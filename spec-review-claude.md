# `omai` Spec Review — Claude

## Core Thesis

The plan describes a beautifully engineered CLI compiler. But the thing that gets mass-adopted won't be the best-engineered — it'll be the one that an AI agent can install, discover, and use in under 30 seconds with zero human help after initial auth.

Every suggestion below serves one goal: **collapse the distance between "I have omai" and "the AI is making authenticated API calls."**

---

## The 10 Biggest Changes

### 1. `omai` should BE an MCP server, not just consume them

This is the single highest-leverage architectural decision you can make.

Right now `omai serve --mcp` is buried in the "Ideas" section. It should be the **primary consumption interface for AI agents** and a core architectural constraint from day one.

Why: Every major AI runtime (Claude, Cursor, Windsurf, Copilot, Codex, etc.) already speaks MCP. If `omai` exposes all installed sources as a single MCP server, then every AI agent gets every connection for free — no custom integration, no CLI parsing, no stdout scraping.

```bash
# Human sets up once:
omai add hubspot
omai auth set hubspot

# AI runtime config (e.g. claude_desktop_config.json):
{ "mcpServers": { "omai": { "command": "omai", "args": ["serve"] } } }

# Now the AI sees: hubspot_contacts_list, hubspot_contacts_get, stripe_charges_create...
# All auth handled. All discovery handled. One integration point forever.
```

**What changes:** The `CompiledSource` → `OperationSpec` pipeline should be designed so that the same compiled artifacts serve both CLI dispatch AND MCP tool exposure. The `Adapter` trait's `execute()` is already transport-agnostic enough. Add `omai-serve` as a thin MCP stdio server that walks the source index and delegates to the same adapter execute path.

**Why it's 100x:** Instead of each AI product needing to know about omai's CLI, they all just mount one MCP server. omai becomes invisible infrastructure. That's how you win.

### 2. Drop bincode, use MessagePack or just JSON — debuggability is a feature

The plan uses bincode for compiled artifacts and the source index. The claimed benefit is ~5μs parse time vs ~50μs for JSON.

That 45μs savings is invisible next to any network call, but the cost is real:

- Compiled artifacts are opaque — can't `cat` or `jq` them
- Debugging requires `omai source inspect` for every investigation
- AI agents can't read or reason about the format
- Any bincode version bump is a breaking change with no migration path
- You need `omai source inspect` to exist at all (with JSON, you don't)

**Use JSON for everything.** Or MessagePack if you genuinely measure a performance problem (you won't). The source index is a few KB. Compiled artifacts for even huge APIs are under 1MB. JSON parses in under 1ms for all realistic sizes.

**What changes:** Replace `bincode` with `serde_json` for `compiled.json` and `index.json`. Delete the `omai source inspect` command — it's just `cat`. Remove the bincode workspace dependency.

**Why it's 100x:** Every file in `~/.local/share/omai/` becomes human-readable and AI-readable. Users debug with `jq`. AI agents can read source definitions directly. You remove an entire command and a dependency.

### 3. Two crates, not five — ship faster, split later

The 5-crate workspace is premature modularization. In practice:

- `omai-vault` will never be used independently — it's tightly coupled to omai-core's types
- `omai-adapter` depends on both core and vault — it's not an independent library
- `omai-testkit` as a separate crate adds compile overhead and cross-crate test ergonomic pain
- Every type change in `omai-core` triggers recompilation of everything anyway

**Start with two crates:**

```
crates/
  omai/          # library: types, config, vault, adapters, everything
  omai-cli/      # binary: clap, dispatch, output, main
```

This gives you:

- One `use omai::` import path everywhere
- Faster incremental compilation (fewer crate boundaries to cross)
- Simpler refactoring (move code between modules, not crates)
- Tests colocated with code, not in a separate crate

Split into more crates **when and if** you have a concrete reason (e.g., someone wants to use the vault as a standalone library). Until then, modules within a single library crate give you the same code organization without the overhead.

**Why it's 100x:** You ship v1 in half the time. The crate boundary decisions you make now are almost certainly wrong — you don't know enough yet. Modules are free to restructure; crate boundaries are expensive.

### 4. `omai add hubspot` must work on day one — ship a built-in catalog

The plan defers the catalog to post-v1. This is the single biggest adoption mistake you can make.

Nobody wants to paste URLs. Nobody wants `--openapi --name`. AI agents definitely don't want to figure out the right OpenAPI spec URL for HubSpot.

**Ship a built-in catalog as a TOML or JSON file compiled into the binary:**

```toml
# catalog.toml (compiled into the binary via include_str!)
[hubspot]
adapter = "openapi"
url = "https://api.hubspot.com/api-catalog-public/v1/apis/crm/v3/openapi.json"
auth = "bearer"
auth_header = "Authorization"
description = "HubSpot CRM API"
tags = ["crm", "marketing", "sales"]

[stripe]
adapter = "openapi"
url = "https://raw.githubusercontent.com/stripe/openapi/master/openapi/spec3.json"
auth = "bearer"
auth_header = "Authorization"
prefix = "Bearer"
description = "Stripe Payments API"

[github]
adapter = "openapi"
url = "https://raw.githubusercontent.com/github/rest-api-description/main/descriptions/api.github.com/api.github.com.json"
auth = "bearer"
auth_header = "Authorization"
prefix = "token"
description = "GitHub REST API"
```

Start with 10-20 popular APIs. The catalog grows with each release. Community PRs add more.

```bash
omai add hubspot          # just works — resolves from built-in catalog
omai add hubspot --url <override>  # expert path still available
```

**Why it's 100x:** The command `omai add hubspot` becomes a one-word sentence. No flags, no URLs, no documentation needed. AI agents can install sources by name. The catalog is the product.

### 5. Auto-detect auth and chain the setup flow — never make the user run two commands

The current flow after `omai add`:

```
Added 'hubspot' (openapi)
  12 resources, 47 operations
  Run `omai auth set hubspot` to configure credentials    ← user has to remember this
```

This should be:

```
Added 'hubspot' (openapi) — 12 resources, 47 operations

This source needs a Bearer token for authentication.
Enter your HubSpot API key (or press Enter to skip):
▸ ████████████████

✓ Credentials stored for 'hubspot'.
  Try: omai hubspot contacts list
```

**The `add` command should detect the auth scheme from the spec and immediately offer to configure it.** One command, one flow, done. If the user skips, they can come back with `omai auth set` later.

For OAuth sources, it should say: "This source uses OAuth. Run `omai auth login hubspot` to authenticate via browser." — and offer to do it right now.

**Why it's 100x:** The user goes from zero to authenticated in one command. The "run this other command" pattern is where 50% of users drop off.

### 6. Add a token-efficient output mode for AI agents

AI agents pay per token. A typical `omai hubspot contacts list` might return 50KB of JSON. The agent probably needs 500 bytes of it.

**Add `--compact` and response shape hints:**

```bash
# Default: full API response (for humans and piping)
omai hubspot contacts list

# Compact: minified JSON, no whitespace
omai hubspot contacts list --compact

# Skinny: only specified fields (like GraphQL field selection)
omai hubspot contacts list --fields id,email,firstname

# Summary: AI-friendly summary of the response
omai hubspot contacts list --summary
# Output: "200 OK. Array of 20 contacts. Fields: id, email, firstname, lastname, createdate. Next page: ?after=abc123"
```

The `--fields` flag is the killer feature here. It works like a projection — only include specified top-level fields from each object in the response. This is trivial to implement (it's a jq filter under the hood: `[.[] | {id, email, firstname}]`) but the ergonomics of `--fields` vs writing jq are night and day for an AI.

The `--summary` flag returns a one-line structured description of the response shape, count, and pagination info. An AI can decide if it needs the full response or has enough context.

**Why it's 100x:** AI agents burn 100x fewer tokens on response parsing. The `--fields` flag alone could save thousands of tokens per API call. `--summary` lets the AI do reconnaissance before pulling full data.

### 7. Make the MCP adapter async — blocking stdio is a ticking time bomb

The plan says "no async anywhere" and uses blocking reads on MCP child process stdout. This will cause real bugs:

- MCP servers can send notifications at any time (progress, logging, resource updates). Blocking on `read_line()` will miss or deadlock on interleaved messages.
- Some MCP servers write large responses across multiple lines or with delays. A single `read_line()` timeout will produce truncated results.
- The `initialize` → `tools/list` → `tools/call` handshake requires reading potentially multiple response lines and filtering by `id`. Blocking reads make this fragile.

**Use `tokio` for the MCP adapter only.** The rest of the codebase stays synchronous. Use `tokio::runtime::Runtime::new().block_on()` as the bridge point in the MCP execute path. This gives you proper async stdin/stdout handling, timeout futures, and notification filtering without infecting the rest of the codebase.

```rust
// In the MCP execute path only:
let rt = tokio::runtime::Builder::new_current_thread()
    .enable_io()
    .enable_time()
    .build()?;
rt.block_on(async { execute_mcp_async(...).await })
```

This is ~200KB of binary size for tokio's current-thread runtime. Worth it.

Alternatively, if you truly want zero async: use `std::thread` to spawn a reader thread for stdout and a channel to communicate. But this is reinventing async badly.

**Why it's 100x:** MCP is the bridge to the AI ecosystem. A flaky MCP adapter that deadlocks on chatty servers will kill adoption. Get this right.

### 8. Shell completions from the source index — generated and installed automatically

This is listed under "Ideas" but should be a core v1 feature. Tab completion is the single biggest UX improvement for CLI tools.

```bash
omai hub<TAB>        → omai hubspot
omai hubspot con<TAB> → omai hubspot contacts
omai hubspot contacts <TAB> → list  get  create  update  delete  search
omai hubspot contacts list --<TAB> → --limit  --after  --properties  --jq
```

**Generate completions from the source index on every `omai add` and `omai source sync`:**

```bash
# Auto-generated on source changes:
~/.local/share/omai/completions/zsh/_omai
~/.local/share/omai/completions/bash/omai
~/.local/share/omai/completions/fish/omai.fish
```

`omai doctor --fix` should auto-install the completion file into the user's shell config.

**Implementation:** clap has built-in completion generation via `clap_complete`. Since your subcommands are dynamic (from the index), generate a wrapper script that calls `omai --help --json` and parses the output, OR generate static completion files that are regenerated on index changes.

**Why it's 100x:** Humans discover commands by pressing Tab, not by reading docs. Every installed source becomes instantly navigable. The setup cost is zero because it's automatic.

### 9. Structured error output for AI agents

The plan has good human error formatting. But AI agents parse stderr output with regex, which is fragile.

**Add `--error-json` or include errors in the exit contract:**

When the exit code is non-zero and `--json` is set, stderr should emit structured JSON:

```json
{
  "error": "auth_not_configured",
  "message": "Authentication not configured for 'hubspot'",
  "source": "hubspot",
  "fix": "omai auth set hubspot",
  "docs": "https://omai.sh/docs/auth"
}
```

The `fix` field is the most important part — it tells the AI exactly what command to run to resolve the problem. An AI agent that gets this error can literally run the fix command (or tell the human to).

**Even simpler:** On any non-zero exit, if `--json` was passed, write a JSON error object to stdout (not stderr). This makes error handling for AI consumers trivial:

```python
result = run("omai hubspot contacts list --json")
data = json.loads(result.stdout)
if "error" in data:
    print(f"Fix: {data['fix']}")
```

**Why it's 100x:** AI agents can handle errors programmatically instead of pattern-matching on human-readable strings. The `fix` field creates a self-healing loop.

### 10. The install script is as important as the binary

The plan mentions "download one file, put it in PATH, done." That's 3 steps too many.

**Ship a one-liner:**

```bash
curl -fsSL https://omai.sh/install | sh
```

This should:

1. Detect OS and architecture
2. Download the right binary from GitHub Releases
3. Put it in `~/.local/bin/` (or `/usr/local/bin/` with sudo)
4. Add to PATH if needed
5. Run `omai doctor --fix` to set up directories
6. Install shell completions
7. Print: "Done. Try: omai add hubspot"

Also ship via:

- `brew install omai` (Homebrew — macOS/Linux)
- `cargo install omai` (Rust users)
- `npx omai` (Node users who want to try it)
- GitHub Releases with checksums and signatures

**Why it's 100x:** `curl | sh` is how every successful CLI tool distributes. The install experience IS the first impression. Make it memorable.

---

## Spec-Specific Surgical Fixes

### Spec 1: Foundation

**Drop `ExecMetadata::McpStdio` — it's redundant.** The transport config lives in the manifest. The compiled artifact should only know it's an MCP tool; how to reach the server is a runtime concern, not a compile-time one. This simplifies the type system and makes it possible to change transport without recompiling.

**Make `CommandTree` carry summaries.** Right now the index only has names. Add a one-line summary per resource and per verb. This costs a few KB of index size but makes `--help` output useful without loading the full compiled artifact, and makes AI discovery much richer at the top level.

**Add `OperationSpec.examples: Vec<Example>`.** Even if empty for auto-compiled sources, the field should exist so curated packages can populate it. An `Example` is just `{ args: HashMap<String, Value>, description: String }`. AI agents learn faster from examples than from parameter schemas.

### Spec 2: Vault

**The vault is fine.** Don't over-engineer it. The one change worth making: use `{source}:{key_type}` as the handle format consistently from the start (e.g., `hubspot:api_key`, `hubspot:access_token`, `github:GITHUB_TOKEN`). This naturally supports multiple secrets per source and makes the vault conceptually clean.

The GPT review suggests a source/connection split. For v1, don't. It's premature abstraction. If a user needs two HubSpot accounts, they can `omai add hubspot-prod` and `omai add hubspot-staging`. The naming convention handles it. Add the connection abstraction in v2 when you have real user feedback on multi-account patterns.

### Spec 3: OpenAPI Adapter

**The resource extraction heuristic will break on real APIs.** `/crm/v3/objects/contacts/{contactId}` → "use last noun segment" → `contacts` works, but `/api/v2/marketing/emails/statistics` → `statistics`? That's wrong — it should probably be `marketing-emails` or similar.

**Better approach:** Use the OpenAPI `tags` field as the primary resource grouping. Most well-maintained specs have meaningful tags. Fall back to path heuristics only when tags are missing. This produces much better resource names for real-world APIs.

**Add `--dry-run` to `omai add`.** Show what would be compiled (resources, operations, auth scheme) without actually installing. This lets users preview before committing, and it's invaluable for debugging bad specs.

### Spec 4: MCP Adapter

**The tool naming heuristic table is too rigid.** `list_issues` → `issues/list` works, but `search_codebase` → `codebase/search`? `run_query` → `query/run`? These don't make sense as resource/verb pairs.

**Better approach:** Don't try to force MCP tools into resource/verb hierarchy. Keep them flat by default: `omai github-mcp search-codebase`, `omai github-mcp run-query`. Only group into resources when the source package explicitly defines the grouping. Flat is honest; bad hierarchy is confusing.

**Add `--keep-alive` flag to `omai add --mcp`** that stores a preference in the manifest. When set, the MCP child process is kept alive for 60 seconds after the last call (using a simple background process). This eliminates cold-start cost for repeated calls during an AI agent session. Dead simple: fork, exec, hold the handle, kill on timeout.

### Spec 5: CLI Integration

**The `--json` flag doing double duty (help format + output format) is confusing.** When an AI runs `omai hubspot contacts list --json`, does it get JSON-formatted output or JSON-formatted help? It gets output, because `--help` isn't set. But the cognitive load of "is --json about the command or about the output" will trip up both humans and AI.

**Better:** `--json` always means "output format." For help, `--help` alone already works. If you want JSON help, just make `--help` detect whether stdout is a pipe and auto-format as JSON when piped, human-readable when TTY. Or use `omai help --json hubspot` as the explicit JSON help path.

**Add `--timeout` as a global source execution flag.** Network calls with no timeout are a common source of hangs in agent workflows. Default 30s, configurable per-call.

### Spec 6: OAuth + Hardening

**The OAuth flow is fine, but add device flow for headless machines.** Many omai users will be on remote servers, CI machines, or containers where a browser can't open. The OAuth 2.0 Device Authorization Grant (RFC 8628) handles this:

```
omai auth login hubspot

No browser available. Use device flow:
1. Visit: https://hubspot.com/device
2. Enter code: ABCD-1234
3. Waiting for authorization...

✓ Authentication successful for 'hubspot'.
```

This is critical for AI agent setups on cloud machines.

**SIGPIPE handling should use `reset_sigpipe` from the `nix` crate or the simpler approach:** just `set_var("RUST_BACKTRACE", "0")` and handle `BrokenPipe` errors gracefully in the output functions. Don't use `unsafe` for this — there's a stable Rust pattern.

---

## What the GPT Review Got Wrong

The GPT review recommends splitting `source` from `connection` as the "#1 structural improvement." I disagree for v1. Here's why:

1. **It doubles the concept count.** Users need to learn sources AND connections AND how they relate. For v1, `omai add hubspot` + `omai auth set hubspot` is two concepts. Adding connections makes it three.
2. **The naming convention solves multi-account.** `omai add hubspot-prod`, `omai add hubspot-staging`. Simple, obvious, no new abstractions.
3. **You don't have user data yet.** You don't know how people will actually use multi-account. Building the abstraction now means guessing. Ship the simple thing, learn, then add the right abstraction.
4. **It changes every spec.** The GPT review admits this: "This should change Specs 1, 2, 3, 4, 5, and 6." That's a full rewrite of the plan for a feature whose design you're guessing at.

Ship `source` as the only concept in v1. If users scream for multi-account, add `connection` in v2 with the benefit of knowing exactly what they need.

The GPT review also recommends a separate `omai discover` command. This adds surface area for marginal benefit. `--help --json` is elegant, well-understood, and doesn't require AI agents to learn a new verb. Just make the JSON schema richer and version it.

---

## The Missing Piece Nobody Mentioned

### `omai` should generate its own MCP tool descriptions for AI context injection

When an AI runtime mounts omai as an MCP server, the tool descriptions need to be incredibly good. Not just "Search contacts" — that's what a bad OpenAPI summary gives you.

The tool descriptions should include:

```json
{
  "name": "hubspot_contacts_search",
  "description": "Search HubSpot contacts by query string. Returns matching contacts with their properties. Use --fields to limit returned properties and reduce response size. Paginate with --after using the cursor from the previous response.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Search query (searches across name, email, phone, company)"
      },
      "fields": {
        "type": "string",
        "description": "Comma-separated list of properties to return (e.g., 'id,email,firstname'). Reduces response size."
      },
      "limit": {
        "type": "integer",
        "description": "Max results per page (default: 20, max: 100)"
      }
    },
    "required": ["query"]
  }
}
```

This is strictly better than what the raw OpenAPI spec provides. The compilation step should **enhance** descriptions, not just pass them through. Source packages should include curated descriptions that tell the AI exactly how to use each tool effectively.

**Why it's 100x:** The quality of MCP tool descriptions directly determines how well AI agents use the tools. Better descriptions = fewer retries = faster task completion = happier users.

---

## Priority-Ordered Action List

If I'm choosing what to do, in what order, to maximize adoption velocity:


| Priority | Change                                           | Impact                    | Effort |
| -------- | ------------------------------------------------ | ------------------------- | ------ |
| 1        | Built-in catalog (`omai add hubspot` works)      | Adoption gate             | Medium |
| 2        | `omai serve` as MCP server                       | AI ecosystem bridge       | Medium |
| 3        | Drop bincode, use JSON everywhere                | Debuggability, simplicity | Low    |
| 4        | Two crates instead of five                       | Dev velocity              | Low    |
| 5        | Auto-chain auth setup after `omai add`           | Onboarding friction       | Low    |
| 6        | One-liner install script                         | First impression          | Low    |
| 7        | Shell completions (auto-generated)               | Daily UX                  | Medium |
| 8        | Token-efficient output (`--fields`, `--compact`) | AI cost reduction         | Medium |
| 9        | Async for MCP adapter (tokio current-thread)     | Reliability               | Medium |
| 10       | Structured error JSON with `fix` field           | AI self-healing           | Low    |


---

## One-Sentence Summary

The specs describe an excellent CLI compiler — to make it a category-defining tool, **ship a catalog so `omai add X` just works, expose everything as one MCP server so every AI gets it for free, and ruthlessly cut complexity** (fewer crates, JSON not bincode, flat MCP tool names) **so that the distance from install to first authenticated AI call is under 60 seconds.**