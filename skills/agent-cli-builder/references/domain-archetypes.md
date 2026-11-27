# Domain Archetypes & Stack Selection

Public platform CLIs (`gws`, `lark-cli`, `ant`, `cf`) share a luxury many real-world systems lack: **their published HTTP/OpenAPI specification is the complete truth.** Every valid field, enum, and constraint lives in one machine-readable schema.

In enterprise, developer-infrastructure, and hardware/engineering systems, **the backend API is frequently only half the system.** Applying a thin OpenAPI-wrapper mindset to those substrates produces CLIs that pass unit tests and silently corrupt production records or blow up agent context windows.

Identify which of the four domain archetypes below matches your target before choosing your language, read/write architecture, or helper boundaries.

---

## Archetype 1: Thin-Backend / Frontend-Heavy Record Systems

**Signature:** A generic backend (`POST /records {type, fieldValues}` or loosely typed REST/RPC) shared by one or more rich web applications (Angular, React, Vue) where the *actual* business logic lives client-side: cascading required fields, `OnChange` / `OnSave` rule engines, custom string-encoded field formats (embedded XML, URI-encoded query trees, rich-text HTML subsets, JSON-in-string steps), and implicit copy/clone exclusions.

### Why TypeScript Is the Default Recommendation Here (When Frontend Source Exists)

When you can read or depend on the web application's TypeScript/JavaScript source code, internal npm packages, or published sourcemaps, **build the CLI in TypeScript**:

1. **Reuse or vendor frontend logic instead of hand-porting it.** Hand-porting a web UI's rule engine, query-DSL parser/serializer, or change-tracker into Python/Rust/Go inevitably drifts on edge cases (event execution order, state save/restore semantics, date-token formatting, HTML entity normalization). In TypeScript, you can depend on the frontend package directly or extract its framework-free model/rule/query modules via a deterministic vendor script pinned by per-file SHA-256 checksums (`vendor:check` in CI). Behavior matches the web UI *by construction*.
2. **Types first, frontend-sourced.** Port or import the frontend's field-metadata models and Zod-validate wire payloads against them before writing command handlers.
3. **Fast, low-friction distribution.** Bundle with `tsup`/`esbuild` into a single ESM entry point on Node `>= 20` (native `fetch`, built-in `node:sqlite`, `--use-system-ca` for corporate TLS roots) — `<50 ms` cold start without Python `venv`/`uv` drift.

*(Caveat: this recommendation specifically relies on having access to JS/TS frontend source, packages, or official TS types. When no frontend code exists or the client is closed/non-JS, pick by distribution constraints in §5.)*

### Architectural Patterns for Archetype 1

- **Bidirectional Field Codecs:** Never sniff HTML with loose regexes on read or pass raw strings blindly on write. Resolve each field's true logical type from live schema metadata (`Rich Text` vs `Plain Text`, multi-select, person, custom structured string). Compile `Rich Text` cleanly between Markdown and the UI's sanitized HTML AST while leaving `Plain Text` byte-exact so `<script>` repro snippets and stack-trace indentation survive untouched.
- **Form Session Write Pipeline (`plan → ask → validate → write → verify`):**
  1. `plan`: Run the UI's rule engine locally over the record in user-interaction order (`open` → `set` cascade → `save`) to compute dynamically required fields, restricted lookup choices, and side-effected values — sending only user-requested deltas when the server re-evaluates rules on write.
  2. `ask`: If rules require additional fields (such as a status-transition `reason`), halt with `validation/input_required` and enumerate the exact valid lookup choices from the form session. Never guess a reason.
  3. `validate`: Run non-persisting server validation (`--validate`) if the backend offers a debug/check mode.
  4. `write`: Pin optimistic concurrency (`rev` / `If-Match`) and suppress noisy watcher emails by default unless `--notify` is passed.
  5. `verify`: Read the committed record back and report any `divergence` between predicted and persisted fields.
- **Metadata-Driven Read Projections:** Avoid hardcoded record-type allowlists that go blind on 200+ custom tenant types. Project universal identity/routing keys plus non-empty custom fields dynamically from schema metadata, capping large strings inline (`2 KB` preview + hint) on quick reads.

---

## Archetype 2: Document, Specification & Knowledge Substrates

**Signature:** Long technical specs, wikis, architecture manuals, or HTML/XML portals (`50` to `3,000+` pages) backed by simple `GET /tree` and `GET /doc/{id}` endpoints, sometimes split across source repositories (Markdown/AsciiDoc/XML) and rendered web portals with separate access-control groups.

### Architectural Patterns for Archetype 2

