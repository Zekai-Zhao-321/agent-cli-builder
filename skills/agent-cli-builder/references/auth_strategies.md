# Auth Strategies

Auth has many legitimate flavors. Pick the one that fits where your CLI runs in production, then add 1–2 fallbacks for the other modes. There's no universal best — `gh` chose OAuth+device-code for SaaS portability; internal corp CLIs ride Kerberos because AD is already deployed; cloud-platform CLIs ride the SDK chain. Pick to match your environment, not abstract neatness.

## The menu

- **OS / SSO passthrough** — Kerberos SPNEGO (Windows AD, Linux kinit), AAD/Okta token cache, macOS Keychain. The CLI inherits the user's existing OS-level identity. No `<cli> auth login` needed. **Dominant in enterprise/corporate environments.**
- **Cloud SDK chain** — `boto3.Session()`, `google.auth.default()`, `DefaultAzureCredential`. Walks env vars → instance metadata → CLI cache → … The right default for any CLI wrapping a cloud platform.
- **Personal access tokens (PAT)** — user pastes once, CLI stores. Simple, agent-friendly, the dominant SaaS pattern. `gh auth login --with-token` is the canonical implementation. Pair with **pipe-to-auth-login** (`echo "$KEY" | mycli auth login`) so an agent can install a token from an environment variable without it appearing in shell history or `ps`. Prefer this over `mycli auth login --token <KEY>` for the same reason.
- **OAuth with device code** — `gh auth login` style. User completes a one-time device flow (browser on any machine they have); refresh tokens persist. The browser is human-only and one-time; once done, the agent doesn't see it.
- **Service-account file / env var** — JSON file at `$MYCLI_CREDENTIALS_FILE`, or inline token in `$MYCLI_TOKEN`. CI workhorse. Pair with one of the above for non-CI use.
- **Workload identity** — IAM role from instance metadata (EC2, ECS), K8s service-account token, AKS managed identity, GCE service account. The CLI gets auth for free when it runs inside a managed cloud workload. For federation-style flows, prefer `$MYCLI_IDENTITY_TOKEN_FILE` (read JWT from a file) over `$MYCLI_IDENTITY_TOKEN` (inline in env) — the file path doesn't leak secrets via `ps` or shell history.

Most production CLIs combine 2–3 of these. The credential resolver tries them in priority order and uses the first that's available.

## Multi-tier credential precedence

When multiple auth sources coexist (and they will — the developer has an env var, a profile, and a federation rule all configured simultaneously), the CLI needs an explicit, documented precedence chain. A well-designed one looks like:

1. **Explicit flag / env var** (`--api-key`, `$MYCLI_TOKEN`) — highest, because the user specifically asked for it this invocation.
2. **Named profile** (`--profile <name>`, `$MYCLI_PROFILE`) — explicit selection of a stored identity.
3. **Federation / workload identity** — env-var-configured but not flag-passed; lower than an explicitly-named profile because a named profile is a deliberate choice, while federation env vars may be ambient from the platform.
4. **Implicit profile** (whatever `active_config` or `"default"` resolves to) — lowest tier, because it "just happened to be lying around" rather than being explicitly chosen.

Two important implementation details:

**One-shot multi-source warning.** When more than one source is configured simultaneously, emit a single stderr notice naming each source and the precedence winner — no secret values printed, just the source names (e.g. `"Note: multiple auth sources configured (--api-key, active profile); using --api-key per precedence. Run 'mycli auth status' for details."`). Use `sync.Once` or equivalent so the warning fires once per CLI invocation, not once per API call.

**Credentials-file existence check for profiles.** If your CLI's logout (`mycli auth logout`) deletes the credentials file but preserves the profile config (so settings like `workspace_id` / `base_url` survive a re-login), the credential resolver must check whether the credentials file actually exists before counting that profile as a valid source. Without this check, a stale profile entry blocks fall-through to federation or other lower-tier sources.

