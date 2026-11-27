# Command Grammar, `+helper` Boundaries & I/O Contracts

## 1. Command Grammar: Uniform `<noun> <verb>`

Agents pattern-complete commands across tools (`gh`, `kubectl`, `lark-cli`, `gws`). Mixing flat hyphenated verbs (`get-ticket`) alongside grouped commands (`ticket comment add`) forces extra `--help` round-trips.

```text
cli <noun> <verb> [args] [flags]        # 1:1 composable primitives
cli <noun> <sub-noun> <verb> [flags]    # sub-resources owned by a parent ID
cli <noun> +<helper> [args] [flags]     # opinionated workflow or domain compiler
cli api <METHOD> <path> [flags]         # the sole flat utility: raw protocol passthrough
```

- **Nouns represent capabilities or universal substrates, not one team's jargon.** If bugs, sightings, tasks, and change-requests share one record substrate, name the noun `article` or `issue` — never `triage_bug` or `--bug-id`.
- **Sub-resources nest under the object they hang off.** If comments, links, or attachments only exist on a parent ID (`/articles/{id}/links`), nest them (`cli article link add <id>`), rather than scattering peer top-level nouns.
- **Terse top-level aliases** (`cli read <id>` → `cli article read <id>`) are fine *only* as exact aliases with identical flags and output envelopes, never as a second divergent grammar.

---

## 2. Plain Verb vs. `+helper`: The Four-Part Test

Do **not** define `+helper` as *"makes multiple HTTP calls"* (some critical `+create` helpers make one `POST`) or *"used frequently"* (`read` is the most frequent verb and is plain).

> **Rule:** A `+helper` earns its `+` prefix only when it encapsulates something an agent **cannot safely and cheaply reconstruct** from plain verbs, public schemas, and its own shell.

Use `+` when at least one of these four holds:

1. **Frontend-traced wire compilation:** The correct wire payload requires undocumented client-side encoding or hidden sibling-field injection that generic `--field` / `--json` callers would get semantically wrong (corrupting behavior, not merely formatting).
2. **State-preserving read-merge-write:** Updating a watcher list, ACL, or tag string where a naive direct `PUT` silently wipes entries added by other users (`+subscribe` / `+unsubscribe`).
3. **Named, recurring multi-hop workflow:** Consolidating 5+ sequential fetches into one concurrent call (`+investigate`, `+triage`, `+view`) to eliminate multi-turn latency and intermediate context bloat.
4. **Opaque product-taxonomy branching:** Detecting whether an ID is a leaf item, a child comment, or a 200,000-member container and bounding queries accordingly so unpaginated joins do not time out.

**Ship both ends of the spectrum on purpose.** Because CLI agents have a shell, `article read --include comments,links` (composable plain primitive) and `article +investigate` (full role-aware bundle) complement each other rather than competing.

---

## 3. Spec-Driven Command Registration (`defineCommand`)

Hand-written command files drift: `--dry-run` goes silent on three verbs, confirmation gates track file age instead of blast radius, `--help` advertises dead flags, and unit tests mock hallucinated URLs.

Register every command through **one declarative specification** (`defineCommand`):

```ts
defineCommand(parent, {
  name: 'add <id>',
  summary: 'Add a member to a workspace',
  risk: 'high-risk-write',              // 'read' | 'write' | 'high-risk-write'
  scopes: ['workspace.members:write'],  // metadata for schema/preview/docs — never a client-side gate
  flags: [{ flags: '--user <email>', description: 'Member email', required: true }],
  avoidWhen: [{ when: 'updating an existing member role', use: 'cli workspace member update' }],
  prerequisites: ['workspace id from `cli workspace list`'],
  examples: [{ description: 'Preview member addition', argv: ['ws_1', '--user', 'a@example.com', '--dry-run'] }],
  parse: (pos, opts) => ({ id: validateId(pos[0], 'workspace_id'), user: opts.user }),
  plan: (args) => [{ method: 'POST', url: `/v1/workspaces/${encodeURIComponent(args.id)}/members`, body: { user: args.user } }],
  project: (res, args) => ({ added: true, workspace_id: args.id, member_id: res[0].id }),
});
```

