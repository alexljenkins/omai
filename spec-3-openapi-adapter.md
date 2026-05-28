# Spec 3: OpenAPI Adapter

> Spec fetch, $ref resolution, compile, execute, `omai add --openapi`, source sync/inspect

## Dependency Graph Position

```
Spec 1: Foundation
  │
  ├── Spec 2: Vault ──────────┐
  │                            │
  ├── Spec 3: OpenAPI ◄── YOU ARE HERE
  │       │                    │
  │       └────────────────────┼── Spec 5: CLI Integration
  │                            │
  └── Spec 6: OAuth + Hardening
```

**Depends on:**
- Spec 1 (Foundation) — needs `CompiledSource`, `OperationSpec`, `ParamSpec`, `OmaiDirs`, source index, naming utilities, `SourceManifest`.
- Spec 2 (Vault) — needs `SecretHandle` resolution for injecting auth into HTTP requests.

**Blocks:** Spec 5 (CLI Integration) — needs at least one working adapter to wire up the full dispatch path.

## Goal

Implement the OpenAPI adapter: fetch specs from URLs or local files, resolve `$ref` pointers, compile into `CompiledSource` artifacts, and execute operations as HTTP requests with auth injection. Wire up `omai add --openapi`, `omai source sync`, `omai source inspect`, and the dynamic `omai <source> <resource> <verb>` execution path.

After this spec, a user can install an OpenAPI source, browse its operations via `--help`, and execute authenticated API calls with results on stdout.

## Deliverables

### 1. Spec Fetching (`omai-adapter/src/openapi/fetch.rs`)

Fetch OpenAPI specs from local files or remote URLs.

```rust
pub enum SpecSource {
    Url(String),
    FilePath(PathBuf),
}

pub struct FetchedSpec {
    pub content: serde_json::Value,
    pub format: SpecFormat,
    pub checksum: String,  // SHA-256 of raw content
}

pub enum SpecFormat {
    Json,
    Yaml,
}

pub fn fetch_spec(source: &SpecSource) -> Result<FetchedSpec, OmaiError>;
```

**Implementation:**
- **URL fetch:** Use `ureq` (blocking HTTP). Follow redirects. Accept `application/json` and `application/x-yaml`.
- **File read:** Read from local filesystem. Support `.json`, `.yaml`, `.yml` extensions.
- **Format detection:** Try JSON parse first. If it fails, try YAML (using `serde_yaml`). If both fail, error.
- **Checksum:** SHA-256 of the raw bytes before parsing (for pinning/integrity).
- **Error handling:** Clear messages for network errors, 404s, parse failures, unsupported formats.
- **No caching:** Every fetch hits the source. Caching is a future optimization.

### 2. `$ref` Resolution (`omai-adapter/src/openapi/resolve.rs`)

Recursively resolve all `$ref` pointers in the OpenAPI document.

```rust
pub fn resolve_refs(spec: &mut serde_json::Value) -> Result<(), OmaiError>;
```

**Implementation:**
- Walk the JSON tree depth-first.
- When a `{"$ref": "#/components/schemas/Foo"}` is encountered, look up the target in the same document and inline it.
- Handle recursive/circular `$ref` by tracking visited paths and inserting a placeholder on cycle detection.
- Support only local (`#/...`) references in v1. Remote `$ref` (`http://...`, `./other-file.json#/...`) produce a warning and are left unresolved.
- OpenAPI 3.0 and 3.1 `$ref` locations: `components/schemas`, `components/parameters`, `components/requestBodies`, `components/responses`, `components/headers`.

**Edge cases:**
- `$ref` pointing to nonexistent path → error with the broken ref path.
- Circular `$ref` (A → B → A) → break cycle, emit warning to stderr.
- `$ref` mixed with sibling properties (technically invalid per spec, but common) → resolve `$ref` and merge siblings.

### 3. Compilation (`omai-adapter/src/openapi/compile.rs`)

Transform a resolved OpenAPI spec into a `CompiledSource`.

```rust
pub fn compile_openapi(
    name: &str,
    spec: &serde_json::Value,
    manifest: &SourceManifest,
) -> Result<CompiledSource, OmaiError>;
```

**Steps:**

1. **Extract base URL:** From `servers[0].url`. If relative, require the spec's origin URL as base. If no servers, error.

