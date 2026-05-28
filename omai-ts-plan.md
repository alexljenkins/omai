# `omai` — TypeScript-Native Rewrite Plan

## Executive Summary

**Core thesis: The best API documentation for an AI agent is executable TypeScript code.**

Instead of compiling OpenAPI specs and MCP servers into CLI commands behind a Rust binary, `omai` should compile them into **TypeScript functions, types, and modules** that AI agents can read, search, and execute using the tools they already have — file reads, grep, and a terminal.

LLMs are code-native. They understand a TypeScript function signature with JSDoc better than any `--help --json` output, any JSON Schema document, or any CLI flag reference. By converting every API surface into idiomatic TypeScript, we eliminate the entire abstraction layer between "what the API does" and "what the agent understands."

The product becomes:

```
omai add hubspot
```

This generates a TypeScript SDK at `~/.omai/sdk/hubspot/` that contains typed functions for every API operation, complete interfaces for every data shape, and JSDoc documentation for every parameter. An agent discovers the API by reading `.ts` files. It calls the API by invoking `omai exec`. It searches across all APIs with grep.

No new CLI grammar to learn. No `--help --json` to parse. No schema format to understand. Just code.

---

## Why Not a CLI?

The original `omai` plan builds a Rust CLI that compiles API specs into subcommands: `omai hubspot contacts list --limit 10`. Three reviews (GPT, Claude, Gemini) all pushed in the same direction — richer metadata, better discovery, curated catalogs, MCP server mode. But they all accepted the fundamental premise: build a CLI, expose it to agents.

That premise is wrong, or at least not ambitious enough.

**The CLI approach forces agents through three layers of translation:**

