# Spec 6: OAuth + Hardening

> Browser auth flow, token refresh, omai doctor, cross-platform builds, testkit, error quality

## Dependency Graph Position

```
Spec 1: Foundation
  │
  ├── Spec 2: Vault ──────────┐
  │                            │
  ├── Spec 3: OpenAPI ─────────┼── Spec 5: CLI Integration
  │                            │
  ├── Spec 4: MCP ─────────────┘
  │
  └── (all above) ── Spec 6: OAuth + Hardening ◄── YOU ARE HERE
```

**Depends on:** All previous specs (1–5). This is the final spec that ties everything together.
**Blocks:** Nothing — this is the release-readiness spec.

## Goal

Add OAuth browser-based authentication, token refresh, full `omai doctor` diagnostics, cross-platform build targets, comprehensive end-to-end test fixtures in `omai-testkit`, and a quality pass on error messages and edge cases. After this spec, omai is ready for v1 release.

## Deliverables

### 1. OAuth Browser Auth Flow (`omai auth login`)

Replace the stub from Spec 1. Implements the OAuth 2.0 Authorization Code flow with PKCE for sources that use OAuth.

**Flow:**

```
User runs: omai auth login hubspot

1. Look up OAuth config from source's AuthBinding (or manifest)
   - authorization_url, token_url, client_id, scopes
   - client_secret (from vault, if confidential client)

2. Generate PKCE challenge:
   - code_verifier: 128-byte random string, base64url-encoded
   - code_challenge: SHA-256 of code_verifier, base64url-encoded
   - method: S256

3. Generate random state parameter (CSRF protection)

4. Start local HTTP server on localhost:0 (OS-assigned port)
   - Callback URL: http://localhost:{port}/callback

5. Build authorization URL:
   {auth_url}?
     response_type=code
     &client_id={client_id}
     &redirect_uri=http://localhost:{port}/callback
     &scope={scopes}
     &state={state}
     &code_challenge={code_challenge}
     &code_challenge_method=S256

6. Open browser: open(url) on macOS, xdg-open on Linux, start on Windows

7. Print to stderr:
   "Opening browser for authentication..."
   "If the browser doesn't open, visit: {url}"
   "Waiting for callback..."

8. Wait for callback on local server:
   - GET /callback?code={code}&state={state}
   - Validate state matches
   - Extract authorization code

9. Exchange code for tokens:
   POST {token_url}
   Content-Type: application/x-www-form-urlencoded

   grant_type=authorization_code
   &code={code}
   &redirect_uri=http://localhost:{port}/callback
   &client_id={client_id}
   &code_verifier={code_verifier}

10. Parse token response:
    - access_token → store in vault as {source}:access_token
    - refresh_token → store in vault as {source}:refresh_token (if present)
    - expires_in → store expiry timestamp in vault metadata
    - token_type → verify it's "bearer"

11. Serve success page to browser:
    "<html><body><h1>Authentication successful!</h1><p>You can close this window.</p></body></html>"

12. Shut down local server.

13. Print to stderr:
    "Authentication successful for 'hubspot'."
    "Access token stored. Expires in {expires_in}."
```

**Implementation modules:**

```rust
// omai-vault/src/oauth.rs (or omai-cli/src/oauth.rs)

pub struct OAuthConfig {
    pub authorization_url: String,
    pub token_url: String,
    pub client_id: String,
    pub client_secret: Option<SecretHandle>,  // for confidential clients
    pub scopes: Vec<String>,
    pub redirect_uri: Option<String>,         // override auto-detected
}

pub struct OAuthTokens {
    pub access_token: String,
    pub refresh_token: Option<String>,
    pub expires_at: Option<u64>,  // unix timestamp
    pub token_type: String,
}

pub fn start_oauth_flow(
    config: &OAuthConfig,
    vault: &Vault,
) -> Result<OAuthTokens, OmaiError>;

pub fn exchange_code(
    config: &OAuthConfig,
    code: &str,
    code_verifier: &str,
    redirect_uri: &str,
    vault: &Vault,
) -> Result<OAuthTokens, OmaiError>;
```

