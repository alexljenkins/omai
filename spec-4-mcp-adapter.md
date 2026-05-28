# Spec 4: MCP Adapter

> stdio + HTTP transport, tool discovery, compile, execute, `omai add --mcp`

## Dependency Graph Position

```
Spec 1: Foundation
  │
  ├── Spec 2: Vault ──────────┐
  │                            │
  ├── Spec 3: OpenAPI          │
  │                            │
  ├── Spec 4: MCP ◄── YOU ARE HERE
  │       │                    │
  │       └────────────────────┼── Spec 5: CLI Integration
  │                            │
  └── Spec 6: OAuth + Hardening
```

**Depends on:**
- Spec 1 (Foundation) — needs `CompiledSource`, `OperationSpec`, `ExecMetadata::McpTool`/`McpStdio`, source index, `SourceManifest`, `SourceLocator::StdioCommand`.
- Spec 2 (Vault) — needs `SecretHandle` resolution for injecting env vars into child processes and for HTTP MCP auth.
- Spec 3 (OpenAPI) — needs the `Adapter` trait defined in `omai-adapter/src/lib.rs`. (Could also be factored so the trait is defined in Spec 1, but Spec 3 is where it's first implemented.)

**Blocks:** Spec 5 (CLI Integration) — the MCP adapter is the second adapter type that the dispatch layer needs to handle.

## Goal

Implement the MCP adapter: discover tools from MCP servers via stdio or HTTP transport, compile tool schemas into `CompiledSource` artifacts, and execute tool calls. Wire up `omai add --mcp` and the execution path for MCP sources.

After this spec, a user can install an MCP source (either stdio-based like `npx @anthropic/mcp-server` or HTTP-based), browse its tools via `--help`, and execute tool calls with results on stdout.

## MCP Protocol Background

MCP (Model Context Protocol) defines a JSON-RPC 2.0 interface for tool discovery and execution. The relevant operations for omai:

1. **`initialize`** — handshake with protocol version and capabilities
2. **`tools/list`** — returns available tools with names, descriptions, and JSON Schema `inputSchema`
3. **`tools/call`** — executes a tool with a JSON argument object, returns content blocks

### JSON-RPC 2.0 Message Format

```json
// Request
{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {}}

// Response
{"jsonrpc": "2.0", "id": 1, "result": {"tools": [...]}}

// Error
{"jsonrpc": "2.0", "id": 1, "error": {"code": -32600, "message": "..."}}
```

## Deliverables

### 1. Transport Abstraction (`omai-adapter/src/mcp/transport.rs`)

Define a transport layer that abstracts stdio vs HTTP communication.

```rust
pub trait McpTransport {
    /// Send a JSON-RPC request and receive the response
    fn request(&mut self, method: &str, params: serde_json::Value) -> Result<serde_json::Value, OmaiError>;

    /// Close the transport (kill child process, close connection)
    fn close(&mut self) -> Result<(), OmaiError>;
}
```

#### Stdio Transport

Spawn a child process, communicate via stdin/stdout using newline-delimited JSON-RPC.

```rust
pub struct StdioTransport {
    child: std::process::Child,
    stdin: std::io::BufWriter<std::process::ChildStdin>,
    stdout: std::io::BufReader<std::process::ChildStdout>,
    next_id: u64,
}

impl StdioTransport {
    pub fn spawn(
        command: &str,
        args: &[String],
        env_vars: &HashMap<String, SecretValue>,
    ) -> Result<Self, OmaiError>;
}
```

**Spawn flow:**
1. Split `command` into program + args (handle `npx @scope/package` patterns).
2. Resolve env vars from vault via `SecretHandle` → `SecretValue`.
3. Spawn child process with `std::process::Command`:
   - Set `stdin` to `Piped`.
   - Set `stdout` to `Piped`.
   - Set `stderr` to `Inherit` (MCP server stderr goes to omai's stderr).
   - Inject resolved env vars into the child's environment.
4. Wrap stdin/stdout in buffered readers/writers.

**Message flow:**
1. Write JSON-RPC request as a single line to child's stdin, followed by `\n`.
2. Read response line from child's stdout.
3. Parse as JSON-RPC response.
4. Match response `id` to request `id`.

**Lifecycle (v1 — per-invocation):**
```
spawn → initialize → [discover | call tool] → close (kill child)
```

Every `omai <mcp-source> ...` invocation spawns a fresh child process. No session persistence, no keep-alive. Simple and stateless.

**Timeout:** Wait up to 30 seconds for response. If the child process doesn't respond, kill it and return timeout error. Make timeout configurable via manifest (`timeout_secs` field).

#### HTTP Transport

Connect to an MCP server via HTTP using Streamable HTTP (preferred) or SSE fallback.

```rust
pub struct HttpTransport {
    endpoint: String,
    session_id: Option<String>,
    next_id: u64,
}

impl HttpTransport {
    pub fn new(endpoint: &str) -> Self;
}
```

**Streamable HTTP flow (MCP 2025-03-26):**
1. Send `POST` to the endpoint with `Content-Type: application/json` and `Accept: application/json, text/event-stream`.
2. If the response is `application/json` → parse as JSON-RPC response.
3. If the response is `text/event-stream` → read SSE events, extract JSON-RPC response from `event: message` data.
4. If the server returns a `Mcp-Session-Id` header, include it in subsequent requests.

**SSE fallback:**
1. Open SSE connection with `GET` to the endpoint.
2. Wait for the `endpoint` event that provides the POST URL for messages.
3. Send JSON-RPC requests via `POST` to that URL.
4. Read responses from the SSE stream.

**Auth for HTTP MCP:**
- If the source has an `AuthBinding`, resolve the secret and include as `Authorization` header.
- Same mechanism as OpenAPI auth injection.

### 2. MCP Initialization (`omai-adapter/src/mcp/discover.rs`)

The MCP protocol requires an initialization handshake before any other operations.

```rust
pub fn initialize(transport: &mut dyn McpTransport) -> Result<ServerCapabilities, OmaiError>;

pub struct ServerCapabilities {
    pub tools: bool,
    pub resources: bool,
    pub prompts: bool,
    pub protocol_version: String,
}
```

**Initialize request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {},
    "clientInfo": {
      "name": "omai",
      "version": "0.1.0"
    }
  }
}
```

**After initialize, send `initialized` notification:**
```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

