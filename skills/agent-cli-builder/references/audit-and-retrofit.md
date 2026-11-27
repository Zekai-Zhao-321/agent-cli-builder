# Evidence-First Architecture Review, Retrofit Playbook & Shared-Core MCP

## 1. Evidence-First Guardrail (Never Fabricate Reviews)

When asked to review, audit, or assess an existing CLI's agent-readiness, **never invent grades or claims for surfaces you have not inspected.**

If the user only gives a CLI name or README summary without source access or command outputs:
1. State clearly that a verified review requires evidence, and ask for at least: top-level `--help` + 2 subcommand `--help` outputs, one success stdout sample, and one error sample with `stdout` and `stderr` captured separately (or a pointer to the repo/binary so you can run them yourself).
2. If you comment on a design doc or README alone, label it explicitly: **"Qualitative review of stated intent — not a verified runtime audit."**

---

## 2. Eight-Point Evidence Diagnostic Checklist

Replace arbitrary point-counting with an evidence-backed diagnosis (`Verified OK` / `Gap` / `N/A` / `Unverified — needs sample`) across eight architectural pillars:

| # | Pillar | What to verify in code or live output |
|---|---|---|
| 1 | **Stream & Envelope Purity** | Non-TTY `stdout` emits exactly one valid JSON object (or explicit JSONL stream) with `{ok, data, metadata}`; zero spinners/warnings on `stdout`; C0 control chars sanitized; `>10 KB` payloads spilled to user-scoped disk with `{path, size_bytes}` receipts; composite views report failed sections in `_partial` rather than `[]`. |
| 2 | **Branchable Error Contract** | Non-zero exit codes derive from a closed `error.type` category + declared `subtype` registry + machine `details` (`retryable`, `valid_values[]`, `missing_scopes[]`, `request_id`). `401` (`authentication`) is distinct from `403` (`authorization` / proxy / ACL). Batch mutations surface `partial_failure` with per-item results. |
| 3 | **Grammar & Introspection** | Uniform `<noun> <verb>` grammar; `+helper` commands satisfy the 4-part test alongside composable plain verbs and `cli api`; `cli schema commands` / `show` / `output` resolve offline in O(1); spec-driven registration eliminates flag/help/preview drift. |
| 4 | **Domain-Matched Read & Write Shapes** | Query-fluent domains expose raw SQL/DSL + `--explain` presets; bulk docs expose `search → outline → section` progressive disclosure; simple writes use `--field`, API objects use `--json`/`@file://`, and rich-text/stateful records use `init / pull / diff / push` workspaces; thin-backend systems encode frontend codecs/rules rather than raw string passthrough. |
| 5 | **Previews & Orthogonal Safety** | `--explain` (zero-IO request plan), `--dry-run` (zero-write target/effect preview), and `--validate` (where supported) stay honest; `high-risk-write` and rule-widened writes exit `10` with plan preview until `--yes`; `<CLI>_MAX_RISK` caps sessions (including `cli api`); writes never auto-retry on `5xx`. |
| 6 | **Turn-Aware Auth & Async Closure** | Zero interactive browser/stdin hangs in non-TTY mode; `metadata.identity` echoed; split-flow login when browser auth is needed; operations `> 5s` support `--async` + `--wait` (emitting `{task_id}` even on wait timeout) and every emitted handle has a CLI poll verb. |
| 7 | **Companion Skill Hygiene** | Lean `SKILL.md` (`<= 1.5k` tokens) + on-demand `references/*.md`; pushy trigger `description`; zero restated flag dumps, zero process-history dead knowledge, zero internal-doc citations; `cli-min-version` stamped with `_notice` drift detection. |
| 8 | **Mechanical Gates & Blind Evals** | Single `verify` gate enforcing syntax bans, executable spec+skill examples, bidirectional skill↔registry & subtype→skill checks, clean package tarball, and stateful loopback `FakeServer` + blind `pass^3` (`with_skill` vs `without_skill`) evaluations. |

---

## 3. Incremental Retrofit Sequence (Human-First → Agent-Native)

When upgrading an existing CLI with active human users, you rarely need a big-bang rewrite *unless* the old tool is a TUI-coupled script or written in the wrong language to share critical frontend rules/models (see [domain-archetypes.md](domain-archetypes.md)).

### Step 0 — Measure Before Changing (15–30 min)
Capture top-level + 3 subcommand `--help` outputs, one success run, three forced errors (bad flag, missing auth, fake ID) with `stdout`/`stderr` separated, and one large list output; inspect where printing, exit codes, and credentials live in source. Produce a 1-page gap table and skip steps already satisfied.

### Ordered Shippable Diffs
1. **Unify output & error emission in one module:** Move all progress/banners to `stderr`; add `--output json` + non-TTY auto-detection emitting `{ok, data, metadata}` without breaking interactive human TTY tables.
2. **Introduce the typed `CliError` hierarchy:** Map exceptions and HTTP statuses (`401` vs `403`, `404`, `429`, `5xx`) to a closed `type`/`subtype` + exit-code table; ban raw `throw new Error` / scattered `sys.exit(1)` by lint.
3. **Fail fast in non-TTY (`--non-interactive`):** Replace blocking confirmation/input prompts with `validation/input_required` (`exit 2`, enumerating `valid_values`) or `confirmation_required` (`exit 10` with preview until `--yes`). Guard empty-pipe IDE terminals before reading `stdin`.
4. **Introduce `defineCommand` on one pilot noun:** Centralize boundary ID/path validation, `plan()`, `--explain` / `--dry-run`, `--yes` gating, and `<CLI>_MAX_RISK` on one pilot resource, plus CI execution of its `examples[]`.
5. **Migrate remaining nouns & add `cli schema` + `cli api`:** Delete per-file boilerplate as commands move onto specs; expose `schema commands` / `output` directly from the registry.
6. **Shape high-cost reads & multi-field writes:** Add default field projections, `_truncated` / disk spill receipts, `_partial` on composite views, and `init/pull/diff/push` workspaces where `--json` quoting hurts.
7. **Author the companion `SKILL.md` + wire `verify` drift gates:** Add bidirectional command/flag and error-subtype checks so code and skill stay locked together forever.

---

## 4. When an MCP Server Is Also Needed (Shared-Core Thin Adapter)

Default to **CLI + Skill**. Add an MCP server **only** when serving a shell-less host (web chat clients, sandboxed extensions without `bash`) or enforcing per-tool host-level allowlists.

- **Never build MCP-only** (impossible to pipe, inspect in shell, or debug reproducibly) and **never shell out to the CLI binary per MCP call** (double process/auth overhead).
- **Share `core/` in-process:** Keep validation, codecs, `plan()`, HTTP retry, and projections in `core/`; each MCP tool adapter should be `~10–15` lines wrapping one `core/` call in an error-boundary decorator that returns the **exact same `{ok, data, error, metadata}` JSON structure** as the CLI.
- **Safety upshift at the MCP boundary:** Default destructive MCP write tools to `dry_run = true` unless `dry_run = false` is passed explicitly after previewing.
- **Derive or drift-test MCP tools against the CLI registry:** Enforce 1:1 parity (excluding human-only interactive commands like `auth login`) in CI, and structure MCP tool docstrings concisely (`Capability` → `When to use` → `When NOT to use` → `Args`).