1. **Discover**: Run `omai hubspot --help --json` → parse a custom JSON schema → understand what operations exist
2. **Translate**: Map understood operations to CLI syntax → construct a command string with flags
3. **Parse**: Read stdout → parse the response (hoping it's valid JSON) → extract what's needed

Each layer is a failure point. The agent has to understand omai's CLI grammar, flag naming conventions, and output contract. It's a protocol the agent must learn on top of everything it already knows.

**The TypeScript approach is zero-translation:**

1. **Discover**: Read `hubspot/contacts.ts` → see function signatures → already understands
2. **Call**: Write a function call → execute it
3. **Receive**: Get a typed response → already knows the shape

The agent doesn't learn a new protocol. It reads code — the thing it's best at.

### What the reviews missed

All three reviews assumed the right abstraction is a CLI and focused on making it better (richer metadata, better discovery, MCP server mode). But the real insight is: **the CLI is an abstraction layer that exists for humans, not for AI**. Agents don't need subcommands, flags, and help text. They need functions, types, and documentation — which is exactly what TypeScript provides.

---

## Architecture

### Generated SDK structure

```
~/.omai/
  sdk/
    hubspot/
      index.ts              # re-exports all modules
      contacts.ts           # contact CRUD operations
      companies.ts          # company operations
      deals.ts              # deal operations
      types.ts              # shared interfaces and enums
      _meta.ts              # source metadata (version, auth type, base URL)
    stripe/
      index.ts
      charges.ts
      customers.ts
      subscriptions.ts
      types.ts
      _meta.ts
    github/
      index.ts
      repos.ts
      issues.ts
      pulls.ts
      types.ts
      _meta.ts
    linear-mcp/
      index.ts
      tools.ts              # MCP tools as typed functions
      types.ts
      _meta.ts
  runtime/
    client.ts               # HTTP client with auth injection
    mcp-transport.ts        # MCP stdio/HTTP transport
    vault.ts                # vault interface (reads from encrypted store)
    executor.ts             # expression evaluator for `omai exec`
    config.ts               # paths, settings
  omai.config.json          # installed sources, auth status
  vault.enc                 # encrypted secrets (same as original plan)
```

### What agents see

An agent exploring `~/.omai/sdk/hubspot/contacts.ts` sees:

```typescript
import { OmaiClient } from "../runtime/client";

// ─── Types ───────────────────────────────────────────────

export interface Contact {
  id: string;
  properties: {
    email?: string;
    firstname?: string;
    lastname?: string;
    company?: string;
    phone?: string;
    [key: string]: string | undefined;
  };
  createdAt: string;
  updatedAt: string;
  archived: boolean;
}

export interface ListContactsParams {
  /** Max results per page (default: 10, max: 100) */
  limit?: number;
  /** Cursor for next page of results */
  after?: string;
  /** Comma-separated list of properties to include */
  properties?: string[];
}

export interface ListContactsResponse {
  results: Contact[];
  paging?: {
    next?: { after: string };
  };
}

export interface CreateContactParams {
  properties: {
    email: string;
    firstname?: string;
    lastname?: string;
    company?: string;
    phone?: string;
    [key: string]: string | undefined;
  };
}

export interface SearchContactsParams {
  /** Search query — matches across name, email, phone, company */
  query: string;
  /** Max results (default: 10, max: 100) */
  limit?: number;
  /** Cursor for pagination */
  after?: string;
}

// ─── Operations ──────────────────────────────────────────

const client = new OmaiClient("hubspot");

/**
 * List all contacts in HubSpot CRM.
 * Returns paginated results. Use `after` cursor from response for next page.
 *
 * @mutates false
 * @paginated cursor (response.paging.next.after)
 */
export async function listContacts(
  params?: ListContactsParams
): Promise<ListContactsResponse> {
  return client.get("/crm/v3/objects/contacts", { query: params });
}

/**
 * Get a single contact by ID.
 *
 * @mutates false
 */
export async function getContact(
  contactId: string,
  params?: { properties?: string[] }
): Promise<Contact> {
  return client.get(`/crm/v3/objects/contacts/${contactId}`, { query: params });
}

/**
 * Create a new contact. Email is required.
 *
 * @mutates true
 * @idempotent false
 */
export async function createContact(
  params: CreateContactParams
): Promise<Contact> {
  return client.post("/crm/v3/objects/contacts", { body: params });
}

/**
 * Search contacts by query string.
 * Searches across name, email, phone, and company fields.
 *
 * @mutates false
 */
export async function searchContacts(
  params: SearchContactsParams
): Promise<ListContactsResponse> {
  return client.post("/crm/v3/objects/contacts/search", { body: params });
}

/**
 * Delete a contact by ID. This is permanent.
 *
 * @mutates true
 * @dangerous true
 */
export async function deleteContact(contactId: string): Promise<void> {
  return client.delete(`/crm/v3/objects/contacts/${contactId}`);
}
```

Compare this to the CLI approach where the agent would run `omai hubspot contacts search --help --json` and parse:

```json
{
  "command": "omai hubspot contacts search",
  "parameters": [
    { "name": "query", "type": "string", "required": true, "location": "body" },
    { "name": "limit", "type": "integer", "required": false, "location": "body" },
    { "name": "after", "type": "string", "required": false, "location": "body" }
  ]
}
```

The TypeScript version is strictly superior for AI consumption:

- Types show the exact shape of inputs AND outputs
- Function signatures show which params are required vs optional
- JSDoc tags communicate mutation level and safety metadata
- The agent can grep across all sources: `grep -r "searchContacts\|search" ~/.omai/sdk/`
- The agent can see relationships between types by reading imports
- No parsing step — the code IS the schema

### How agents interact

**Discovery — by reading files:**

```
Agent reads: ~/.omai/sdk/hubspot/index.ts
  → sees: export * from './contacts'
  → sees: export * from './companies'
  → sees: export * from './deals'

Agent reads: ~/.omai/sdk/hubspot/contacts.ts
  → sees: listContacts, getContact, createContact, searchContacts, deleteContact
  → sees full parameter types and return types
  → sees JSDoc with behavior metadata
```

**Search — by grepping:**

```
Agent runs: grep -r "search" ~/.omai/sdk/
  → hubspot/contacts.ts: export async function searchContacts(
  → github/repos.ts: export async function searchRepos(
  → linear-mcp/tools.ts: export async function searchIssues(
```

**Execution — via `omai exec`:**

```bash
omai exec 'hubspot.contacts.searchContacts({ query: "john@acme.com" })'
# Returns: JSON response from HubSpot API

omai exec 'github.repos.listRepos({ org: "openai" })'
# Returns: JSON array of repos

omai exec 'stripe.charges.createCharge({ amount: 1000, currency: "usd" })'
# Returns: Stripe charge object
```

**Or via direct TypeScript execution (for agents in a Node/Bun/Deno environment):**

```typescript
import { searchContacts } from "~/.omai/sdk/hubspot/contacts";

const results = await searchContacts({ query: "john" });
console.log(results.results.map(c => c.properties.email));
```

---

## Conversion Pipelines

### OpenAPI → TypeScript

This is a solved problem with mature tooling. The pipeline:

```
OpenAPI Spec (JSON/YAML)
  ↓  fetch + resolve $refs
Resolved Schema
  ↓  extract schemas → TypeScript interfaces
  ↓  extract operations → async functions
  ↓  extract auth → client config
  ↓  group by tag/resource → separate .ts files
Generated SDK
```

**Existing tools that prove feasibility:**

| Tool | Weekly Downloads | Approach |
|------|-----------------|----------|
| `openapi-typescript` | 2.6M | Types only, runtime-free, millisecond generation |
| `@hey-api/openapi-ts` | Growing fast | Full SDK with types + client, used by Vercel/PayPal |
| `Kubb` | Plugin ecosystem | Generates types, clients, Zod schemas, mocks from one spec |

All three handle OpenAPI 2.0, 3.0, and 3.1. All resolve `$ref` recursively. All produce idiomatic TypeScript.

**omai's generator would be custom but simple — it stands on proven shoulders:**

1. **Schema → Interface**: Direct mapping. OpenAPI `object` → TS `interface`. `array` → `T[]`. `oneOf` → union. `allOf` → intersection. `enum` → string literal union. This is mechanical.

2. **Operation → Function**: Each OpenAPI path+method becomes an async function. `operationId` becomes the function name (camelCased). Tags determine which file the function lives in. Path params become function params. Query/header/body params become an options object.

3. **Response → Return Type**: The `200`/`201` response schema becomes the return type. Multiple response codes become a union or a discriminated type.

4. **Auth → Client Config**: Security schemes are extracted into `_meta.ts` and wired into the runtime client. The generated functions never mention auth — it's injected by the runtime.

**Handling real-world spec quality:**

Raw OpenAPI specs are messy. Missing `operationId`, vague descriptions, inconsistent naming. The generator handles this with:

- **Fallback naming**: No `operationId`? Generate from `METHOD /path` → `getContacts`, `createContact`
- **Tag grouping**: No tags? Group by first path segment
- **Description enrichment**: Short descriptions get expanded with parameter context
- **Curated overrides**: Source packages can carry override files that fix names, descriptions, and groupings for known-bad upstream specs

### MCP → TypeScript

MCP tools have a simpler schema than OpenAPI. Each tool is defined by:

```json
{
  "name": "search_issues",
  "description": "Search for issues matching a query",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "description": "Search query" },
      "limit": { "type": "integer", "description": "Max results" }
    },
    "required": ["query"]
  }
}
```

The pipeline:

```
MCP Server
  ↓  connect (stdio or HTTP)
  ↓  tools/list → get all tool definitions
  ↓  inputSchema (JSON Schema) → TypeScript interfaces
  ↓  tool name + description → async function + JSDoc
  ↓  group by prefix → separate .ts files (or single tools.ts)
Generated SDK
```

**JSON Schema → TypeScript is fully automatable:**

| JSON Schema | TypeScript |
|-------------|-----------|
| `{ "type": "string" }` | `string` |
| `{ "type": "integer" }` | `number` |
| `{ "type": "boolean" }` | `boolean` |
| `{ "type": "array", "items": { "type": "string" } }` | `string[]` |
| `{ "type": "object", "properties": {...} }` | `interface` |
| `{ "enum": ["a", "b"] }` | `"a" \| "b"` |
| `{ "oneOf": [...] }` | Union type |
| Optional properties | `prop?: type` |

Tools like `json-schema-to-typescript` (3M+ weekly downloads) handle this conversion including complex nested schemas, `$ref`, `allOf`/`anyOf`/`oneOf`, and custom formats.

**MCP-specific considerations:**

- MCP tools don't have response schemas. Return types default to `Promise<unknown>` or a generic `McpToolResult` type. The generated JSDoc documents expected output shape from the tool description where possible.
- MCP tool names are flat (e.g., `search_issues`, `create_issue`, `get_issue`). The generator groups them by common prefix into modules when patterns emerge, or keeps them in a single `tools.ts` when grouping would be forced.
- MCP resources and prompts also get TypeScript representations — resources become typed read functions, prompts become template functions.

### Automation guarantees

Both pipelines are fully deterministic: same input spec → same output TypeScript. This means:

- `omai add` and `omai sync` can regenerate the SDK at any time
- Diffs between versions are meaningful and reviewable
- The generated code can be committed to version control if desired
- CI/CD can validate that the generated SDK matches the upstream spec

---

## Runtime and Execution Model

### The `omai exec` command

The primary execution interface for agents:

```bash
omai exec '<module>.<function>(<args>)'
```

Under the hood:

1. Parse the expression to extract module, function, and arguments
2. Load the generated SDK for the module
3. Resolve auth from the vault
4. Execute the function (HTTP call for OpenAPI, tool call for MCP)
5. Print the JSON response to stdout
6. Exit with appropriate code (0 for success, 1 for API error, 2 for omai error)

**The runtime is the secret weapon.** The generated TypeScript looks like it uses a generic HTTP client, but `omai exec` intercepts and handles:

- **Auth injection**: Reads encrypted credentials from the vault, injects headers/tokens
- **Base URL resolution**: Routes to the correct API endpoint
- **Error handling**: Translates HTTP errors into structured JSON on stderr
- **Response formatting**: Pretty-prints or compacts based on flags

```bash
# Basic call
omai exec 'hubspot.contacts.listContacts({ limit: 5 })'

# With jq filtering
omai exec 'hubspot.contacts.listContacts()' | jq '.results[].properties.email'

# Compact output for agents
omai exec --compact 'github.repos.listRepos({ org: "openai" })'

# Fields projection
omai exec --fields id,name,description 'github.repos.listRepos({ org: "openai" })'
```

### Implementation options for the evaluator

The `omai exec` evaluator doesn't need a full TypeScript runtime. It needs to:

1. Parse a function call expression
2. Map it to an HTTP request or MCP tool call
3. Execute and return the result

**Option A: Lightweight expression parser (recommended for v1)**

Don't evaluate TypeScript at all. Parse the expression as `<source>.<module>.<function>(<json-args>)` and map it to the compiled operation. The TypeScript files are purely for agent comprehension — execution is handled by a fast, purpose-built evaluator.

```
"hubspot.contacts.listContacts({ limit: 5 })"
  → source: hubspot
  → module: contacts
  → function: listContacts
  → args: { limit: 5 }
  → maps to: GET /crm/v3/objects/contacts?limit=5
  → with auth: Bearer <vault-resolved-token>
```

This approach is fast (no JS runtime startup), secure (no eval), and simple. The TypeScript SDK is documentation that the evaluator can mechanically follow.

**Option B: Embedded TypeScript runtime (v2+)**

Use Bun or Deno as an embedded runtime to actually execute the generated TypeScript. This enables:

- Complex expressions: `hubspot.contacts.listContacts().then(r => r.results.filter(c => c.properties.company === "Acme"))`
- Multi-step scripts: agents can write and execute `.ts` files
- Full SDK usage: the generated code works as a real npm package

The tradeoff is startup time (~20-50ms for Bun) and binary size. Worth it in v2 when the expression parser's limitations become apparent.

### MCP server mode

`omai serve` exposes all installed sources as a single MCP server — same as the original plan, but the tool descriptions are generated from the TypeScript signatures:

```bash
omai serve --stdio
# or
omai serve --http --port 3847
```

The MCP tool list is derived directly from the generated SDK. Each exported async function becomes an MCP tool. The TypeScript types become the `inputSchema`. The JSDoc becomes the tool description.

This means the TypeScript SDK is the single source of truth for all interfaces — CLI, MCP, and direct import.

---

## Auth and Security

The auth model is intentionally identical to the original plan. The generated TypeScript never contains secrets. The `OmaiClient` constructor takes a source name, and auth is resolved at runtime from the encrypted vault:

```typescript
// What the generated code says:
const client = new OmaiClient("hubspot");
// What actually happens: vault lookup → decrypt → inject Authorization header

// What the agent sees in _meta.ts:
export const meta = {
  name: "hubspot",
  authType: "bearer",          // tells agent what kind of auth is needed
  authConfigured: true,        // tells agent if auth is ready
  baseUrl: "https://api.hubspot.com",
  version: "v3",
  generatedAt: "2026-04-08T12:00:00Z",
};
```

The vault, key management, and secret handling work exactly as specified in the original plan (AES-256-GCM, machine-derived key, `SecretHandle` abstraction). The TypeScript layer doesn't change the security model — it changes the discovery and invocation model.

```bash
omai auth set hubspot              # interactive prompt for API key
omai auth login hubspot            # browser-based OAuth flow
omai auth status                   # show which sources have credentials
```

---

## What This Enables That the CLI Can't

### 1. Cross-source discovery via grep

```bash
# Find all "search" operations across every installed API
grep -rn "export async function.*search" ~/.omai/sdk/
# → hubspot/contacts.ts:48: export async function searchContacts(
# → github/search.ts:12: export async function searchCode(
# → linear-mcp/tools.ts:33: export async function searchIssues(
# → stripe/customers.ts:28: export async function searchCustomers(
```

With the CLI approach, this requires running `omai --help --json`, parsing the full inventory, filtering by name. With TypeScript, it's one grep.

### 2. Type-aware parameter construction

An agent reading TypeScript knows that `createContact` requires `{ properties: { email: string } }` at the type level. With a CLI, it knows `--email` is a required string flag — but not that it's nested inside a `properties` object, not how it relates to other parameters, and not what the full request shape looks like.

### 3. Response shape prediction

TypeScript return types tell the agent exactly what the response looks like before making the call. The agent can plan multi-step workflows without trial-and-error:

```typescript
// Agent reads: Promise<ListContactsResponse>
// Agent reads: interface ListContactsResponse { results: Contact[]; paging?: {...} }
// Agent knows: I'll get results[].properties.email for email addresses
// Agent knows: I'll need paging.next.after for the next page
```

### 4. IDE integration for humans

The generated TypeScript SDK works in any editor with TypeScript support. Humans get autocomplete, hover-for-docs, go-to-definition, and type checking. The same artifact serves both AI agents and human developers.

### 5. Composable multi-source workflows

```typescript
// Agent can reason about composing functions across sources:
const contacts = await hubspot.contacts.searchContacts({ query: "acme" });
for (const contact of contacts.results) {
  const tickets = await linear.tools.searchIssues({
    query: contact.properties.email
  });
  console.log(`${contact.properties.email}: ${tickets.length} issues`);
}
```

This kind of cross-source composition is natural in TypeScript and awkward in CLI piping.

---

## Comparison: CLI Approach vs TypeScript Approach

| Dimension | CLI Approach | TypeScript Approach |
|-----------|-------------|-------------------|
| **Discovery** | `omai --help --json` → parse JSON | `cat contacts.ts` → read code |
| **Learning curve (agent)** | Must learn omai's CLI grammar | Zero — reads TypeScript |
| **Learning curve (human)** | Learn subcommands and flags | Read/import TypeScript |
| **Search** | Run `omai --help --json`, filter in memory | `grep -r "search" ~/.omai/sdk/` |
| **Parameter understanding** | JSON Schema with names + types | Full TypeScript interfaces |
| **Response prediction** | None (unknown until called) | Return type visible in signature |
| **Execution** | `omai hubspot contacts list --limit 10` | `omai exec 'hubspot.contacts.listContacts({limit:10})'` |
| **Multi-source composition** | Shell pipes, jq, xargs | TypeScript function composition |
| **Error handling** | Parse stderr text | Structured errors (same) |
| **Type safety** | None — string flags | Full TypeScript type checking |
| **IDE support** | Shell completions | Full TypeScript LSP |
| **Debugging** | `--verbose` flag | Read the generated code |
| **Extensibility** | Add adapter modules in Rust | Generate more .ts files |
| **Binary size** | ~5MB Rust binary | ~20MB (runtime included) |
| **Startup time** | ~1ms | ~5-20ms (expression parser), ~30-50ms (full TS runtime) |

### Where the CLI approach wins

- **Raw execution speed**: Rust binary with no runtime is faster for single-shot calls
- **Binary simplicity**: Single static binary, no Node.js dependency
- **Shell-native**: Pipes, redirects, and shell scripting are natural
- **Human muscle memory**: `omai hubspot contacts list` feels like a native CLI tool

### Where TypeScript wins

- **Agent comprehension**: LLMs understand TypeScript better than any CLI grammar
- **Discovery speed**: grep is faster than parsing JSON inventories
- **Type safety**: Agents see exact input/output shapes
- **Composability**: Multi-step workflows are natural functions, not shell pipes
- **Ecosystem**: TypeScript SDK can be imported in existing projects
- **Dual-use**: Same artifact works for AI agents AND human developers in their code

---

## Implementation Language for omai Itself

The original plan uses Rust. For the TypeScript-native approach, the implementation language should shift:

**Recommended: TypeScript (Bun runtime)**

- The generated SDK is TypeScript — the generator should be too (dogfooding)
- Bun provides fast startup (~20ms), built-in TypeScript support, and a small footprint
- The vault and auth layer can be implemented in TypeScript with `node:crypto`
- `omai exec` becomes trivial — it's just `import` + `eval` in the same runtime
- The OpenAPI parser and code generator are most naturally written in TypeScript
- Distribution: single `bun` binary + omai as a global install (`bun install -g omai`)

**Alternative: Rust binary + generated TypeScript**

- Rust handles the vault, auth, HTTP client, and `omai exec` evaluator
- TypeScript files are generated but not executed by a JS runtime
- `omai exec` uses a custom expression parser (no JS eval)
- Pros: faster, smaller binary, no Node/Bun dependency
- Cons: can't execute complex TypeScript expressions, two-language codebase

**Recommendation**: Start with TypeScript/Bun for v1. The developer experience and iteration speed are worth the ~20ms startup penalty. If startup time becomes a real issue, the expression parser can be rewritten in Rust later — but the generated SDK stays TypeScript regardless.

---

## Phases

### Phase 1: Generator core

- OpenAPI spec parser (fetch, resolve `$ref`, normalize)
- TypeScript code generator (schemas → interfaces, operations → functions)
- File layout generator (group by tag, create index.ts, types.ts)
- `omai add <url> --openapi --name <name>` generates SDK files
- `omai add <name>` from built-in catalog
- Built-in catalog with 10-20 popular APIs

### Phase 2: Execution runtime

- `omai exec '<expression>'` evaluator
- HTTP client with auth injection from vault
- Vault (encrypted secret store, same as original plan)
- `omai auth set`, `omai auth status`, `omai auth login`
- stdout/stderr/exit-code contract
- `--compact`, `--fields` output modifiers

### Phase 3: MCP support

- MCP server discovery (stdio + HTTP transport)
- MCP tool definitions → TypeScript functions
- `omai add <command> --mcp --name <name>`
- `omai exec` for MCP tool invocation
- `omai serve --stdio` (expose all sources as single MCP server)

### Phase 4: SDK polish

- `omai sync <source>` (regenerate from upstream)
- `omai diff <source>` (show changes since last sync)
- Response type inference improvements
- Curated source packages with enriched descriptions
- Auto-pagination support (`--auto-paginate` flag)
- Shell completions

### Phase 5: Advanced runtime

- Direct `import` support (omai as an npm package)
- Multi-step script execution (`omai run script.ts`)
- Embedded Bun runtime for complex expressions
- Connection pooling and warm sessions
- Webhook-to-notification bridge

---

## Feasibility Assessment

### Can OpenAPI → TypeScript be fully automated?

**Yes.** This is a solved problem with multiple production-grade tools:

- `openapi-typescript` (2.6M weekly downloads) generates types from any OpenAPI 3.x spec in milliseconds
- `@hey-api/openapi-ts` generates complete typed SDKs, used in production by Vercel and PayPal
- `Kubb` generates types, clients, validators, and mocks from a single spec

omai's generator is simpler than these tools — it only needs types + function signatures + JSDoc, not React Query hooks or Zod validators. The hard parts (recursive `$ref` resolution, `allOf`/`oneOf` handling, parameter location mapping) are all well-understood.

**Edge cases and mitigations:**

| Problem | Mitigation |
|---------|-----------|
| Missing `operationId` | Generate from HTTP method + path: `GET /users` → `listUsers` |
| No tags for grouping | Group by first path segment or flatten into single file |
| Deeply nested `$ref` chains | Recursive resolution (standard in all existing tools) |
| Circular `$ref` references | Break cycles with TypeScript `type` aliases |
| Huge specs (AWS, Azure) | Filter by tag/path prefix at install time |
| Poor descriptions | Curated source packages provide override descriptions |
| Undocumented response schemas | Fall back to `Promise<unknown>`, document in JSDoc |

### Can MCP → TypeScript be fully automated?

**Yes.** MCP tool schemas are simpler than OpenAPI:

- Every tool has a `name`, `description`, and `inputSchema` (JSON Schema)
- `json-schema-to-typescript` (3M+ weekly downloads) handles JSON Schema → TypeScript
- The MCP TypeScript SDK already demonstrates this mapping

The main limitation is that MCP tools don't define response schemas, so return types are less precise. This is inherent to MCP, not a conversion problem.

### Can this scale to arbitrary integrations?

**Yes**, with caveats:

- **OpenAPI**: Any valid OpenAPI spec converts automatically. Quality of output depends on quality of input spec, but curated overrides handle the worst cases.
- **MCP**: Any MCP server that implements `tools/list` converts automatically.
- **GraphQL** (future): Introspection queries → TypeScript types is well-understood (graphql-codegen has 5M+ downloads).
- **gRPC** (future): `.proto` files → TypeScript is supported by `protobuf-ts` and similar tools.
- **Custom APIs** (future): Manual TypeScript definitions can be written and placed in the SDK directory.

The pattern is general: any API with a machine-readable schema can be converted to TypeScript.

---

## Language Comparison

The question: **if we're converting API specs into code for AI agents to read, which programming language should we target?**

### Evaluation criteria

1. **LLM comprehension accuracy**: How accurately do LLMs understand and generate code in this language?
2. **Type expressiveness**: How precisely can the language describe API shapes (optional fields, unions, generics)?
3. **Conciseness**: How compact is the generated code? (Fewer tokens = cheaper for agents)
4. **Executability**: Can the generated code actually run, or is it documentation-only?
5. **Ecosystem tooling**: Do tools exist to generate this language from OpenAPI/MCP/JSON Schema?
6. **1-shot call accuracy**: How likely is an LLM to call the right function with the right arguments on the first try?
7. **Search/grep friendliness**: How easy is it to search and navigate generated code?
8. **Agent environment fit**: Do AI agents commonly operate in environments where this language runs?

### Comparison table

| Criterion | TypeScript | Python | Go | Rust | JSON Schema | Kotlin | Elixir |
|-----------|-----------|--------|-----|------|-------------|--------|--------|
| **LLM comprehension** | ★★★★★ | ★★★★★ | ★★★★ | ★★★ | ★★★ | ★★★★ | ★★ |
| **Type expressiveness** | ★★★★★ | ★★★ | ★★★ | ★★★★★ | ★★★★ | ★★★★★ | ★★★ |
| **Conciseness** | ★★★★ | ★★★★★ | ★★★ | ★★ | ★★★ | ★★★ | ★★★★ |
| **Executability** | ★★★★★ | ★★★★★ | ★★★★ | ★★★ | ★ | ★★★★ | ★★★ |
| **Ecosystem tooling** | ★★★★★ | ★★★★ | ★★★ | ★★ | ★★★★★ | ★★★ | ★★ |
| **1-shot call accuracy** | ★★★★★ | ★★★★ | ★★★ | ★★ | ★★★ | ★★★★ | ★★ |
| **Grep friendliness** | ★★★★ | ★★★★ | ★★★★ | ★★★ | ★★ | ★★★ | ★★★ |
| **Agent environment fit** | ★★★★★ | ★★★★ | ★★★ | ★★ | ★★★★ | ★★★ | ★ |
| **Overall** | **38/40** | **34/40** | **27/40** | **22/40** | **25/40** | **29/40** | **20/40** |

### Detailed rationale

**TypeScript (winner)**

- LLMs are trained on massive TypeScript corpora (npm has 3M+ packages, TypeScript is the #1 language on GitHub by repo activity)
- The type system is uniquely suited to API shapes: interfaces with optional properties, union types for polymorphism, generics for pagination patterns, string literal types for enums
- `export async function searchContacts(params: SearchParams): Promise<SearchResponse>` — an LLM reads this and knows exactly what to do
- Directly executable via Node/Bun/Deno — the generated code works, not just documents
- The OpenAPI → TypeScript pipeline has the most mature tooling of any language
- AI coding agents (Cursor, Copilot, Codex, Claude) all run in environments where TypeScript is native
- 1-shot accuracy is highest because LLMs have seen millions of `fetch` + TypeScript patterns

**Python (runner-up)**

- LLMs know Python equally well for algorithmic tasks, but Python's type hints are less expressive than TypeScript interfaces
- `Optional[str]` and `TypedDict` exist but are less natural than TS interfaces with `?`
- Runtime-only type checking means the types are documentation, not enforcement
- Excellent ecosystem (pydantic, openapi-python-client) but TypeScript tooling is more mature for code generation
- Great for data science/ML contexts where agents already operate in Python
- Conciseness is excellent — Python syntax is the most compact
- Would be the right choice IF the primary agent environment were Python-only

**Go**

- Clean syntax but limited type system (no generics until recently, no union types, no optional fields without pointers)
- Error handling boilerplate (`if err != nil`) adds noise that wastes agent tokens
- `struct` types are readable but verbose compared to TS interfaces
- Good for infrastructure but not for API client patterns
- LLM accuracy is good but below Python/TypeScript for application code

**Rust**

- The most expressive type system (enums, traits, lifetimes, generics) but too complex for API description
- `Option<String>`, `Result<T, E>`, lifetime annotations add cognitive load that doesn't help agents
- LLMs generate Rust with the lowest accuracy of mainstream languages (0.65% of LeetCode solutions are Rust)
- Verbose: a simple API function signature might be 5-10 lines
- Not directly executable in agent environments (requires compilation)
- Great language for writing omai, wrong language for the generated SDK

**JSON Schema**

- The "native" format for API description — but it's not code
- Agents can read it, but can't grep it naturally (deeply nested JSON)
- Not executable — purely documentation
- LLMs understand it but make more errors constructing calls from schema than from code
- No function signatures, no return types, no JSDoc-style documentation
- Works as an intermediate format but not as the agent-facing representation

**Kotlin**

- Excellent type system (data classes, null safety, coroutines)
- Good LLM accuracy but smaller training corpus than TypeScript/Python
- Not common in agent environments (JVM startup cost is prohibitive)
- Would be strong if the target were Android/JVM ecosystems
- OpenAPI-to-Kotlin tooling exists but is less mature

**Elixir**

- Extremely niche for LLM training data — only 0.05% of LeetCode solutions are Elixir. LLMs frequently produce syntax errors (wrong pipe operator placement, atom vs string confusion, incorrect pattern matching in function heads)
- Dynamically typed with optional `@spec`/`@type` annotations. Typespecs exist but are not enforced at compile time and are less expressive than TypeScript interfaces — no structural typing, no union types for API shape description, `optional()` map key syntax is non-obvious
- Concise syntax and excellent `@doc`/`@moduledoc` documentation support. Pipe operator (`|>`) makes data transformation chains readable, but this doesn't help for API schema representation where the goal is function signatures and types, not data pipelines
- Requires the BEAM VM and Mix build system. No single-binary distribution story. `iex` REPL exists but startup is slower than Node/Bun. Not a language agents can quickly eval in
- Very limited OpenAPI/JSON Schema → Elixir codegen ecosystem. `OpenApiSpex` exists for server-side spec generation but there is no mature OpenAPI → Elixir client generator comparable to `openapi-typescript` or `@hey-api/openapi-ts`
- Virtually no AI coding agents operate in Elixir environments. Cursor, Copilot, Claude Code, and Codex all target TypeScript/Python/Go/Rust workflows. An Elixir-generated SDK would sit unused by every mainstream agent runtime
- The language has genuine strengths (fault tolerance, pattern matching, the actor model) but none of them apply to the problem of "describe an API surface so an LLM can read it and call it correctly"

### Why TypeScript wins specifically for AI agents

The key insight is that **LLM "coding accuracy" benchmarks measure the wrong thing for this use case.** LeetCode pass rates favor Python because those are algorithmic puzzles. But omai's use case is:

1. **Reading** function signatures and types (comprehension, not generation)
2. **Constructing** function calls with the right parameters (pattern matching, not algorithms)
3. **Understanding** relationships between types (type navigation, not problem solving)

For these tasks, TypeScript's structural type system and the sheer volume of TypeScript API client code in training data make it the clear winner. An LLM has seen `fetch('/api/contacts', { method: 'GET', headers: {...} })` millions of times. It knows how TypeScript API patterns work at a deep level.

Python's weaker type system means the LLM has less information to work with when constructing calls. Rust's complexity adds noise. Go's limited types can't express the nuances of API shapes. JSON Schema requires an extra translation step from schema to function call.

**TypeScript gives LLMs the richest signal with the least noise for the specific task of understanding and calling APIs.**

---

## Open Questions

1. **Expression parser vs full runtime**: Should v1 use a lightweight expression parser (fast, no dependencies) or embed Bun for real TypeScript execution (more powerful, ~30ms startup)? Recommendation: start with expression parser, add Bun in v2.

2. **Generated code formatting**: Should we optimize for human readability (prettier-formatted, full JSDoc) or agent token efficiency (minimal whitespace, abbreviated docs)? Recommendation: human-readable by default, with a `--compact` flag on `omai add` for token-optimized generation.

3. **SDK as npm package**: Should the generated SDK be installable as an npm package (`import { listContacts } from '@omai/hubspot'`)? Recommendation: yes, in v2. v1 uses `omai exec` only.

4. **Type completeness vs simplicity**: Some OpenAPI specs have hundreds of types. Should we generate all of them or only types referenced by operations? Recommendation: only generate types referenced by operations, with a `--full-types` flag for completeness.

5. **MCP tool grouping**: How aggressively should we group flat MCP tool names into modules? `create_issue`, `list_issues`, `get_issue` → `issues.ts` with `create`, `list`, `get`? Recommendation: group by common prefix when 3+ tools share it, otherwise keep flat.

6. **Version management**: When `omai sync` regenerates the SDK, how do we handle breaking changes in the upstream spec? Recommendation: `omai diff` shows changes before applying, `omai sync --dry-run` previews without writing.

7. **Offline operation**: Should the generated SDK be fully self-contained (no network calls to discover operations) or can it lazy-load schemas? Recommendation: fully self-contained. All types and function signatures are generated at install time. Only actual API calls hit the network.