(Notifications have no `id` field.)

### 3. Tool Discovery (`omai-adapter/src/mcp/discover.rs`)

List available tools from the MCP server.

```rust
pub fn discover_tools(transport: &mut dyn McpTransport) -> Result<Vec<McpTool>, OmaiError>;

pub struct McpTool {
    pub name: String,
    pub description: Option<String>,
    pub input_schema: serde_json::Value,  // JSON Schema object
}
```

**Request:**
```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}
```

**Response parsing:**
- Extract `result.tools` array.
- Each tool has `name`, `description`, `inputSchema`.
- `inputSchema` is a JSON Schema object describing the tool's parameters.

### 4. Compilation (`omai-adapter/src/mcp/compile.rs`)

Transform discovered MCP tools into a `CompiledSource`.

```rust
pub fn compile_mcp(
    name: &str,
    tools: &[McpTool],
    manifest: &SourceManifest,
) -> Result<CompiledSource, OmaiError>;
```

**Steps:**

1. **For each tool:**

   a. **Determine resource and verb:**
      - Try to split tool name into resource + verb. Common MCP patterns:
        - `list_issues` → resource `issues`, verb `list`
        - `get_user` → resource `user`, verb `get` (singularize? no — keep as-is)
        - `create_task` → resource `task`, verb `create`
        - `search_documents` → resource `documents`, verb `search`
      - If the tool name doesn't fit verb_resource or resource_verb patterns, treat it as a top-level operation.
      - Use the naming utilities from Spec 1 for kebab-case conversion.

   b. **Extract parameters from `inputSchema`:**
      - Walk the JSON Schema `properties` object.
      - For each property, create a `ParamSpec`:
        - `name`: property key, kebab-cased.
        - `param_type`: from JSON Schema `type` field.
        - `required`: check against the `required` array in the schema.
        - `description`: from the `description` field.
        - `location`: always `ParamLocation::ToolInput`.
      - Nested objects: flatten to dotted names (`outer.inner`) or accept as JSON string.

   c. **Build `OperationSpec`:**
      ```rust
      OperationSpec {
          id: tool.name.clone(),
          resource: Some("issues".to_string()),  // or None for top-level
          verb: "list".to_string(),
          summary: tool.description.clone(),
          parameters: vec![...],
          exec: ExecMetadata::McpTool {
              tool_name: tool.name.clone(),
          },
      }
      ```

