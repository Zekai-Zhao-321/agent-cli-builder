# Think Like an Agent

Read this lens first. Every pattern in `agent-cli-builder` is a consequence of designing for the mind that actually calls the tool.

## 1. You Are the Canonical User

The agent reading this file is the same kind of intelligence that will drive the CLI being built. That gives you direct introspective ground truth on what wastes context, what causes retry loops, and where human-CLI habits fail.

Without this lens, builders — human and AI alike — pattern-match to human developer-experience advice from training data (*"add an interactive wizard"*, *"wrap every SQL filter into a friendly subcommand"*, *"print colorful tables"*). Those norms optimize for human eyes, human working memory, and human typing speed. Applied blindly to an agent caller, they burn context and hide composability.

## 2. The Agent Cognitive Profile

| Dimension | Human operator | AI agent caller | Design consequence |
|---|---|---|---|
| **Perception** | Visual cortex scans a 200-page web page or wide table in 2 seconds | Reads every token linearly; 25K tokens of raw HTML dilutes recall across the whole session | Default-small projections, coarse-to-fine doc slicing (`search → outline → section`), `>10 KB` disk spill with `{path, size_bytes}` receipts |
| **Syntax fluency** | Typing raw SQL, OData, jq, or nested JSON under time pressure is error-prone | Writes SQL, OData, GraphQL, regexes, and JSON fluently on the first try | Expose query languages and raw API escape hatches directly; never replace them with dozens of narrow filter wrappers |
| **Memory across sessions** | Remembers `--help`, team conventions, and yesterday's debugging | Starts every session cold; knows only training data (which may be stale) plus loaded skill/tool text | Progressive skill routing (`SKILL.md` → `references/`), self-describing `cli schema`, and in-band `_notice` version drift warnings |
| **Failure & retry behavior** | Notices a subtle warning and stops | Loops mechanically unless the failure is typed, unambiguous, and carries recovery metadata | Closed `error.type` + `subtype` + structured `details` (`retryable`, `valid_values`, `missing_scopes`); non-retryable policy/ACL exits (`exit 10`) |
| **Input errors** | Typos (`--limti`) | Confident structural hallucinations (`../` or `?fields=x` inside an ID, guessed enum values, stale flags from old docs) | Strict boundary validation (`exit 2`), URL path-segment encoding, curated conceptual-alias hints |
| **Execution environment** | Persistent terminal, open browser, Ctrl-C at will | Turn-based subprocess pipe with hard `10s`–`120s` harness timeouts and no interactive browser | Non-TTY auto-JSON, zero blocking prompts, split-flow login, closed async loops (`--async` / `--wait`) |

## 3. Piggyback on Pretrained Priors (Compress the Manual to One Sentence)

Large language models arrive pretrained on billions of tokens of canonical developer protocols: **`git`**, **`SQL`**, **POSIX file trees**, **unified diffs**, and **`gh`**. Whenever you map a domain problem onto one of those pretrained state machines instead of inventing bespoke verbs, **you get an entire mental model of sequencing, invariants, and recovery for free:**

