# InfraOps MCP Server

Multi-provider MCP server for infrastructure operations (v3.3.0). TypeScript, Node.js 18+, stdio transport.

## Quick Reference

- **Build:** `npm run build` (tsc → dist/, then esbuild writes the self-contained change-window CLI to `dist/bundle/change-mgr-cli.js`)
- **Dev:** `npm run dev` (tsx watch)
- **Entry:** `src/index.ts` → `dist/index.js`
- **Tests:** `npx vitest run` (test files in `tests/`)
- **Test watch:** `npm run test:watch` (vitest watch mode)
- **Clean:** `npm run clean` (removes `dist/`)
- **Run:** use `./start.sh` for full env var initialization (fetches secrets from BWS); use `node dist/index.js` only for standalone debugging where providers without env vars stay disabled.

## Architecture

```
src/
├── index.ts              # Server init, conditional provider registration
├── constants.ts          # CHARACTER_LIMIT (25K), DEFAULT_LIMIT, REQUEST_TIMEOUT
├── types.ts              # Coolify API response interfaces + CoolifyPrivateKey
├── schemas/common.ts     # Shared Zod schemas (UUID, pagination, response format, CoolifyInstance)
├── services/             # API clients (one per provider)
│   ├── coolify-client.ts # Multi-instance support (prod/dev)
│   ├── github-client.ts  # GitHub REST API (deploy keys, repos)
│   ├── hetzner-client.ts
│   ├── cloudflare-client.ts
│   ├── namecheap-client.ts
│   ├── porkbun-catalog.ts # Reviewed classification of the pinned Porkbun MCP's tools
│   ├── porkbun-gateway.ts # Lazy child-process client for the Porkbun MCP server
│   ├── supabase-client.ts
│   ├── ssh-client.ts     # SSH backend (prod — Hetzner)
│   ├── orb-client.ts     # OrbStack `orb run` backend (dev — local)
│   └── vps-dispatch.ts   # Routes vps_* ops to ssh/orb based on instance
└── tools/                # Tool registration modules (registerXxxTools functions)
    ├── projects.ts, applications.ts, private-keys.ts,
    │   deployments.ts, env-vars.ts, databases.ts,
    │   servers.ts, services.ts, control.ts, diagnostics.ts,
    │   storages.ts, scheduled-tasks.ts, database-backups.ts,
    │   github-apps.ts, docs.ts                            # Coolify (~86 tools)
    ├── github.ts                                         # GitHub (4 tools)
    ├── hetzner-servers.ts, hetzner-networking.ts          # Hetzner (26 tools)
    ├── vps.ts                                             # VPS SSH (7 tools)
    ├── namecheap-domains.ts, namecheap-dns.ts             # Namecheap (19 tools)
    ├── porkbun.ts                                         # Porkbun gateway (3 tools)
    ├── cloudflare-dns.ts, cloudflare-pages.ts,
    │   cloudflare-workers.ts, cloudflare-r2.ts,
    │   cloudflare-tunnels.ts, cloudflare-security.ts      # Cloudflare (44 tools)
    └── supabase-projects.ts, supabase-database.ts,
        supabase-functions.ts, supabase-config.ts          # Supabase (28 tools)
```

**~217 tools total** across 8 providers. (`src/utils/` holds the shared `response`/`summaries`/`masking` helpers used by the Coolify read tools.)

See [RUNBOOK.md](./RUNBOOK.md) for provider configuration details (env vars, BWS secret IDs, `.claude.json` wiring, troubleshooting).

## This repo runs from the local checkout — keep `main` current

There is **no remote deploy**: Claude Code launches this MCP as a subprocess from
*this working checkout* via `start.sh` → `node dist/index.js`. So a stale local
`main` (or a stale `dist/`) means **every build agent on this machine is using
out-of-date infra tooling**. The `SessionStart` hook
(`.claude/hooks/session-sync.sh`) fast-forwards `main` at session start *only when
safe* (on `main`, clean, behind origin); otherwise it just notifies. It never
switches branches, deletes, or blocks startup.

