# Research-First Discovery, Shipped Skills, Drift Gates & Blind Evals

## 1. Build Against Verified Reality, Never Docs Vibes

Before adding or deepening a CLI surface, verify how the upstream system *actually* behaves. One hallucinated endpoint paired with a matching unit-test mock ("Mock Echo") gives 100% green CI and 100% broken production calls.

1. **Mine source repositories over rendered prose:** Check official API schema/docs repos (permission include tables, enum definitions, rate limits) and — for thin-backend systems — the web UI's own frontend source or open-source wrapper clients whose routes and selectors enumerate real user workflows.
2. **Record negative space as a first-class deliverable:** *"This feature has no API"* or *"this tenant lacks scope X — do not retry"* (backed by directory/schema evidence) belongs in your domain contract docs and skill gotchas so agents stop hunting for phantom flags.
3. **Split live probes into two tables:**
   - *Wire-correctness probes* (does `$filter` require `$orderby`? does `DELETE` hard-delete or soft-trash?): answerable on any sandbox/test account.
   - *Deployment-specific probes* (is scope X consented on the default app?): never hardcode tenant branches in CLI code; keep declared scopes as metadata and let runtime `403` return identity-aware remediation.

---

## 2. The Four-Surface Documentation Partition

Partition agent-facing documentation by **what question it answers and when it loads** — each fact lives in exactly one home:

| Surface | Question answered | When loaded | Owns | Never put here |
|---|---|---|---|---|
| **Shipped `SKILL.md` + `references/*.md`** | *Which* command, in what order, and what silently fails? | Trigger time (`SKILL.md`), per-domain on demand (`references/`) | Intent → command routing table, multi-step workflows, query-DSL cheat sheets, gotchas, negative space | Full flag tables, raw JSON Schemas, changelog history |
| **`cli <cmd> --help`** | *How* do I invoke this specific command? | Invocation time | Generated flags, defaults, `Avoid when` + `Prerequisites`, 2–3 offline-runnable examples (`--dry-run` / `--explain`) | Multi-service architecture essays |
| **`cli schema commands` / `show` / `output`** | What commands exist, what risk/scopes do they carry, and what exact JSON comes back? | On demand in O(1) | Ground-truth command registry, request schemas, and literal `{ok, data, metadata}` envelope shapes | Prose tutorials |
| **Repo `docs/` (ADRs, doctrine)** | *Why* is the codebase architected this way? | Maintainer / contributor time | Architecture, ADRs, upstream provenance, probe archives | Runtime instructions (installed skills cannot open repo `docs/`!) |

---

## 3. Anti-Slop Skill Authoring Standard

A CLI's companion skill (`.agents/skills/<cli>/SKILL.md`) is runtime prompt code. Keep it sharp and mechanically linted:

- **Lean router + deep per-noun reference pages:** Keep `SKILL.md` `<= 1,500 tokens` (an intent routing table, critical safety/auth rules, and links into `references/<noun>.md`). Never add a `README.md` inside the skill folder.
- **Pushy, accurate frontmatter `description` (`< 1,024` chars):** Third person, names the CLI binary verbatim, lists the exact user trigger nouns/URLs/IDs (`Use when...`), and adds cross-skill negative triggers (`Do NOT use for X — use Y instead`) only where real neighbor collisions exist.
- **Version-stamp + in-band `_notice`:** Stamp `metadata: { version, cli, cli-min-version }` in `SKILL.md`. When the installed binary and skill drift apart, emit a one-line `metadata._notice.skill` in the JSON envelope with the exact update command.
- **Zero dead knowledge or marketing filler (enforced by style lint):**
  - Ban process-history phrases (`previously`, `used to`, `no longer`, `now supports`) — agents only care about current behavior.
  - Ban internal design citations (`ADR 0012`, `doctrine`, `§4.2`) — broken pointers for standalone skill installs.
  - Ban marketing/hedge words (`seamless`, `powerful`, `robust`, `simply`, `just`, `probably`, `might want to`) — state direct imperative rules.
  - Enforce **one canonical term list** (`article` vs `record`, `helper` vs `shortcut`, `preview` vs `dry run`) so synonyms never fragment agent search.