**Local server:** Use `std::net::TcpListener` for the callback server. No need for a full HTTP framework — parse the raw GET request manually (it's just a query string on a fixed path). Synchronous, blocking, single-threaded.

**Browser opening:** Use the `open` crate for cross-platform browser launch, or shell out to `open` (macOS), `xdg-open` (Linux), `start` (Windows).

### 2. Token Refresh

Automatic access token refresh when a refresh token is available and the access token has expired (or is about to expire).

**Flow (integrated into adapter execution):**

```
Before making API request:
1. Check if source uses OAuth auth
2. Load access token from vault
3. Check expiry timestamp from vault metadata
4. If expired (or within 60-second buffer):
   a. Load refresh token from vault
   b. If refresh token exists:
      POST {token_url}
      grant_type=refresh_token
      &refresh_token={refresh_token}
      &client_id={client_id}
   c. Parse response → update access_token (and optionally new refresh_token)
   d. Store updated tokens in vault
   e. Print to stderr: "omai: token refreshed for 'hubspot'"
5. Use the (refreshed) access token for the request
```

**Token refresh module:**

```rust
// omai-vault/src/oauth.rs

pub fn refresh_token_if_needed(
    source_name: &str,
    config: &OAuthConfig,
    vault: &Vault,
) -> Result<SecretValue, OmaiError>;
```

**Edge cases:**
- Refresh token also expired → error with suggestion to re-run `omai auth login`.
- No refresh token → use access token as-is (it either works or the API returns 401).
- Token refresh fails → try the existing access token anyway (some APIs have longer grace periods).
- Concurrent refresh (multiple omai invocations) → last-write-wins on vault. Acceptable for v1.

### 3. `omai auth rotate <source>`

Replace the stub from Spec 1.

**Behavior depends on auth type:**

- **OAuth:** Run the full `omai auth login` flow again (re-authenticate).
- **API Key / Bearer Token:** Prompt for new value (same as `omai auth set`).
- **Basic Auth:** Prompt for new username + password.

Print to stderr: "Credentials rotated for '{source}'."

### 4. `omai doctor` — Full Diagnostics

Replace the stub from Spec 1 with comprehensive health checks.

**Output:**

```
omai doctor

System:
  version:     0.1.0
  platform:    aarch64-apple-darwin
  data dir:    ~/.local/share/omai/ (exists, writable)
  config dir:  ~/.config/omai/ (exists, writable)

Vault:
  key file:    present (mode 0600)
  vault file:  present (3 secrets)
  encryption:  AES-256-GCM, decryptable

Sources: 3 installed
  hubspot:     openapi, 47 ops, auth OK, last sync 2h ago
  stripe:      openapi, 120 ops, auth MISSING, last sync 1d ago
  github-mcp:  mcp (stdio), 5 tools, auth OK, last sync 5m ago

Connectivity:
  hubspot:     https://api.hubspot.com → 200 OK (120ms)
  stripe:      https://api.stripe.com → 200 OK (85ms)
  github-mcp:  npx @github/mcp → spawns OK

Issues:
  ⚠ stripe: no credentials configured. Run `omai auth set stripe`.
  ⚠ github-mcp: last sync was 5 days ago. Run `omai source sync github-mcp`.
```

**Checks:**

| Check | What | Pass | Fail |
|-------|------|------|------|
| Data directory | Exists and writable | ✓ | Create or report permissions |
| Config directory | Exists and writable | ✓ | Create or report permissions |
| Vault key | File exists, correct permissions | ✓ present (mode 0600) | ✗ missing / bad permissions |
| Vault decrypt | Can decrypt vault file | ✓ decryptable | ✗ corrupt / wrong key |
| Secret count | How many secrets stored | N secrets | — |
| Source count | How many sources installed | N installed | — |
| Source auth | Each source has credentials | auth OK | auth MISSING |
| Source compile | Compiled artifact loadable | ✓ | ✗ corrupt compiled artifact |
| Index health | Index matches filesystem | ✓ | ⚠ stale (auto-rebuild offered) |
| Connectivity | Can reach base URL | 200 OK (Nms) | ✗ timeout / error |
| MCP stdio | Can spawn and initialize | spawns OK | ✗ spawn failed |

**`--json` flag:** Full diagnostic output as JSON.

**`--fix` flag (optional v1):** Auto-fix simple issues:
- Missing directories → create them.
- Stale index → rebuild.
- Bad vault key permissions → fix to 0600.

### 5. Cross-Platform Build Targets

**Build matrix:**

| Target | Triple | Notes |
|--------|--------|-------|
| Linux x86_64 | `x86_64-unknown-linux-musl` | Static binary, no libc dependency |
| Linux ARM | `aarch64-unknown-linux-musl` | For ARM servers / Raspberry Pi |
| macOS Intel | `x86_64-apple-darwin` | |
| macOS ARM | `aarch64-apple-darwin` | M1/M2/M3 |
| Windows | `x86_64-pc-windows-msvc` | |

**CI configuration (GitHub Actions):**

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo test --workspace

  build:
    strategy:
      matrix:
        include:
          - target: x86_64-unknown-linux-musl
            os: ubuntu-latest
          - target: aarch64-unknown-linux-musl
            os: ubuntu-latest
          - target: x86_64-apple-darwin
            os: macos-latest
          - target: aarch64-apple-darwin
            os: macos-latest
          - target: x86_64-pc-windows-msvc
            os: windows-latest
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}
      - run: cargo build --release --target ${{ matrix.target }}
      - uses: actions/upload-artifact@v4
        with:
          name: omai-${{ matrix.target }}
          path: target/${{ matrix.target }}/release/omai*

  release:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: [test, build]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
      - uses: softprops/action-gh-release@v2
        with:
          files: omai-*/omai*
