# `omai` — Design Plan

## Summary

`omai` ("Oh My AI") is a terminal-native integration runtime written in Rust. One binary, namespaced installed sources, secure local execution, and a source packaging model that starts with OpenAPI and MCP and grows into broader adapter families later.

The product goal: any API or tool surface becomes a first-class CLI namespace that humans can use directly and AI agents can discover, authenticate against, and call — all without secrets ever entering agent-visible surfaces.

v1 locks in:

- Rust workspace with 5 crates
- Single CLI binary, synchronous one-shot execution (no async runtime)
- First-class OpenAPI and MCP sources only
- Namespaced command UX: `omai hubspot contacts list`
- Machine-derived encrypted local vault (no unlock ceremony)
- Source index backed by filesystem layout
- `--help` / `--json` at every subcommand level for AI discoverability
- Clean stdout/stderr/exit-code contract optimized for piping and agent consumption

## Product Direction

The core mental model:

- `omai add <source>` installs a source package
- `omai source sync` refreshes and recompiles it
- `omai <source> ...` runs source-native commands
- `omai auth ...` manages credentials without exposing secrets

This replaces the `mcp2cli` "bake"-centric model. Compilation still exists, but as an internal detail of install/sync, not the primary user-facing concept.

## CLI Shape

### Primary commands

```
omai add hubspot
omai add https://example.com/openapi.json --openapi --name hubspot
omai source list
omai source inspect hubspot
omai source sync hubspot
omai source remove hubspot
omai auth set <source>
omai auth login <source>
omai auth status [source]
omai auth rotate <source>
omai doctor
omai <source> <resource> <verb> [--params...]
```

### Naming rules

- Source names: `lower-kebab-case`
- Resource names: `lower-kebab-case` nouns
- Operation verbs normalize to: `list | get | create | update | delete | search | call`
- If a source does not map cleanly to resource/verb form, fall back to `omai <source> call <operation>`

### Reserved names

The following source names are reserved and cannot be used by installed sources:

`add`, `source`, `auth`, `doctor`, `help`, `flow`, `session`, `registry`, `config`

Any attempt to `omai add` a source with a reserved name must error with a clear message.

### Examples

```bash
omai hubspot contacts list
omai stripe charges create --amount 1000 --currency usd
omai linear list-issues
omai github repos get --owner openai --repo omai
```

### Help and discoverability

`--help` / `-h` works at every subcommand level and short-circuits before parameter validation:

```bash
omai --help                           # all sources + global commands
omai -h                               # same
omai hubspot --help                   # all resources under hubspot
omai hubspot contacts --help          # all verbs under contacts
omai hubspot contacts search --help   # parameters for search
```

`--json` / `-j` modifies the output of `--help` to return structured JSON instead of formatted text:

```bash
omai --help --json                    # full source inventory as JSON
omai hubspot contacts search -h -j    # operation schema as JSON
```

The `--json` flag on `--help` is the primary AI discoverability mechanism. An agent calls `omai -h -j` to get a full inventory, then drills into `omai hubspot -h -j` for a source's command tree, then `omai hubspot contacts search -h -j` for parameter schema. No custom introspection subsystem needed.

`omai help` is an alias for `omai --help`.

## Architecture

### Crate structure

```
/crates/
  omai-cli/        # Binary entry point: clap, dispatch, output, --help --json
  omai-core/       # Shared types, config dirs, naming, errors, source index
  omai-vault/      # Encrypted local vault, SecretHandle, key management
  omai-adapter/    # Shared adapter traits + protocol-specific implementations
    src/
      lib.rs       # AdapterTrait, compile traits, shared types
      openapi/     # OpenAPI: spec fetch, $ref resolution, compile, execute
      mcp/         # MCP: stdio + HTTP discovery, compile, execute
  omai-testkit/    # Fixture servers, fake sources, fake vaults, test helpers
```

5 crates. Boundaries:

- **omai-vault** is separate because it's a security boundary — auditable independently, minimal surface area
- **omai-adapter** is one crate with submodules — shared adapter traits and compile logic at the root, protocol-specific logic in subdirectories. New adapters (GraphQL, etc.) add new submodules without restructuring
- **omai-core** owns types and config layout; everything depends on it
- **omai-cli** is the only binary; everything else is library crates
- **omai-testkit** is `dev-dependencies` only

### Runtime model

v1 is fully synchronous. Every `omai <source> <command>` invocation:

1. Reads the source index (~100μs)
2. Loads the matched source's compiled artifact (~50μs, bincode)
3. Matches the subcommand from argv (clap)
4. Resolves auth via vault (~50μs, decrypt-in-memory)
5. Fires HTTP request (network-bound, ureq, blocking)
6. Prints response body to stdout
7. Exits with appropriate code

No async runtime. No background process. No supervisor. Total tool overhead target: < 1ms excluding network.

### Implementation defaults

| Concern | Choice | Rationale |
|---------|--------|-----------|
| CLI parsing | `clap` (derive) | Subcommands from compiled artifacts at startup |
| HTTP | `ureq` | Blocking, no async runtime, ~500KB smaller than reqwest |
| JSON | `serde_json` | Industry standard |
| Serialization | `serde` + `bincode` | Fast compiled artifact format |
| Config formats | `serde_json` + `toml` | TOML for manifests, JSON for artifacts and index |
| jq filtering | `jaq-core` | Pure Rust jq subset, no external binary needed |
| Output coloring | `termcolor` | Cross-platform (handles Windows console) |
| Encryption | `aes-gcm` crate | AES-256-GCM for vault |
| Config dirs | `dirs` crate | XDG on Linux, standard paths on macOS/Windows |

## Source Model

### SourceManifest

Defined in TOML. Created during `omai add`, stored alongside compiled artifacts.

Contents:

- source name
- source version
- adapter type: `openapi` or `mcp`
- source locator (URL, file path, or stdio command)
- auth schema (what kind of credentials this source needs)
- compile options (include/exclude globs, method filters, naming overrides)
- patches (inline or file references for fixing broken upstream specs)
- checksum of the fetched upstream content (for pinning and integrity)
- install metadata (timestamp, origin, trust level)

### Installation modes

**From name (future: catalog/registry lookup):**

```bash
omai add hubspot
```

In v1 this requires `--openapi` or `--mcp` flag plus a locator. Catalog-based resolution is deferred to the registry milestone.

**From direct URL or path:**

```bash
omai add https://api.hubspot.com/api-catalog-public/v1/apis --openapi --name hubspot
omai add ./local-spec.json --openapi --name myapi
omai add "npx @anthropic/mcp-server" --mcp --name claude-mcp
omai add "npx @anthropic/mcp-server" --mcp --name claude-mcp --env ANTHROPIC_API_KEY
```

The `--env` flag names environment variables the child process needs. The actual values are stored in the vault via `omai auth set`, never on the command line.

This:
1. Creates a `SourceManifest` in `sources/{name}/manifest.toml`
2. Fetches upstream spec/metadata, stores as `sources/{name}/upstream.*`
3. Applies any patches
4. Compiles to `sources/{name}/compiled.bin`
5. Updates the source index

### Source packages

Source packages may carry patch files so upstream inconsistencies are fixed in package space, not hardcoded in runtime logic.

> **Open question:** What format for patches? JSON Patch (RFC 6902)? OpenAPI Overlay? Custom diff format? Decision deferred — start with no patch support in the very first implementation, add when the first broken upstream spec is encountered.

### Filesystem layout

```
~/.local/share/omai/
  sources/
    index.bin              # lightweight bincode index: name -> metadata
    hubspot/
      manifest.toml        # SourceManifest
      upstream.json        # raw fetched spec (pinned by checksum)
      compiled.bin         # bincode CompiledSource
    stripe/
      manifest.toml
      upstream.json
      compiled.bin
  vault.enc                # AES-256-GCM encrypted secret store
~/.config/omai/
  .vault-key               # 256-bit random key, chmod 0600
  config.toml              # global user config (if needed)
```