2. **Extract auth scheme:** From `securityDefinitions` (OAS 2) or `components/securitySchemes` (OAS 3). Map to `AuthType`:
   - `apiKey` in header → `ApiKeyHeader`
   - `apiKey` in query → `ApiKeyQuery`
   - `http` scheme `bearer` → `BearerToken`
   - `http` scheme `basic` → `BasicAuth`
   - `oauth2` → `OAuth` (with token URL and scopes)
   - Create `AuthBinding` with `SecretHandle` = source name.

3. **Iterate paths and operations:** For each `path` + `method` combination:

   a. **Determine resource and verb:**
      - Use `naming::normalize_verb(method, path, operation_id)` from Spec 1.
      - Extract resource name from the path: `/contacts/{id}` → resource `contacts`.
      - Multi-segment paths: `/crm/v3/contacts/{id}` → resource `contacts` (use last noun segment).
      - If the path doesn't fit resource/verb form, create a top-level op with the `operationId` kebab-cased.

   b. **Extract parameters:**
      - Path parameters from the URL template.
      - Query parameters from `parameters` array.
      - Header parameters from `parameters` array (exclude auth-related headers).
      - Body parameters from `requestBody` → flatten top-level properties of the schema into individual `ParamSpec` entries.
      - Map OpenAPI types to `ParamType`: `string`, `integer`, `number`, `boolean`, `array`, `object`.
      - Carry `required`, `description`, and `default` from the spec.

   c. **Build `OperationSpec`:**
      ```rust
      OperationSpec {
          id: format!("{resource}.{verb}"),  // or operation_id for top-level ops
          resource: Some("contacts".to_string()),
          verb: "list".to_string(),
          summary: operation.summary,
          parameters: vec![...],
          exec: ExecMetadata::Http {
              method: "GET".to_string(),
              path_template: "/crm/v3/contacts".to_string(),
              content_type: Some("application/json".to_string()),
          },
      }
      ```

4. **Apply compile options:** If the manifest has `CompileOptions`:
   - `include` globs: only compile operations matching these path patterns.
   - `exclude` globs: skip operations matching these path patterns.
   - `method_filter`: only compile operations with these HTTP methods.

5. **Build `CompiledSource`:**
   - Aggregate all `OperationSpec` records.
   - Compute checksum of the compiled output.
   - Serialize to bincode and write to `sources/<name>/compiled.bin`.

6. **Update the source index:**
   - Extract `CommandTree` from the compiled operations.
   - Update or insert the `IndexEntry`.

**Compile warnings (stderr):**
- Operations without `operationId` (auto-generate from method+path).
- Parameters without types (default to `string`).
- Duplicate operation IDs after normalization (append suffix).
- Unsupported features (webhooks, callbacks, links).

### 4. Execution (`omai-adapter/src/openapi/execute.rs`)

Execute a compiled operation as an HTTP request.

```rust
pub fn execute_openapi(
    operation: &OperationSpec,
    compiled: &CompiledSource,
    args: &HashMap<String, serde_json::Value>,
    vault: &Vault,
    stdin_body: Option<String>,
) -> Result<ExecutionResult, OmaiError>;

pub struct ExecutionResult {
    pub status: u16,
    pub headers: Vec<(String, String)>,
    pub body: String,
}
```

**Steps:**

1. **Build URL:**
   - Start with `compiled.base_url`.
   - Append the operation's `path_template`.
   - Substitute path parameters: `{id}` → value from args.
   - Append query parameters as URL query string.

2. **Build headers:**
   - Add header parameters from args.
   - Add `Content-Type` if there's a body.
   - Add `Accept: application/json` by default.

3. **Build body:**
   - If `stdin_body` is provided, use it directly.
   - Otherwise, collect all `Body`-location params from args and assemble into a JSON object.
   - Skip body entirely for GET/DELETE requests (unless explicitly provided).

4. **Inject auth:**
   - If `compiled.auth_binding` is set, resolve the `SecretHandle` via vault.
   - Based on `AuthType`:
     - `ApiKeyHeader` → add header.
     - `ApiKeyQuery` → add query parameter.
     - `BearerToken` → add `Authorization: Bearer <token>` header.
     - `BasicAuth` → resolve username + password handles, add `Authorization: Basic <base64>` header.
     - `OAuth` → resolve access token handle, add as Bearer. (Refresh logic in Spec 6.)