```

**Platform-specific code:**
- Vault key permissions: `chmod 0600` on Unix, skip on Windows.
- Browser opening: `open` (macOS), `xdg-open` (Linux), `cmd /c start` (Windows).
- Config directories: `dirs` crate handles this.
- Path separators: use `std::path::PathBuf` everywhere (already done).

**Musl build notes:**
- `aes-gcm` uses hardware AES instructions when available (auto-detected via `cpuid`). On musl, this works fine.
- `ureq` with musl requires `rustls` (not OpenSSL). Add `ureq = { version = "2", features = ["tls"] }` or ensure `rustls` is the default TLS backend.
- Cross-compilation for `aarch64-unknown-linux-musl` may need `cross` tool or Docker.

### 6. `omai-testkit` — End-to-End Test Infrastructure

Flesh out the `omai-testkit` crate from its Spec 1 shell into a full test infrastructure.

**Components:**

#### Mock HTTP Server (`omai-testkit/src/fixtures.rs`)

```rust
pub struct MockServer {
    addr: std::net::SocketAddr,
    handle: std::thread::JoinHandle<()>,
}

impl MockServer {
    /// Start a mock HTTP server that serves canned responses
    pub fn start(routes: Vec<MockRoute>) -> Self;

    /// Get the server's base URL
    pub fn url(&self) -> String;

    /// Shut down the server
    pub fn shutdown(self);
}

pub struct MockRoute {
    pub method: String,
    pub path: String,
    pub response_status: u16,
    pub response_body: String,
    pub response_headers: Vec<(String, String)>,
}
```

Use `std::net::TcpListener` + manual HTTP parsing (or `tiny_http` crate). Keep it minimal — these are test servers, not production HTTP servers.

#### Mock MCP Server (`omai-testkit/src/mock_mcp.rs`)

```rust
pub struct MockMcpServer {
    /// Path to the mock server binary/script
    pub command: String,
    pub args: Vec<String>,
}

impl MockMcpServer {
    /// Create a mock that responds to initialize, tools/list, and tools/call
    pub fn with_tools(tools: Vec<McpTool>, responses: HashMap<String, serde_json::Value>) -> Self;
}
```

Implement as a simple Rust binary in `omai-testkit` that reads JSON-RPC from stdin and writes to stdout. Compile as part of the test build.

#### Fake Vault (`omai-testkit/src/fake_vault.rs`)

```rust
pub struct FakeVault {
    secrets: HashMap<String, String>,
}