## Profiles as a domain-determined choice

Some CLIs benefit from a full profile system (`mycli profile activate/list/get/set` + `--profile <name>` global flag). The pattern wins when:

- The same agent shows up across sessions with a stable role or identity (e.g. always using the same avatar, voice, or workspace).
- Per-invocation flag burden is high without a profile (8+ flags that rarely change).
- Multiple distinct identities coexist on one machine (personal vs CI vs team contexts).

When it doesn't win: simple CLIs where auth is the only thing that persists (env var + credentials file is enough), or CLIs where the agent never reuses configuration across sessions. Not every CLI needs profiles — this is a domain-determined choice, like granularity.

If you do ship profiles, surface the list of available profile names in `auth status` and (if you ship a top-level `agent-context`) in that schema, so the agent discovers available identities without parsing config files.

## The single constraint

**No browser flows in the agent path.** OAuth web redirects, SSO sign-in pages, and `xdg-open` device flows don't work in agent harnesses (no browser, no display). That's the entire hard rule.

Everything else is fine — agents read credential files, refresh Kerberos tickets, run `aws sso login --no-browser`, compose auth chains, write helper scripts. They write code; design like it.

If a flow needs a browser, gate it to humans: ship a `<cli> auth login` command that's documented "human only", and make sure your CLI also has a non-browser path (PAT, env var, file) that agents use afterward. The browser part runs once per machine. The agent only sees the persisted state.

## SSO passthrough is underrated

If your CLI lives inside a corporate environment with AD / Kerberos / AAD / Okta already deployed, **just use it**. No `<cli> auth login`, no separate token store, no sync between credential systems.

```python
# Python — pyspnego/SSPI on Windows, GSSAPI on Linux.
import httpx
from requests_kerberos import HTTPKerberosAuth, OPTIONAL
resp = httpx.get(
    "https://api.corp.example.com/v1/widgets",
    auth=HTTPKerberosAuth(mutual_authentication=OPTIONAL),
)
```

The user runs `kinit user@REALM` once (or just signs into Windows on a domain-joined machine); the OS ticket cache holds the TGT; the CLI reads from there. The agent doesn't manage credentials at all. When the ticket expires (~10 h), the CLI returns `AUTH_ERROR` with `Run \`kinit user@REALM\`` — a shell command the agent or human can run, no browser.

This pattern looks invisible from the agent's viewpoint. Every internal Big-Co CLI that does this appears as "no auth setup needed" because there's nothing to wire up.

## What good auth-failure UX looks like

Concrete shell commands in `error.suggestions[]`, not vague advice:

```json
{"error": {
  "code": "AUTH_ERROR",
  "exit_code": 3,
  "message": "Kerberos ticket expired or missing.",
  "suggestions": [
    "Run `kinit user@REALM` to refresh your Kerberos ticket.",
    "Run `klist` to inspect the current ticket."
  ]
}}
```

vs.

```json
{"suggestions": ["Log in again."]}
```

The first lets the agent recover without a turn. The second wastes context.

For browser-required steps, label them clearly so the agent surfaces and stops instead of trying:

```json
{"suggestions": [
  "Run `gh auth login` (human only — opens a browser).",
  "Or set `GH_TOKEN=…` if running in CI."
]}
```

## Split-flow device code (turn-aware login)

