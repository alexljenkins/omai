# Spec 1: Foundation

> Workspace, core types, config dirs, index, clap skeleton, naming utilities

## Dependency Graph Position

```
Spec 1: Foundation (solo, everything depends on this)
  │
  ├── Spec 2: Vault
  ├── Spec 3: OpenAPI
  ├── Spec 4: MCP
  ├── Spec 5: CLI Integration
  └── Spec 6: OAuth + Hardening
```

**Depends on:** Nothing — this is the base layer.
**Blocks:** All other specs.

## Goal

Stand up the Rust workspace with all 5 crates, define the shared type system that every other spec builds on, implement the filesystem/config layout, source index, naming utilities, and a working clap skeleton with `omai --help`, `omai source list`, `omai source remove`, and `omai doctor` (stub).

After this spec, `cargo build` produces a single `omai` binary that can list/remove sources from the index and render help at every level — but cannot yet install, compile, or execute anything.

## Crates to Create

```
/
  Cargo.toml                    # workspace root
  crates/
    omai-cli/Cargo.toml
    omai-cli/src/main.rs
    omai-cli/src/dispatch.rs
    omai-cli/src/output.rs
    omai-cli/src/help.rs
    omai-core/Cargo.toml
    omai-core/src/lib.rs
    omai-core/src/types.rs
    omai-core/src/config.rs
    omai-core/src/naming.rs
    omai-core/src/index.rs
    omai-core/src/errors.rs
    omai-vault/Cargo.toml
    omai-vault/src/lib.rs
    omai-adapter/Cargo.toml
    omai-adapter/src/lib.rs
    omai-testkit/Cargo.toml
    omai-testkit/src/lib.rs
```

`omai-vault`, `omai-adapter`, and `omai-testkit` are created as empty crate shells with their `Cargo.toml` and a minimal `lib.rs`. They exist so the workspace compiles and inter-crate dependencies can be declared, but their real implementation is in later specs.

## Workspace Cargo.toml

```toml
[workspace]
resolver = "2"
members = [
  "crates/omai-cli",
  "crates/omai-core",
  "crates/omai-vault",
  "crates/omai-adapter",
  "crates/omai-testkit",
]

[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
bincode = "1"
thiserror = "2"
clap = { version = "4", features = ["derive"] }
```

Each crate's `Cargo.toml` uses `workspace = true` for shared fields and references `workspace.dependencies` where applicable.

## Deliverables

### 1. Core Types (`omai-core/src/types.rs`)

These are the shared types the entire system builds on. Define them now; later specs populate and use them.

```rust
/// Adapter family for a source
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub enum AdapterType {
    OpenApi,
    Mcp,
}

/// Minimal index entry — enough for clap to build subcommands
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct IndexEntry {
    pub name: String,
    pub adapter_type: AdapterType,
    pub command_tree: CommandTree,
    pub last_sync: u64,  // unix timestamp
}

/// Hierarchical command structure for a source
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CommandTree {
    /// resource_name -> list of verb names
    /// e.g. "contacts" -> ["list", "get", "create", "update", "delete"]
    pub resources: BTreeMap<String, Vec<String>>,
    /// top-level operations that don't fit resource/verb form
    /// e.g. ["call-something", "search"]
    pub top_level_ops: Vec<String>,
}

/// Full compiled source artifact (loaded only for the matched source)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompiledSource {
    pub name: String,
    pub adapter_type: AdapterType,
    pub operations: Vec<OperationSpec>,
    pub auth_binding: Option<AuthBinding>,
    pub base_url: Option<String>,
    pub compile_checksum: String,
    pub compiled_at: u64,
}

/// Single executable operation
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OperationSpec {
    pub id: String,                         // unique operation identifier
    pub resource: Option<String>,           // e.g. "contacts" (None for top-level ops)
    pub verb: String,                       // e.g. "list", "get", "create"
    pub summary: Option<String>,            // human-readable description
    pub parameters: Vec<ParamSpec>,
    pub exec: ExecMetadata,                 // adapter-specific execution details
}

/// Parameter definition for CLI and validation
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ParamSpec {
    pub name: String,                       // CLI flag name (kebab-case)
    pub param_type: ParamType,
    pub required: bool,
    pub description: Option<String>,
    pub location: ParamLocation,
    pub default: Option<serde_json::Value>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ParamType {
    String,
    Integer,
    Number,
    Boolean,
    Array,
    Object,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ParamLocation {
    Path,
    Query,
    Header,
    Body,
    ToolInput,   // MCP tool arguments
}

/// Adapter-specific execution metadata
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ExecMetadata {
    Http {
        method: String,
        path_template: String,
        content_type: Option<String>,
    },
    McpTool {
        tool_name: String,
    },
    McpStdio {
        tool_name: String,
        command: String,
        args: Vec<String>,
    },
}

/// How this source authenticates
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AuthBinding {
    pub secret_handle: String,   // vault key reference
    pub auth_type: AuthType,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum AuthType {
    ApiKeyHeader { header_name: String },
    ApiKeyQuery { param_name: String },
    BearerToken,
    BasicAuth,
    OAuth { token_url: Option<String>, scopes: Vec<String> },
}

/// Opaque handle to a vault-stored secret — never contains the secret itself
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq, Hash)]
pub struct SecretHandle(pub String);
```