XDG-compliant on Linux. `dirs` crate handles macOS (`~/Library/Application Support/omai/`) and Windows (`%APPDATA%/omai/`) equivalents.

### Source index

The index is a lightweight bincode file mapping source names to their command trees and metadata — just enough for clap to build subcommands without loading full compiled artifacts.

**Index entry contains:**
- source name
- adapter type
- command tree (resource names → verb names, no execution metadata)
- last sync timestamp

**Full compiled artifact** (with parameter schemas, auth bindings, execution details) is loaded only for the matched source after clap resolves which source the user is invoking.

**Index lifecycle:**
- Rebuilt from filesystem whenever sources change (`add`, `remove`, `sync`)
- Read on every invocation (single file read, small, fast)
- If index is missing or corrupt, rebuild from scanning `sources/*/manifest.toml`

This hybrid (filesystem for storage, index for lookup) gives us:
- Sub-millisecond startup for source resolution
- Aliases and metadata without symlinks (future)
- Filesystem as source of truth — index is a cache, always rebuildable

## Compiled Model

Every installed source compiles to a `CompiledSource` artifact stored as bincode.

### Core types

```
SourceManifest        # TOML manifest describing the source
CompiledSource        # Compiled artifact with full command tree
OperationSpec         # Single operation: path/method/params/auth binding
SecretHandle          # Opaque reference to a vault-stored secret
AdapterExecContext    # Adapter-specific execution metadata
```

### CompiledSource contains

- normalized command tree (resources → verbs → OperationSpec)
- typed parameters with CLI metadata (name, type, required, location, description)
- auth bindings (which SecretHandle to resolve for this source)
- adapter-specific execution metadata (base URL, content types, transport config)
- source checksum and compilation timestamp

### Serialization

Compiled artifacts use **bincode** for speed (~5μs parse for typical sources). Human-readable inspection via `omai source inspect hubspot` which deserializes and prints JSON.

The runtime executes only compiled artifacts, never raw upstream specs directly.

## OpenAPI Adapter (v1)

The OpenAPI adapter:

- Fetches specs from local files or remote URLs (JSON and YAML)
- Resolves `$ref` pointers recursively
- Normalizes servers/base URL handling
- Flattens parameters by location (path, query, header, body)
- Normalizes operation names into CLI-safe resource/verb forms
- Supports request body binding from flags or stdin
- Compiles to `OperationSpec` records with full parameter schemas
- Supports source-level patch files for broken upstream specs (future)

Auth headers are never part of the compiled artifact. Auth resolves through vault-backed `SecretHandle` references at execution time.

### Parameter handling

- Path params: substituted into URL template
- Query params: appended as URL query parameters
- Header params: injected as HTTP headers
- Body params: assembled into JSON body (or read from `--stdin`)
- Boolean params: `--flag` (no value) maps to `true`
- Required params without defaults: enforced by clap

### Verb normalization

OpenAPI `operationId` and HTTP method + path patterns normalize to standard verbs:

| Pattern | Verb |
|---------|------|
| GET /resources | `list` |
| GET /resources/{id} | `get` |
| POST /resources | `create` |
| PUT/PATCH /resources/{id} | `update` |
| DELETE /resources/{id} | `delete` |

Operations that don't fit the pattern use the original `operationId` kebab-cased, or fall back to `call`.

> **Open question:** Should normalization also cover `upload`, `download`, `subscribe`, `export`? Start with the core set and expand based on real-world source usage.

## MCP Adapter (v1)

The MCP adapter supports:

- **stdio transport**: spawns a child process, communicates via stdin/stdout
- **HTTP transport**: connects to an MCP server via HTTP (Streamable HTTP or SSE fallback)
- **Tool discovery**: calls `tools/list` to enumerate available tools
- **Tool execution**: calls `tools/call` with typed arguments

### Compilation

MCP tools compile to `OperationSpec` with:
- `tool_name` as the operation identifier
- Parameters from the tool's `inputSchema`
- Location is always `tool_input` (single JSON object)

