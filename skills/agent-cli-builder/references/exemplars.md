# Good Examples Index: Production Agent-Native CLIs

No single CLI is universal canon — each is shaped by its domain's API completeness, read/write risk profile, and distribution constraints. Use this index to jump straight to the right open-source reference for the specific mechanism you are designing, and read §3 before copying patterns across different domain shapes.

---

## 1. Lookup by Design Problem ("Where Do I See X Done Well?")

| Mechanism you are designing | Best open-source exemplar to inspect | What makes its implementation strong |
|---|---|---|
| **Typed error taxonomy (`type` + `subtype` + `missing_scopes` + lint gate)** | [`larksuite/cli`](https://github.com/larksuite/cli) (`lark-cli`) | RFC-7807-inspired categories + declared subtypes enforced by CI lint, actionable `hint` and `missing_scopes` fields, consistent across 200+ commands |
| **Opinionated `+shortcut` / `+helper` workflows alongside raw API** | [`larksuite/cli`](https://github.com/larksuite/cli) & [`googleworkspace/cli`](https://github.com/googleworkspace/cli) (`gws`) | `lark-cli` ships `im +messages-send`, `calendar +agenda`, `drive +sync`, `markdown +patch`, `minutes +detail`; `gws` ships `gmail +triage`, `gmail +send`, `sheets +append` right beside raw resource verbs |
| **Turn-aware split-flow OAuth / device login & user-vs-bot identity** | [`larksuite/cli`](https://github.com/larksuite/cli) | Non-blocking device-code start/complete split built for turn-based agent harnesses; explicit `--as user\|bot` identity control with strict-mode pinning; `--recommend` curated scope onboarding |
| **In-band `_notice` channel for skill/CLI version drift** | [`larksuite/cli`](https://github.com/larksuite/cli) | Surfaces update and skill-sync notices inside envelope metadata where agents actually read them, without corrupting `stdout` JSON |
| **Runtime schema introspection from live upstream metadata** | [`googleworkspace/cli`](https://github.com/googleworkspace/cli) & [`larksuite/cli`](https://github.com/larksuite/cli) | `gws schema drive.files.list` and `lark-cli schema calendar.events.instance_view` expose parameters, request/response structures, required scopes, and supported identities offline/on-demand |
| **Layered multi-service skill packaging (`SKILL.md` trees)** | [`googleworkspace/cli`](https://github.com/googleworkspace/cli) & [`larksuite/cli`](https://github.com/larksuite/cli) | `gws` partitions into `shared`, per-service, `+helper`, recipe, and persona skills; `lark-cli` ships domain skill packs installable via `npx skills add larksuite/cli` |
| **`git`-like workspace verbs (`pull` / `diff` / `push` / `sync`), `git-remote-*` helper & TS shared-core CLI+MCP** | [`aloth/olcli`](https://github.com/aloth/olcli) (`olcli`) | Maps web-only Overleaf projects onto `git` priors (`olcli pull` skipping locally modified files, `diff --exit-code`, `push --dry-run`, `git clone overleaf::...`), backed by one TypeScript library powering CLI, git remote helper, and `olcli-mcp` |
| **Single schema generating CLI + SDKs + Terraform + MCP at scale** | [Cloudflare `cf` / Wrangler](https://blog.cloudflare.com/cf-cli-local-explorer/) | ~3,000 operations generated from one canonical schema so flags, types, and vocabulary stay mechanically aligned across every surface |
| **Output transforms, `@file://` inline substitution & credential precedence** | [`anthropics/anthropic-cli`](https://github.com/anthropics/anthropic-cli) (`ant`) | Separate `--format` (`json`, `jsonl`, `raw`, `yaml`, `pretty`) and `--format-error`; built-in GJSON `--transform`; recursive `@file://` / `@data://` payload loading; 4-tier credential precedence with one-shot multi-source stderr warning; OS-level pipe data check |
| **Ecosystem-standard `<noun> <verb>` grammar & `api` escape hatch** | [`cli/cli`](https://github.com/cli/cli) (`gh`) | The baseline vocabulary every coding agent already has in muscle memory (`gh pr view --json ... --jq ...`, `gh api`, `gh auth status`) |
| **Offline request/response schemas + binary download JSON receipts + `--wait`** | [`heygen-cli`](https://github.com/heygen-com/heygen-cli) | `--request-schema` / `--response-schema` with zero network calls; `{path, size_bytes}` stdout JSON on media downloads; `--async` paired with backoff `--wait` |

---

## 2. Profiles of the Core Exemplars

### `lark-cli` — Feishu / Lark Open Platform CLI ([`larksuite/cli`](https://github.com/larksuite/cli))
- **Stack & scale:** Go single binary; 200+ commands across 11+ domains (IM, Docs, Drive, Base, Sheets, Slides, Calendar, Mail, Tasks, VC/Minutes, Wiki) + bundled Agent Skills.
- **Why it stands out:** Arguably the most complete end-to-end production realization of agent-native collaboration tooling in open source. Notice how it solves real agent friction on documents (`drive +sync` for Markdown synchronization and `markdown +patch` for targeted section edits instead of forcing full-document overwrites), separates `--as user` vs `--as bot` principals cleanly, previews mutations via `--dry-run`, exposes `lark-cli schema <method>`, and enforces its error taxonomy and per-command affordances mechanically in CI.

### `gws` — Google Workspace CLI ([`googleworkspace/cli`](https://github.com/googleworkspace/cli))
- **Stack & scale:** Rust single binary; dynamically constructs its command surface from Google's Discovery Service across Drive, Gmail, Calendar, Sheets, Docs, and Chat.
- **Why it stands out:** Canonical demonstration of *raw API completeness + curated `+helper` ergonomics*. Agents pass full nested payloads via `--json` and query params via `--params` validated against `gws schema <method>`, stream paginated collections via `--page-all` NDJSON, preview HTTP calls with `--dry-run`, and load only the relevant slice of its layered skill hierarchy.

### `olcli` — Overleaf CLI, Git Remote Helper & MCP ([`aloth/olcli`](https://github.com/aloth/olcli))
- **Stack & scale:** TypeScript / Node.js (`@aloth/olcli`); wraps Overleaf's web-editor endpoints where no public free-tier REST API exists.
- **Why it stands out:** Textbook demonstration of **piggybacking on pretrained `git` priors** and **TypeScript shared-core packaging**. Instead of inventing custom document-sync terminology, `olcli` exposes `pull` (refusing to clobber locally modified files without `--force`), `diff --exit-code`, `push --dry-run`, `sync`, and a literal `git-remote-overleaf` helper (`git clone overleaf::https://www.overleaf.com/project/<id>` with unpulled-remote push protection) — so any LLM immediately knows the safe edit loop from one sentence. The same TypeScript core simultaneously serves the CLI, the Git remote helper, and an MCP server (`olcli-mcp`) with write-confirmation prompts.

### `ant` — Anthropic Developer Platform CLI ([`anthropics/anthropic-cli`](https://github.com/anthropics/anthropic-cli))
- **Stack & scale:** OpenAPI-generated CLI for the Claude platform.
- **Why it stands out:** Sharp low-level I/O ergonomics: `@file://` / `@data://` eliminates temp-file boilerplate when embedding prompts or images inside nested JSON; `--transform` avoids external `jq` dependencies; careful `stdin` data-availability probing avoids hanging inside IDE integrated terminals that attach empty pipes.

### `gh` (`cli/cli`) & Cloudflare `cf`
- **`gh`** defines the universal CLI grammar (`<noun> <verb>`, `api` passthrough, `auth status`, environment token precedence `GH_TOKEN`) that models generalize from. Match `gh` naming whenever a concept overlaps (`list`, `view`/`read`, `create`, `edit`/`update`, `delete`, `status`).
- **`cf`** demonstrates how very large surfaces (thousands of endpoints) eliminate per-command drift through generation rather than human review.

---

## 3. Critical Caveat: What NOT to Copy Blindly

Exemplars succeed because their choices match their backend's physics. Two assumptions in `lark-cli` and `gws` **do not transfer** to every system:

1. **Do NOT copy *"if one generic API call can send it, skip `+helper`"* onto thin-backend systems.**
   Google Discovery and Feishu OAPI publish complete, server-enforced schemas. Many internal or enterprise ticket/validation/ERP backends expose a generic `POST /items {fields}` endpoint while hiding required field cascades, wire encodings, and status-transition rules inside a web UI's JavaScript bundle. On those substrates, raw `--json` produces broken records — you *must* ship frontend-sourced codecs, form-session validation, and `+helper` compilers (see [domain-archetypes.md](domain-archetypes.md)).
2. **Do NOT copy *"put `--json` on every write"* onto multi-KB prose/rich-text workflows.**
   Passing a 15 KB Markdown report plus a 20-step JSON array on `argv` breaks in real shells (especially Windows PowerShell) and wastes tokens on retries. Use `git`-like `init / pull / diff / push` file workspaces (`olcli`'s `pull`/`diff`/`push` and `lark-cli`'s `drive +sync` / `markdown +patch` point in this exact file-centric direction — see [writes-workspaces-and-safety.md](writes-workspaces-and-safety.md)).