**Design notes:**
- `CommandTree` uses `BTreeMap` for deterministic ordering in help output.
- `ExecMetadata` is an enum so each adapter carries only its own execution context.
- `SecretHandle` is a newtype wrapping a String key — it never contains secret material.
- All types derive `Serialize`/`Deserialize` for bincode and JSON round-tripping.

### 2. Config Layout (`omai-core/src/config.rs`)

```rust
use dirs;

pub struct OmaiDirs {
    pub data_dir: PathBuf,      // ~/.local/share/omai/
    pub config_dir: PathBuf,    // ~/.config/omai/
    pub sources_dir: PathBuf,   // ~/.local/share/omai/sources/
    pub index_path: PathBuf,    // ~/.local/share/omai/sources/index.bin
    pub vault_path: PathBuf,    // ~/.local/share/omai/vault.enc
    pub vault_key_path: PathBuf,// ~/.config/omai/.vault-key
}
```

- Use the `dirs` crate for platform-appropriate paths.
- `OmaiDirs::new()` constructs all paths.
- `OmaiDirs::ensure()` creates directories if they don't exist (called on write operations).
- All path computation is deterministic and testable (accept optional root override for tests).

### 3. Naming Utilities (`omai-core/src/naming.rs`)

Functions:

- `to_kebab_case(s: &str) -> String` — convert any string to `lower-kebab-case`
- `normalize_verb(method: &str, path: &str, operation_id: Option<&str>) -> String` — map HTTP method + path patterns to standard verbs (`list`, `get`, `create`, `update`, `delete`, `search`, `call`)
- `is_reserved_name(name: &str) -> bool` — check against reserved names: `add`, `source`, `auth`, `doctor`, `help`, `flow`, `session`, `registry`, `config`
- `validate_source_name(name: &str) -> Result<(), OmaiError>` — validates kebab-case, non-empty, non-reserved

Reserved names list as a `const` array.

### 4. Error Types (`omai-core/src/errors.rs`)

```rust
#[derive(Debug, thiserror::Error)]
pub enum OmaiError {
    #[error("Source '{0}' not found")]
    SourceNotFound(String),

    #[error("Source name '{0}' is reserved")]
    ReservedName(String),

    #[error("Invalid source name '{0}': {1}")]
    InvalidSourceName(String, String),

    #[error("Source '{0}' already exists")]
    SourceAlreadyExists(String),

    #[error("Index corrupted, rebuilding: {0}")]
    IndexCorrupted(String),

    #[error("Config directory error: {0}")]
    ConfigError(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Serialization error: {0}")]
    Serialization(String),

    // Placeholders — later specs add variants via feature flags or extension
    #[error("Vault error: {0}")]
    Vault(String),

    #[error("Adapter error: {0}")]
    Adapter(String),

    #[error("Auth error: {0}")]
    Auth(String),

    #[error("Network error: {0}")]
    Network(String),
}
```

Error variants for vault, adapter, auth, and network are defined now as String-wrapping placeholders. Later specs may refine them, but having them in the enum from the start means match arms compile across all crates.

### 5. Source Index (`omai-core/src/index.rs`)

The index is a `Vec<IndexEntry>` serialized as bincode.

Functions:

- `read_index(path: &Path) -> Result<Vec<IndexEntry>, OmaiError>` — reads and deserializes. Returns empty vec if file doesn't exist. Returns `IndexCorrupted` on parse failure (caller decides whether to rebuild).
- `write_index(path: &Path, entries: &[IndexEntry]) -> Result<(), OmaiError>` — serializes and writes atomically (write to temp file, rename).
- `rebuild_index(sources_dir: &Path) -> Result<Vec<IndexEntry>, OmaiError>` — scans `sources/*/manifest.toml`, parses each manifest, extracts command tree, builds index entries. This is the fallback when the index is missing or corrupt.
- `remove_from_index(entries: &mut Vec<IndexEntry>, name: &str) -> bool` — removes by name, returns whether it was found.
- `find_in_index(entries: &[IndexEntry], name: &str) -> Option<&IndexEntry>` — lookup by source name.

