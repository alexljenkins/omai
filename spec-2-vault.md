# Spec 2: Vault

> Encrypted store, key management, SecretHandle resolution, auth set/auth status, redaction

## Dependency Graph Position

```
Spec 1: Foundation
  │
  ├── Spec 2: Vault ◄── YOU ARE HERE
  │       │
  │       ├── Spec 3: OpenAPI (uses vault for auth injection)
  │       ├── Spec 4: MCP (uses vault for env var injection)
  │       └── Spec 5: CLI Integration (uses vault for header redaction)
  │
  └── Spec 6: OAuth + Hardening (extends vault with token storage)
```

**Depends on:** Spec 1 (Foundation) — needs `OmaiDirs`, `SecretHandle`, `AuthType`, `OmaiError::Vault`.
**Blocks:** Specs 3, 4, 5 (they need secret resolution for authenticated requests and redaction).

## Goal

Implement the encrypted local vault that stores API keys, tokens, and credentials. Provide a clean API for storing secrets, resolving `SecretHandle` references at execution time, and redacting secret values from output. Wire up `omai auth set` and `omai auth status` CLI commands.

After this spec, a human can store credentials and verify they're configured. Adapters (Specs 3/4) will call the vault API to inject credentials into HTTP requests.

## Threat Model Recap

The primary threat actor is an **AI agent** that:
- Runs `omai` commands and reads stdout/stderr
- Can run shell commands and read files on the system
- Should use authenticated APIs without ever seeing credentials

The vault doesn't need to be impenetrable — it needs to ensure secrets never appear in agent-visible surfaces (stdout, stderr, help output, compiled artifacts, error messages).

## Deliverables

### 1. Vault Key Management (`omai-vault/src/key.rs`)

**Key generation:**
- Generate a cryptographically random 256-bit (32-byte) key using `rand` crate's `OsRng`.
- Write to `~/.config/omai/.vault-key` with file mode `0600` (Unix) via `std::fs::set_permissions`.
- On Windows, rely on default user-only ACL (no chmod equivalent needed for v1).

**Key loading:**
- Read the key file into a 32-byte array.
- Validate length (exactly 32 bytes).
- Return as `VaultKey` newtype.

**Key lifecycle:**
- Generated on first `omai auth set` if it doesn't exist.
- Never regenerated, rotated, or deleted by normal operations.
- If key file is missing and vault file exists, that's an error (orphaned vault).

```rust
pub struct VaultKey([u8; 32]);

impl VaultKey {
    pub fn generate() -> Self;
    pub fn load(path: &Path) -> Result<Self, OmaiError>;
    pub fn save(&self, path: &Path) -> Result<(), OmaiError>;
    pub fn exists(path: &Path) -> bool;
}

impl Drop for VaultKey {
    fn drop(&mut self) {
        // Zero the key bytes on drop
        self.0.iter_mut().for_each(|b| *b = 0);
    }
}
```

**Security rules for the key file:**
- Never log, print, or include the key path in `--help` output.
- Never reference in error messages shown to users (use generic "vault key not found" without the path).
- The `Drop` impl zeros key bytes — defense in depth, not a guarantee.

### 2. Encrypted Store (`omai-vault/src/store.rs`)

The vault is a single encrypted file at `~/.local/share/omai/vault.enc`.

**Internal structure (decrypted):**

```rust
#[derive(Debug, Serialize, Deserialize)]
struct VaultContents {
    version: u32,  // always 1 for now
    secrets: HashMap<String, SecretEntry>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
struct SecretEntry {
    /// The secret value (plaintext when decrypted in memory)
    value: String,
    /// What kind of secret this is
    secret_type: SecretType,
    /// When this secret was stored
    stored_at: u64,
    /// Optional metadata
    metadata: HashMap<String, String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum SecretType {
    ApiKey,
    BearerToken,
    BasicAuthUsername,
    BasicAuthPassword,
    OAuthClientId,
    OAuthClientSecret,
    OAuthAccessToken,
    OAuthRefreshToken,
}
```

