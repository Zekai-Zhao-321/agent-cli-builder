# Writes, Local Workspaces, Auth Lanes & Async Safety

## 1. Match the Write Surface to Payload Physics

Early agent-CLI advice prescribed a single rule: *"put `--json` and `--params-file` on every mutating command."* Production experience disproved that blanket rule. Offering `--json`, `--params-file`, `--field`, `--set`, and bespoke per-field subcommands simultaneously creates competing mutation paths, while passing multi-KB Markdown/HTML or nested step arrays inside `--json` triggers Windows PowerShell quoting corruption and forces callers to reconstruct huge payloads on every `input_required` retry.

Use **one canonical path per mutation shape**:

| Mutation shape | Canonical interface | Why it fits agents |
|---|---|---|
| **1–3 scalar edits** (`status`, `owner`, `priority`, tags) | `cli <noun> update <id> --field key=value` | Zero temp files, readable in confirmation previews |
| **Clean API-native nested objects** (cloud configs, spreadsheet specs, raw passthrough) | `cli <noun> create --json '<payload>'` / stdin `-` / `@file://path` | Direct 1:1 mapping to published OpenAPI/Discovery schemas (`gws`, `ant`) |
| **Stateful, multi-field, or rich-text records** (tickets, specs, wiki pages, test cases with step arrays + cascading form rules) | **Local File Workspace (`init` / `pull` / `diff` / `push`)** | Coding agents have native `Read`/`Edit`/`Write` file tools; editing `.md` and `fields.json` on disk avoids shell escaping completely and survives multi-turn `input_required` loops |

---

## 2. The `git`-Like Local Workspace Pattern (`init` / `pull` / `diff` / `push`)

Why borrow `git`'s exact verbs? Because every LLM has massive pretrained intuition for `git`: telling an agent *"this works like `git` (`pull` → edit local files → `diff` → `push`)"* transfers working-tree discipline, review-before-push, and non-destructive conflict handling in one sentence without spending skill tokens explaining custom state verbs. When the upstream service genuinely hosts file trees (like Overleaf in [`olcli`](https://github.com/aloth/olcli)), you can even ship an actual `git-remote-<scheme>` helper (`git clone overleaf::https://...`) alongside `pull`/`diff`/`push`/`sync` so native `git` tooling works out of the box.

When a record spans multiple rich-text bodies, structured arrays, and status transitions:

1. **`cli <noun> init <type> [dir] [--from <id>]` (`read` risk):** Fetches live schema/rules, scaffolds `<dir>/.<cli>.json` (`id: null`, bound `environment`), `fields.json` (decoded friendly types: `string[]`, typed objects), and `<field>.md` files for rich-text bodies.
2. **`cli <noun> pull <id> [dir]` (`read` risk):** Materializes an existing record to disk, preserving verbatim whitespace inside `<pre>` / `<code>` blocks.
3. **`cli <noun> diff [dir] [--validate]` (`read` risk):** Verifies environment match, computes local edits vs concurrent remote edits, flags field-level `conflicts`, and optionally runs server-side validation.
4. **`cli <noun> push [dir] [--validate] [--notify]` (`write` / `high-risk-write`):** Refuses on `rev_conflict`, commits changes in deterministic rule order (`status → reason → fields`), and **immediately re-baselines `.json` + `.md` files from the committed server record** so a follow-up `diff` is clean even when server rules normalize HTML or stamp derived fields.

**Dual-Baseline Trick (`.<cli>.json`):** Store both `baseline.local` (exact decoded values written to `fields.json` / `.md`) and `baseline.wire` (exact raw server strings at `pull` time), excluding server rollups like comment-count strings. Untouched local files never show false diffs, and concurrent comments or disjoint server field edits fast-forward cleanly without false conflicts! Reject unknown stray `.json` files in the workspace directory loudly (`exit 2`) rather than silently ignoring them.

---

## 3. Three Distinct Preview Mechanisms (Never Conflate Them)

Agents ask three different pre-execution questions. Give each an honest flag:

| Flag | Question answered | Network / I/O allowed | Output contract |
|---|---|---|---|
| **`--explain`** | *"What upstream requests or query does this command encode?"* | **Zero network, zero auth, zero remote reads** (pure `argv` plan) | `{ requests: [{method, url, body, note?}], post_processing?, replay_hint }` |
| **`--dry-run`** | *"What will change if I run this write?"* | **Zero writes.** Static request plan for simple verbs; GET-only `describeTarget` (resolving an opaque ID's title/owner before `delete`) or local-vs-remote state diff (`download`/`upload`/`conflict`) for workspace syncs | Request plan + resolved `target` or computed `diff` |
| **`--validate`** | *"Does the server's schema and rule engine accept this payload?"* | Non-persisting server check (e.g. `?debug=true` / dry-run API parameter); `read` risk | Rule/schema validation result, honestly labeled *payload-valid* (since server debug modes often skip ACL or optimistic-lock checks) |

---

## 4. Orthogonal Three-Layer Write Safety

Never collapse safety into a single `--force` flag. Separate three independent axes:

### Layer A — Consent (`risk` class + `--yes` + dynamic `confirmWhen`)
- `read`: No mutation (`--explain`).
- `write`: Self-scoped, reversible mutations (own drafts, local bookmarks, invertible pairs like `pin`/`unpin`) — `--dry-run` supported, no `--yes` gate.
- `high-risk-write`: Irreversible, shared-container, external-messaging, ACL-changing, or watcher-notifying mutations — **exits `10` (`confirmation_required`) without `--yes`**, returning the exact preview plan in `error.details.preview`. After user approval, the agent re-runs the identical command with `--yes`.
- **Dynamic escalation (`confirmWhen`):** Even on an ordinary `write`, if read-only preflight detects that server rules will mutate extra fields the caller did not pass or trigger server-side actions, escalate to `exit 10` with the widened diff so the user consents to the hidden side effects *before* commit.

### Layer B — Policy Ceiling (`<CLI>_MAX_RISK`)
- Support `<CLI>_MAX_RISK=read|write|high-risk-write` in the environment so parent orchestrators, CI jobs, and unattended runs can hard-cap subagents (`<CLI>_MAX_RISK=read`).
- **`--yes` can NEVER lift `<CLI>_MAX_RISK`** (consent is not policy), and **raw `cli api <METHOD>` is governed by the exact same ceiling** (`GET`/`HEAD` = `read`; `POST`/`PUT`/`PATCH`/`DELETE` = `high-risk-write`). Invalid `<CLI>_MAX_RISK` values fail closed (`exit 2`).

### Layer C — Identity & Read/Write Auth Lanes
- Where OAuth/app registrations carry broad scopes, bind **separate read and write lanes** per process (`read` commands use a least-privilege read-only client + a mechanical HTTP `GET` allowlist that blocks sneaky write-via-read-scope quirks like `POST /messages/{id}/forward`).
- **Echo acting identity (`metadata.identity`)** in every success and error envelope (`user` vs `bot`, principal, auth source).
- **No browser popups in the agent path:** Prefer OS SSO passthrough (Kerberos/SSPI, system keychain), env/stdin tokens (`echo "$TOKEN" | cli auth login`), or **turn-aware split-flow device login** (`cli auth login --no-wait` emits `{verification_url, device_code}` and exits so the agent surfaces the URL to the user and completes next turn with `--device-code`).
- **Proxy-aware diagnostics (`auth doctor`):** In corporate networks, an HTTP `403` from an intercepting proxy (missing `NO_PROXY` bypass) looks nothing like an expired `401` token — inspect `HTTP_PROXY`/`NO_PROXY` and report the exact fix.

---

## 5. Idempotency-Aware Retries & Closed Async Loops

- **HTTP retry discipline:** Auto-retry `GET`/`HEAD` on `429`/`5xx`/transient network errors. **Never auto-retry non-idempotent writes on `5xx`** (a `502`/`504` often means *"committed, response lost"* → double-create or double-send); writes auto-retry **only on `429`**, parsing `Retry-After` in both integer-seconds and HTTP-date forms (avoiding `parseInt(date) === NaN` 0ms retry storms!). Attach automatic idempotency/transaction UUIDs on `POST` creates whenever the upstream API supports them.
- **Close every async handle (`> 5s` rule):** Agent harnesses kill commands at `10s`–`120s`. Ship both `--async` (returns `{task_id, state}` immediately for fan-out) and `--wait` (bounded backoff poll that, on timeout, exits `5` *while still emitting `{task_id, state}` in `data`* so the next turn resumes via `cli task get <id>` instead of re-submitting!). Never emit a `monitor_url` or `operation_id` that no CLI command can poll, and keep a local `~/.cache/<cli>/jobs.jsonl` ledger keyed by idempotency token for disconnect recovery.
- **Untrusted content & secret hygiene:** Redact `Bearer`, API keys, cookies, and SPNEGO headers across all logs/errors, and clearly bound untrusted external text (ticket bodies, emails) so agents treat it as data rather than instructions.
