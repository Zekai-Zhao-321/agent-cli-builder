---
name: agent-cli-builder
description: Design, refactor, and review agent-native CLIs and their companion skills for AI agents (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Antigravity). Use whenever designing a new CLI for agents, retrofitting a human-first CLI for unattended tool use, choosing between a CLI and an MCP server, structuring read/write/workspace commands, or authoring a CLI's shipped SKILL.md. Do NOT use for one-off shell scripts or generic terminal UX unrelated to AI agents.
---

# agent-cli-builder

Design CLIs for an AI agent caller first — tools an agent runs unattended, parses mechanically, self-corrects on failure, and learns via a companion skill.

## What "Agent-Native" Means

1. **Pay per token:** `stdout` is structured data only; progress/logs go to `stderr`.
2. **No eyes:** Raw 200-page HTML dumps degrade recall; reads project and slice progressively.
3. **Mechanical retries:** Failures branch on `type`/`subtype`/`details`; never auto-retry writes on `5xx`.
4. **Confident hallucinations:** Traversals in IDs, query strings, or bad enums fail closed (`exit 2` + `valid_values`).
5. **Cold start:** Put routing, recipes, gotchas, and negative space in a skill; flags in `--help`; shapes in `cli schema`.
6. **Turn timeouts (`10s`–`120s`):** Split browser login across turns; give `> 5s` jobs `--async` and `--wait` handles the CLI polls.

Build **CLI + Skill** first (`Skill = manual`, `CLI = contract`, `Backend = substrate`). Add MCP only as a thin shared-core adapter for shell-less hosts.

## Think Like an Agent

Before adding any command, flag, or wrapper, ask:

> **"What friction does this address, and do I (the agent) actually have that friction?"**

- **Piggyback on pretrained priors (`git`, `SQL`, `gh`):** Map stateful edits onto `git` (`pull` → edit → `diff` → `push` or `git-remote-*`) and queries onto `SQL`; one sentence activates pretrained muscle memory.
- **Never wrap what you speak natively:** SQL, query DSLs (OData, KQL, JQL), JSON, pipes, and local file edits.
- **Wrap where friction is severe:** coarse-to-fine doc slicing, multi-hop triage fan-out, hidden frontend rules, read-merge-write, and safety gates.

## Universal Invariants

- **Envelopes:** Non-TTY `stdout` emits `{ok: true, data, metadata}` or `{ok: false, error: {code, exit_code, type, subtype, message, hint, suggestions, details}, metadata}`. Split `401` (`authentication`) from `403` (`authorization`). Surface batch `partial_failure` with per-item `data` and degraded sections via `_partial`. Spill `> ~10 KB` payloads to disk (`{path, size_bytes}`).
- **Spec-driven:** One `defineCommand` spec generates `--help`, `schema`, previews, gates, and CI tests.
- **Explain:** Compose execution server-side; decompose explanation client-side (`--explain` reveals requests/queries, replayable via `cli api`).
- **3-layer safety:** Separate **consent** (`exit 10` until `--yes` on `high-risk-write` or rule-widened writes), **policy** (`<CLI>_MAX_RISK` ceiling covering `cli api`), and **identity lanes** (read vs write apps).
- **Mechanical gates:** Enforce typed errors, stdout purity, executable examples, skill↔registry drift, and `_notice` stamps in `verify`.

## Domain-Shaped Choices

| Dimension | Decision rule |
|---|---|
| **Substrate & stack** | **Thin backend with JS/TS web UI holding validation, cascades, ASTs, or field types (frontend source/packages accessible)** → **TypeScript**: import/vendor UI rule/model modules (SHA-256 checked) into one bundle. **Complete OpenAPI/Discovery** → **Go** (`lark-cli`, `gh`) or **Rust** (`gws`) static binaries. **Retrofit** → keep existing stack. |
| **Write surface** | `1–3` scalars → `--field k=v`. API objects → `--json` / stdin / `@file://`. **Multi-KB prose/LaTeX/Markdown, step arrays, cascading rules, or concurrent edits** → **`git`-like Workspaces (`init / pull / diff / push`)** with dual baselines. |
| **Previews** | `--explain` (zero-IO plan) vs `--dry-run` (target/effect diff) vs `--validate` (non-persisting server check). |
| **Granularity** | Add `+helper` *only* for hidden wire compilation, state-preserving read-merge-write, recurring fan-out (`+investigate`), or taxonomy branching — alongside `<noun> <verb>` primitives. |
| **Read & offline** | Queries → raw SQL/DSL + `@preset`. Long docs → `search → outline → section` + web fallback. Sandboxed lookups → local `sqlite` lane. |

## Good Examples Index

| Exemplar | Mechanisms worth studying |
|---|---|
| **[`lark-cli`](https://github.com/larksuite/cli)** (Feishu, Go) | Lint-enforced `type`/`subtype` + `missing_scopes`; `+shortcut` (`drive +sync`, `markdown +patch`); split-flow login; `--as user\|bot`; `_notice` |
| **[`gws`](https://github.com/googleworkspace/cli)** (Rust) | Discovery `gws schema`; `+triage` / `+send` + raw REST; layered skills; `--page-all` NDJSON; `--dry-run` |
| **[`olcli`](https://github.com/aloth/olcli)** (Overleaf, TS) | `git`-like `pull` / `diff --exit-code` / `push --dry-run` + `git-remote-overleaf` (`git clone overleaf::...`); TS shared-core CLI + MCP |
| **[`gh`](https://github.com/cli/cli)** (GitHub, Go) | Baseline `<noun> <verb>` grammar, `gh api`, `--json <fields> --jq`, `auth status` |
| **[`cf`](https://blog.cloudflare.com/cf-cli-local-explorer/)** (Cloudflare) | Single schema generating CLI, SDKs, Terraform, and MCP (~3,000 ops) |
| **[`ant`](https://github.com/anthropics/anthropic-cli)** (Anthropic) | `--format` / `--format-error`, GJSON `--transform`, `@file://`, 4-tier auth warning |
| **[`heygen-cli`](https://github.com/heygen-com/heygen-cli)** | Offline `--request-schema`, binary `{path, size_bytes}`, `--async` + `--wait` |

## Reference Router

- [think-like-an-agent.md](references/think-like-an-agent.md) — priors (`git`/`SQL`), friction classes, loading eras
- [domain-archetypes.md](references/domain-archetypes.md) — TS frontend reuse, doc compilers, SQLite lanes
- [command-and-io-contracts.md](references/command-and-io-contracts.md) — `<noun> <verb>`, `+helper` test, `defineCommand`, envelopes
- [writes-workspaces-and-safety.md](references/writes-workspaces-and-safety.md) — `git`-like workspaces, previews, 3-layer safety
- [skills-and-enforcement.md](references/skills-and-enforcement.md) — discovery, 4-surface docs, `verify` & blind evals
- [exemplars.md](references/exemplars.md) — exemplar matrix (`lark-cli`, `gws`, `olcli`, `gh`, `cf`, `ant`)
- [audit-and-retrofit.md](references/audit-and-retrofit.md) — evidence-first review, Step 0 retrofit & MCP