impl FakeVault {
    pub fn new() -> Self;
    pub fn with_secret(mut self, handle: &str, value: &str) -> Self;
    // Implements the same resolve interface as Vault
}
```

In-memory vault for testing — no file I/O, no encryption. Used in unit tests that need auth resolution without the full vault stack.

#### Fake Source (`omai-testkit/src/fake_source.rs`)

```rust
pub struct FakeSource;

impl FakeSource {
    /// Create a pre-compiled OpenAPI source with N operations
    pub fn openapi(name: &str, operations: usize) -> (SourceManifest, CompiledSource);

    /// Create a pre-compiled MCP source with N tools
    pub fn mcp(name: &str, tools: usize) -> (SourceManifest, CompiledSource);

    /// Install a fake source into the given data directory
    pub fn install(dirs: &OmaiDirs, name: &str, manifest: &SourceManifest, compiled: &CompiledSource) -> Result<(), OmaiError>;
}
```

#### Test Fixture Files

```
fixtures/
  openapi/
    petstore-v3.json          # Petstore OpenAPI 3.0
    petstore-v2.json          # Petstore Swagger 2.0
    petstore.yaml             # YAML variant
    minimal.json              # 1 path, 1 operation
    complex-refs.json         # deep $ref chains
    circular-refs.json        # circular $ref
    large-spec.json           # 100+ operations (compile performance)
    broken-spec.json          # missing required fields
    no-operation-ids.json     # operations without operationId
  mcp/
    simple-tools.json         # 3 basic tool definitions
    complex-schemas.json      # tools with nested inputSchema
    no-tools.json             # server with empty tool list
```

### 7. Error Quality Pass

Review and improve every error message in the codebase.

**Checklist:**

- [ ] Every error variant in `OmaiError` has a clear, user-friendly message.
- [ ] Every error includes a suggestion for what to do next.
- [ ] No error message contains file paths that are implementation details (e.g., no `bincode deserialization failed at offset 42`).
- [ ] No error message contains secret values.
- [ ] Network errors include the URL that failed.
- [ ] Auth errors suggest `omai auth set` or `omai auth login`.
- [ ] Missing source errors list installed sources.
- [ ] Missing parameter errors show usage hint.
- [ ] Compile errors (bad spec) include the problematic path/operation.
- [ ] All errors are tested (at least one test per error variant).

**Error message template:**

```
omai: error: {what happened}

  {context or details}
  {suggestion: Run `omai <command>` to fix.}
```

### 8. Edge Case Hardening

Test and handle these edge cases:

| Scenario | Expected behavior |
|----------|-------------------|
| No sources installed | `omai --help` shows only global commands. `omai source list` shows helpful message. |
| Source with 0 operations | Compile warning. Source appears in list but has no subcommands. |
| Source with 1000+ operations | Compiles (may take a few seconds). Help output paginated or summarized. |
| Very long parameter values | Passed correctly to HTTP request / MCP call. |
| Unicode in source names | Rejected (kebab-case ASCII only). |
| Unicode in parameter values | Passed through correctly. |
| Empty response body | Stdout is empty (no output). Exit code based on status. |
| Binary response body | Written as raw bytes to stdout. |
| Network timeout | Error after ureq's default timeout. |
| DNS resolution failure | Clear error message. |
| TLS certificate error | Clear error message with suggestion to check URL. |
| Vault key deleted while omai running | Error on next secret resolve attempt. |
| Index file deleted while omai running | Rebuild from filesystem. |
| Disk full during write | IO error propagated clearly. |
| SIGPIPE (piped to head) | Graceful exit, no panic. |
| Ctrl+C during execution | Graceful exit, child processes killed. |

**SIGPIPE handling:** Set SIGPIPE to SIG_DFL on Unix so piping to `head` doesn't cause a panic. This is the standard behavior for CLI tools.

```rust
// main.rs, first thing
#[cfg(unix)]
unsafe {
    libc::signal(libc::SIGPIPE, libc::SIG_DFL);
}
```

**Ctrl+C handling:** Use `ctrlc` crate to register a handler that kills child processes (MCP stdio) before exiting.

## Dependencies (Cargo.toml additions)

```toml
# workspace.dependencies additions
open = "5"              # cross-platform browser open
sha2 = "0.10"           # SHA-256 for PKCE (may already be in workspace from Spec 3)
ctrlc = "3"             # Ctrl+C handling