**Atomic write:** Write to `index.bin.tmp` then `fs::rename()` to `index.bin`. This prevents corruption from interrupted writes.

### 6. Source Manifest Parsing

Define `SourceManifest` as a TOML-parseable struct in `omai-core/src/types.rs` (or a dedicated `manifest.rs` if the file gets large):

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SourceManifest {
    pub name: String,
    pub version: String,
    pub adapter_type: AdapterType,
    pub locator: SourceLocator,
    pub auth_schema: Option<AuthSchema>,
    pub compile_options: Option<CompileOptions>,
    pub checksum: Option<String>,
    pub installed_at: u64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum SourceLocator {
    Url(String),
    FilePath(String),
    StdioCommand { command: String, args: Vec<String>, env_vars: Vec<String> },
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AuthSchema {
    pub auth_type: AuthType,
    pub secret_handle: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompileOptions {
    pub include: Option<Vec<String>>,
    pub exclude: Option<Vec<String>>,
    pub method_filter: Option<Vec<String>>,
}
```

Provide `SourceManifest::from_toml_file(path: &Path)` and `SourceManifest::to_toml_file(path: &Path)`.

### 7. CLI Skeleton (`omai-cli/`)

#### `main.rs`

Entry point:
1. Read the source index (or empty vec if no index exists yet).
2. Build clap command tree: global commands (`source`, `auth`, `doctor`, `help`) plus one subcommand per indexed source.
3. Parse argv with clap.
4. Dispatch to handler.
5. Exit with appropriate code.

#### Clap structure

```
omai
├── add <source>            (stub — prints "not yet implemented")
├── source
│   ├── list
│   ├── inspect <name>      (stub)
│   ├── sync <name>         (stub)
│   └── remove <name>
├── auth
│   ├── set <source>        (stub)
│   ├── login <source>      (stub)
│   ├── status [source]     (stub)
│   └── rotate <source>     (stub)
├── doctor                   (stub — prints basic system info)
├── help                     (alias for --help)
└── <source>                 (dynamic subcommands from index)
    └── <resource>
        └── <verb> [--params]  (stub — "source not compiled" or similar)
```

**Dynamic subcommands:** After parsing the index, iterate over `IndexEntry` items and add each as a clap subcommand. Under each source subcommand, add resource subcommands, and under each resource, add verb subcommands. This gives `--help` at every level for free.

**Stub commands:** Commands that depend on later specs (`add`, `auth set`, `source sync`, `source inspect`, actual execution) print a clear "not yet implemented" message and exit with code 2. This lets the full CLI surface be visible and navigable from day one.

#### `dispatch.rs`

Route parsed clap matches to handler functions. Structure:

```rust
pub fn dispatch(matches: &ArgMatches, dirs: &OmaiDirs) -> Result<i32, OmaiError> {
    match matches.subcommand() {
        Some(("source", sub)) => dispatch_source(sub, dirs),
        Some(("auth", sub))   => dispatch_auth(sub, dirs),
        Some(("add", sub))    => not_yet_implemented("add"),
        Some(("doctor", _))   => dispatch_doctor(dirs),
        Some((source_name, sub)) => dispatch_source_command(source_name, sub, dirs),
        None => { /* print help */ Ok(0) }
    }
}
```

#### `output.rs`

Output utilities:

- `print_stdout(data: &str)` — write to stdout, no trailing newline unless the data has one.
- `print_stderr(msg: &str)` — write to stderr with `omai: ` prefix.
- `print_json<T: Serialize>(val: &T)` — serialize to JSON and write to stdout.
- `print_error(err: &OmaiError)` — format error to stderr, return appropriate exit code.

#### `help.rs`

Help rendering:

- When `--help` is present without `--json`: clap's default help rendering (automatic).
- When `--help --json` is present: intercept before clap's help and render structured JSON. This is the AI discoverability surface.

JSON help structure (for a source):
```json
{
  "source": "hubspot",
  "adapter": "openapi",
  "resources": {
    "contacts": {
      "verbs": ["list", "get", "create", "update", "delete", "search"]
    }
  },
  "top_level_ops": []
}
```

JSON help structure (for an operation):
```json
{
  "source": "hubspot",
  "resource": "contacts",
  "verb": "search",
  "summary": "Search contacts by query",
  "parameters": [
    {
      "name": "query",
      "type": "string",
      "required": true,
      "description": "Search query string"
    }
  ]
}
```

### 8. `omai source list`

Read the index and print a table:

```
Sources:
  hubspot     openapi   3 resources   synced 2h ago
  stripe      openapi   12 resources  synced 1d ago
  claude-mcp  mcp       5 tools       synced 5m ago
```

With `--json`: output the index entries as a JSON array.

When no sources are installed: print a helpful message directing to `omai add`.

### 9. `omai source remove <name>`

1. Check name exists in index.
2. Remove `sources/<name>/` directory recursively.
3. Remove from index.
4. Write updated index.
5. Print confirmation to stderr.

Does NOT remove vault secrets (credentials may be reused if the source is re-added). Print a note: "Credentials for '{name}' were not removed. Use `omai auth remove {name}` to delete stored secrets."

### 10. `omai doctor` (stub)

Print basic system information:

```
omai v0.1.0
data dir:   ~/.local/share/omai/
config dir: ~/.config/omai/
sources:    3 installed
vault:      not configured
```

Later specs flesh this out with vault health, connectivity checks, etc.

## Implementation Notes

- **Edition 2024:** Use Rust edition 2024 as specified in the workspace config.
- **No async:** Everything is synchronous. No tokio, no async/await anywhere.
- **bincode v1:** Use `bincode` v1 (not v2) for simplicity. The `serialize`/`deserialize` API is straightforward.
- **TOML parsing:** Use `toml` crate for manifest parsing. Add to workspace dependencies.
- **Test infrastructure:** Write unit tests inline (`#[cfg(test)]` modules) for:
  - Naming: kebab-case conversion, verb normalization, reserved name checking
  - Index: round-trip serialize/deserialize, atomic write, rebuild from filesystem
  - Config: path construction, directory creation
  - Types: serialization round-trips for all types

## Acceptance Criteria

1. `cargo build` compiles all 5 crates with zero warnings.
2. `cargo test` passes all unit tests.
3. Running `./target/debug/omai --help` prints the full command tree.
4. Running `./target/debug/omai source list` prints "No sources installed" (or similar).
5. Running `./target/debug/omai source remove nonexistent` prints appropriate error.
6. Running `./target/debug/omai add something` prints "not yet implemented".
7. Running `./target/debug/omai doctor` prints system info stub.
8. The source index can round-trip through bincode serialization.
9. Naming utilities correctly normalize verbs and validate source names.
10. Reserved names are rejected: `omai add source` fails with a clear error.
11. All paths use the `dirs` crate and are platform-appropriate.
12. No `unwrap()` or `expect()` in library code — all errors propagate via `Result<T, OmaiError>`.

## Files Changed

```
NEW  Cargo.toml
NEW  crates/omai-cli/Cargo.toml
NEW  crates/omai-cli/src/main.rs
NEW  crates/omai-cli/src/dispatch.rs
NEW  crates/omai-cli/src/output.rs
NEW  crates/omai-cli/src/help.rs
NEW  crates/omai-core/Cargo.toml
NEW  crates/omai-core/src/lib.rs
NEW  crates/omai-core/src/types.rs
NEW  crates/omai-core/src/config.rs
NEW  crates/omai-core/src/naming.rs
NEW  crates/omai-core/src/index.rs
NEW  crates/omai-core/src/errors.rs
NEW  crates/omai-vault/Cargo.toml
NEW  crates/omai-vault/src/lib.rs
NEW  crates/omai-adapter/Cargo.toml
NEW  crates/omai-adapter/src/lib.rs
NEW  crates/omai-testkit/Cargo.toml
NEW  crates/omai-testkit/src/lib.rs
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_to_kebab_case` | naming | camelCase, PascalCase, snake_case, spaces all normalize |
| `test_normalize_verb_list` | naming | `GET /contacts` -> `list` |
| `test_normalize_verb_get` | naming | `GET /contacts/{id}` -> `get` |
| `test_normalize_verb_create` | naming | `POST /contacts` -> `create` |
| `test_normalize_verb_update` | naming | `PUT /contacts/{id}` -> `update`, `PATCH` too |
| `test_normalize_verb_delete` | naming | `DELETE /contacts/{id}` -> `delete` |
| `test_normalize_verb_fallback` | naming | unknown patterns use kebab-cased operationId |
| `test_reserved_names` | naming | all 9 reserved names detected |
| `test_validate_source_name` | naming | valid names pass, reserved/empty/invalid fail |
| `test_index_roundtrip` | index | write then read gives identical entries |
| `test_index_empty` | index | reading nonexistent file returns empty vec |
| `test_index_corrupt` | index | reading garbage bytes returns IndexCorrupted |
| `test_index_remove` | index | remove entry by name |
| `test_index_find` | index | find entry by name |
| `test_config_dirs` | config | paths are non-empty and platform-appropriate |
| `test_manifest_toml_roundtrip` | types | SourceManifest serializes to TOML and back |
| `test_compiled_source_bincode_roundtrip` | types | CompiledSource serializes to bincode and back |
| `test_error_display` | errors | all error variants produce non-empty messages |