| Underlying problem | Invented vocabulary (high token tax) | Pretrained prior (near-zero token tax) | What the agent already knows without being told |
|---|---|---|---|
| Editing stateful remote docs, LaTeX projects, or multi-field records | `download-draft`, `stage-bundle`, `check-staleness`, `publish-changes` | **`git` workflow:** `init`, `pull`, `status`, `diff --exit-code`, `push --dry-run`, `sync` (or a `git-remote-<scheme>` helper like [`olcli`](https://github.com/aloth/olcli)'s `git clone overleaf::...`) | Pull before editing; inspect `diff` before `push`; never overwrite unpulled remote edits without explicit force; local files are the working tree |
| Filtering/joining structured tables or telemetry | Twenty flags (`--by-owner`, `--since-days`, `--only-open`) | **`SQL` / native DSL:** `cli sql "<SELECT ...>"` + `@preset` | Arbitrary `WHERE`, `GROUP BY`, `JOIN`, ordering, and `LIMIT` composition |
| Resource CRUD + raw API escape | Mixed `get-widget`, `new_widget`, `raw-call` | **`gh` grammar:** `cli <noun> <verb>` + `cli api <METHOD> <path>` | `list`, `read`/`view`, `create`, `update`, `delete`, `auth status` |

**Test:** If explaining your workflow in `SKILL.md` takes 40 lines of state-transition prose, ask whether renaming and shaping it after `git` or `SQL` collapses that manual to a single sentence (*"Works like `git`: `pull` → edit files → `diff` → `push`"*).

## 4. Three Classes of Friction

Before adding any command, flag, helper, or skill paragraph, ask: **"What friction is this addressing, and does the agent actually have that friction?"**

1. **Human-only friction (do NOT wrap).**
   Writing `WHERE status = 'open' AND owner = 'alice'`, formatting ISO-8601 dates, piping JSON into `jq`, or editing local Markdown/JSON files. Wrapping these into bespoke subcommands (`find-open-by-owner`) fragments composition and bloats discovery surfaces. Expose the underlying query language or file format directly; add lightweight `@preset` aliases only for 5–10 high-frequency queries that reveal their underlying query via `--explain`.
2. **Agent-heavy friction (wrap aggressively).**
   - *Bulk document scanning:* An API that only offers `GET /doc/{id}` (full 40 KB HTML) needs CLI-manufactured progressive disclosure (`search` → `outline` → `section`) and HTML-to-Markdown table/diagram compilation.
   - *Hidden client-side business rules:* When a web UI injects hidden fields, evaluates cascading form rules, or encodes custom XML/URI strings before `POST`, raw API passthrough produces schema-valid, semantically broken records. Encode those invariants in the CLI's codec/write pipeline or a `+helper`.
   - *Multi-hop context assembly:* When triaging one item always requires fetching the item, comments, links, history, and external references across 6 endpoints, a concurrent `+investigate` helper saves 5 turns of round-trip latency and context churn.
3. **Shared friction (universal hygiene).**
   Mutating the wrong production target, leaking tokens in logs, ambiguous command grammar, or silent partial failures when one upstream call `403`s.

## 5. Tool Surfaces Map Directly to CLI Surfaces

Whether an agent calls tools over MCP or invokes binaries via `bash`, the underlying tool-design contract is identical:

| Tool-design concept | CLI surface |
|---|---|
| Tool selection prompt | Shipped `SKILL.md` YAML `description` + routing table |
| Input schema | Subcommand `--help` + `cli schema show` / `cli schema commands` |
| Few-shot examples | CI-executed examples in `--help` and workflow recipes in `references/` |
| Return type | `{ok, data, metadata}` envelope + `cli schema output` |
| Destructive / read-only annotations | Risk class (`read` / `write` / `high-risk-write`), `--dry-run`, `<CLI>_MAX_RISK` |
| Error recovery contract | Exit code + `error.type` / `subtype` / `details` / `suggestions[]` |

## 6. Tool Design Is API Design

Classic API trade-offs reappear unchanged at the CLI layer:

- **REST-shaped (`cli <noun> <verb>`)**: Clean 1:1 resource operations (`list`, `read`, `create`, `update`, `delete`). Composable floor.
- **GraphQL-shaped (`--fields`, `--include`, `cli sql`)**: Caller asks for the exact slice (`read 42 --include comments,links --fields id,status`), avoiding both under-fetching and payload bloat.
- **RPC-shaped (`cli <noun> +<helper>`)**: Opinionated workflow or domain compiler (`+investigate`, `+view`, `+sync`).
- **BFF-shaped (companion `SKILL.md` + `references/`)**: Task- and role-oriented guidance over the same binary without polluting core code.

Unlike a shell-less MCP client (which cannot pipe tools together), a shell-capable agent has `bash`. **You do not have to choose between narrow primitives and compound helpers** — ship the composable plain verbs *and* the high-leverage `+helper` for the same territory.

## 7. Check the Loading-Model Era of Any Advice

Agent-tooling advice goes stale when the context-loading model shifts:

| Loading model | Upfront context cost | What holds here |
|---|---|---|
| **Eager MCP / Function-calling** | Every tool schema loads on Turn 1 of every session | Keep tool count tiny ("minimum viable toolset"); every parameter description is a permanent tax |
| **Staged MCP discovery** | Meta-search loads upfront; schemas load per call | Larger tool catalogs work, but each call still lacks shell composition and local file editing |
| **CLI via shell + Progressive Skill** | Only ~150–250 tokens of `SKILL.md` frontmatter load upfront; `SKILL.md` body loads on trigger; `references/*.md`, `--help`, and `schema` load on demand | Surface breadth is nearly free *as long as* grammar is uniform, `SKILL.md` stays lean (`<= 1.5k` tokens), and exhaustive flags stay in `--help` / `schema` |

Whenever you read a rule saying *"never expose more than 10 tools"*, check its era: that rule protects eager-MCP context budgets, not a spec-driven CLI paired with a progressive skill.

## 8. Eight Self-Check Questions Before Shipping Any Command

1. **Would I know when to pick this command vs its neighbor from `--help` and the skill routing table alone?**
2. **Does this command exist only because humans dislike typing a query/JSON expression I already write fluently?** (If yes, cut it and expose the query/payload path.)
3. **Can I map this workflow onto a pretrained prior (`git` `pull/diff/push`, `SQL`, `gh`) so a one-sentence hint activates the whole state machine?**
4. **How many tokens does the default output burn on a realistic production object — including pathological 50 KB fields or 10,000-child containers?**
5. **If I pass a subtly wrong flag, enum, or stale ID, can I recover in one turn without guessing or calling `--help` three times?**
6. **Can a preset or `+helper` teach me how to customize it via `--explain`?**
7. **If a multi-section read hits a `403` or timeout on one section, will I see `_partial` or mistake `[]` for "zero items exist"?**
8. **Does the naming match the CLI ecosystem (`gh`, `kubectl`, `lark-cli`, `gws`) I already have muscle memory for?**
