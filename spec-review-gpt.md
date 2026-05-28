# `omai` Spec Review

## Executive Take

The current plan is strong on runtime shape, Rust boundaries, and the "single binary, raw stdout, agent-friendly CLI" direction. The biggest gap is that it is still optimized more like a very clean compiler/runtime project than a category-defining adoption product.

If the goal is mass adoption by humans and AI agents, the center of gravity should shift from:

- "compile OpenAPI and MCP into a CLI"

to:

- "be the universal local connection layer that any AI can discover and use safely, quickly, and consistently"

That means the highest-value changes are not mostly lower-level implementation details. They are product-shaping changes around connection modeling, distribution, discoverability, onboarding, and warm-runtime performance.

## The Biggest Improvements

### 1. Split `source` from `connection`

This is the single biggest structural improvement.

Right now the specs mostly treat:

- `source` = the integration definition
- `source` = the authenticated instance
- `source` = the thing the user invokes

That breaks down fast in the real world:

- multiple HubSpot accounts
- multiple GitHub orgs
- staging vs prod
- one source definition reused across many authenticated tenants
- one human machine hosting connections for multiple agents/tasks

Recommended model:

- `source`: the installable integration package or adapter definition
- `connection`: a configured instance of that source, including auth, environment, account metadata, aliases, and defaults

Example UX:

```bash
omai source add hubspot
omai connect hubspot sales-prod
omai connect hubspot sandbox
omai connection list
omai sales-prod contacts list
omai hubspot@sandbox contacts list
```

Why this is better:

- makes the product work for real teams and real environments
- lets AI discover actual usable connections, not just abstract source definitions
- avoids baking "one secret per source name" into the architecture
- makes auth, OAuth, and env-var injection much cleaner
- gives a natural place for metadata like workspace/account/org labels

This should change Specs 1, 2, 3, 4, 5, and 6.

### 2. Move curated source packages and registry/catalog into the core plan

`omai add hubspot` is the dream. The current plan says that dream is deferred, while v1 mostly requires direct URLs, flags, and raw upstream specs.

That is too expensive for adoption.

Raw OpenAPI and raw MCP should exist as power-user paths. They should not be the primary onboarding path.

Promote these into the main plan:

- official built-in catalog
- installable source packages
- versioned manifests
- signed or checksum-pinned packages
- patch/overlay support from day one
- curated naming, aliases, auth recipes, examples, and filters

Recommended rule:

- `omai add hubspot` should work out of the box
- `omai add <url> --openapi --name x` should remain an expert/fallback path

Why this is better:

- dramatically better setup for humans and AI
- upstream spec weirdness gets fixed once in package space
- install flow becomes predictable and documentable
- the ecosystem can grow around packages instead of every user hand-tuning compile flags

This is probably the difference between a neat tool and a real platform.

### 3. Make `omai serve --mcp` a first-class milestone, not a side idea

This may be the most important adoption feature for AI agents.

If `omai` can expose all installed connections as one MCP server, then any MCP-capable agent immediately gets:

- one integration point
- unified discovery
- vault-hidden credentials
- a stable local tool surface

Example:

```bash
omai serve --mcp
```

Then an agent connects once and sees every installed connection/tool surface behind one bridge.

Why this is better:

- removes the need for every AI product to integrate `omai` natively
- turns `omai` into infrastructure, not just a CLI
- makes "single tool/interface for any connection" literally true
- makes the repo much more likely to become the default local integration runtime

I would move this from "Ideas" into the main roadmap very early, ideally immediately after the core source/connection model is stable.

### 4. Stop making `--help --json` the primary machine contract

`--help --json` is clever and useful, but it should not be the main long-term machine interface.

Help is for humans. Discovery contracts are for machines.

Add a stable, versioned machine surface such as:

```bash
omai discover
omai discover hubspot
omai discover hubspot contacts list
```

or:

```bash
omai schema ...
```

The output should have an explicit schema version and include more than command shape:

- connection/source identity
- auth readiness
- operation summaries
- examples
- side-effect level
- idempotency
- pagination model
- output shape hints
- rate limit hints
- latency/cost hints where known