The compiled model does not assume MCP is "just tools" — `OperationSpec` has a capability field that can represent tools, resources, and prompts, so future MCP capabilities fit without schema changes.

### Transport config

Stored in the `SourceManifest`:
- stdio: command string and optional env vars (env var values are `SecretHandle` references, never plaintext)
- HTTP: endpoint URL

### Session handling in v1

MCP stdio sources spawn a child process per invocation: start process → initialize → call tool → read response → kill process. This is simple and stateless.

Persistent sessions (keep-alive child processes, connection reuse) are deferred to the supervisor milestone.

## Execution Model

### Output contract

Optimized for AI agents and piping. Simple rules:

| Stream | Content |
|--------|---------|
| **stdout** | Response body exactly as returned by the API. JSON stays JSON, plain text stays plain text. |
| **stderr** | Diagnostics, progress, and error messages. |
| **Exit code** | `0` for success (2xx), `1` for API error (4xx/5xx), `2` for omai-internal error (bad args, network failure, auth failure, etc.) |

**Headers are dropped by default.** Response headers may contain auth tokens, cookies, rate-limit info, or echoed authorization values. Exposing them by default is a security risk for agent-visible stdout.

Optional flags:
- `--include-headers` / `-i`: Print response headers before body (curl-style). Redacts any header value that matches a stored vault secret.
- `--raw`: Include HTTP status line before headers and body.

**No envelope wrapping.** APIs return their own status codes and success indicators. omai does not add a wrapper object — stdout is the raw API response body.

**Piping works naturally:**

```bash
omai hubspot contacts list | jq '.[0].id'
omai github repos list --user octocat | jq '.[].name'
```

### stdin binding

- `--stdin`: Read stdin and bind to request body (or to a named parameter with `--stdin=param-name`)
- Automatic stdin binding only happens when exactly one valid body-type parameter exists and stdin is not a TTY

### jq integration

Built-in jq filtering via `jaq-core`:

```bash
omai hubspot contacts list --jq '.[0:5] | .[].email'
```

This avoids requiring external `jq` and works identically across platforms.

## Security

### Threat model

The primary threat actor for v1 is an **AI agent** that:
- Runs `omai` commands and reads stdout/stderr
- Can run shell commands and read files on the system
- Should be able to use authenticated API sources without seeing credentials

Secondary: standard secret hygiene (no plaintext secrets in logs, configs, or compiled artifacts).

### Vault: machine-derived key model

```
~/.local/share/omai/vault.enc       # AES-256-GCM encrypted secret store
~/.config/omai/.vault-key            # 256-bit random key, chmod 0600
```

**How it works:**

1. On first `omai auth set`, generate a cryptographically random 256-bit key and write to `.vault-key` with file mode `0600`
2. Secrets are encrypted at rest using AES-256-GCM with this key
3. Every invocation: read key file → decrypt needed secret in-memory → inject into HTTP request → zero the memory
4. No password, no prompt, no unlock ceremony — fully transparent to the user

**Performance:** ~50μs to read key + decrypt a single secret. No IPC, no supervisor, no prompt.

**Why this is good enough against AI agents:**
- Agents interact through tool interfaces — they call `omai <command>` and read stdout
- The vault key path is never mentioned in help text, `--help --json` output, or any command output
- Even if an agent reads `.vault-key`, it needs to know the vault path, encryption scheme, and wire format — none of which appear in agent-facing surfaces
- omai never has a "dump secrets" command
- `omai auth status` shows `✓ hubspot: API key configured` — never the value

**Security rules (enforced in code):**
- No raw secrets in command flags (except `omai auth set` which is human-only setup)
- No secrets serialized into manifests, compiled artifacts, logs, traces, or stdout
- `SecretHandle` is the only way runtime code references secrets — it's an opaque ID
- Header injection happens inside the adapter execute function only
- `--include-headers` redacts any value matching a stored secret
- Error messages never include secret values, even in debug mode

**Containers:** Mount `~/.config/omai/.vault-key` and `~/.local/share/omai/vault.enc` (or their parent directories). Works identically.

### Auth setup (human-only)

Initial credential setup must be done by a human:

```bash
omai auth set hubspot                              # interactive prompt for API key
omai auth set hubspot --api-key-env HUBSPOT_KEY    # read from env var (var name, not value)
omai auth login hubspot                            # browser-based OAuth flow
omai auth status                                   # show which sources have credentials
omai auth rotate hubspot                           # refresh/replace credentials
```

After setup, AI agents use `omai hubspot ...` commands transparently — credentials are resolved, injected, and refreshed without the agent's involvement or awareness.

### Supported secret types (v1)

- API keys (header or query parameter injection)
- Bearer tokens
- Basic auth credentials (username + password)
- OAuth client credentials (client ID + secret → auto-fetch access token)
- OAuth access tokens (from `omai auth login` browser flow)
- OAuth refresh tokens (auto-refresh when access token expires)

## Project Structure

```
/
  Cargo.toml                    # workspace root
  crates/
    omai-cli/
      Cargo.toml
      src/
        main.rs                 # entry point
        dispatch.rs             # source/command routing
        output.rs               # stdout/stderr formatting, --json, --include-headers
        help.rs                 # --help --json rendering
    omai-core/
      Cargo.toml
      src/
        lib.rs
        types.rs                # CompiledSource, OperationSpec, etc.
        config.rs               # XDG dirs, config layout
        naming.rs               # kebab-case, verb normalization
        index.rs                # source index read/write/rebuild
        errors.rs               # error types
    omai-vault/
      Cargo.toml
      src/
        lib.rs
        store.rs                # encrypted store read/write
        key.rs                  # key generation, file management
        handle.rs               # SecretHandle resolution
    omai-adapter/
      Cargo.toml
      src/
        lib.rs                  # AdapterTrait, shared compile types
        openapi/
          mod.rs
          fetch.rs              # spec fetching (URL/file)
          resolve.rs            # $ref resolution
          compile.rs            # OpenAPI -> OperationSpec
          execute.rs            # build HTTP request, fire, return body
        mcp/
          mod.rs
          discover.rs           # tool listing via stdio/HTTP
          compile.rs            # MCP tools -> OperationSpec
          execute.rs            # tool invocation
          transport.rs          # stdio and HTTP transport abstraction
    omai-testkit/
      Cargo.toml
      src/
        lib.rs
        fixtures.rs             # mock HTTP servers, sample specs
        fake_vault.rs           # in-memory vault for testing
        fake_source.rs          # pre-compiled test sources
  docs/
  fixtures/                     # sample OpenAPI specs, MCP tool definitions
  examples/
```

## Cross-Platform Builds

```bash
cargo build --release --target x86_64-unknown-linux-musl    # Linux (static, no libc dep)
cargo build --release --target x86_64-apple-darwin           # macOS Intel
cargo build --release --target aarch64-apple-darwin          # macOS ARM
cargo build --release --target x86_64-pc-windows-msvc        # Windows
```

Ship 4 binaries on GitHub Releases. Users download one file, put it in PATH, done.

## Delivery Phases

### Phase 1: Foundation

- Cargo workspace with 5 crates
- Shared types: `CompiledSource`, `OperationSpec`, `SecretHandle`, source index
- Config/state directory layout (XDG via `dirs`)
- clap skeleton with `omai --help`, `omai help`, `omai doctor`
- Source index read/write/rebuild
- `omai source list`, `omai source remove`

### Phase 2: Vault and auth

- Encrypted local vault (AES-256-GCM)
- Key generation and management
- `omai auth set`, `omai auth status`
- `SecretHandle` resolution in adapter execute path
- Redaction in error messages and `--include-headers`

### Phase 3: OpenAPI adapter

- Spec fetching (URL + file)
- `$ref` resolution
- Compile to `OperationSpec` (verb normalization, parameter flattening)
- `omai add <url> --openapi --name <name>`
- `omai <source> <resource> <verb> [--params]`
- `omai source sync <source>`
- `omai source inspect <source>`
- stdin body binding
- jq filtering via `jaq-core`

### Phase 4: MCP adapter