- **Compiler-Grade Progressive Disclosure:** Agents cannot visually skim. Manufacture a coarse-to-fine pipeline even when the backend API has none:
  `search` (ranked hits + IDs, ~200 tokens) → `outline` / `tree` (section headings + anchors + token estimates, ~400 tokens) → `section` / `read` (one targeted section compiled to clean GFM Markdown, ~500–1,500 tokens) → `pull` (local mirror for cross-section `rg`).
- **Dual-Plane Resolution & Permission Fallback:** Users frequently hold web-view access without source-repo access (or vice versa). Probe lightweight provenance headers (`Range: bytes=0-16383`) to resolve exact source coordinates, materialize raw source when accessible, and **automatically fall back to compiling rendered HTML** (preserving `rowspan`/`colspan` register tables and decoding embedded PlantUML/Mermaid diagram source comments) when source access is absent — returning `ok: true` with `metadata.mode` stating which lane answered.
- **Variant / Version Pruning Before Emission:** Multi-generation specs often tag paragraphs/bitfields with feature expressions (`Project="A, REMOVEDBY(B)"`). Evaluate the target project/version filter in the CLI compiler *before* emitting Markdown so the agent never reads 10 irrelevant hardware/API generations.

---

## Archetype 3: Hybrid Multi-Lane & Offline-Capable Systems

**Signature:** Engineering, analytics, or telemetry ecosystems where data is split across a web portal (narrative prose), an RPC/search index (cross-corpus address/symbol lookup), and periodic structured exports or local artifacts — often accessed from network-sandboxed agent runners.

### Architectural Patterns for Archetype 3

- **Unify Heterogeneous Substrates Behind Task Nouns:** Never expose `cli rest-portal ...` vs `cli rpc-service ...` as the primary mental model. Route by task (`search`, `pull`, `decode`, `sql`, `addr`), record `metadata.transport` in the envelope, and fail over across lanes automatically when one credential or service is unavailable.
- **Local `sqlite` Cache Lane:** When structured definitions, schemas, or periodic snapshots exist, ship `cli cache sync` to index them into a local SQLite database (`node:sqlite` / `rusqlite`) and expose `cli sql "<SELECT ...>"` (enforcing read-only `SELECT`/`WITH`) plus `@preset` templates. Inside restricted sandboxes with zero network access, queries and deterministic hex/schema decoders still run in `<10 ms`.

---

## Archetype 4: Multi-Service Collaboration & Cloud Platforms

**Signature:** Broad suites spanning 5–20 distinct services (mail, chat, calendar, docs, drive, tasks, tickets) over a well-documented REST/Graph/Discovery API (`lark-cli`, `gws`).

### Architectural Patterns for Archetype 4

- **One-Batch `+view` Home Screens:** Bare `cli <service>` or `cli <service> +view` executes one server-side `$batch` call returning situational awareness, summary counts, and **every resource ID a follow-up verb needs** (if `create` or `reply` needs an ID no view mints, the loop is broken). Omit failed sections and report them in `_partial: [{section, status, error_code}]`.
- **Wall-Clock & Timezone Discipline:** Never mix UTC `toISOString()` blindly with naive local calendar timestamps (`{dateTime, timeZone}`). Reject DST gap/fold ambiguities explicitly and echo `_timezone` on every time-scoped view.
- **Layered Skills:** Once commands exceed ~50 across multiple domains, split skills into a thin router + per-service/workflow reference pages so unrelated domain guidance never taxes context.

---

## 5. Language & Runtime Selection Matrix

Do not default blindly to Python + Typer. Pick the stack from the substrate and distribution constraints:

| Stack | Choose when | Watch out for |
|---|---|---|
| **TypeScript (`Node >= 20` + `tsup` single bundle + `Commander`/`Zod`)** | Thin-backend systems with reusable JS/TS frontend rules/models/parsers; platforms publishing rich official `.d.ts` types; rapid iteration with strict union-exhaustiveness gates and built-in `node:sqlite` | Pass `--use-system-ca` in shims for corporate TLS CAs; guard Commander's camelCase option indexing and parent-flag capture in one `defineCommand` wrapper |
| **Go (`Cobra`)** | Zero-dependency single static binary across Linux/macOS/Windows/containers; high-fan-out network CLIs over clean REST/OAPI specs (`lark-cli`, `gh`) | Enforce strict schema/subtype registries via codegen or custom `go test` repo gates (no union types out of the box) |
| **Rust (`clap` + `serde` + `schemars`)** | Single static binary + compile-time JSON Schema derivation (`schemars`) + embeddable shared-core crate (`gws`) | Enable `rustls-tls-native-roots` so OS/corporate CAs work out of the box; longer compile cycles |
| **Existing repo language (Python `Click`/`Typer`, etc.)** | Incremental retrofit of an established CLI already installed on user machines | Pin dependencies tightly; isolate `venv`/`uv tool` runtime; disable Rich/Click auto-word-wrapping on `stdout` |