5. **Fire request:**
   - Use `ureq` to execute the HTTP request.
   - Read response body as string.
   - Capture status code and response headers.

6. **Return result:**
   - `ExecutionResult` with status, headers, body.
   - The CLI layer (Spec 5) handles output formatting and exit codes.

**Error handling:**
- Network errors → `OmaiError::Network`.
- Auth resolution failure → `OmaiError::Auth` with message about running `omai auth set`.
- Missing required parameters → `OmaiError::Adapter` listing which params are missing.
- HTTP 4xx/5xx → still return `ExecutionResult` (the CLI layer decides exit codes based on status).

### 5. Adapter Trait (`omai-adapter/src/lib.rs`)

Define the shared trait that both OpenAPI and MCP adapters implement:

```rust
pub trait Adapter {
    /// Fetch upstream content and return raw bytes/parsed content
    fn fetch(&self, manifest: &SourceManifest) -> Result<FetchedContent, OmaiError>;

    /// Compile fetched content into a CompiledSource
    fn compile(
        &self,
        name: &str,
        content: &FetchedContent,
        manifest: &SourceManifest,
    ) -> Result<CompiledSource, OmaiError>;

    /// Execute an operation from a compiled source
    fn execute(
        &self,
        operation: &OperationSpec,
        compiled: &CompiledSource,
        args: &HashMap<String, serde_json::Value>,
        vault: &Vault,
        stdin_body: Option<String>,
    ) -> Result<ExecutionResult, OmaiError>;
}

pub enum FetchedContent {
    Json(serde_json::Value),
    Binary(Vec<u8>),
}
```

The OpenAPI adapter implements this trait. The MCP adapter (Spec 4) implements the same trait with its own fetch/compile/execute logic.

### 6. CLI: `omai add <url> --openapi --name <name>`

Replace the stub from Spec 1.

**Flow:**

1. Parse flags: `--openapi` (required for v1), `--name <name>` (required), URL or file path as positional arg.
2. Validate source name (kebab-case, not reserved, not already installed).
3. Create source directory: `sources/<name>/`.
4. Fetch the spec → save as `sources/<name>/upstream.json`.
5. Resolve `$ref` pointers.
6. Compile to `CompiledSource` → save as `sources/<name>/compiled.bin`.
7. Write `SourceManifest` → save as `sources/<name>/manifest.toml`.
8. Update source index.
9. Print summary to stderr:
   ```
   Added 'hubspot' (openapi)
     12 resources, 47 operations
     Run `omai auth set hubspot` to configure credentials
     Run `omai hubspot --help` to explore commands
   ```

**Flags:**

| Flag | Required | Description |
|------|----------|-------------|
| `--openapi` | yes (v1) | Source type is OpenAPI |
| `--name <name>` | yes | Source name (kebab-case) |
| `--include <glob>` | no | Only compile operations matching path pattern |
| `--exclude <glob>` | no | Skip operations matching path pattern |
| `--methods <list>` | no | Only compile these HTTP methods (comma-separated) |

### 7. CLI: `omai source sync <name>`

Replace the stub from Spec 1.

**Flow:**

1. Load the `SourceManifest` for the named source.
2. Re-fetch the upstream spec.
3. Compare checksum with stored checksum.
4. If unchanged: print "Already up to date." and exit.
5. If changed:
   a. Save new upstream spec.
   b. Re-compile.
   c. Update compiled artifact.
   d. Update manifest checksum.
   e. Update source index.
   f. Print summary of changes (new/removed operations count).

Auth bindings are preserved across sync — credentials are not touched.

### 8. CLI: `omai source inspect <name>`

Replace the stub from Spec 1.

**Flow:**

1. Load the `CompiledSource` for the named source.
2. Deserialize from bincode.
3. Print as formatted JSON to stdout:

```json
{
  "name": "hubspot",
  "adapter_type": "openapi",
  "base_url": "https://api.hubspot.com",
  "operations": [
    {
      "id": "contacts.list",
      "resource": "contacts",
      "verb": "list",
      "summary": "List all contacts",
      "parameters": [...],
      "exec": {
        "method": "GET",
        "path_template": "/crm/v3/objects/contacts"
      }
    }
  ],
  "auth_binding": {
    "secret_handle": "hubspot",
    "auth_type": "bearer_token"
  }
}
```

