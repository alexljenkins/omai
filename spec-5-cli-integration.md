# Spec 5: CLI Integration

> Dispatch wiring, output contract, --help --json at all levels, jq filtering, stdin binding, exit codes

## Dependency Graph Position

```
Spec 1: Foundation
  │
  ├── Spec 2: Vault ──────────┐
  │                            │
  ├── Spec 3: OpenAPI ─────────┼── Spec 5: CLI Integration ◄── YOU ARE HERE
  │                            │
  ├── Spec 4: MCP ─────────────┘
  │
  └── Spec 6: OAuth + Hardening
```

**Depends on:**
- Spec 1 (Foundation) — clap skeleton, types, index, config dirs.
- Spec 2 (Vault) — redaction for `--include-headers`.
- Spec 3 (OpenAPI) — working adapter for end-to-end execution testing.
- Spec 4 (MCP) — second adapter type for polymorphic dispatch.

**Blocks:** Spec 6 (OAuth + Hardening) — this spec finalizes the user-facing CLI contract that Spec 6 hardens.

## Goal

Polish the CLI into its final user-facing form. Wire the complete dispatch path from argv through clap to adapter execution and back to formatted output. Implement the output contract (stdout/stderr/exit-code), `--help --json` at every subcommand level, jq filtering via `jaq-core`, stdin body binding, `--include-headers`, `--raw`, and the full exit code contract.

After this spec, omai is a fully functional CLI tool. A human or AI agent can install sources, discover commands, execute API calls, filter output, and pipe results — with clean, predictable behavior at every step.

## Deliverables

### 1. Unified Dispatch (`omai-cli/src/dispatch.rs`)

Refactor the dispatch module from Spec 1's stub routing into the final dispatch architecture.

**Dispatch flow:**

```
argv
 │
 ├── "add" ──────────── add.rs (Spec 3/4)
 ├── "source" ────────── source.rs
 │     ├── "list"
 │     ├── "inspect"
 │     ├── "sync"
 │     └── "remove"
 ├── "auth" ──────────── auth.rs (Spec 2)
 │     ├── "set"
 │     ├── "login"      (stub → Spec 6)
 │     ├── "status"
 │     ├── "rotate"     (stub → Spec 6)
 │     └── "remove"
 ├── "doctor" ────────── doctor.rs (stub → Spec 6)
 ├── "help" ──────────── (alias for --help)
 │
 └── <source_name> ───── source_exec.rs
       ├── <resource>
       │     └── <verb> [--params...] ─── adapter.execute()
       └── <top_level_op> [--params...] ── adapter.execute()
```

**Key responsibilities:**

1. **Index loading:** Read source index at startup. If missing/corrupt, attempt rebuild.
2. **Dynamic subcommand registration:** For each indexed source, register clap subcommands with resources and verbs.
3. **Adapter selection:** Based on the matched source's `adapter_type`, dispatch to OpenAPI or MCP adapter.
4. **Parameter collection:** Parse `--key value` flags from clap into a `HashMap<String, serde_json::Value>`.
5. **Execution:** Call the appropriate adapter's `execute()` method.
6. **Output formatting:** Apply `--jq`, `--include-headers`, `--raw` post-processing.
7. **Exit code:** Map execution result to exit code.

**Source execution module (`omai-cli/src/source_exec.rs`):**

```rust
pub fn execute_source_command(
    source_name: &str,
    matches: &ArgMatches,
    dirs: &OmaiDirs,
) -> Result<i32, OmaiError> {
    // 1. Load CompiledSource from sources/<name>/compiled.bin
    // 2. Load SourceManifest from sources/<name>/manifest.toml
    // 3. Match resource + verb (or top-level op) from matches
    // 4. Find the OperationSpec
    // 5. Collect params from clap matches
    // 6. Handle stdin binding
    // 7. Create Vault instance
    // 8. Dispatch to adapter based on adapter_type
    // 9. Process ExecutionResult (output formatting, exit code)
}
```

### 2. Output Contract (`omai-cli/src/output.rs`)

Implement the full output contract from the design plan.

#### stdout

- **Default:** Response body exactly as returned by the API. JSON stays JSON, plain text stays plain text.
- **No envelope wrapping.** Never add a wrapper object around the API response.
- **No trailing newline** unless the response body contains one.
- **Binary responses:** Write raw bytes to stdout (support piping to files).

#### stderr