**Encryption scheme: AES-256-GCM**

- Use `aes-gcm` crate.
- Each write generates a fresh 96-bit (12-byte) random nonce.
- File format: `[12 bytes nonce][remaining bytes ciphertext+tag]`
- AES-256-GCM provides authenticated encryption — tampered ciphertext is detected.

**Store operations:**

```rust
pub struct Vault {
    dirs: OmaiDirs,
}

impl Vault {
    pub fn new(dirs: OmaiDirs) -> Self;

    /// Store a secret. Creates key file and vault file if they don't exist.
    pub fn set(&self, handle: &str, value: &str, secret_type: SecretType) -> Result<(), OmaiError>;

    /// Resolve a SecretHandle to its plaintext value. Decrypts vault, reads one secret, zeros memory.
    pub fn resolve(&self, handle: &SecretHandle) -> Result<SecretValue, OmaiError>;

    /// Check if a secret exists without decrypting its value.
    pub fn exists(&self, handle: &str) -> Result<bool, OmaiError>;

    /// List all secret handles with their types and timestamps (never values).
    pub fn list(&self) -> Result<Vec<SecretStatus>, OmaiError>;

    /// Remove a secret by handle.
    pub fn remove(&self, handle: &str) -> Result<bool, OmaiError>;

    /// Check vault health (key exists, vault decryptable, etc.)
    pub fn health(&self) -> VaultHealth;
}
```

**`SecretValue` wrapper:**

```rust
pub struct SecretValue(String);

impl SecretValue {
    pub fn expose(&self) -> &str;
}

impl Drop for SecretValue {
    fn drop(&mut self) {
        // Zero the string bytes on drop
        unsafe {
            let bytes = self.0.as_bytes_mut();
            bytes.iter_mut().for_each(|b| *b = 0);
        }
    }
}

impl std::fmt::Debug for SecretValue {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "SecretValue(***)")
    }
}

impl std::fmt::Display for SecretValue {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "***")
    }
}
```

- `Debug` and `Display` never show the value — even accidental `println!("{:?}", secret)` is safe.
- `Drop` zeros the backing bytes.
- `expose()` is the only way to access the plaintext — makes it grep-able in code review.

**Read/write flow:**

```
Write:
  1. Load (or generate) VaultKey
  2. Read + decrypt existing vault (or start with empty VaultContents)
  3. Insert/update the secret entry
  4. Serialize VaultContents to bincode
  5. Generate fresh 12-byte nonce
  6. Encrypt with AES-256-GCM
  7. Write [nonce][ciphertext] to vault.enc.tmp
  8. Rename to vault.enc (atomic)

Read (resolve):
  1. Load VaultKey
  2. Read vault.enc
  3. Split into [12-byte nonce][ciphertext]
  4. Decrypt with AES-256-GCM
  5. Deserialize VaultContents
  6. Look up the requested handle
  7. Return SecretValue (or error)
  8. VaultContents dropped -> memory freed (not explicitly zeroed in v1, but SecretValue is)
```

### 3. SecretHandle Resolution (`omai-vault/src/handle.rs`)

The handle module provides the bridge between the type system (`SecretHandle` from omai-core) and the vault store.

```rust
/// Status of a stored secret (never contains the value)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecretStatus {
    pub handle: String,
    pub secret_type: SecretType,
    pub stored_at: u64,
    pub metadata: HashMap<String, String>,
}

/// Health check result
#[derive(Debug)]
pub struct VaultHealth {
    pub key_exists: bool,
    pub vault_exists: bool,
    pub vault_decryptable: bool,
    pub secret_count: usize,
    pub error: Option<String>,
}
```

### 4. Redaction (`omai-vault/src/redact.rs`)

When `--include-headers` is used, response headers must be redacted against stored secrets.