2. **Build `CompiledSource`:**
   - No `base_url` for stdio MCP (transport config is in the manifest).
   - For HTTP MCP, `base_url` is the endpoint URL.
   - Auth binding from the manifest (if configured).

3. **Write compiled artifact and update index** (same as OpenAPI).

**MCP tool naming heuristics:**

| MCP tool name pattern | Resource | Verb |
|----------------------|----------|------|
| `list_<noun>` / `<noun>_list` | noun | list |
| `get_<noun>` / `<noun>_get` / `read_<noun>` | noun | get |
| `create_<noun>` / `add_<noun>` | noun | create |
| `update_<noun>` / `edit_<noun>` | noun | update |
| `delete_<noun>` / `remove_<noun>` | noun | delete |
| `search_<noun>` / `find_<noun>` | noun | search |
| anything else | — | top-level op (kebab-cased) |

### 5. Execution (`omai-adapter/src/mcp/execute.rs`)

Execute a compiled MCP tool call.

```rust
pub fn execute_mcp(
    operation: &OperationSpec,
    compiled: &CompiledSource,
    manifest: &SourceManifest,
    args: &HashMap<String, serde_json::Value>,
    vault: &Vault,
    stdin_body: Option<String>,
) -> Result<ExecutionResult, OmaiError>;
```

**Flow (stdio):**

1. Resolve env var secrets from vault.
2. Spawn child process via `StdioTransport::spawn(...)`.
3. Send `initialize` + `notifications/initialized`.
4. Send `tools/call`:
   ```json
   {
     "jsonrpc": "2.0",
     "id": 3,
     "method": "tools/call",
     "params": {
       "name": "list_issues",
       "arguments": {"project": "ABC", "limit": 10}
     }
   }
   ```
5. Read response.
6. Kill child process.
7. Extract content from response:
   - MCP returns `result.content` array of content blocks.
   - Each block has `type` (`text`, `image`, `resource`) and content.
   - For `text` blocks: concatenate text content.
   - For `image` blocks: base64 data (print as-is or note "image content").
   - Return concatenated text as the body.

**Flow (HTTP):**

1. Create `HttpTransport::new(endpoint)`.
2. Send `initialize` + `notifications/initialized`.
3. Send `tools/call`.
4. Read response.
5. Extract content (same as stdio).

**Argument assembly:**
- Collect all `--param value` flags from CLI.
- Build a JSON object matching the tool's `inputSchema`.
- If `--stdin` is provided, parse stdin as JSON and merge/use as the arguments object.
- Validate required fields.

**Error handling:**
- JSON-RPC error responses → `OmaiError::Adapter` with the error message.
- Child process crash → `OmaiError::Adapter` with stderr output.
- Timeout → `OmaiError::Adapter` with timeout message.
- Missing tool name (should not happen with compiled source) → internal error.

**Exit codes (for MCP):**
- Tool call succeeds and `result.isError` is false → exit 0.
- Tool call succeeds but `result.isError` is true → exit 1 (tool-level error).
- Transport/protocol error → exit 2.

### 6. CLI: `omai add <locator> --mcp --name <name>`

**Usage:**

```bash
omai add "npx @modelcontextprotocol/server-github" --mcp --name github-mcp
omai add "npx @anthropic/mcp-server" --mcp --name claude-mcp --env ANTHROPIC_API_KEY
omai add "python -m my_mcp_server" --mcp --name my-server
omai add https://mcp.example.com/sse --mcp --name remote-mcp --http
```

**Flow (stdio):**

1. Parse flags: `--mcp`, `--name`, optional `--env` (repeatable, names env vars the child needs).
2. Validate source name.
3. Create source directory.
4. **Discovery compile:**
   a. Spawn the MCP server as a child process.
   b. Initialize.
   c. Call `tools/list` to discover available tools.
   d. Kill child process.
