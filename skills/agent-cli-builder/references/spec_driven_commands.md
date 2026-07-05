# Spec-Driven Commands & the Explain Doctrine

The highest-leverage pattern in this skill. One declarative spec per command generates
every surface that command has; one request builder inside that spec serves execution,
preview, and tests. Validated at production scale (~75 commands migrated in one repo):
the bug classes it eliminates — silent dry-runs, per-file gate drift, stale help, wrong
examples, tests that enshrine hallucinated endpoints — stopped recurring the week it
landed.

## The problem it solves

Hand-registered commands duplicate cross-cutting behavior per file: a `try/catch`, an
`if (dryRun)` block, an ad-hoc `would_delete` preview shape, a help string, a schema
entry somewhere else, a skill routing row somewhere else again. Every copy drifts
independently. Audited symptoms from a real codebase, pre-migration:

- Three write commands whose `--dry-run` emitted *nothing* — empty stdout, exit 0 — while
  sibling commands in the same file did it correctly (copy-paste drift).
- The confirmation gate tracked **file age, not risk**: a reversible mail-flag was gated
  while directory-mutating group-membership writes ran ungated.
- A hand-maintained schema map missing three whole services; help text advertising flags
  the code never read.
- A test suite that mocked a **nonexistent endpoint** (the command was hallucinated
  against a URL the API doesn't have; the mock made CI green; the shipped skill taught
  agents the recipe; every real invocation burned a confirmation and then 404'd).

## The spec

```ts
defineCommand(parent, {
  name: 'add',                       // subcommand + positionals: 'get <id>'
  summary: 'Add a member to a team (directory write; requires --yes)',
  risk: 'high-risk-write',           // 'read' | 'write' | 'high-risk-write' (blast radius)
  scopes: ['members.write'],         // metadata: docs/preview/skill — never a gate
  flags: [{ flags: '--team-id <id>', description: 'Team ID', required: true }, ...],
  avoidWhen: [{ when: '...', use: 'other-command' }],   // affordance → --help
  prerequisites: ['team id from `cli teams list`'],      // affordance → --help
  examples: [{ description: 'Preview the write',
               argv: ['--team-id', 't-1', '--user-id', 'u-1', '--dry-run'] }],
  parse: (positionals, opts) => {    // validate; throw typed ValidationError (exit 2)
    validateResourceId(opts.teamId, 'team_id');
    return { teamId: opts.teamId, userId: opts.userId };
  },
  plan: (args) => [{                 // THE request builder — see below
    method: 'POST',
    url: `/teams/${encodeURIComponent(args.teamId)}/members`,
    body: { user_id: args.userId, role: 'member' },
  }],
  project: (responses, args) => ({ added: true, team_id: args.teamId }),   // snake_case
})
```

What the runner generates from this:

| Surface | From |
|---|---|
| Commander/clap wiring, flag parsing | `name`, `flags` |
| `--help` affordance block (avoid-when, prerequisites, runnable examples) | `avoidWhen`, `prerequisites`, `examples` |
| `--explain` / `--dry-run` preview: `{action, risk, scopes, requests[], post_processing, replay_hint}` | `plan()` |
| The confirmation gate (exit 10, plan as the preview payload) | `risk` |
| Execution (send `plan()`'s requests, project the responses) | `plan()` + `project()` |
| Schema introspection (`cli schema commands [path]`) | the registry |
| The fixtures your skill routing table is linted against | the registry |
| The examples CI executes | `examples` |

New commands are mostly data. Migrating a hand-rolled file is deleting its plumbing.

## One request builder, three consumers

`plan()` returns the exact upstream requests — method, URL with encoded query, body.
Three consumers share it and therefore cannot diverge:

1. **Execute** replays the plan through the HTTP core (which owns retry/idempotency).
2. **`--explain` / `--dry-run`** render it, each request replayable verbatim via the raw
   escape hatch (`cli api <METHOD> <url>`).
3. **Wire tests** assert against it — the test *is* the request contract, which is what
   prevents the hallucinated-endpoint-with-passing-mock failure mode.

For genuinely dynamic steps (principal resolution, ETag pre-fetch, pagination loops,
202-Accepted polling), use an `execute()` override — but `plan()` still renders the
request shapes with `note:` annotations (`'If-Match from the preceding GET'`,
`'{resolved:<token>}'`, `'follows nextLink until exhausted'`). Previews stay
honest about what they can't know statically.

## The explain doctrine

> **Compose execution server-side; decompose explanation client-side.**
> **A preset must always reveal the query it encodes.**

The origin insight: a CLI for a database exposed saved queries *and returned the
translated SQL with each one*, so an agent could graduate from calling the preset to
customizing the raw query. Generalized: your helpers/presets/views are saved queries
over the upstream API; `--explain` is the returned SQL.

- Global `--explain` on reads; `--dry-run` on writes (same rendering; writes add the
  gate semantics). Zero network either way.
- Virtual views additionally carry their encoding in-band (`_filter: "importance eq
  'high'"`) — always-on few-shot for query customization at a few tokens' cost.
- The skill shrinks: instead of maintaining filter cheat-sheets that drift, it says
  "run any helper with `--explain` to see the queries it encodes."
- Do **not** decompose *execution* into shell pipelines — that trades one batched
  round-trip for N process spawns. The value of a compound command is server-side
  composition; explanation is what gets decomposed.

## Risk classes (blast radius, not habit)

| Class | Definition | Runner behavior |
|---|---|---|
| `read` | No mutation | `--explain` only |
| `write` | Self-scoped, reversible (own draft/task, mark read, exactly-invertible pairs like pin/unpin) | `--dry-run` plan; no gate |
| `high-risk-write` | Irreversible, or visible to / affecting other principals or shared containers (send, share, delete, membership, container creation visible to invitees) | exit-10 gate without `--yes`; plan is the confirmation preview; agent re-runs the same argv with `--yes` |

Declare risk in the spec so gating is a property of the command, not of when the file
was written. Batch writes declare counts in the plan ("would add 47 members").

## Parser foot-guns (ban them, don't document them)

Real bugs from one production audit, all silent:

- **Multi-word flags stored camelCased** (Commander): `opts['page-all']` is *always
  undefined* — `--page-all` was a no-op while the envelope's own hint advertised it.
  Ban raw kebab indexing by lint.
- **Parent-flag capture** (non-positional parsing): a `--top` declared on the service
  root for the view *captures a trailing `--top`* before any subcommand sees it — four
  list commands silently ignored the flag. Fix once in the spec runner: resolve each
  subcommand option against the nearest ancestor's CLI-set value.
- **Ancestor required-options** fire on subcommand dispatch — a required `--query` on a
  parent breaks every `+helper` beneath it; validate in `parse()` instead.
- **Unknown enum values** silently becoming defaults or upstream 404s: `parse()`
  validates with `valid_values[]` in the error.

Whatever your framework, find its equivalents *before* the migration and encode them in
the runner + lint — per-command vigilance does not scale.

## Migration order (retrofit)

1. Land the runner + one pilot feature end to end (incl. rewritten command-driven wire
   tests — the pilot is the template every later migration copies).
2. Add the executable-examples harness immediately (see
   [contract_enforcement.md](contract_enforcement.md)) so every migrated example is
   CI-run from day one.
3. Migrate feature-by-feature; delete each service function the specs absorb.
4. Leave genuinely custom machinery (streaming transfer engines) as documented
   exceptions with removal plans — then **ban the old pattern** by test so it can't
   quietly return.