With `--json`: same output (it's already JSON). Without `--json`: pretty-printed with colors on TTY.

### 9. CLI: `omai <source> <resource> <verb> [--params]`

Wire up the dynamic source execution path (replacing the "not yet implemented" stub).

**Flow:**

1. Clap matches the source name as a subcommand (from the index).
2. Load the full `CompiledSource` from `compiled.bin`.
3. Match the resource + verb (or top-level op) from the remaining args.
4. Parse `--param value` flags against the operation's `ParamSpec` list.
5. Call `execute_openapi(...)`.
6. Print `ExecutionResult.body` to stdout.
7. Exit with code based on HTTP status:
   - 2xx → exit 0
   - 4xx/5xx → exit 1

**Parameter parsing:**
- Required params without values → clap error with `--help` hint.
- `--flag` (no value) for boolean params → `true`.
- Unknown flags → error.
- `--stdin` → read stdin as body (Spec 5 adds the full stdin binding logic).

## Dependencies (Cargo.toml additions)

```toml
# workspace.dependencies additions
ureq = "2"
serde_yaml = "0.9"
sha2 = "0.10"
base64 = "0.22"
url = "2"
glob-match = "0.2"

# omai-adapter/Cargo.toml
[dependencies]
omai-core = { path = "../omai-core" }
omai-vault = { path = "../omai-vault" }
ureq = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
serde_yaml = { workspace = true }
bincode = { workspace = true }
sha2 = { workspace = true }
base64 = { workspace = true }
url = { workspace = true }
glob-match = { workspace = true }
thiserror = { workspace = true }
```

## Implementation Notes

- **No async:** All HTTP requests use `ureq` (blocking). No tokio.
- **YAML support:** `serde_yaml` for parsing YAML specs. Not a workspace-wide dependency — only in `omai-adapter`.
- **Large specs:** For v1, compile all operations. If compile time becomes an issue with large specs (AWS, Azure), add lazy compilation or progress indicators. Not a blocker for the initial implementation.
- **OAS 2 vs OAS 3:** Support both OpenAPI 2.0 (Swagger) and 3.0/3.1. Detect version from `swagger` (v2) or `openapi` (v3) top-level field. The compile step normalizes both into the same `OperationSpec` format.
- **Server URL handling:** OAS 3 `servers` array can have multiple entries with variables. For v1, use `servers[0].url` and substitute any `{variable}` with its `default` value. More sophisticated server selection is deferred.
- **Body parameter flattening:** For `requestBody` with `application/json` content type, flatten the top-level properties of the schema into individual CLI flags. Nested objects become `--outer.inner` dotted flags. Arrays become `--items` accepting multiple values or JSON strings.

## Acceptance Criteria

1. `omai add https://petstore3.swagger.io/api/v3/openapi.json --openapi --name petstore` installs the Petstore spec.
2. `omai petstore --help` lists all resources (pet, store, user).
3. `omai petstore pet --help` lists verbs (list, get, create, update, delete, etc.).
4. `omai petstore pet get --help` shows parameters (petId).
5. `omai petstore pet get --pet-id 1` returns the pet JSON on stdout (if the Petstore server is running).
6. `omai source inspect petstore` prints the compiled artifact as formatted JSON.
7. `omai source sync petstore` re-fetches and recompiles (or prints "up to date").
8. `$ref` resolution handles the Petstore spec's references correctly.
9. Auth injection works: `omai auth set petstore --api-key-env TEST_KEY` then requests include the API key header.
10. Exit code is 0 for 2xx, 1 for 4xx/5xx.
11. YAML specs are accepted (test with a local YAML fixture).
12. Compile options (`--include`, `--exclude`, `--methods`) filter operations correctly.
13. Reserved names are still rejected during `omai add`.
14. `omai add` with an already-installed name errors cleanly.
15. Network errors produce clear error messages on stderr.
16. `omai source list` reflects the newly added source after `omai add`.

## Files Changed

```
EDIT crates/omai-adapter/Cargo.toml                   (add dependencies)
EDIT crates/omai-adapter/src/lib.rs                    (Adapter trait, module declarations)
NEW  crates/omai-adapter/src/openapi/mod.rs            (module structure)
NEW  crates/omai-adapter/src/openapi/fetch.rs          (spec fetching)
NEW  crates/omai-adapter/src/openapi/resolve.rs        ($ref resolution)
NEW  crates/omai-adapter/src/openapi/compile.rs        (OpenAPI -> CompiledSource)
NEW  crates/omai-adapter/src/openapi/execute.rs        (HTTP request execution)
EDIT crates/omai-cli/Cargo.toml                        (add omai-adapter dependency)
EDIT crates/omai-cli/src/dispatch.rs                   (wire up add, sync, inspect, source execution)
NEW  crates/omai-cli/src/add.rs                        (omai add handler)
EDIT crates/omai-cli/src/main.rs                       (register new subcommand handlers)
EDIT Cargo.toml                                        (workspace dependency additions)
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_fetch_local_json` | fetch | load a local JSON spec file |
| `test_fetch_local_yaml` | fetch | load a local YAML spec file |
| `test_fetch_checksum_deterministic` | fetch | same content produces same checksum |
| `test_fetch_invalid_format` | fetch | non-JSON/YAML file produces error |
| `test_resolve_simple_ref` | resolve | `$ref` to components/schemas inlines correctly |
| `test_resolve_nested_refs` | resolve | chain of $ref A -> B -> C resolves fully |
| `test_resolve_circular_ref` | resolve | circular $ref doesn't infinite loop |
| `test_resolve_missing_ref` | resolve | $ref to nonexistent path errors clearly |
| `test_compile_petstore` | compile | Petstore spec compiles to expected operations |
| `test_compile_verb_normalization` | compile | GET /pets -> list, GET /pets/{id} -> get, etc. |
| `test_compile_parameter_extraction` | compile | path, query, header, body params extracted |
| `test_compile_auth_extraction` | compile | securitySchemes mapped to AuthBinding |
| `test_compile_include_filter` | compile | --include glob filters operations |
| `test_compile_exclude_filter` | compile | --exclude glob filters operations |
| `test_compile_method_filter` | compile | --methods filter works |
| `test_compile_oas2_support` | compile | Swagger 2.0 spec compiles correctly |
| `test_compile_no_operation_id` | compile | operations without operationId get auto-generated IDs |
| `test_compile_duplicate_verbs` | compile | duplicate normalized verbs get suffixed |
| `test_execute_get_request` | execute | GET request builds correct URL and headers |
| `test_execute_post_with_body` | execute | POST request assembles JSON body from params |
| `test_execute_path_substitution` | execute | `{id}` in path is replaced with param value |
| `test_execute_query_params` | execute | query params appended to URL correctly |
| `test_execute_auth_injection_bearer` | execute | Bearer token injected into Authorization header |
| `test_execute_auth_injection_api_key` | execute | API key injected into custom header |
| `test_execute_auth_injection_basic` | execute | Basic auth header computed and injected |
| `test_execute_missing_required_param` | execute | error lists the missing parameter |
| `test_execute_stdin_body` | execute | stdin content used as request body |
| `test_add_creates_all_files` | cli | manifest.toml, upstream.json, compiled.bin, index updated |
| `test_add_rejects_duplicate` | cli | adding same name twice errors |
| `test_add_rejects_reserved` | cli | reserved names rejected |
| `test_sync_unchanged` | cli | sync with no upstream changes says "up to date" |
| `test_sync_changed` | cli | sync with upstream changes recompiles |
| `test_inspect_output` | cli | inspect outputs valid JSON matching compiled artifact |

### Test Fixtures

Create fixture files in `fixtures/`:
- `fixtures/petstore-v3.json` — Petstore OpenAPI 3.0 spec
- `fixtures/petstore-v2.json` — Petstore Swagger 2.0 spec
- `fixtures/petstore.yaml` — Petstore in YAML format
- `fixtures/circular-refs.json` — spec with circular $ref for testing
- `fixtures/minimal.json` — minimal valid OpenAPI spec (1 path, 1 operation)

Use `omai-testkit` to provide mock HTTP servers that serve these fixtures during tests.