**The full chain to make a code change live: PR → merge → `git sync` → (if
`package-lock.json` changed and the sync happened outside a session start, a one-time
manual `npm ci`) → `/mcp reconnect infraops`.** You do **not** need a local `npm run build`: `dist/` is
tracked and the CI `Build` workflow fails any PR whose committed `dist/` does not
match a fresh build (`git status --porcelain dist/`), so a merged `main` always
carries current compiled output — `git sync` brings it down via git (the session-sync hook also runs
`npm ci` when a fast-forward changes `package-lock.json`, so the pinned Porkbun
package is installed). The one
remaining step is reloading the runtime: the MCP runs as a subprocess
(`start.sh` → `node dist/index.js`) launched at session start, so a session that
was already open is still executing the OLD `dist/`. Re-spawn it in place with
`/mcp reconnect infraops` (lighter than a full session restart); the session-sync
hook emits this reminder automatically when a fast-forward changed `dist/` or `package-lock.json`.
`npm ci` deletes and reinstalls `node_modules`, so an infraops started from this checkout
while it runs (another session starting, or a reconnect) can fail to import its
dependencies; once the install finishes, `/mcp reconnect infraops` recovers it.

## Provider agent — escalation when the MCP isn't enough

`bin/provider-agent` exposes this repo as a gated, stateful agent a consumer build
agent can call when it needs a capability the infraops MCP does **not yet expose**
(a missing tool, schema, or provider client). The provider agent may add/extend
tools and verify with `npm run build` + `npx vitest run`, but must **not** run them
against live infrastructure — see `provider-agent-brief.md` for the exact gate. Its
edits land on a `provider-agent/<session>` review branch for you to review/merge.

## Providers

| Provider | Prefix | Always On | Env Vars Required |
|----------|--------|-----------|-------------------|
| Coolify | `coolify_` | Yes | `COOLIFY_PROD_BASE_URL`, `COOLIFY_PROD_API_TOKEN` (or legacy `COOLIFY_BASE_URL`/`COOLIFY_API_TOKEN`) |
| VPS | `vps_` | Yes | None for prod (defaults to 40.160.102.182 via SSH). Dev uses `orb run` — no env vars needed beyond optional `VPS_DEV_ORB_MACHINE` (default `local-dev-ops-vm`). |
| GitHub | `github_` | No | `GITHUB_TOKEN` |
| Hetzner | `hetzner_` | No | `HETZNER_API_TOKEN` |
| Namecheap | `namecheap_` | No | `NAMECHEAP_API_USER`, `NAMECHEAP_API_KEY`, `NAMECHEAP_PROXY_TOKEN` |
| Porkbun | `porkbun_` | No | `PORKBUN_API_KEY`, `PORKBUN_SECRET_API_KEY` (optional `PORKBUN_TOOL_GROUPS`) |
| Cloudflare | `cloudflare_` | No | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |
| Supabase | `supabase_` | No | `SUPABASE_ACCESS_TOKEN` |

Optional providers only register their tools when their env vars are set.

### Coolify Multi-Instance

All Coolify tools accept an `instance` parameter (`"prod"` or `"dev"`). **Read tools default to `"prod"`; mutating tools require it explicitly** (see the invariant below — a bare write can no longer silently hit prod).

- **Prod**: `COOLIFY_PROD_BASE_URL` + `COOLIFY_PROD_API_TOKEN` (falls back to `COOLIFY_BASE_URL`/`COOLIFY_API_TOKEN`)
- **Dev**: `COOLIFY_DEV_BASE_URL` + `COOLIFY_DEV_API_TOKEN` (optional — local OrbStack VM at `http://192.168.139.217:8000`, a.k.a. `coolify-dev.local`)

#### Coolify: which tool when (three overlapping paths, intentional)

There are **three** MCP paths to Coolify, by design (redundancy/resilience — if one breaks, the other works):