5. Compile discovered tools into `CompiledSource`.
6. Write manifest (with `SourceLocator::StdioCommand`), compiled artifact, index.
7. If `--env` flags were provided, prompt user to set the values via `omai auth set` (or auto-chain).
8. Print summary.

**Flow (HTTP):**

1. Parse `--http` flag (indicates HTTP transport).
2. Connect to the endpoint.
3. Discover tools.
4. Compile and store (with `SourceLocator::Url`).

**Flags:**

| Flag | Required | Description |
|------|----------|-------------|
| `--mcp` | yes | Source type is MCP |
| `--name <name>` | yes | Source name (kebab-case) |
| `--env <VAR>` | no | Env var the child process needs (repeatable). Values stored in vault. |
| `--http` | no | Use HTTP transport instead of stdio |
| `--timeout <secs>` | no | Response timeout in seconds (default: 30) |

### 7. Env Var Injection for stdio

MCP stdio sources often need environment variables (API keys, tokens) passed to the child process. The `--env` flag on `omai add` records which env vars are needed, and `omai auth set` stores their values.

**Flow:**
1. `omai add "npx @github/mcp" --mcp --name github --env GITHUB_TOKEN`
   - Manifest records: `env_vars: ["GITHUB_TOKEN"]`
2. `omai auth set github`
   - Prompts for `GITHUB_TOKEN` value.
   - Stores in vault with handle `github:GITHUB_TOKEN`.
3. On execution, vault resolves `github:GITHUB_TOKEN` → value, injects into child process env.

**Naming convention for vault handles:**
- Source-level auth (API keys, tokens): handle = source name (e.g., `github`).
- Env vars for stdio: handle = `{source}:{VAR_NAME}` (e.g., `github:GITHUB_TOKEN`).

## Dependencies (Cargo.toml additions)

```toml
# No new workspace dependencies needed — ureq (for HTTP transport),
# serde_json, and existing deps cover MCP needs.
# The MCP adapter uses the same omai-adapter crate.

# omai-adapter/Cargo.toml additions (if not already present from Spec 3)
# None — ureq, serde_json, serde already there.
```

## Implementation Notes

