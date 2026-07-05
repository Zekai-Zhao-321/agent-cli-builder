# Contract Enforcement: Rules That Can't Drift

> Any rule that *can* be checked by lint, test, or generation *must* be.
> A rule that lives only as prose is a rule that drifts.

This is the difference between a contract and a wish. One production codebase built to
this skill's earlier version had every convention written down — "never `throw new
Error`", "every write takes `--dry-run` and returns a plan", "views are one batched
call", "view code lives in view.ts" — and an audit found every one of them violated,
some within weeks of being written. The violations weren't malice or ignorance; they
were entropy. Prose doesn't push back. The fix wasn't better prose; it was converting
each rule into a machine the same week it was written. None of those violations has
recurred since.

Agents make this *more* urgent, not less: when the contributors are agents, review
bandwidth doesn't scale with contribution volume — mechanical gates do.

## The enforcement toolbox

### 1. Syntax bans (lint)

Ban the known foot-guns outright. Production set that earned its keep:

- `throw new Error(...)` outside the typed-error module → forces the typed hierarchy so
  category/exit-code/details are always right. (Scope the ban to `src/`; tests
  legitimately use bare `Error` as exit-spy sentinels.)
- Raw writes to `process.stdout` outside the one envelope renderer → stdout purity is
  structural, not disciplinary.
- The parser foot-gun of your framework (e.g. `opts['multi-word']` kebab indexing where
  the parser stores camelCase — a class of *silently dead flags*). The day this ban
  landed it found ten more latent sites the audit had missed.

### 2. Boundary tests with self-expiring exceptions

Layer rules (`core` never imports `features`; features never import siblings) as a repo
test over the import graph — a plain data table anyone can read, no plugin required. The
key design: the exceptions table is **self-expiring** —

```ts
const EXCEPTIONS = [{ file, imports, reason: '…moves to X in phase Y…' }];
// test 1: no violations outside EXCEPTIONS
// test 2: every EXCEPTION still exists — delete the entry when fixed
```

Test 2 is what makes grandfathering safe: a fixed exception left in the table *fails the
build*, so the table can only shrink. Apply the same shape to any "allowed for now"
list (hand-rolled legacy code, deprecated patterns).

### 3. Drift tests (doc ↔ code)

Docs that describe code rot unless the code checks them:

- **Registry ↔ reference doc**: the error-taxonomy doc must mention every category and
  subtype declared in code — adding a taxonomy member without documenting it fails CI.
- **Skill ↔ command tree**: every command a skill page mentions must exist in the
  registered command tree (and, harder but worth it, vice versa for coverage). The
  motivating incident: a skill page that said typed membership commands "are not
  implemented yet" and routed agents to the raw API — *months after the commands
  shipped, with tests*. Agents followed the page and bypassed validation and dry-run.
- **Vocabulary check**: every structured error code the binary can emit appears in some
  skill page with handling guidance — an error an agent can see with no guidance
  anywhere is a drift bug.

### 4. Executable examples (the strongest one)

**CI runs every example your specs and skill ship.** Each example must be offline-safe
(`--dry-run`/`--explain`), execute zero network calls, and emit a successful envelope —
asserted by driving the *real* command tree, not string-matching the docs.

Why this is non-negotiable: agents copy examples verbatim. A wrong example is worse than
no example. The motivating incident: a shipped skill taught a reply recipe against an
endpoint that *does not exist* in the API — and the test suite passed because the test
mocked the same hallucinated URL. Executable examples + wire tests asserted against the
request builder (see [spec_driven_commands.md](spec_driven_commands.md)) close both
halves of that failure mode.

Corollary gate: every registered command ships ≥1 example — a command without one has no
just-in-time teaching surface.

### 5. Contract snapshot harnesses

The envelope and exit codes ARE the contract — pin them end to end, not via unit tests
of constructors:

- For every error category: construct → `handleError` → assert the captured stdout JSON
  and the process exit code (spy on `process.exit`).
- For every write: `--dry-run` emits a plan and performs **zero** network calls; every
  `high-risk-write` without `--yes` exits with the gate code and the plan as preview.
  With spec-driven registration this is one parameterized test over the registry, not
  per-feature copies.

### 6. Generation (the strongest prevention)

Enforcement catches drift; generation makes it impossible. Where a surface can be
generated from the spec registry (help text, schema entries, gate behavior, preview
shapes), there is nothing left to drift. Reserve hand-authoring for judgment: routing,
recipes, gotchas, negative space.

## Wire tests: assert the request, not the mock's opinion

Mock-at-the-boundary testing has a failure mode: the mock encodes the same wrong belief
as the code, and CI goes green on a fantasy. Defenses, in order of strength:

1. Wire tests assert **exact method/URL/query-encoding/body** — via the spec's request
   builder where available (`--explain` output is the test contract).
2. Every claim in the request builder traces to a **cited doc** (see
   [research_first_prd.md](research_first_prd.md)) — the test then pins the citation,
   not a guess.
3. A dry-run E2E tier (no credentials, runs on fork PRs) plus a live tier
   (create→use→cleanup, real credentials, skipped on forks) — the live tier is what
   ultimately catches doc rot, run as a checklist when credentials allow.

## Retrofit order

1. Land the typed-error module + envelope renderer first (everything else asserts
   against them).
2. Add the snapshot harness and the write-contract test — they immediately catch the
   silent-dry-run class.
3. Add syntax bans; fix what they find (there will be finds).
4. Add boundary tests with the exceptions table populated from reality; shrink it.
5. Add drift tests + the examples harness as you migrate commands to specs.
6. Wire all of it into one verify gate (`build → typecheck → lint → test → doc-lints`)
   that CI and the pre-PR ritual share — one command, binary outcome.