Device-code auth needs one more refinement for agents: the harness is turn-based, and a
command that prints the verification URL *and then blocks polling for completion* means
the user never sees the URL (many harnesses don't stream intermediate output). The
production pattern (pioneered by lark-cli, validated since):

1. `cli auth login --no-wait` → returns `{verification_url, device_code}` immediately.
2. The agent sends the URL to the user **as its final message of the turn** and stops.
3. Next turn (user says "done"), the *agent* runs `cli auth login --device-code <code>`
   to complete the poll. Codes are single-use: never cached across sessions.

Also expose `auth check <capability>` as a predicate (exit-code answer, clean streams)
so scripts can branch without parsing.

## Identity is a first-class dimension

When the CLI can act as more than one principal — user vs app/bot tokens, multiple
profiles, multiple tenants — identity confusion becomes the #1 empty-result bug ("why is
my calendar empty?" → the token was app-only and can't see `/me`). Production rules:

- **Echo the acting identity in every envelope** (`metadata.identity: {type, principal}`),
  success *and* error. The skill's first diagnostic for empty results: check identity.
- **Permission remediation is identity-aware**: a delegated token lacking a scope →
  "re-login with the scope"; an app identity → "grant it in the admin console" (with the
  URL when the API provides one). Same 403, opposite fixes.
- **Deployment generality**: declared scopes are metadata (docs, previews, skill tables)
  — never gates. No code branches on tenant or client id; nothing is hidden because
  consent *might* be missing; denial surfaces at call time as a typed
  `authorization` error. Tenant-specific facts ("scope X isn't consented on the default
  app in tenant Y") live in skill gotchas as default-profile notes.
- If misuse across identities is a real risk, offer a *user-controlled* strict mode that
  pins the CLI to one identity — mechanical, opt-in, never inferred.

## `auth status` is your debugger

Ship `<cli> auth status` returning `{principal, expires_at, scopes, source}`. The **`source` field** — which auth method actually won — is the most useful field for debugging. `kerberos_sspi` vs `credentials_file` vs `environment` vs `workload_identity` answers half the auth questions you'll ever get.

## HTTP status → exit code

For REST-backed CLIs, map HTTP status to the exit-code taxonomy at the HTTP-client boundary. The canonical mapping table lives in [output_contract.md](output_contract.md) ("HTTP status → exit code") — copy it from there, do not re-derive. The bundled clients (`http.py` / `http.rs`) implement it.

The relevant detail for *auth specifically*: `401` and `403` both map to exit code 3 (`AUTH`). Forward the upstream `error.message` and `error.suggestions[]` from the response body when present — most decent APIs return both, and "expired Kerberos ticket — run kinit" is dramatically better recovery context than "401 Unauthorized".

## Secret masking

One masking function, applied to all verbose/debug output:

```python
import re
_PATTERNS = [
    re.compile(r"(Bearer\s+)([A-Za-z0-9._\-]+)"),
    re.compile(r"(\"token\"\s*:\s*\")([^\"]+)(\")"),
    re.compile(r"(api[_-]?key=)([^&\s]+)"),
]

def mask(text: str) -> str:
    for pat in _PATTERNS:
        text = pat.sub(lambda m: m.group(1) + "***" + (m.group(3) if m.lastindex == 3 else ""), text)
    return text
```

Apply to every `--verbose` log line, every error message that quotes a request, and every cached response.

## Common mistakes

- Browser-only auth, no PAT/device-code/token-paste fallback. Bottlenecks every agent invocation on a human at a workstation.
- Auth prompts inside command flows (`mycli widgets create` pops a login). Auth completes *before* commands run; missing creds mean exit 3 plus structured suggestions, not a blocking prompt.
- Generic "log in again" suggestions. Name the shell command (`kinit user@REALM`).
- Treating agents as incapable of running `kinit` / `aws sso login --no-browser` / `gcloud auth print-access-token`. They can; they just can't open a browser.
- Hard-coded `TOKEN` env var name. Namespace it: `MYCLI_TOKEN`.
- A shadow auth path you forgot to document. Every credential source must appear in `auth status.source`.
- Codex strips `*TOKEN*` env vars by default (`codex-rs/core/src/exec_env.rs:65–71`). Tell users in your shipped `SKILL.md`; they fix once in `~/.codex/config.toml` with `[shell_environment_policy] include_only = ["MYCLI_*"]`.
- Logging the raw request body in `--verbose`. Mask first.