| Path | Instance selection | Use for |
|------|--------------------|---------|
| `infraops` `coolify_*` | `instance` **parameter** | Anything needing infraops' extras: cross-provider work, BWS-sourced secrets, the security-drift subsystem, compose helpers (`set_compose_config`, `reset_labels`), `audit_standards`. |
| `coolify-1` MCP | **server identity = prod** | Pure prod Coolify work where you want the instance baked in (can't misroute). Tracks upstream `@masonator/coolify-mcp`; has `search_docs`. |
| `coolify-dev` MCP | **server identity = dev** | Pure dev/OrbStack Coolify work; physically cannot touch prod. |

Key safety difference: in `infraops` the target is a *parameter* (so mutations now require it explicitly), whereas the standalone `coolify-1`/`coolify-dev` encode the instance in the *server identity* (impossible to misroute). For a dev app like FacelessTT, `infraops coolify_deploy({uuid, instance: "dev"})` and `coolify-dev deploy` reach the **same** OrbStack instance.

#### Ported capabilities (parity with the standalone MCP)

These were ported from `@masonator/coolify-mcp` so agents can stay on the single audited `infraops` path:
- **Database backups** (`coolify_{list,get}_database_backups`, `coolify_{list,get}_backup_executions`, `coolify_{create,update,delete}_database_backup`, `coolify_delete_backup_execution`) — `/databases/{uuid}/backups`.
- **Deployment cancel** (`coolify_cancel_deployment`) — `POST /deployments/{uuid}/cancel`.
- **Cross-app bulk env** (`coolify_bulk_set_app_env`) — sets ONE key/value across many app UUIDs (vs `coolify_bulk_create_app_envs` = many keys, one app); returns a per-app succeeded/failed summary.
- **GitHub-App management** (`coolify_{list,get,create,update,delete}_github_app`, `coolify_list_github_app_repos`, `coolify_list_github_app_branches`) — Coolify's `/github-apps` resource, distinct from the `github_*` deploy-key provider.
- **`coolify_search_docs`** — BM25 search over the official Coolify docs (lazy-cached fetch of `llms-full.txt`). **Instance-agnostic — takes no `instance` parameter.**

#### Read-tool response conventions (token hygiene)

- **`summary` (default `true`)** on `coolify_list_{applications,databases,services,servers,projects}` and `coolify_overview` returns a compact projection (essential fields only). Pass `summary: false` for full objects. This replaces the old behavior where lists were stringified in full and could flood context (`list_applications` once returned 185K chars). Projections live in `src/utils/summaries.ts`.
- **`reveal` (default `false`)** on `coolify_list_applications` / `coolify_get_application` / `coolify_get_service`: webhook HMAC secrets (`manual_webhook_secret_*`) and `http_basic_auth_password` are masked unless `reveal: true` (`src/utils/masking.ts`). `null` is preserved (= "no secret set"). Env-var `value`/`real_value` masking is unchanged (env-vars.ts).
- **`jsonResponse` (`src/utils/response.ts`)** is serialize-only; truncation (25K via `truncateToLimit`) and secret redaction are applied centrally by the `installRedaction` wrapper (`src/utils/register-sanitized.ts`) after serialization, so a secret is never split across a truncation boundary.

### VPS Multi-Instance

All `vps_*` tools (`vps_exec`, `vps_health`, `vps_read_file`, `vps_write_file`, `vps_docker_ps`, `vps_docker_logs`, `vps_docker_stats`) accept the same `instance` parameter and MUST be kept in sync with the Coolify instance when debugging Coolify-managed containers. Omitting `instance` defaults to `"prod"` so existing callers keep working.

- **Prod** (`instance: "prod"`): SSH into the OVHcloud VPS at `VPS_HOST` (default `40.160.102.182`) as `VPS_USER` (default `root`), key from `VPS_SSH_KEY_PATH` (default `~/.ssh/hetzner_ed25519`). Unchanged from pre-v3.3.0 behavior.
- **Dev** (`instance: "dev"`): `orb run -m $VPS_DEV_ORB_MACHINE bash -c <cmd>` against an OrbStack Linux machine. The optional `VPS_DEV_ORB_MACHINE` env var selects the OrbStack machine name and defaults to `"local-dev-ops-vm"` (see `src/services/orb-client.ts`); the machine is routable at `192.168.139.217`. Runs as `devon`, so the docker-specific tools automatically prefix `sudo docker` — callers of `vps_exec` must add `sudo` themselves for raw docker commands.

**Why this exists:** prior to v3.3.0 the `vps_*` tools silently ignored any instance intent and always hit Hetzner prod, so pairing `coolify_list_applications({instance: "dev"})` with `vps_exec(...)` misrouted and returned phantom "container not found" results. See the routing dispatcher in `src/services/vps-dispatch.ts`.

### Porkbun gateway

Porkbun is reached through three tools (`porkbun_list_tools`, `porkbun_read`, `porkbun_write`) that forward to Porkbun's official `@porkbunllc/mcp-server`, run as a child process. The child starts lazily on the first Porkbun call, never at infraops startup, and receives only the two Porkbun keys. The package is pinned to an exact version in `package.json`; `porkbun-catalog.ts` classifies every tool it serves (a test fails on any unclassified tool). Upgrading the pin is a PR that also updates the catalog. Purchase, top-up, sandbox, and API-key-request tools are denied. See RUNBOOK.md for secrets and troubleshooting.

### Private Repo Deployment Workflow

Full end-to-end workflow for deploying a private repo:

1. `coolify_create_private_key` → generates Ed25519 key pair, stores in Coolify, returns public key
2. `github_add_deploy_key` → adds public key to GitHub repo (read-only)
3. `coolify_create_application_deploykey` → creates app linked to the private key
4. `coolify_set_compose_config` → (for compose apps) sets domains, compose location, clears labels
5. `coolify_deploy` → triggers deployment

### Compose App Configuration

For `dockercompose` build pack apps:
- **Do NOT use `domains`** on the application — use `docker_compose_domains` instead
- `coolify_set_compose_config` sets `docker_compose_domains`, `docker_compose_location`, and clears `custom_labels` in one call
- `coolify_reset_labels` clears stale Traefik labels after domain changes

## Patterns

- Tools use `server.registerTool()` with Zod input schemas
- Each tool file exports a `registerXxxTools(server: McpServer)` function
- Clients handle HTTP requests + error formatting; tools handle schema + response shaping
- Response character limit of 25K to avoid flooding LLM context
- Namecheap uses a proxy service (`namecheap-proxy`) for IP whitelisting — not direct API
- Coolify client functions accept an optional `instance` parameter as the last argument
- SSH key generation uses `ssh2.utils.generateKeyPairSync('ed25519')` — zero additional deps
- **Central secret redaction:** `installRedaction(server)` (`src/utils/register-sanitized.ts`) patches `registerTool` once so EVERY tool response is redacted by default (`src/utils/redaction.ts`: secret field-names + value-shapes — PEM keys, JWTs, token prefixes, BWS access tokens, connection-string passwords). Redaction precedes truncation (`jsonResponse` is serialize-only; the wrapper truncates). Opt out per-call with `reveal: true` (audited via high-power-audit-log); pure value-read tools (`vps_read_file`, `vps_exec`, `vps_docker_logs`, `cloudflare_get_kv_value`, `cloudflare_query_d1`, `namecheap_domains_get_contacts`) are in `ALWAYS_BYPASS`. Kill switch: `INFRAOPS_DISABLE_REDACTION=1`. Existing `masking.ts`/`env-vars.ts`/`private-keys.ts` masks stay as defense-in-depth.

## Adding a New Provider

1. Create `src/services/<provider>-client.ts` with `isXxxConfigured()` export
2. Create `src/tools/<provider>-<feature>.ts` with `registerXxx(server)` export
3. Import and conditionally register in `src/index.ts`
4. Prefix all tool names with `<provider>_` to avoid collisions

## Known Non-obvious Invariants

**Mutating `coolify_*` tools require an explicit `instance`; reads default to `prod`**
The `instance` selector is split across two shared schemas in `src/schemas/common.ts`: read tools use `CoolifyInstanceSchema` (`.default("prod")`), while every mutating tool uses `CoolifyInstanceRequiredSchema` (no default). Classification follows each tool's `readOnlyHint` annotation — `readOnlyHint: false` ⇒ required. A bare mutating call (e.g. `coolify_deploy({uuid})` with no `instance`) is now **rejected at the Zod tool boundary**, by design: it used to silently default to prod (Hetzner) and could deploy a dev app to the wrong place. Reads keep the convenience default because a misrouted read is harmless. When adding a new mutating tool, wire its `instance` field to `CoolifyInstanceRequiredSchema`, not `CoolifyInstanceSchema` (guarded by `tests/instance-schema.test.ts`). Note: this only affects the MCP tool boundary — internal callers (e.g. `src/security-drift/*`) invoke the `coolifyGet/Post/...` client helpers directly with an explicit instance arg and are unaffected.

**Service vs. Application env var endpoints are different**
Coolify has two distinct resource types with separate env var APIs:
- *Application* (single-container, Flavor A/B): `/applications/{uuid}/envs` — use `coolify_*_app_env` tools
- *Service* (docker-compose multi-container, Flavor C): `/services/{uuid}/envs` — use `coolify_*_service_env` tools

Calling `coolify_create_app_env` with a service UUID fails with a validation error. Always check which resource type a UUID belongs to before writing env vars.

**Service writes require base64-encoded `docker_compose_raw`**
`POST /services` and `PATCH /services/{uuid}` reject raw YAML. `coolify_create_service` and `coolify_update_service` take plain YAML and encode it with `Buffer.from(yaml, "utf8").toString("base64")` before sending. The GET endpoints return raw YAML. `POST /services` also returns 422 when both `type` and `docker_compose_raw` are sent, so `coolify_create_service` takes exactly one.

**`coolify_list_deployments` uses a non-obvious endpoint path**
The deployment history endpoint is `/deployments/applications/{app_uuid}` (not `/applications/{uuid}/deployments`). Response is `{ count, deployments: [] }`, not a raw array.

**`dist/` is tracked in git — every `src/` change must rebuild AND commit `dist/`, or the runtime stays stale**
This repo commits its compiled output: `dist/` is NOT gitignored, because the MCP server (`dist/index.js`) and the headless drift/change-manager CLIs (`dist/cli/*.js`) run from it, not from `src/`. Vitest transpiles `src/` directly, so **a green test suite does NOT prove `dist/` is current** — you can change `src/`, pass all tests, commit, and ship a stale `dist/` whose runtime behavior lacks your change. Always `npm run build` and `git add dist/` in the same commit as the `src/` change (or a follow-up build commit). Symptom that bit us once: control-plane taxonomy routing worked in tests but the committed `dist/security-drift/taxonomy.js` still had the old classifier. When reviewing a PR that edits `src/`, confirm the matching `dist/` files are in the diff.

## Security-Drift Subsystem (`src/security-drift/`)

Feeds the security detector into the daily 3am drift job + the change-manager
approval pipeline. The detector itself is **repo-managed in `~/Projects/security-standards`** (detect lane) (`security-standards/scripts/security-scan.sh`,
plus the skills/hooks linter `security-standards/scripts/skills-security-scan.sh`) and deployed to
`~/.claude/bin/` by `security-standards/scripts/install-security-scan-launchd.sh` — which also installs the
standalone weekly `com.devon.security-scan` LaunchAgent (Mon 09:00, logs-only). The runtime
resolves the scanner at `~/.claude/bin/security-scan.sh` (`paths.ts`, env-overridable via
`SECURITY_SCAN_PATH`). CLI entry: `dist/cli/security-drift-cli.js run` (chained into
`scripts/drift-audit.sh`). Modules: `scan-parser` → `taxonomy` (classify, deny-by-default)
→ `baseline` (0600-validated accepted baseline + diff) → `autofix` (guarded chmod) →
`emit` (CM escalations) → `notify` (alert-hub urgent) → `runner`
(orchestrator). `security-scan.sh` includes Check 13: control-plane git drift (`~/.claude`
tracked-file tamper-evidence) — critical-set changes escalate URGENT; `settings.local.json`
churn is dropped by `taxonomy.ts`. Nothing applies an approved security item: its plan is a manual
checklist. Shared file locations live in `paths.ts`. See `~/docs/security-audit/security-drift-taxonomy.md`
for the authoritative tier rules.

### Credential-rotation lane (WS-0.7)

`cred-findings` reports which credential rotations are due; the orchestrator's rotation proposer
raises them and its rotation service (SDS) executes them
(spec: `~/docs/software-delivery-system/2026-07-02-ws07-credential-rotation-spec.md`):

- **Registry:** per-repo `.cred-consumers.toml` (this repo's covers the machine/ops-scope
  creds) maps each managed credential → its consumers (BWS secret, Keychain item, Coolify
  env, GH Actions secret). Files are listed in `~/.config/infra-drift/cred-consumers.list`
  (deny-by-default: unlisted ⇒ unmanaged). Parsed by `cred-consumers.ts` (strict-subset
  TOML parser, deliberately dependency-free).
- **Detect:** `cred-rotation.ts` emits `cred.exposure-rotate` (FAIL, one-shot until the
  exposure is recorded resolved in the 0600 `cred-rotation-state.json`),
  `cred.rotation-age` (WARN past per-class max age; infra-brain rules #1031/#1032) and
  `cred.rotation-requested` (WARN, same NORMAL tier and plan as rotation-age) from the
  date in a registry entry's `rotate_requested = "YYYY-MM-DD"` (UTC; a future date waits)
  until a rotation is recorded on or after it — state `lastRotated`, else registry
  `last_rotated`; `created` does not count. A `rotate_requested` that is not a quoted
  real date is contained to its credential as `cred.invalid-rotate-requested` (WARN);
  every other credential still loads (it is the only key whose bad value does not fail
  the whole registry). An open exposure supersedes age and request. A
  `revoke-no-replacement` credential is recorded revoked only when one of its registry
  exposures was resolved with a `ts` equal to its `lastRotated`; it then raises neither, and a
  `lastRotated` from an ordinary rotation before a re-classification still ages. The registry holds
  no such row now, and nothing writes that pair any more. `credFindings` serves `cred-findings`.
  The 3am run reads no rotation state: `credScan` merges only `registryFindings` via
  `extraFindings` (`cred.invalid-rotate-requested` and `cred.unknown-class`, the latter even for a
  credential with an exposure, plus `cred.registry-error` when the list or a registry file it
  names can't be read), and raises none of the three rotation triggers for any credential
  (ADR-0059 amendment 12). Classifications are pre-built per credential and routed through
  `taxonomy.ts`'s `cred.*` branch (no plan ⇒ URGENT manual, never guessed). Every
  classification is a manual checklist; a credential flagged `rotated_by_sds` gets none.
- **Execute:** the orchestrator's rotation service, for a credential marked `rotated_by_sds`
  (its `docs/operations/rotation-executor.md`). This repo executes nothing. An unflagged row
  rotates by hand: Devon mints and revokes at the provider console, then runs `record-rotation`.
  The rotation proposer, not this scan, raises its due findings (ADR-0059 amendment 12 item 4).
  Orphan creds are closed via
  `security-drift-cli.js resolve-exposure --cred <id> --exposure <id>`.
- **Recording a finished rotation** (by hand, or an SDS rotation unit): after
  the new credential is verified, run
  `node dist/cli/security-drift-cli.js record-rotation --cred <id> --date <YYYY-MM-DD | now>`.
  It refuses an id absent from every listed `.cred-consumers.toml`, a
  `revoke-no-replacement` credential, and a date
  that is not a real `YYYY-MM-DD` (UTC midnight) or is in the future; `now` records the
  current instant. It writes `lastRotated` atomically (0600, fsync, tmp+rename) and
  prints old -> new.
  That clears `cred.rotation-age` and any `cred.rotation-requested` from `cred-findings`.
- **What is due, for the SDS:** `node dist/cli/security-drift-cli.js cred-findings [--now <ISO>]`
  prints the `cred.*` findings as JSON (`{"schema_version": 1, "findings": [...],
  "last_rotated": {...}}`), each finding as its check plus the values its detail embeds (`id`,
  `class`, and `exposure_id`/`exposure_date`, `rotate_requested` or `anchor`). `last_rotated` is
  each `rotated_by_sds` row's age anchor, due or not, or `null` for a row with no date. It is read-only. The orchestrator's rotation proposer
  (ADR-0054 amendment 1) reads it so that "due" is decided here and nowhere else; its
  `tests/fixtures/rotation_findings.json` pins the shape, so change both together. It exits
  non-zero, rather than reporting nothing due, when the registry list names no file or the
  rotation state file is missing.
- **Handover to the SDS:** `rotated_by_sds = true` on a registry entry (a boolean; anything else
  fails the registry) hands that credential's rotation to the orchestrator's proposer. The 3am
  scan builds no checklist for it; its registry findings still post. `cred-findings` reports
  `rotated_by_sds` on every finding; the proposer acts only on flagged credentials.
- **Never in the lane:** Coolify PG passwords (volume-recreate only), BWS machine tokens
  (console-only), brain MCP keys (claude.ai connector re-key — manual, paired reconfig).
- **Consumer mapping:** `scripts/cred-consumer-sweep.py` — fingerprint (sha256) hash-compare
  across Keychain/shell/config/BWS/Coolify surfaces; prints locations + hash prefixes only,
  never values. Its attestation date goes in `consumers_verified`.

### Known Non-obvious Invariants (security-drift)

**Security findings POST to the SAME `/api/sync` but with `source:"security"`; reconcile is source-scoped.**
`change-manager/app/reconcile.py` resolves any open item NOT present in the current sync.
Without source-scoping, a security sync would mark every Coolify *drift* item resolved (and
vice-versa). The runner therefore POSTs the FULL current non-auto finding set every run (not
the diff) so reconcile resolves cleared items correctly; the baseline/diff gates only the
immediate URGENT email.

**No executor applies an approved security item, so a security plan must never promise execution.**
Every non-auto remediation is `manual:`; only the auto-fix tier carries `exec:` (guarded chmod, run
in the 03:00 scan itself). The Coolify `run-window` excludes `source==="security"` and
`source==="rotation"`, so the Sonnet agent never receives either: a `rotation` item belongs to the
orchestrator's rotation service, and the agent would otherwise act on it as a change.

**Auto-fix is Node `O_NOFOLLOW` + `fchmod`-on-fd, not bash `chmod`.** The taxonomy's TOCTOU /
symlink / hardlink / owner guards require operating on the open fd (the inode), which bash's
path-based `chmod` cannot do safely. The path-allowlist is deny-by-default (empty ⇒ nothing
auto-fixes); a blocked guard re-tiers the finding to URGENT.

**The detector lives in `security-standards` but RUNS from `~/.claude/bin/`; editing it requires re-running the installer.**
`security-standards/scripts/security-scan.sh` is the source of truth, but both the embedded 3am CLI and the
standalone LaunchAgent execute the *deployed* `~/.claude/bin/security-scan.sh`. Editing the
repo copy has NO effect until `security-standards/scripts/install-security-scan-launchd.sh` redeploys it. The
self-check's runner-integrity gate (`self-check.ts`, step 3) sha256s the deployed scanner, so
a redeploy surfaces exactly one `selfcheck.runner_integrity` URGENT ("scanner hash changed —
verify intentional") on the next run, then records the new hash. This same gate is what catches
any *out-of-band* edit to the deployed copy. Keep the two in sync via the installer, never by
hand-editing `~/.claude/bin/`.

## Secrets

All secrets come from BWS (Bitwarden Secrets Manager) via start.sh. Never hardcode tokens.

<!-- code-standards:start -->
# Code Quality (code-standards layer)

Standards reference: `~/Developer/code-standards/STANDARDS.md`

## Before writing a cross-cutting pattern — query Code Brain

Before implementing a recurring cross-cutting concern (logging, error handling,
auth, notifications, API conventions, secrets, …), query **Code Brain** — the
machine source of record for our paved roads — and follow its rules:

- `get_road("<slug>")` → the decided approach + rules + exemplars, or
- `get_rules(severity="BLOCK")` → the must-follow rules.

Do **not** infer the standard from existing code; it may predate the standard.
When you decide a new cross-cutting pattern, write it back (`add_road` / `add_rule`).

## Before declaring a non-trivial change done

1. Run `make check` — full-repo lint, type-check, and tests must be green.
2. Run `/code-review` — review the diff for correctness bugs and simplification opportunities.

Both gates apply to any change that touches logic, interfaces, or configuration.
Trivial fixes (typos, comment edits) may skip `/code-review` at your discretion.

## Enforcement

A diff-scoped Stop hook enforces this automatically: it runs the linters over your
changed files when the session ends and blocks completion if new violations are
introduced. Existing baseline violations are tracked and do not block.

## Canonical example module

The authoritative pattern for this repo's style is:

the cleanest, most idiomatic existing module in this repo

When writing new code, mirror the structure, naming conventions, and documentation
style of that module.

<!-- code-standards:end -->