- **Diagnostics:** Prefix with `omai: ` (e.g., `omai: added 'hubspot' (openapi)`).
- **Errors:** Prefix with `omai: error: ` (e.g., `omai: error: source 'hubspot' not found`).
- **Warnings:** Prefix with `omai: warning: ` (e.g., `omai: warning: 3 operations had no operationId`).
- **Progress:** Only when stderr is a TTY. No progress output when piping.

```rust
pub fn stderr_info(msg: &str);      // omai: {msg}
pub fn stderr_error(msg: &str);     // omai: error: {msg}
pub fn stderr_warning(msg: &str);   // omai: warning: {msg}
pub fn stderr_success(msg: &str);   // omai: {msg} (same as info, semantically different)
```

#### Exit codes

| Code | Meaning | When |
|------|---------|------|
| 0 | Success | API returned 2xx, or tool call succeeded |
| 1 | API/tool error | API returned 4xx/5xx, or MCP tool returned `isError: true` |
| 2 | omai internal error | Bad args, network failure, auth failure, missing source, parse error |

```rust
pub fn exit_code_from_status(status: u16) -> i32 {
    if (200..300).contains(&status) { 0 } else { 1 }
}

pub fn exit_code_from_error(_err: &OmaiError) -> i32 {
    2
}
```

**Important:** `main()` calls `std::process::exit(code)` after all output is flushed. Do not exit early — always flush stdout/stderr first.

### 3. `--help --json` at Every Level (`omai-cli/src/help.rs`)

The `--help --json` combination is the primary AI discoverability mechanism. It must work at every subcommand level.

**Global flags (registered on every command):**

```rust
#[derive(clap::Args)]
pub struct GlobalFlags {
    /// Output help as JSON (use with --help)
    #[arg(long, short = 'j')]
    pub json: bool,
}
```

**Detection:** Before clap processes `--help` (which normally prints and exits), intercept when both `--help` and `--json` are present. This requires a pre-parse step or custom clap help handler.

**Implementation approach:**
- Use clap's `disable_help_flag(true)` on all commands.
- Add `--help` / `-h` as a regular boolean flag.
- After parsing, check if `--help` is set.
- If `--help` without `--json`: print clap's auto-generated help (call `cmd.print_help()`).
- If `--help` with `--json`: render JSON help for the current subcommand level.

**JSON help at each level:**

#### `omai --help --json`
```json
{
  "version": "0.1.0",
  "commands": {
    "add": {"description": "Install a new source"},
    "source": {"description": "Manage installed sources"},
    "auth": {"description": "Manage credentials"},
    "doctor": {"description": "Check system health"}
  },
  "sources": [
    {
      "name": "hubspot",
      "adapter": "openapi",
      "resources": ["contacts", "companies", "deals"],
      "top_level_ops": []
    },
    {
      "name": "github-mcp",
      "adapter": "mcp",
      "resources": ["issues", "repos"],
      "top_level_ops": ["search"]
    }
  ]
}
```

#### `omai <source> --help --json`
```json
{
  "source": "hubspot",
  "adapter": "openapi",
  "base_url": "https://api.hubspot.com",
  "resources": {
    "contacts": {
      "verbs": ["list", "get", "create", "update", "delete", "search"],
      "description": "Contact management"
    },
    "companies": {
      "verbs": ["list", "get", "create", "update", "delete"],
      "description": "Company management"
    }
  },
  "top_level_ops": []
}
```

#### `omai <source> <resource> --help --json`
```json
{
  "source": "hubspot",
  "resource": "contacts",
  "verbs": [
    {
      "name": "list",
      "summary": "List all contacts",
      "parameters": [
        {"name": "limit", "type": "integer", "required": false, "description": "Max results"},
        {"name": "after", "type": "string", "required": false, "description": "Pagination cursor"}
      ]
    },
    {
      "name": "get",
      "summary": "Get a contact by ID",
      "parameters": [
        {"name": "contact-id", "type": "string", "required": true, "description": "Contact ID"}
      ]
    }
  ]
}
```

#### `omai <source> <resource> <verb> --help --json`
```json
{
  "source": "hubspot",
  "resource": "contacts",
  "verb": "search",
  "summary": "Search contacts by query",
  "parameters": [
    {"name": "query", "type": "string", "required": true, "description": "Search query string"},
    {"name": "limit", "type": "integer", "required": false, "default": 10, "description": "Max results"},
    {"name": "properties", "type": "array", "required": false, "description": "Properties to include"}
  ],
  "exec": {
    "method": "POST",
    "path": "/crm/v3/objects/contacts/search"
  }
}
```