---

## 4. Mechanical Drift Machines (`verify` Gate)

> Any rule checkable by lint, test, or generation *must* be. Prose conventions decay within weeks under high-velocity agent contributions.

Wire all repo gates into **one single command (`npm run verify` / `make verify`)**:

1. **AST / lint bans:** Forbid raw `throw new Error` in `src/` (require typed `CliError`), forbid direct `stdout` writes outside the single envelope emitter, and forbid framework option-indexing foot-guns.
2. **Import boundaries with self-expiring exceptions:** Features never import sibling features; any temporary grandfather table asserts *both* that no unlisted violation exists *and* that every listed exception still fails (so fixed debt must be deleted immediately).
3. **Bidirectional skill ↔ code drift gates:**
   - *Skill → Registry:* Parse every `cli ...` synopsis/example across `SKILL.md`, `references/*.md`, and `command-tree.md` (including ```` ```text ```` fences and `a|b|c` alternations!) and assert every subcommand **and `--flag`** exists on the live command tree.
   - *Registry → Skill:* Assert every error `subtype` in the closed error taxonomy is documented in skill prose with recovery guidance.
4. **CI-executed examples:** Execute every `CommandSpec.examples[]` entry *and* every offline command block in skill pages against the real parser (`--explain` / `--dry-run`) asserting exit `0` and `0` network calls.
5. **Clean package tarball gate (`package:check`):** Run `pack --dry-run` and assert zero leakage of `.env`, lockfiles, `tests/`, `docs/`, source maps, or `evals/` rubrics. *(If you keep `.agents/skills/<cli>/evals/evals.json` in Git for skill-search indexers, exclude `!.agents/skills/<cli>/evals/**` from package `files` so CLI installs stay lean and blind-eval sandboxes never leak answers!)*

---

## 5. Four-Tier `(CLI × Skill × Agent)` Evaluation Architecture

Static unit tests prove code compiles; agent evaluations prove agents succeed without thrashing.

| Tier | Speed & cost | What it runs & catches |
|---|---|---|
| **Tier 0: Static & Contract Gates** | `< 15s`, `$0`, every commit | Typecheck, syntax bans, bidirectional skill/flag drift gates, offline execution of all spec & skill examples |
| **Tier 1: Stateful Loopback `FakeServer`** | `< 20s`, `$0`, every PR | Seed an in-memory HTTP loopback server from **scrubbed real upstream captures** (returning strict `404 NotMocked` on unrecorded routes) rather than brittle URL-hash VCR cassettes or fictional mocks. Grade final mutated server state and parsed payload ASTs (HTML DOM, query AST, workspace files) |
| **Tier 2: Blind Out-of-Tree Agent & Trigger Suite** | Minutes, release / skill PRs | Unpack the built tarball into an isolated temp directory *outside* the repo tree (zero `rg` cheating on `src/` or `evals/`), strip rubrics, co-mount neighbor skills to test crowded Turn-1 trigger accuracy, and run paired **`with_skill` vs `without_skill`** tasks |
| **Tier 3: Sandbox Live Canaries** | Nightly / pre-release | Read-only production dialect probes (`MAX_RISK=read`) + full lifecycle write/cleanup canaries against a pre-production sandbox environment |

### Crucial Tier-2 Metrics: `pass^k` Over `pass@k` & Silent UX Decay Budgets
- **Measure `pass^3` (`3/3` clean runs), not `pass@3`:** An enterprise CLI mutates shared state where retries are costly. A flaky task with `75%` single-run success scores `98.4%` on `pass@3` yet only **`42.2%` on `pass^3`**!
- **Track 5 signals jointly:** (1) final state/AST accuracy, (2) total tokens, (3) unexpected non-zero CLI exits, (4) `--help` call count, and (5) turn count. Capable frontier models hide broken `--help` or poisoned skill prose by burning 4 extra repair turns — efficiency budgets expose silent UX decay immediately, and `with_skill < without_skill` pinpoints active skill poisoning.