- **No async:** Stdio transport uses blocking `BufReader`/`BufWriter`. HTTP transport uses `ureq`. No tokio.
- **Per-invocation process:** Every `omai <mcp-source> <tool>` spawns and kills a child process. This is the v1 model. Session persistence is deferred to the supervisor milestone.
- **MCP protocol version:** Target `2025-03-26` (Streamable HTTP). Fall back to `2024-11-05` (SSE) if the server rejects the newer version.
- **No resources/prompts in v1:** Only `tools/list` and `tools/call` are supported. MCP resources and prompts are deferred. The `OperationSpec` has a capability field for future expansion.
- **Child process cleanup:** Use `child.kill()` and `child.wait()` on close. If the child doesn't exit within 5 seconds after kill, abandon it (OS will clean up on process exit).
- **npx handling:** Many MCP servers are installed via `npx @scope/package`. The command string should be parsed with shell-like splitting (`shlex` crate or manual splitting on spaces, respecting quotes).
- **Stderr passthrough:** MCP servers often log to stderr. In v1, the child's stderr is inherited (goes to omai's stderr). This is noisy but useful for debugging. A future flag could suppress it.
- **SSE parsing:** For HTTP transport SSE mode, parse the event stream manually (it's simple: `event:`, `data:`, blank line delimiters). No need for an SSE crate.

## Acceptance Criteria

1. `omai add "npx @modelcontextprotocol/server-everything" --mcp --name everything` installs an MCP source (with the everything test server).
2. `omai everything --help` lists available tools.
3. `omai everything <tool> --help` shows parameters.
4. `omai everything echo --message "hello"` executes the tool and returns output on stdout.
5. `omai source inspect everything` shows the compiled artifact as JSON.
6. `omai source sync everything` re-discovers tools and recompiles.
7. Stdio transport correctly handles the initialize/call/close lifecycle.
8. HTTP transport works with a test MCP HTTP server.
9. Env var injection: `--env` flag records needed vars, values resolve from vault at execution time.
10. Tool naming heuristics map `list_issues` → resource `issues`, verb `list`.
11. Tools that don't fit resource/verb form appear as top-level operations.
12. JSON-RPC error responses are surfaced as clear error messages.
13. Child process timeout produces clear error after 30 seconds.
14. Exit codes: 0 for success, 1 for tool error, 2 for transport error.
15. `omai source list` shows MCP sources alongside OpenAPI sources.
16. Dynamic subcommands work identically for both OpenAPI and MCP sources.

## Files Changed

```
NEW  crates/omai-adapter/src/mcp/mod.rs                (module structure)
NEW  crates/omai-adapter/src/mcp/transport.rs           (McpTransport trait, StdioTransport, HttpTransport)
NEW  crates/omai-adapter/src/mcp/discover.rs            (initialize, tools/list)
NEW  crates/omai-adapter/src/mcp/compile.rs             (MCP tools -> CompiledSource)
NEW  crates/omai-adapter/src/mcp/execute.rs             (tools/call execution)
EDIT crates/omai-adapter/src/lib.rs                     (MCP adapter implements Adapter trait)
EDIT crates/omai-cli/src/dispatch.rs                    (handle --mcp in add command)
EDIT crates/omai-cli/src/add.rs                         (MCP add flow alongside OpenAPI)
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_stdio_transport_roundtrip` | transport | send request, receive response via stdio pipes |
| `test_stdio_spawn_and_kill` | transport | child process starts and is killed on close |
| `test_stdio_timeout` | transport | timeout after N seconds returns error |
| `test_stdio_child_crash` | transport | child crash detected and reported |
| `test_http_transport_json_response` | transport | HTTP POST returns JSON-RPC response |
| `test_http_transport_sse_response` | transport | HTTP SSE event stream parsed correctly |
| `test_http_session_id` | transport | session ID from header reused in subsequent requests |
| `test_initialize_handshake` | discover | initialize + initialized notification flow |
| `test_initialize_version_negotiation` | discover | protocol version handling |
| `test_discover_tools` | discover | tools/list returns parsed McpTool array |
| `test_discover_empty_tools` | discover | server with no tools returns empty list |
| `test_compile_tool_list_verb` | compile | `list_issues` -> resource `issues`, verb `list` |
| `test_compile_tool_get_verb` | compile | `get_user` -> resource `user`, verb `get` |
| `test_compile_tool_create_verb` | compile | `create_task` -> resource `task`, verb `create` |
| `test_compile_tool_unknown_pattern` | compile | `do_something` -> top-level op |
| `test_compile_parameters_from_schema` | compile | JSON Schema properties become ParamSpecs |
| `test_compile_required_params` | compile | required array correctly marks params |
| `test_compile_nested_schema` | compile | nested objects flattened or accepted as JSON |
| `test_execute_stdio_tool_call` | execute | full lifecycle: spawn -> init -> call -> response -> kill |
| `test_execute_http_tool_call` | execute | HTTP tool call with JSON response |
| `test_execute_tool_error` | execute | isError response returns exit code 1 |
| `test_execute_jsonrpc_error` | execute | JSON-RPC error surfaced as OmaiError |
| `test_execute_env_var_injection` | execute | env vars resolved from vault and passed to child |
| `test_execute_argument_assembly` | execute | CLI params assembled into tool arguments JSON |
| `test_add_mcp_stdio` | cli | `omai add "cmd" --mcp --name x` installs source |
| `test_add_mcp_http` | cli | `omai add url --mcp --name x --http` installs source |
| `test_add_mcp_with_env` | cli | `--env VAR` records env var in manifest |
| `test_mcp_content_extraction` | execute | text content blocks concatenated, image blocks noted |

### Test Fixtures

Use `omai-testkit` to provide:
- **Mock MCP stdio server:** A simple Rust binary or script that speaks JSON-RPC over stdin/stdout, responds to `initialize`, `tools/list`, and `tools/call`.
- **Mock MCP HTTP server:** A minimal HTTP server that accepts JSON-RPC POST requests and returns tool responses.
- **Test tool schemas:** Pre-defined `McpTool` definitions with various `inputSchema` shapes.