```rust
pub struct Redactor {
    /// All secret values currently in the vault (loaded once, used for matching)
    secret_values: Vec<String>,
}

impl Redactor {
    /// Load all secret values from the vault for redaction matching
    pub fn from_vault(vault: &Vault) -> Result<Self, OmaiError>;

    /// Redact any occurrence of a stored secret value in the input string
    pub fn redact(&self, input: &str) -> String;
}

impl Drop for Redactor {
    fn drop(&mut self) {
        for val in &mut self.secret_values {
            unsafe {
                val.as_bytes_mut().iter_mut().for_each(|b| *b = 0);
            }
        }
    }
}
```

Redaction replaces matching substrings with `[REDACTED]`. Matching is exact byte-for-byte (no fuzzy matching). This catches:
- API keys echoed in response headers
- Bearer tokens in `Authorization` echo headers
- Any other secret value that appears in header values

**Note:** Redaction is conservative — if a secret value is very short (< 8 chars), it might false-positive on common strings. Document this as a known limitation. In practice, API keys and tokens are long enough that this isn't an issue.

### 5. CLI: `omai auth set` (`omai-cli`)

Replace the stub from Spec 1 with a working implementation.

**Usage:**

```bash
omai auth set <source>                              # interactive prompt
omai auth set <source> --api-key-env HUBSPOT_KEY    # read from env var
omai auth set <source> --bearer-env TOKEN_VAR       # bearer token from env
omai auth set <source> --basic                      # prompt for username + password
```

**Flow (interactive):**