Why this is better:

- gives AI agents a contract they can rely on without scraping help semantics
- allows the human help text to evolve without breaking machine clients
- makes future integrations simpler for SDKs, editors, and agent runtimes

Keep `--help --json`, but demote it to a convenience layer rather than the canonical protocol.

### 5. Add an enrichment layer to the compiled model

The current compiled model is good for execution, but too thin for great AI use.

`OperationSpec` should carry more metadata, even if some of it is optional:

- aliases and canonical names
- examples of valid invocations
- example request/response bodies
- read-only vs mutating vs destructive classification
- idempotent/non-idempotent marker
- pagination instructions
- common filters or recommended `--jq` snippets
- auth scope requirements
- expected content type and response shape summary
- tags like `search`, `sync`, `admin`, `dangerous`, `long-running`
- quality/confidence score when generated from weak upstream metadata

Why this is better:

- AI picks the right command faster
- humans understand what a command really does
- safety improves without requiring heavyweight policy systems
- low-quality upstream specs become usable through package enrichment

This is the bridge between "compiled adapter output" and "dense, useful tool surface".

### 6. Pull a lightweight warm runtime forward in the roadmap

The current "spawn MCP child per invocation" and "fresh HTTP request every time" approach is elegant, but it is not likely to feel "fast as fook" in real agent loops.

For broad agent adoption, warm execution matters a lot:

- repeated MCP tool calls
- OAuth token refresh checks
- repeated calls to the same API host
- batchy agent workflows

I would introduce an optional lightweight supervisor earlier, not later:

- connection pooling for HTTP
- persistent MCP sessions
- short-lived in-memory auth/material handling
- local cache for discovery artifacts
- maybe even per-connection warm state

Why this is better:

- much better perceived speed
- avoids MCP cold-start penalties
- creates room for flows, batching, and serve-mode later without redesign

The CLI can still support pure one-shot mode. But warm mode should become part of the near-term product strategy, not a distant future add-on.

### 7. Make onboarding a product feature, not just docs

Mass adoption dies on setup friction.

The current plan is technically installable, but not yet irresistibly easy.

Promote a golden-path onboarding flow:

- one-line install script
- Homebrew and npm-style install entry points if sensible
- `omai init`
- `omai doctor --fix`
- guided `omai add hubspot`
- guided `omai auth login hubspot`
- shell completions
- first-run examples

Target outcome:

- fresh machine to first successful authenticated call in under 5 minutes

Why this is better:

- lowers drop-off dramatically
- makes the product easier for both humans and agent-assisted setup
- turns docs into reinforcement instead of a prerequisite

### 8. Build around curated "AI-usable surfaces", not raw upstream breadth

One of the biggest hidden risks is overwhelming the CLI and discovery surfaces with too much raw upstream detail, especially from large OpenAPI specs.

AI does not need every raw operation equally. It needs the right operations, clearly named, with high signal.

Recommended additions:

- operation curation profiles
- hide/deprioritize low-value endpoints by default
- source-level aliases for common workflows
- package-defined examples
- "recommended operations" lists
- resource summaries written for action, not spec compliance

Why this is better:

- reduces noise in agent discovery
- lowers token cost
- increases task success rate
- makes huge APIs actually usable

This matters especially for Specs 3 and 5.

### 9. Add policy and safety metadata earlier than planned

You explicitly said the vault is "good enough" for v1, which is reasonable. But mass agent adoption will need more than secret hiding.

The missing piece is operation-level trust boundaries.

Recommended early metadata:

- read-only / mutating / destructive
- requires-confirmation
- allowed-for-agent / human-only
- default-deny lists per connection
- rate-limit ceilings
- scope tags like `billing`, `admin`, `prod`

Why this is better:

- agents can use `omai` more aggressively with less fear
- humans can safely expose powerful connections
- the product becomes much more enterprise-ready without changing its core feel

This does not need to be heavy. Even basic metadata would be a huge win.

### 10. Add sync, diff, and trust tooling much earlier

For long-term usage, the trust loop matters almost as much as initial install.

Move these features earlier:

- `omai source diff`
- `omai source test`
- `omai source verify`
- changelog on sync
- breaking-change warnings
- source/package provenance display

Why this is better:

- users trust updates more
- agents can reason about drift
- package maintainers can ship improvements without feeling opaque

This is especially important if curated source packages become central.

## Spec-Specific Improvements

### Spec 1: Foundation

Biggest changes:

- add `ConnectionManifest` or equivalent from the start
- version the machine discovery schema explicitly
- extend `OperationSpec` to include safety, examples, aliases, and quality metadata
- avoid hard-baking auth as a single `secret_handle` on the source itself

Why:

- the current type system is clean, but too narrow for the product ambition

### Spec 2: Vault

Biggest changes:

- make secrets connection-scoped, not just source-scoped
- support multiple secret entries per connection cleanly
- add provider abstraction now: encrypted file default, OS keychain where available
- distinguish setup handles like `client_id`, `access_token`, `refresh_token`, env vars, and account metadata more explicitly

Why:

- multi-account and multi-env support will otherwise become painful very quickly

### Spec 3: OpenAPI Adapter

Biggest changes:

- make overlays/patches a real v1 feature, not deferred
- support curation rules and packaging metadata at compile time
- compile examples and response hints into the discoverable output
- add aggressive filtering/profiling for huge specs

Why:

- raw OpenAPI quality is too inconsistent to be the primary user experience

### Spec 4: MCP Adapter

Biggest changes:

- prioritize warm sessions earlier
- preserve richer MCP semantics in the compiled model, even if v1 mostly executes tools
- make `omai serve --mcp` a direct extension of this spec
- include clearer content handling for non-text MCP outputs

Why:

- MCP is the best bridge to agent ecosystems, so this area should be treated strategically, not just as another adapter

### Spec 5: CLI Integration

Biggest changes:

- add a dedicated machine discovery command instead of overloading help
- add `--format` options for compact/token-efficient output
- add connection-aware discovery and execution
- introduce a very small structured error schema for machine consumers

Why:

- this spec defines the surface agents will actually live inside

### Spec 6: OAuth + Hardening

Biggest changes:

- move onboarding and `doctor --fix` earlier
- make OAuth clearly connection-aware
- add connectivity/test flows around actual configured connections
- prioritize install/release packaging and "time to first success"

Why:

- hardening should include onboarding hardening, not just technical hardening

## Recommended Roadmap Reorder

If the goal is adoption, I would reshape the roadmap roughly like this:

### Phase A: Core model

- foundation
- source vs connection split
- stable `discover` schema
- enriched operation metadata

### Phase B: Adoption path

- built-in catalog / source packages
- overlays/patches
- `omai init`
- `omai doctor --fix`
- shell completions and install packaging

### Phase C: Auth and usable connections

- vault
- connection-scoped auth
- OAuth login/refresh
- auth status by connection

### Phase D: Execution adapters

- OpenAPI adapter
- MCP adapter
- curated package compilation

### Phase E: Agent ecosystem bridge

- `omai serve --mcp`
- stable discovery for external agents
- connection-aware tool exposure

### Phase F: Speed and scale

- optional warm supervisor
- persistent MCP sessions
- HTTP connection reuse
- flow/batching primitives

## Highest-Leverage Product Thesis

If I had to condense the 100x improvement into one sentence:

`omai` should not just be "a CLI generated from APIs"; it should be "the local operating system for AI connections."

That means the product should optimize for:

- install by name, not by URL
- connect accounts, not just compile specs
- discover via stable machine schema, not only help text
- expose everything through one bridge agents already understand
- preserve speed through warm execution
- compress noisy upstream APIs into dense, high-signal tool surfaces

## Top 5 Changes To Make First

If you only change five things, I would choose these:

1. Split `source` and `connection`.
2. Move curated source packages/catalog into the main plan.
3. Add a versioned `discover` machine interface.
4. Make `omai serve --mcp` an early core milestone.
5. Pull warm-session/runtime support forward for repeated MCP and HTTP use.

Those five changes would do the most to make `omai` easier to install, easier for AI to understand, more powerful in real workflows, and much more likely to become the default interface layer for AI-connected tools.