- stdio transport (spawn, initialize, call, kill)
- HTTP transport (Streamable HTTP)
- Tool discovery and compilation
- `omai add <command> --mcp --name <name>`
- Execution through same dispatch path as OpenAPI

### Phase 5: OAuth and browser auth

- `omai auth login <source>` (browser-based OAuth flow)
- OAuth callback server on localhost
- Token storage in vault (access + refresh tokens)
- Auto-refresh on token expiry
- `omai auth rotate <source>`

### Phase 6: Hardening

- `omai doctor` (check vault, sources, connectivity)
- `--help --json` at every subcommand level
- Cross-platform build and test (Linux musl, macOS, Windows)
- End-to-end test fixtures in `omai-testkit`
- Error message quality pass
- README and usage documentation

## Test Cases

- `omai add <url> --openapi --name hubspot` installs and pins a direct OpenAPI source
- `omai hubspot contacts list` executes using the compiled artifact and returns raw API response on stdout
- `omai source list` shows all installed sources
- `omai source sync hubspot` refreshes upstream content and recompiles without losing auth bindings
- `omai source remove hubspot` cleans up all artifacts and index entry
- `omai auth set hubspot` stores credentials in the encrypted vault
- `omai auth status` shows credential status without revealing secret values
- MCP stdio and MCP HTTP sources both execute through the same dispatch path
- `omai hubspot contacts search --help --json` returns structured parameter schema
- `--include-headers` redacts values matching stored secrets
- Exit code is `0` for 2xx, `1` for 4xx/5xx, `2` for omai errors
- Piping `omai ... | jq '...'` works correctly (clean JSON on stdout)
- Vault key file has mode `0600` and is never referenced in any command output
- Broken/missing index file triggers automatic rebuild from filesystem
- Reserved source names (`add`, `source`, `auth`, etc.) are rejected on install
- macOS, Linux, and Windows builds all produce a single usable binary

## Assumptions and Defaults

- v1 source families are OpenAPI and MCP only
- v1 is fully synchronous (ureq, no tokio)
- GraphQL adapter is deferred until the adapter system is proven
- There is no requirement to preserve `mcp2cli` CLI compatibility
- Sub-millisecond tool overhead (excluding network) is a hard target
- The future supervisor, flows, and agent-serving features build on the same types and crate structure, not as separate products
- All secrets resolve through `SecretHandle` — no env var fallback, no `.env` loading, no flag-based secret passing

## Open Questions

These are known unknowns to resolve during implementation:

1. **Source name collisions with future subcommands:** The reserved names list covers current commands. How do we handle future command additions that might collide with already-installed source names?
2. **Patch format:** When we add source patches for broken upstream specs, what format? JSON Patch (RFC 6902)? OpenAPI Overlay (OAS 3.1)? Custom? Decide when the first real case appears.
3. **Built-in catalog packaging:** When the catalog/registry is added, should catalog entries be compiled into the binary (`include_bytes!`), shipped as a sidecar file, or fetched on first use?
4. **Verb normalization boundaries:** Core set is `list|get|create|update|delete|search|call`. Should `upload`, `download`, `subscribe`, `export` be in the normalized set or left as kebab-cased originals?
5. **Windows named pipes:** Is there an ergonomic Rust crate for cross-platform IPC (Unix domain sockets + Windows named pipes) or will we need a platform abstraction? (Relevant for supervisor milestone.)
6. **MCP stdio lifecycle cost:** Spawning a child process per invocation may be expensive for some MCP servers. Profile real-world MCP servers to determine if session persistence needs to be prioritized.
7. **Large OpenAPI specs:** Some specs (AWS, Azure) have thousands of operations. How do we handle compile time and index size? Lazy compilation? Operation filtering in the manifest?

---

## Later: Deferred to Post-v1

These features are part of the long-term vision but explicitly out of scope for v1. They are designed to slot into the v1 architecture without restructuring.

### Supervisor and persistent sessions

An on-demand local supervisor process for:

- Pooled HTTP connections (skip TLS handshake on repeated calls to same host)
- Persistent MCP stdio sessions (keep child process alive across invocations)
- Secure secret brokering (CLI process never reads vault key directly; supervisor holds decrypted secrets in memory)
- Parallel execution for flows

The supervisor would be:
- Started on first need (`omai session start` or `omai flow run`)
- Communicate via Unix domain socket (Linux/macOS) or named pipe (Windows)
- Auto-stop on idle timeout or `omai session stop`
- One per user

New crate: `omai-supervisor`

When added, the CLI detects whether the supervisor is running and routes execution through it when available, falling back to direct execution when not. One-shot commands remain fast without the supervisor.

### Async runtime (tokio + reqwest)

When the supervisor is added, `tokio` becomes the async runtime for the supervisor process. `reqwest` replaces `ureq` for supervisor-routed requests (connection pooling, HTTP/2).

One-shot commands (no supervisor) can remain synchronous with `ureq` — the supervisor uses async internally but the CLI↔supervisor IPC is a simple request/response over the socket.

### Flows

`omai flow run <file>` for multi-step orchestration. YAML DAG files with:

- Steps with IDs and command references
- Typed args with structured bindings (`from: steps.users.body[0].id`)
- `depends_on` for dependency ordering
- Independent steps execute in parallel (via supervisor)
- Per-step retry policy and `continue_on_error`
- Global `max_parallel` limit
- Connection and session reuse via supervisor

Expression language for bindings: **jq subset via `jaq-core`** — powerful, well-documented, already a v1 dependency for output filtering. The same `--jq` that works for single-command output filtering becomes the binding language for flows.

### jq piping between tool calls

Enable jq expressions to transform the output of one omai command as input to the next within a single process:

```bash
omai hubspot contacts list --jq '.[0].id' | xargs omai hubspot contacts get --id
```

This already works at the shell level with the v1 `--jq` flag. The flow system would do this in-memory without shell piping overhead.

### Registry and catalog

Source resolution order:

1. Local installed overrides
2. Official built-in catalog shipped with the binary
3. Explicitly trusted configured registries
4. Direct URL/path/Git locators

Commands:

```bash
omai add hubspot           # resolves from catalog without --openapi flag
omai registry add <url>    # trust a third-party registry
omai registry list
```

Trust rules:

- Official catalog entries are pinned and versioned with the binary
- Third-party registries are opt-in
- Direct URL installs are checksum-pinned and marked local/unmanaged
- Source package provenance recorded in installed metadata

New crate: `omai-registry`

### OS keychain integration

Alternative vault provider using OS-native secret storage:

- macOS: Keychain Services
- Windows: DPAPI / Credential Manager
- Linux: Secret Service (GNOME Keyring, KDE Wallet)

Provider abstraction in `omai-vault` already supports this — add a `VaultProvider` trait with the encrypted-file provider as default and OS keychain as an alternative.

### GraphQL adapter

New submodule in `omai-adapter`:

- Schema introspection
- Query/mutation extraction as OperationSpec
- Selection set generation
- Variable binding from CLI params

### Additional adapter families (ideas)

- Browser DOM / automation
- Local programs and shell commands
- Computer-use integrations
- AI model APIs (chat completions, embeddings, etc.)
- Database connections (SQL, key-value stores)

## Ideas

- `omai tool serve --stdio` or `--mcp` to expose installed sources as a single MCP-compatible tool surface for external AI agents
- Adapter SDK documentation and templates for community adapter development
- Policy files for source allowlists, denied operations, rate limits, and per-agent scopes
- OCI-backed signed source bundle registries
- WASM-based safe response transforms in source packages
- Source-package generators that observe human API sessions and draft manifests plus patches for review
- Shell completions generation (bash, zsh, fish) from the source index
- `omai replay` for replaying and diffing API responses (regression testing)
- `omai mock <source>` for offline development with recorded responses
- Automatic API changelog detection on `omai source sync` (diff old vs new compiled artifact)
- `omai source diff hubspot` to show what changed since last sync
- Token-efficient output format option (compact JSON, TOON-style) for cost-sensitive AI agent usage