**Text help (without `--json`):**

When `--help` is used without `--json`, render human-readable formatted help. Use clap's built-in formatting where possible. For dynamic source commands, render a custom format:

```
omai hubspot contacts search

Search contacts by query

Usage: omai hubspot contacts search [OPTIONS] --query <QUERY>

Required:
  --query <QUERY>          Search query string

Options:
  --limit <LIMIT>          Max results [default: 10]
  --properties <PROPS>     Properties to include (comma-separated)
  --jq <EXPR>              Filter output with jq expression
  --include-headers        Include response headers
  --raw                    Include HTTP status line
  -h, --help               Print help
  -j, --json               Output help as JSON
```

### 4. jq Filtering (`omai-cli/src/jq.rs`)

Built-in jq filtering via `jaq-core` (pure Rust jq subset).

```rust
pub fn apply_jq(input: &str, expression: &str) -> Result<String, OmaiError>;
```

**Global flag:**

```rust
/// Filter output with a jq expression
#[arg(long)]
pub jq: Option<String>,
```

**Flow:**
1. Execute the operation → get response body as string.
2. If `--jq` is set:
   a. Parse response body as JSON. If not valid JSON, error: "cannot apply jq to non-JSON output".
   b. Compile jq expression via `jaq_core::parse::parse`.
   c. Run the filter.
   d. Serialize result back to JSON string.
   e. Print result to stdout.
3. If `--jq` is not set: print response body as-is.

**jq expression examples:**
```bash
omai hubspot contacts list --jq '.[0:5] | .[].email'
omai github repos list --jq 'map(select(.language == "Rust")) | .[].name'
omai stripe charges list --jq '.data | length'
```

**Error handling:**
- Invalid jq expression → error with the parse error message.
- jq runtime error (e.g., accessing nonexistent field) → error with the runtime message.
- Non-JSON input → error suggesting removal of `--jq`.

### 5. stdin Binding (`omai-cli/src/stdin.rs`)

```rust
pub fn read_stdin_body(param_name: Option<&str>) -> Result<Option<String>, OmaiError>;
```

**Behavior:**