**One `plan()` serves three consumers that can never diverge:**
1. **Live execution** (dispatched through the idempotency-aware HTTP core);
2. **`--explain` / `--dry-run` rendering** (every planned request is replayable verbatim via `cli api`);
3. **Wire-contract tests** (asserting exact HTTP method, encoded URL, and body against cited upstream docs).

**Eliminate argument-parser foot-guns once in the runner + lint:**
- Ban raw kebab-case option indexing (`opts['page-all']`) in frameworks like Commander that store camelCase (`opts.pageAll`).
- Resolve parent-command flag collisions (e.g. a root `--top` capturing a subcommand's `--top`) centrally in the runner.
- Reject unknown enum values in `parse()` with `exit 2` and `details.valid_values[]`.

---

## 4. Output & Error Envelope Contract

### Stream & Format Discipline
- **`stdout` is exclusively structured data; `stderr` is exclusively human UX** (progress, retry notices, one-shot multi-credential warnings).
- **Auto-JSON when `stdout` is non-TTY.** Support explicit `--output json|jsonl|text` (and only advertise modes actually implemented).
- **Sanitize C0 control characters** (`< 0x20` except `\t`, `\n`, `\r`) and strip UTF-8 BOMs at the emitter boundary so downstream `JSON.parse` / `jq` never chokes, and avoid case-colliding JSON keys (`foo` vs `Foo`) that break Windows PowerShell 5.1 `ConvertFrom-Json`.

### Success, Truncation, Spill & Partial Degradation
```json
{
  "ok": true,
  "data": {
    "results": [{ "id": "art_42", "title": "Link training timeout" }],
    "_partial": [{ "section": "similar_items", "status": 503, "error_code": "UPSTREAM_UNAVAILABLE" }],
    "_truncated": { "shown": 50, "original_count": 412, "hint": "Pass --limit 200 or --output jsonl --page-all." }
  },
  "metadata": {
    "source": "mycli v1.2.0",
    "identity": { "principal": "alice@example.com", "via": "sso" }
  }
}
```
- **Never emit `[]` for a failed section in a composite read.** Omit the failed key and populate `_partial` so an agent never reports *"you have zero items"* when a call actually `403`'d or timed out.
- **Spill oversized payloads (`> ~10–32 KB`) to user-scoped cache (`0600` permissions, never world-readable `/tmp`)** and return a compact preview + `{ path, size_bytes, hint }`. Binary downloads likewise write to disk and emit `{ path, size_bytes, mime_type }` JSON on `stdout`.

### Structured Error Taxonomy & Partial Batch Failure
```json
{
  "ok": false,
  "error": {
    "code": "AUTHORIZATION_ERROR",
    "exit_code": 10,
    "type": "authorization",
    "subtype": "missing_entitlement",
    "message": "Authenticated as alice@example.com, but missing write access to project_x.",
    "hint": "Request group 'project_x_writers' before retrying; do not retry with the current credentials.",
    "suggestions": ["cli auth access check project_x"],
    "details": {
      "retryable": false,
      "http_status": 403,
      "missing_groups": ["project_x_writers"],
      "request_id": "req_9a8b"
    }
  },
  "metadata": { "source": "mycli v1.2.0", "identity": { "principal": "alice@example.com", "via": "kerberos" } }
}
```
- **Separate `401` (`authentication` — expired/missing credentials, `exit 3`, fixable via `kinit` / `auth login`) from `403` (`authorization` / `policy` — valid identity lacking permission or blocked by corporate proxy/ACL, `exit 10` or `3` with `retryable: false`).** Conflating `403` with `401` causes agents to loop on `kinit` when their ticket is already valid!
- **Closed `type` union + declared `subtype` registry.** Agents branch on `type`, `subtype`, and `details` (`retryable`, `retry_after_ms`, `param`, `valid_values[]`, `missing_scopes[]`, `upstream_code`), never on `message` prose.
- **Third outcome for batches (`partial_failure`):** When 8 of 10 items succeed and 2 fail, exit non-zero with `ok: false`, `subtype: "partial_failure"`, and per-item results in `data.results[]` so the agent retries *only* the 2 failed IDs.
