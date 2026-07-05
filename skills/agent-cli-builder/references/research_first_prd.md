# Research-First PRDs: Build Against the API's Reality

No service surface gets deepened without a PRD that records what the API *actually*
does — not what its docs imply, not what your training data remembers, not what would be
convenient. The cost of skipping this is concrete: one audited CLI shipped a reply
command against an endpoint that does not exist, with a green test suite (the mock
encoded the same hallucination) and a skill page teaching the recipe. The PRD process
exists to make that class of failure impossible.

## What a PRD must contain

Modeled on two production exemplars (a small single-service PRD and a platform-service
PRD carrying 70 doc citations); match this rigor or don't call it a PRD:

1. **Problem statement** grounded in an audit or user evidence — not a wish list.
2. **API-reality tables**: per operation — endpoint, version (GA/beta), least-privileged
   scope, request/response essentials, constraints (caps, own-only rules, throttling,
   licensing), and a **doc citation for every row**. A claim without a citation is not a
   claim; it goes to probe-pending.
3. **Human-app parity inventory**: every feature the human client shows, with a verdict —
   *implement* / *route elsewhere* / *negative space*.
4. **Command-surface design** at spec-sketch level (flags + planned requests + risk
   class), not code.
5. **Negative space with evidence** (see below).
6. **Out-of-scope with reasons** — YAGNI as a recorded decision, not an omission.
7. **Probe-pending table** (see below).
8. **Implementation plan**: an ordered train of independently-landable steps with
   file-level touch points and a tests-per-verb expectation.
9. **Design decisions** with reasoning — the PRD is a lab notebook, not a spec dump.

## Mining the official docs

The docs repo (for large APIs, usually a public GitHub repo behind the docs site) beats
the rendered site: it's greppable, listable, and diffable.

- **Enumerate before you claim**: list the full API directory tree first. "No file
  matching X exists in v1.0 or beta" is *evidence* of negative space; "I don't remember
  X" is not.
- **Fetch the permission includes**, not just the op page: least-privileged *delegated*
  scopes usually live in per-operation include files the page transcludes. Get the exact
  string.
- **Read for traps, not just shapes.** The valuable findings are the constraints a naive
  implementation violates: a filter parameter that is *silently ignored* unless the same
  property also appears in the sort parameter; a list endpoint whose content fields are
  documented as "always null" (fetch each item's bytes separately); a delete that is
  soft-only; a member-remove keyed by the *membership id, not the user id*;
  per-resource throttling far stricter than the global limit, which shapes batching
  strategy. Encode traps in the request
  builder and its tests — documenting them only in the skill is not enough.
- **Expect the docs to be wrong sometimes.** One API's op pages still carried a metered-
  billing error table while its own concepts page declared metering ended months
  earlier; a "beta" label in a third-party summary turned out to be GA. Docs research
  *corrects* audits and training data — cite everything so conflicts are visible, state
  contradictions verbatim, and resolve them by probe.

## Inventorying the human client

The docs tell you what the API can do; the client tells you what users actually do and
what the vendor considers the home screen. Sources, best first:

1. **Open-source clients** of the same API — even third-party Electron *wrappers* of the
   web app are gold: their selectors and menu wiring enumerate the real feature surface
   (one exemplar mapped a wrapper's CSS selectors row-by-row to the API calls behind them).
2. **The human maintainer's 15-minute pass** — open the real app, note the left nav,
   right-click menus, and anything used daily that your table lacks. Only a human can do
   this; give them a checklist of your specific uncertainties.
3. **Vendor support docs / public screenshots** — cover most UI questions without
   touching minified bundles.
4. **Skip reading obfuscated web-app bundles** — yield per token is terrible.

Every inventory row gets a verdict. "Route elsewhere" is a real verdict (search belongs
to the search command, not five per-service wrappers); so is negative space.

## Negative space is a deliverable

"This feature has no API" — with evidence — is a shippable research outcome. It stops
agents from hunting for nonexistent endpoints, stops future implementers from re-deriving
the absence, and turns into skill gotchas ("this surface has no threads — quote the earlier
message instead"). Record: the claim, the evidence (tree listing, explicit doc statement),
and the agent-facing workaround. The CLI can *enforce* negative space kindly: a flag
that's impossible on one address exits with validation and a use-instead pointer, never
a confused upstream 404.

## The probe-pending table

Live probes (hitting the real API with real credentials) split into two kinds — keep
them separate because only one blocks anything:

| Kind | Examples | Answerable by | Blocks implementation? |
|---|---|---|---|
| **Wire correctness** | does this `$filter` behave; does this payload shape work; is this endpoint real | *any* real token, any tenant | No — docs-cited implementation proceeds; probes validate before "done" |
| **Deployment-specific** | is scope X consented on the default app in tenant Y; is metered billing enabled; admin policy switches | only the target tenant | Never — a failed probe becomes a documented known-gap, not a code branch |

Table format: `| # | question | exact command to run | expected-if-yes | fallback-if-no |`.
The table is the maintainer's live-test checklist. Rules: never present an unprobed
assumption as a verdict; never gate or hide functionality because consent *might* be
missing (declared scopes are metadata; denial is a runtime typed error with
identity-aware remediation).

## The maturity scorecard

A service surface is *mature* when it passes all fifteen (derived from the exemplar
PRDs; use as the audit rubric and the definition of done):

1. Research-first PRD with cited API reality
2. Human-app parity inventory with verdicts
3. Negative space documented with evidence
4. One-batched-call home view (the view mints every ID the next command needs)
5. Virtual-view helpers for the client's smart views (each revealing its encoding)
6. Raw query-language passthrough with a confirmed cheat sheet
7. Full CRUD floor (helpers are never a ceiling; niche fields via `--json` passthrough)
8. Timezone/local-date correctness with round-trip invariants
9. Beta/preview endpoints contained and labeled, degradation defined
10. Write-safety ladder by blast radius (gates, plans, counts)
11. Probe table maintained; failures documented as known-gaps
12. Skill page as router (never an API mirror), with per-command scope table
13. Token-budget-shaped output (projection, hydration, `--out` receipts)
14. Wire-contract test per verb (request asserted, gates, dry-run-zero-calls)
15. Registration hygiene (command tree, docs, changelog, skill copies in sync)

## Working the plan

Execute the PRD as its ordered train — each step independently landable, wire-tested,
and gated through the full verify suite before the next. If agents implement the steps:
give each a file allowlist, the PRD section as its spec, the pilot feature as its
template, and finish the train with an adversarial self-review step that diffs the
result against the PRD before integration.