- `--stdin` flag: explicitly read stdin and bind to request body.
- `--stdin=param-name` flag: read stdin and bind to a specific parameter.
- **Automatic binding:** If no `--stdin` flag, but stdin is not a TTY and exactly one body-type parameter exists, automatically read stdin as that parameter's value.
- If stdin is a TTY and `--stdin` is not set: do nothing (don't hang waiting for input).

**Implementation:**

```rust
pub fn maybe_read_stdin(explicit_stdin: Option<&str>) -> Result<Option<StdinContent>, OmaiError> {
    if let Some(param) = explicit_stdin {
        // Explicit --stdin or --stdin=param: always read
        let content = read_all_stdin()?;
        Ok(Some(StdinContent { content, bind_to: Some(param.to_string()) }))
    } else if !atty::is(atty::Stream::Stdin) {
        // Piped input: read but only bind if exactly one body param
        let content = read_all_stdin()?;
        Ok(Some(StdinContent { content, bind_to: None }))
    } else {
        Ok(None)
    }
}

pub struct StdinContent {
    pub content: String,
    pub bind_to: Option<String>,  // specific param name, or None for auto-bind
}
```

**TTY detection:** Use `atty` crate (or `std::io::IsTerminal` on Rust 1.70+).

### 6. `--include-headers` and `--raw` (`omai-cli/src/output.rs`)

**`--include-headers` / `-i`:**

Print response headers before the body, curl-style:

```
Content-Type: application/json
X-RateLimit-Remaining: 99
X-Request-Id: abc123

{"contacts": [...]}
```

- Headers and body separated by a blank line.
- Header values are run through the `Redactor` from Spec 2 — any value matching a stored secret is replaced with `[REDACTED]`.
- One header per line, `Name: Value` format.

**`--raw`:**

Include the HTTP status line before headers:

```
HTTP/1.1 200 OK
Content-Type: application/json
X-RateLimit-Remaining: 99

{"contacts": [...]}
```

- `--raw` implies `--include-headers`.
- Status line format: `HTTP/1.1 {status} {reason}`.

**For MCP sources:** `--include-headers` and `--raw` are no-ops (MCP doesn't have HTTP headers). Print a warning to stderr if used with an MCP source.

### 7. Global Flags

Flags available on every source command:

| Flag | Short | Description |
|------|-------|-------------|
| `--help` | `-h` | Print help text |
| `--json` | `-j` | Output help as JSON (with `--help`), or format output as JSON (without `--help`) |
| `--jq <EXPR>` | | Filter output with jq expression |
| `--stdin` | | Read body from stdin |
| `--stdin=<PARAM>` | | Read stdin and bind to named parameter |
| `--include-headers` | `-i` | Print response headers (redacted) |
| `--raw` | | Print status line + headers + body |

These are registered as clap args on the dynamic source subcommands, not as global clap flags (because they only apply to source execution, not to `omai source list` etc.).

### 8. Error Formatting

All errors go to stderr with consistent formatting:

```
omai: error: source 'hubspot' not found

  Installed sources: stripe, github-mcp
  Run `omai source list` for details.
```

```
omai: error: missing required parameter --contact-id

  Usage: omai hubspot contacts get --contact-id <ID>
  Run `omai hubspot contacts get --help` for details.
```

```
omai: error: authentication not configured for 'hubspot'

  Run `omai auth set hubspot` to configure credentials.
```

```
omai: error: network error: connection refused

  Check your internet connection and try again.
  Server: https://api.hubspot.com
```

**Error structure:**
1. First line: `omai: error: <concise message>`
2. Blank line.
3. Context/help lines (indented with 2 spaces).
4. Actionable suggestion when possible.

**Security rule:** Error messages never contain secret values. Even if the HTTP request failed after auth injection, the error message shows the URL and status, never the auth header value.

### 9. Output Formatting for `--json` (without `--help`)

When `--json` is used without `--help` on source commands, it's a hint that the consumer wants JSON output. Since omai already outputs the raw API response, this flag has a specific behavior:

- If the response body is valid JSON: pretty-print it (indented).
- If the response body is not JSON: wrap it in a JSON envelope:
  ```json
  {"content": "the response text", "content_type": "text/plain"}
  ```

This ensures `--json` always produces valid JSON on stdout, which is useful for agent consumption.

## Dependencies (Cargo.toml additions)

```toml
# workspace.dependencies additions
jaq-core = "2"
jaq-std = "2"
jaq-parse = "2"
atty = "0.2"       # or use std::io::IsTerminal if MSRV allows
termcolor = "1"

# omai-cli/Cargo.toml additions
jaq-core = { workspace = true }
jaq-std = { workspace = true }
jaq-parse = { workspace = true }
atty = { workspace = true }
termcolor = { workspace = true }
```

## Implementation Notes

- **No async:** Everything remains synchronous.
- **jaq version:** Use `jaq-core` v2. The API is: parse expression → compile filter → apply to value → collect results.
- **TTY detection for colors:** Use `termcolor` for colored stderr output when stderr is a TTY. No colors when piping.
- **Clap help interception:** The cleanest approach is `disable_help_flag(true)` on all commands and adding `--help` as a normal `bool` flag. This lets us check `--help && --json` before printing. When `--help` is true and `--json` is false, manually call `cmd.print_help()`.
- **Argument parsing for dynamic commands:** Since source operations have dynamic parameters (from the compiled artifact), we can't use clap's derive macros for these. Use clap's builder API to dynamically add `--param` args based on the operation's `ParamSpec` list. Required params become required clap args; optional params become optional clap args with defaults.
- **JSON flag semantics:** The `--json`/`-j` flag has dual meaning: with `--help` it changes help format, without `--help` it changes output format. This is consistent and discoverable, but document it clearly in `--help` text.

## Acceptance Criteria

1. `omai --help` prints complete help including installed sources.
2. `omai --help --json` returns valid JSON with source inventory.
3. `omai hubspot --help --json` returns JSON with resources and verbs.
4. `omai hubspot contacts search --help --json` returns JSON with parameter schema.
5. `omai hubspot contacts list | jq '.[0]'` works (clean JSON on stdout, no stderr noise when piping).
6. `omai hubspot contacts list --jq '.[0:5]'` applies built-in jq filter.
7. `echo '{"query":"test"}' | omai hubspot contacts search --stdin` reads body from stdin.
8. `omai hubspot contacts list --include-headers` shows redacted headers then body.
9. `omai hubspot contacts list --raw` shows status line, headers, and body.
10. Exit code is 0 for 2xx, 1 for 4xx/5xx, 2 for omai errors.
11. All errors go to stderr with actionable messages.
12. Error messages never contain secret values.
13. `--json` without `--help` pretty-prints JSON or wraps non-JSON in envelope.
14. Invalid jq expression produces clear error message.
15. `--include-headers` on MCP source prints warning, doesn't crash.
16. Dynamic clap args match the compiled operation's parameters exactly.
17. Required parameters without values produce clap-style error with `--help` hint.
18. `omai help` works as alias for `omai --help`.
19. `-h` and `-j` short flags work.
20. No colors in output when stdout/stderr is not a TTY.

## Files Changed

```
EDIT crates/omai-cli/src/dispatch.rs         (refactored unified dispatch)
EDIT crates/omai-cli/src/output.rs           (full output contract, --include-headers, --raw)
EDIT crates/omai-cli/src/help.rs             (--help --json at all levels)
NEW  crates/omai-cli/src/source_exec.rs      (source command execution path)
NEW  crates/omai-cli/src/jq.rs               (jq filtering via jaq-core)
NEW  crates/omai-cli/src/stdin.rs            (stdin binding)
EDIT crates/omai-cli/src/main.rs             (global flags, clap config changes)
EDIT crates/omai-cli/Cargo.toml              (add jaq, atty, termcolor)
EDIT Cargo.toml                              (workspace dependency additions)
```

## Test Plan

| Test | Scope | What it verifies |
|------|-------|------------------|
| `test_exit_code_2xx` | output | 200 → exit 0 |
| `test_exit_code_4xx` | output | 404 → exit 1 |
| `test_exit_code_5xx` | output | 500 → exit 1 |
| `test_exit_code_omai_error` | output | OmaiError → exit 2 |
| `test_stdout_raw_json` | output | JSON body written to stdout without modification |
| `test_stdout_raw_text` | output | text body written as-is |
| `test_stderr_prefix` | output | error messages prefixed with "omai: error:" |
| `test_include_headers` | output | headers printed before body with blank line separator |
| `test_include_headers_redaction` | output | secret values in headers replaced with [REDACTED] |
| `test_raw_flag` | output | status line + headers + body in correct order |
| `test_raw_implies_headers` | output | --raw includes headers even without --include-headers |
| `test_include_headers_mcp_warning` | output | MCP source with --include-headers prints warning |
| `test_json_flag_pretty_print` | output | --json pretty-prints JSON response |
| `test_json_flag_non_json_envelope` | output | --json wraps non-JSON in envelope |
| `test_jq_simple_filter` | jq | `.[0]` extracts first element |
| `test_jq_nested_filter` | jq | `.data[].name` extracts nested fields |
| `test_jq_pipe_filter` | jq | `map(select(.x)) \| length` works |
| `test_jq_invalid_expression` | jq | bad expression → clear error |
| `test_jq_non_json_input` | jq | non-JSON input → error with suggestion |
| `test_stdin_explicit` | stdin | `--stdin` reads piped input |
| `test_stdin_named_param` | stdin | `--stdin=body` binds to named param |
| `test_stdin_auto_bind` | stdin | piped input auto-binds when one body param exists |
| `test_stdin_tty_no_read` | stdin | no --stdin and TTY stdin → no hang |
| `test_help_json_global` | help | `--help --json` at root level returns valid JSON |
| `test_help_json_source` | help | `source --help --json` returns resources |
| `test_help_json_resource` | help | `source resource --help --json` returns verbs |
| `test_help_json_operation` | help | `source resource verb --help --json` returns params |
| `test_help_text_source` | help | `source --help` (no --json) renders text help |
| `test_dispatch_openapi` | dispatch | OpenAPI source routes to openapi adapter |
| `test_dispatch_mcp` | dispatch | MCP source routes to mcp adapter |
| `test_dispatch_unknown_source` | dispatch | unknown source → helpful error |
| `test_dynamic_param_required` | dispatch | missing required param → clap error |
| `test_dynamic_param_boolean` | dispatch | `--flag` (no value) → true |
| `test_error_no_secrets` | output | error messages with auth context don't leak secrets |
| `test_error_actionable` | output | errors include actionable suggestions |
