# mcp2cli Rewrite — Rust Design Doc

Rewrite of [mcp2cli](https://github.com/knowsuchagency/mcp2cli) for maximum speed, minimal size, zero-dependency cross-platform distribution AND improvements, expandability and more! (99% of the code can be found in the mcp2cli.py file in this repo's root directory.)

## Why Rewrite

The current implementation is pure Python — every CLI invocation pays ~50-100ms for interpreter startup + module imports before any work happens. There's no code generation; specs are parsed dynamically at runtime. For a tool that fires a single HTTP request and prints the result, this overhead dominates.

## Language: Rust

| Requirement       | Rust                   | Go (runner-up)         | Python (current)               |
| ----------------- | ---------------------- | ---------------------- | ------------------------------ |
| Startup time      | ~1-2ms                 | ~3-5ms                 | ~50-100ms + imports            |
| Binary size       | 2-5MB (stripped)       | 8-15MB                 | Entire runtime + deps          |
| Install           | Single static binary   | Single binary          | `pip install` + venv headaches |
| Cross-platform    | `cross` crate, trivial | `GOOS/GOARCH`, trivial | Needs Python installed         |
| No runtime needed | Yes                    | Yes                    | No                             |

Go is a valid alternative if Rust expertise is limited — 80% of the benefit with less effort and trivially easy cross-compilation.

## Architecture: Two-Phase Design

### Phase 1: `bake` (runs once)

Parse the spec (OpenAPI / MCP / GraphQL) and emit a compact config file:

```json
{
  "base_url": "https://api.example.com",
  "auth": { "header": "Authorization", "source": "env:API_KEY" },
  "commands": {
    "list-users": {
      "method": "GET",
      "path": "/users",
      "params": [
        {
          "name": "limit",
          "type": "int",
          "location": "query",
          "required": false
        }
      ]
    },
    "create-user": {
      "method": "POST",
      "path": "/users",
      "params": [
        {
          "name": "name",
          "type": "string",
          "location": "body",
          "required": true
        }
      ]
    }
  }
}
```

All heavy lifting happens here — resolving `$ref`, flattening parameters, computing kebab names, etc. No spec parsing at runtime.

### Phase 2: `run` (every invocation)

The hot path is 5 steps:

```
read baked config (~100us, memory-mapped)
  -> match subcommand from argv (~10us, clap)
  -> build HTTP request from params (~10us, string templating)
  -> fire request (network-bound, ~50-500ms)
  -> format + print response (~100us, serde_json)
```

Total tool overhead: < 1ms. The network call is 99%+ of wall time.

## Crate Choices

| Concern         | Crate           | Why                                                       |
| --------------- | --------------- | --------------------------------------------------------- |
| CLI parsing     | `clap` (derive) | Generates subcommands from baked config at startup        |
| HTTP            | `ureq`          | Blocking, no async runtime, ~500KB smaller than `reqwest` |
| JSON            | `serde_json`    | Industry standard, zero-copy parsing                      |
| jq filtering    | `jaq-core`      | Pure Rust jq — no external `jq` binary needed             |
| Output coloring | `termcolor`     | Cross-platform (handles Windows console)                  |

No `tokio`/`reqwest` — one HTTP call per invocation means async buys nothing and adds ~2MB.

## Command Chaining & Piping

### Shell-level (free, works out of the box)

Standard CLI behavior — stdin in, stdout out, proper exit codes:

```bash
# Sequential, stop on failure
mycli list-users && mycli list-teams

# Pipe output as input
mycli list-users | mycli get-user --stdin

# Conditional
mycli delete-user --id 5 || echo "failed"

# jq intermediary
mycli list-users | jq '.[0].id' | xargs mycli get-user --id
```

Already fast with Rust (~1-2ms startup per invocation).

### Built-in pipeline mode (connection reuse)

Shell chaining opens a new TCP/TLS connection per invocation (~50-200ms handshake each). A built-in `chain` command reuses one connection:

```bash
# Single process, single connection
mycli chain \
  "list-users --limit 1" \
  "get-user --id {0.users[0].id}"

# Or from a pipeline file
mycli run pipeline.json
```

Pipeline file format:

```json
{
  "steps": [
    { "id": "users", "command": "list-users", "args": { "limit": 1 } },
    {
      "id": "detail",
      "command": "get-user",
      "args": { "id": "{{ users.data[0].id }}" }
    },
    {
      "id": "teams",
      "command": "list-teams",
      "args": { "user-id": "{{ detail.id }}" }
    }
  ]
}
```

#### Performance comparison (5 chained calls)

|                         | Shell chaining         | Built-in chain                       |
| ----------------------- | ---------------------- | ------------------------------------ |
| Process startups        | 5 x ~2ms = 10ms        | 1 x ~2ms = 2ms                       |
| TLS handshakes          | 5 x ~100ms = **500ms** | 1 x ~100ms = **100ms**               |
| Serialize between steps | 4 x parse+emit         | Zero (in-memory `serde_json::Value`) |
| **Total overhead**      | **~510ms**             | **~102ms**                           |

#### Parallel execution

Steps without dependencies run concurrently:

```json
{
  "steps": [
    { "id": "users", "command": "list-users" },
    { "id": "teams", "command": "list-teams" },
    {
      "id": "merge",
      "command": "get-dashboard",
      "args": {
        "user-count": "{{ users.total }}",
        "team-count": "{{ teams.total }}"
      },
      "depends_on": ["users", "teams"]
    }
  ]
}
```

Feature-gate parallelism: `cargo build --features parallel` swaps in `tokio` + `reqwest`, otherwise stays lean with blocking `ureq`.

## Internal Architecture

```
+---------------+     +----------------+     +--------------+
| CLI Parser    |---->| Command        |---->| HTTP         |
| (clap)        |     | Resolver       |     | Client       |
|               |     |                |     | (ureq,       |
| single cmd    |     | baked config   |     |  reusable)   |
|  or chain     |     | -> Request     |     |              |
+---------------+     +----------------+     +--------------+
                            |                      |
                      +-----v-------+        +-----v-------+
                      | Template    |        | Response    |
                      | Engine      |<-------| Store       |
                      | {{ ref }}   |        | (in-mem)    |
                      +-------------+        +-------------+
```

Key: the HTTP client is separated from command dispatch. `ureq::agent()` maintains a connection pool — subsequent requests to the same host skip the TLS handshake.

## Cross-Platform Builds

```bash
cargo build --release --target x86_64-unknown-linux-musl    # Linux (static, no libc dep)
cargo build --release --target x86_64-apple-darwin           # macOS Intel
cargo build --release --target aarch64-apple-darwin          # macOS ARM
cargo build --release --target x86_64-pc-windows-msvc        # Windows
```

Ship 4 binaries on GitHub Releases. Users download one file, put it in PATH, done.

## Rollout Strategy

1. **Start with shell chaining only** — proper stdin/stdout/exit codes, zero extra code
2. **Add `chain` mode** when users hit the TLS handshake wall
3. **Add `--features parallel`** if multi-step pipelines become common