# Optional for testkit
tiny_http = "0.12"      # simple HTTP server for test fixtures

# omai-cli/Cargo.toml additions
open = { workspace = true }
ctrlc = { workspace = true }

# omai-testkit/Cargo.toml
[dependencies]
omai-core = { path = "../omai-core" }
omai-vault = { path = "../omai-vault" }
omai-adapter = { path = "../omai-adapter" }
serde = { workspace = true }
serde_json = { workspace = true }
bincode = { workspace = true }
tiny_http = { workspace = true }
```

## Implementation Notes

- **OAuth server is synchronous:** The local callback server uses `TcpListener::accept()` in a loop with a timeout. No async. One connection at a time. This is fine for a callback server that handles one request.
- **PKCE is mandatory:** Even if the server doesn't require it, always send PKCE parameters. This is the current best practice and prevents auth code interception attacks.
- **Token storage in vault:** Access tokens and refresh tokens use compound handles: `{source}:access_token`, `{source}:refresh_token`. The vault metadata stores `expires_at` as a string in the metadata HashMap.
- **Refresh happens pre-request:** The adapter execution path calls `refresh_token_if_needed()` before building the HTTP request. This adds ~50ms for the vault read + expiry check (no network if token is fresh).
- **`omai-testkit` is dev-only:** The `omai-testkit` crate is listed in `[dev-dependencies]` of other crates. It's never compiled into the release binary.
- **CI matrix:** GitHub Actions free tier provides macOS, Linux, and Windows runners. Cross-compilation for `aarch64-linux-musl` may need a cross-compilation setup or QEMU.

## Acceptance Criteria

1. `omai auth login hubspot` opens browser, receives callback, stores tokens.
2. Token refresh happens automatically when access token expires.
3. `omai auth rotate hubspot` re-authenticates for OAuth sources.
4. `omai doctor` prints comprehensive diagnostics for all components.
5. `omai doctor --json` outputs diagnostics as valid JSON.
6. `omai doctor` detects and reports: missing vault key, corrupt index, sources without auth, unreachable APIs.
7. CI builds produce binaries for all 5 targets (Linux x64/ARM, macOS x64/ARM, Windows).
8. All binaries pass tests on their native platform.
9. `omai-testkit` provides working mock HTTP server, mock MCP server, fake vault, and fake sources.
10. End-to-end test: install a source (mock server), execute a command, verify stdout output.
11. End-to-end test: install MCP source (mock stdio server), execute tool, verify output.
12. Every error message is user-friendly, actionable, and secret-free.
13. SIGPIPE handling: `omai hubspot contacts list | head -1` exits cleanly.
14. Ctrl+C during MCP execution kills child process.
15. All fixture files in `fixtures/` are present and used by tests.
16. `cargo test --workspace` passes on Linux, macOS, and Windows.
17. `cargo clippy --workspace` passes with no warnings.
18. Release binary size is reasonable (< 15MB for Linux musl static binary).

## Files Changed

```
NEW  crates/omai-cli/src/oauth.rs                      (OAuth flow, callback server, browser open)
EDIT crates/omai-cli/src/dispatch.rs                    (wire up auth login, auth rotate, full doctor)
EDIT crates/omai-cli/src/auth.rs                        (auth login, auth rotate handlers)
NEW  crates/omai-cli/src/doctor.rs                      (full diagnostics)
EDIT crates/omai-cli/src/main.rs                        (SIGPIPE, Ctrl+C, signal handling)
NEW  crates/omai-vault/src/oauth.rs                     (token refresh, OAuth token management)
EDIT crates/omai-vault/src/store.rs                     (token storage with expiry metadata)
EDIT crates/omai-adapter/src/openapi/execute.rs         (pre-request token refresh)
EDIT crates/omai-adapter/src/mcp/execute.rs             (pre-request token refresh for HTTP MCP)
EDIT crates/omai-testkit/Cargo.toml                     (add dependencies)
EDIT crates/omai-testkit/src/lib.rs                     (module declarations)
NEW  crates/omai-testkit/src/fixtures.rs                (MockServer, MockRoute)
NEW  crates/omai-testkit/src/mock_mcp.rs                (MockMcpServer)
NEW  crates/omai-testkit/src/fake_vault.rs              (FakeVault)
NEW  crates/omai-testkit/src/fake_source.rs             (FakeSource)
NEW  fixtures/openapi/petstore-v3.json
NEW  fixtures/openapi/petstore-v2.json
NEW  fixtures/openapi/petstore.yaml
NEW  fixtures/openapi/minimal.json
NEW  fixtures/openapi/complex-refs.json
NEW  fixtures/openapi/circular-refs.json
NEW  fixtures/openapi/large-spec.json
NEW  fixtures/openapi/broken-spec.json
NEW  fixtures/openapi/no-operation-ids.json
NEW  fixtures/mcp/simple-tools.json
NEW  fixtures/mcp/complex-schemas.json
NEW  fixtures/mcp/no-tools.json
NEW  .github/workflows/ci.yml
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_pkce_challenge` | oauth | code_verifier and code_challenge generated correctly |
| `test_pkce_s256_method` | oauth | S256 hash matches expected value |
| `test_state_generation` | oauth | state is random and URL-safe |
| `test_callback_server_start` | oauth | local server starts and binds to a port |
| `test_callback_parse_code` | oauth | GET /callback?code=X&state=Y parsed correctly |
| `test_callback_state_mismatch` | oauth | wrong state → error |
| `test_token_exchange` | oauth | code → tokens via mock HTTP server |
| `test_token_exchange_error` | oauth | bad code → error response handled |
| `test_token_storage` | oauth | tokens stored in vault with correct handles |
| `test_token_refresh_needed` | oauth | expired token triggers refresh |
| `test_token_refresh_not_needed` | oauth | fresh token skips refresh |
| `test_token_refresh_success` | oauth | refresh returns new access token, stored in vault |
| `test_token_refresh_failure` | oauth | failed refresh returns clear error |
| `test_token_refresh_no_refresh_token` | oauth | no refresh token → use access token as-is |
| `test_auth_rotate_oauth` | cli | rotate re-runs OAuth flow |
| `test_auth_rotate_apikey` | cli | rotate prompts for new API key |
| `test_doctor_all_healthy` | doctor | all checks pass → clean output |
| `test_doctor_no_vault` | doctor | missing vault key reported |
| `test_doctor_no_sources` | doctor | no sources → clean message |
| `test_doctor_missing_auth` | doctor | source without auth flagged |
| `test_doctor_stale_index` | doctor | stale index detected |
| `test_doctor_connectivity` | doctor | mock server connectivity check |
| `test_doctor_json_output` | doctor | --json returns valid JSON |
| `test_mock_http_server` | testkit | mock server serves canned responses |
| `test_mock_mcp_server` | testkit | mock MCP server handles lifecycle |
| `test_fake_vault_resolve` | testkit | fake vault returns pre-set secrets |
| `test_fake_source_install` | testkit | fake source creates correct filesystem layout |
| `test_e2e_openapi_add_and_execute` | e2e | full flow: add source → execute → verify stdout |
| `test_e2e_mcp_add_and_execute` | e2e | full flow: add MCP source → execute → verify stdout |
| `test_e2e_help_json` | e2e | install source → help --json → valid schema |
| `test_e2e_jq_filter` | e2e | execute → --jq → filtered output |
| `test_e2e_auth_set_and_execute` | e2e | auth set → execute → auth header present |
| `test_e2e_include_headers_redaction` | e2e | auth header in response → [REDACTED] |
| `test_sigpipe_graceful` | hardening | pipe to head doesn't panic |
| `test_empty_response_body` | hardening | empty body → empty stdout, exit 0 |
| `test_unicode_param_values` | hardening | unicode in params passed through |
| `test_unicode_source_names_rejected` | hardening | non-ASCII names rejected |
| `test_binary_response_body` | hardening | binary written as raw bytes |
| `test_clippy_clean` | ci | cargo clippy --workspace has no warnings |
| `test_no_unwrap_in_lib` | ci | grep for unwrap() in library crates → none |