1. Validate source name (doesn't need to be installed yet — you can pre-configure auth).
2. Prompt: "Auth type for '{source}': (1) API Key (2) Bearer Token (3) Basic Auth"
3. Prompt for the secret value (stdin, no echo).
4. If API Key: prompt for header name (default: `Authorization` with `ApiKey ` prefix, or custom).
5. Store in vault with handle = source name (e.g., `hubspot`).
6. Write/update the auth schema in the source manifest if the source is installed.
7. Print confirmation to stderr: `Credentials stored for '{source}'.`

**Flow (env var):**

1. Read the named environment variable.
2. If empty/unset, error.
3. Store the value in vault.
4. Print confirmation to stderr.

**Security rules:**
- Never echo the secret value.
- Never accept secrets as command-line flags (except env var *names*).
- The `--api-key-env` flag takes the *name* of the env var, not the value.

### 6. CLI: `omai auth status` (`omai-cli`)

Replace the stub from Spec 1.

**Usage:**

```bash
omai auth status            # all sources
omai auth status hubspot    # specific source
```

**Output:**

```
Auth status:
  hubspot     API key    configured  (stored 2h ago)
  stripe      Bearer     configured  (stored 3d ago)
  github      Basic      configured  (stored 1w ago)
  linear      -          not configured
```

With `--json`:
```json
[
  {
    "source": "hubspot",
    "type": "api_key",
    "configured": true,
    "stored_at": "2025-01-15T10:30:00Z"
  }
]
```

**Rules:**
- Never show secret values.
- Show sources that are installed but have no credentials.
- Show credentials that exist for sources that aren't installed (orphaned).

### 7. CLI: `omai auth remove <source>`

New command not in the Spec 1 stub (referenced by `omai source remove` messaging).

- Remove the vault entry for the given source.
- Print confirmation.
- Does not remove the source itself.

## Dependencies (Cargo.toml additions)

```toml
# workspace.dependencies additions
aes-gcm = "0.10"
rand = "0.8"

# omai-vault/Cargo.toml
[dependencies]
omai-core = { path = "../omai-core" }
aes-gcm = { workspace = true }
rand = { workspace = true }
serde = { workspace = true }
bincode = { workspace = true }
```

## Implementation Notes

- **No async:** All vault operations are synchronous file I/O.
- **File locking:** v1 does not implement file locking on the vault. Concurrent `omai auth set` calls could race, but this is a human-only operation unlikely to be concurrent. Document as known limitation.
- **Memory zeroing:** `SecretValue` and `VaultKey` zero on drop via `Drop` impls. This is best-effort defense in depth — Rust's allocator may copy data, and the OS may swap pages. Not a security guarantee, but raises the bar.
- **No `zeroize` crate in v1:** The manual zeroing is sufficient for the threat model. Can upgrade to `zeroize` crate later for more robust guarantees.
- **Vault format versioning:** `VaultContents.version` field allows future format migrations without breaking existing vaults.

## Acceptance Criteria

1. `omai auth set hubspot --api-key-env TEST_KEY` stores a secret when `TEST_KEY` is set.
2. `omai auth status` shows the stored credential without revealing its value.
3. `omai auth status --json` outputs structured JSON.
4. `omai auth remove hubspot` removes the credential.
5. Vault file is encrypted — `cat vault.enc` shows binary garbage.
6. Vault key file has mode `0600` on Unix.
7. Vault key path never appears in any command output or help text.
8. `SecretHandle` resolution returns the correct plaintext value.
9. `Redactor` correctly replaces secret values with `[REDACTED]`.
10. `SecretValue` debug/display output never shows the value.
11. Decryption with wrong key fails with authentication error (AES-GCM tag check).
12. Missing vault key with existing vault file produces clear error.
13. Vault round-trips: set a secret, resolve it, get the same value back.
14. All error messages from vault operations never contain secret values.

## Files Changed

```
EDIT crates/omai-vault/Cargo.toml          (add dependencies)
EDIT crates/omai-vault/src/lib.rs          (module declarations, public API)
NEW  crates/omai-vault/src/key.rs          (VaultKey generation, load, save)
NEW  crates/omai-vault/src/store.rs        (Vault struct, set/resolve/list/remove)
NEW  crates/omai-vault/src/handle.rs       (SecretStatus, VaultHealth)
NEW  crates/omai-vault/src/redact.rs       (Redactor for header redaction)
EDIT crates/omai-cli/src/dispatch.rs       (wire up auth commands)
NEW  crates/omai-cli/src/auth.rs           (auth set, auth status, auth remove handlers)
EDIT crates/omai-cli/Cargo.toml            (add omai-vault dependency)
EDIT Cargo.toml                            (workspace dependency additions)
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_key_generate` | key | generated key is 32 bytes |
| `test_key_save_load_roundtrip` | key | save then load returns same key |
| `test_key_file_permissions` | key | file mode is 0600 on Unix |
| `test_key_zeroed_on_drop` | key | key bytes are zeroed after drop (best effort check) |
| `test_vault_set_resolve` | store | store a secret, resolve it, values match |
| `test_vault_set_overwrite` | store | setting same handle twice overwrites |
| `test_vault_resolve_missing` | store | resolving nonexistent handle returns error |
| `test_vault_remove` | store | remove entry, subsequent resolve fails |
| `test_vault_list` | store | list returns all handles with types, no values |
| `test_vault_empty` | store | operations on nonexistent vault file work (create on first set) |
| `test_vault_wrong_key` | store | decrypt with wrong key fails with auth error |
| `test_vault_corrupt_file` | store | tampered ciphertext fails decryption |
| `test_vault_atomic_write` | store | write uses temp file + rename |
| `test_vault_health_all_good` | handle | health check passes when everything is configured |
| `test_vault_health_no_key` | handle | health check reports missing key |
| `test_vault_health_orphaned` | handle | vault exists but no key -> specific error |
| `test_secret_value_debug` | store | Debug output shows `***` not the value |
| `test_secret_value_display` | store | Display output shows `***` not the value |
| `test_redactor_exact_match` | redact | redacts exact secret value in header string |
| `test_redactor_multiple_secrets` | redact | redacts multiple different secrets in one string |
| `test_redactor_no_match` | redact | non-secret strings pass through unchanged |
| `test_redactor_partial_match` | redact | doesn't redact partial matches of long secrets |
| `test_auth_set_from_env` | cli | `auth set --api-key-env` reads from env and stores |
| `test_auth_status_output` | cli | status shows configured sources without values |
| `test_auth_status_json` | cli | `--json` output is valid JSON with expected fields |
