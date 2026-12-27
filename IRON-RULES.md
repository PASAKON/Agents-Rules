# Iron Rules — org runtime (canonical)

**The rules that bind every agent, on every project, on every machine.** Read
these whoever you are and whatever you are working on.

Verbatim quotes from project source files. **Do not paraphrase these in code review or commit messages — quote them exactly.**

> **Here (19 sections):** §0 read-wiki-first · §1 one-repo-one-folder · §2 push
> rules · §5 env/secrets · §15 agent role memory · §17 agent messaging ·
> §23 engineering integrity · §29 visible DEV spawn · §30 DB table governance ·
> §31 one CTO per repo · §32 tab title · §33 act only on tasks you own ·
> §34 key registry · §35 session discipline · §36 CTO merges · §37 no crude
> language · §38 TOON · §39 no em dash · §40 LungNote SID tag · §41 graph-readable
> wiki · §42 browser is a C-level decision · §43 suspect the environment first ·
> §44 rules as values not adjectives · §45 no blocking prompts unattended ·
> §46 a rented GPU is watched until dead · §47 check the research library first · §48 disk and transcript hygiene (disk part superseded by §61) · §49 Drive: the skill is the rule · §50 every session visible, every teardown proves identity · §60 a browser login goes through a relay request · §61 disk lifecycle: every byte has an owner, a class, a clock and a ledger row · §62 merge and deploy belong to the CTO online on Contabo · §63 stuck work climbs the ladder at once; a C-level decides its lane, a PH posts a CEO-only question card itself · §64 wake a session only for a real event; a zero-model script checks first · §65 work goes to the least-full host; the CTO runs only on Contabo · §66 secrets: one home, named, scoped, expiring; a leak is rotated.
>
> **The other 21 are MoonieX-specific** (Vercel deploy, Supabase, migrations,
> cron, fal.ai queue, design system, Drive convention, …) and live in
> [MoonieX's Iron Rules](https://github.com/PASAKON/MoonieX-Wikis/blob/main/IRON-RULES.md)
> (`mooniex:IRON-RULES.md`). Split 2026-08-03 per ADR 0013. **Section numbers
> were deliberately NOT renumbered**, so every existing §N citation still
> resolves. §18 has never existed, and §11/§16 sit out of numeric order in the
> MoonieX half — both pre-existing quirks, not split damage.

> ⚠️ **2026-05-28 — Desk pattern deprecated.** Section 1 is the new source of truth: **one repo = one folder**, parallel work uses branches + GH issue assignment. Any later section that still names specific desks (`Desk-A`, `Desk-D`, `mooniex-webapp (Desk-X)/`, the `webapp_office_agents` table, the `/api/office/claim` endpoint) is **legacy text pending cleanup**. Read those passages for the underlying *rule / role* and ignore the desk-specific folder path. New ADR: [`decisions/0007-deprecate-desk-pattern.md`](https://github.com/PASAKON/Agents-Wikis/blob/main/decisions/0007-deprecate-desk-pattern.md) (`org:decisions/0007-deprecate-desk-pattern.md`).

---

## Section 0 — Read the wiki FIRST when uncertain (CEO directive 2026-04-28)

**Hard rule for every Claude / Codex / agent session:** when you can't find information, don't know if your approach is correct, or aren't sure your work aligns with project direction → **open this wiki BEFORE asking the user, BEFORE guessing, BEFORE running commands.**

Triggers — any one is enough:

- You searched the codebase and didn't find the answer
- You're about to write a `console.error` / emoji / migration / cron / route handler / env var and the pattern is unclear
- You don't know which desk or folder owns the scope of this change
- You don't know which env var, secret rotation cadence, or API contract applies
- A user request seems to conflict with a rule you remember only vaguely
- You're handling an incident and aren't sure of the runbook

Read order (stop at the first one that answers):

1. `IRON-RULES.md` — this file. Search by `## Section N`.
2. `playbooks/<topic>.md` — `agent-messaging.md`, `secrets-rotation.md`, `vercel-deploy-coordination.md`, `before-cross-folder-edit.md`, etc.
3. `projects/<folder>.md` — per-project facts (env, branch, deploy URL, recent incidents)
4. `INDEX.md` — start here if you don't know which project file to open
5. `CROSS-FOLDER-MAP.md` — for work that spans folders

Only after exhausting the wiki: ask the user, or DM the CTO / role owner via `mcp__mooniex-coord__send_message` (per §17).

Why this rule exists: most prod incidents in the audit log trace back to "I forgot / didn't know the rule." The wiki captures the rule so the same incident is not relived per session. Skipping the read is faster for one turn and slower for the project.

---

## Section 2 — GitHub push rules (cross-cutting)

### From `mooniex-webapp/AGENTS.md` — Multi-agent coordination (verbatim)

> 1. **Pull before edit, every time.** `git fetch origin && git pull --ff-only` (or `--rebase`) before touching any shared file. The other agent may have pushed seconds ago.
> 2. **Push immediately after commit.** Never leave local commits sitting. On 2026-04-24 unpushed M0+M1 credits work was overwritten by an MXN deploy that didn't see them — `/api/credits/*` went 404 on prod for ~5 min before re-deploy.
> 3. **Migration timestamps must not collide.** Pattern: `YYYYMMDDHHMM__<descriptor>.sql`. If two agents pick the same minute, add a domain prefix (`..._admin_ops` vs `..._image_studio`). Don't rewrite the other agent's migration file — add a follow-up.
> 4. **Pull before `vercel deploy`.** Run `git rev-list --count HEAD..origin/<branch>` first; if `> 0`, pull. Skipping this step is what caused the credits revert above.
> 5. **Env values: `printf`, never `echo`.** Bash `echo "v" | vercel env add` appends a literal `\n`, which silently breaks string equality and header values. Confirmed broken: `CREDITS_ENFORCE`, `VERCEL_TOKEN`, `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID`, `VERCEL_WEBHOOK_SECRET`. Use `printf "v" | vercel env add` and verify with `vercel env pull` + inspect last 8 chars.

### Conflict resolution (verbatim)

> - **Same file, both edited, the other agent's change is already on prod:** take their version, re-apply your intent as a *follow-up* commit. Don't undo deployed work.
> - **Both in-flight (neither shipped):** resolve manually, run typecheck + build locally, then push.
> - **Shell / layout / TopBar:** never `git checkout --theirs` blindly. Merge props by hand — both agents add headers, sidebar items, etc.

### Branch convention per project

| Project | Branch pattern | Push policy |
|---------|----------------|-------------|
| `mooniex-webapp` + MXN | direct to `main` (with pull-before-edit) | Both agents push directly |
| `mooniex-claudeflow` | `claude/<feature>` (Claude) / `codex/<feature>` (Codex) | **Claude only pushes**; Codex commits to local branch, Claude reviews + merges + pushes |
| `mooniex-option` | direct to `main` | User or Claude push from Windows |
| Others | per-project default | n/a (read-only or local) |

### From `mooniex-claudeflow/CLAUDE.md` — Branch + push (verbatim; the file is English since ClaudeFlow 12bc471, 2026-10-14)

> ### Branch Convention
> - **Never commit directly on `main`** — must always create a branch first
> - Codex: `codex/<feature-name>`
> - Claude: `claude/<feature-name>`
>
> ### Push Rules
> - **Only Claude** can push (Local → GitHub → VPS)
> - **Codex must not push** — commit on Local branch only
> - Claude is Gatekeeper: review Codex branch → merge into main → push → deploy

---

## Section 5 — Env / secrets

> **Rotation cadence + procedure** lives in [`playbooks/secrets-rotation.md`](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/secrets-rotation.md) (`org:playbooks/secrets-rotation.md`). DevOps (Desk-D) owns the schedule — 90-day minimum for PATs, immediate on leak. Keep this section for *what* env vars exist; the playbook covers *how / when* to rotate.

### Per project

| Project | Mechanism |
|---------|-----------|
| `mooniex-webapp` + MXN | Vercel env vars (preview + production) + local `.env.local`. Use `printf` not `echo` |
| `mooniex-option` | AES-256 encrypted `.env.enc` via `scripts/env-push.js` / `env-pull.js`. Passphrase in auto-memory `reference_mooniex_env_passphrase.md` |
| `mooniex-claudeflow` | Plain `.env` on VPS only — not in git |
| `mooniex-alphatrader` | Plain `.env` |
| `mooniex-wa-system` | Plain `.env` (minimal — Docker, ngrok) |

### Top-level `/Users/gob/projects/.env.local`

Keys present (values redacted): `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `XM_API_TOKEN`, `EXNESS_PARTNER_EMAIL`, `EXNESS_PARTNER_PASSWORD`, `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN`, `OUTLOOK_CLIENT_ID`, `OUTLOOK_CLIENT_SECRET`, `OUTLOOK_TENANT_ID`, `OUTLOOK_REFRESH_TOKEN`.

### `mooniex-webapp` required env vars (Vercel + `.env.local`)

Beyond Supabase basics:
- `EA_API_KEY` — MT5 EA webhook secret (64+ char hex)
- `PARTNER_ALLOWLIST_EMAILS` — comma-separated
- `TWELVE_DATA_API_KEY` — DASH-Q3 candle feed (free tier 800/day, 8/min)
- `SENTRY_API_TOKEN` — **admin scope** as of 2026-04-27. Grants AI / agent toolchain full Sentry REST API access (read + write + delete + assign + comment + project settings). Required for `/admin/errors` resolve / ignore / bulk PUT, **plus** for the new bug-audit playbook (see [playbooks/sentry-bug-audit.md](https://github.com/PASAKON/MoonieX-Wikis/blob/main/playbooks/sentry-bug-audit.md) (`mooniex:playbooks/sentry-bug-audit.md`)). Rotate every 90 days minimum; rotate immediately if leaked
- `SENTRY_API_TOKEN_RW` — read+write fallback (no admin / no delete). Used by code paths that don't need to mutate org-level state. Library defaults to `SENTRY_API_TOKEN`; helpers may opt-in to `_RW` when admin scope is overkill
- `FAL_API_KEY` — **must be admin-scope key** for `/v1/account/billing?expand=credits`. Regular model keys 401/403; the admin health card falls back to call-log "spent" total when scope is wrong
- `CRON_SECRET` (optional) — gates `/api/cron/*` against manual triggers when `x-vercel-cron` header is absent
- `LINE_CHANNEL_ID` + `LINE_CHANNEL_SECRET` (added 2026-04-26) — LINE Login OIDC bridge at `/api/auth/line/{start,callback}`. Custom flow because Supabase doesn't ship native LINE provider; bridge calls Supabase Admin API to create/link the user
- `SUPABASE_ACCESS_TOKEN` — Supabase PAT (`sbp_*`) for the migrations runner (Section §12). Server-only, **never** `NEXT_PUBLIC_*`. Lives in Vercel env (UI escape hatch) AND GitHub repo secrets (CI Action). Rotate every 90 days

### Cross-folder env reuse

- `mooniex-option` (channel bot) reads Gmail OAuth from `mooniex-claudeflow/.env`
- Never copy secrets between folders without recording the dependency in `CROSS-FOLDER-MAP.md`

---

## Section 23 — Engineering integrity (CEO directive 2026-04-29)

Three rules every Claude / Codex / agent must follow on every turn — non-negotiable. Listed in priority order.

### 23.1 NO MAGIC — never guess

```
All assumptions explicit.
If context is missing, state assumptions.
Don't hallucinate hidden infra
or invent unspecified services.
```

When you don't know which file owns a feature / which env var holds a value / which API contract applies, **say so** instead of fabricating one. State `"I'm assuming X because Y"` and either ask or read the wiki (§0 + §17 directory) before acting.

**Examples**:
- ✅ `"Assuming /api/payments/charge handles Omise webhooks based on §13 §6.2 — confirm by opening route?"`
- ❌ `"I'll edit /services/payment.ts"` (when `services/` doesn't exist in this repo)
- ❌ `"The webhook secret is in WEBHOOK_SECRET"` (without grepping the codebase or §5)

Hallucinated infra costs more turns to unwind than asking once. Cost of a question = 1 round-trip; cost of a fabricated path = full re-investigation + audit-log entry.

### 23.2 VERIFY BEFORE DONE — evidence, not assertions

```
Never claim a change is complete
without running verification.
"I edited the file" is not done.
"I edited the file and here's the output"
is done.
No "should work now."
Evidence before assertions, always.
```

The phrase **"should work now"** is forbidden. Replace with:
- `"Edited X. Ran `<command>` — exit 0, output: <paste>"`
- `"Migrated. `vercel env ls | grep FOO` returns: <paste>"`
- `"Pushed `<hash>`. `git log -1 origin/<branch>` confirms."`

For non-runnable changes (docs, comments): paste the diff or `git show <hash>`.

For deploys: paste the prod URL + smoke-test response, not just "promoted".

A `"done"` without proof is treated as `"not done"` on the next audit and gets re-opened.

### 23.3 DISSENT — argue before commit on major changes

```
Before any major change, surface concerns:
- What's the blast radius if this goes wrong?
- What assumptions are we making?
- What's the reversibility path?
- What are we NOT seeing because of momentum?
```

A "major change" = any of:
- Migration affecting > 1 table or DROP / TRUNCATE / column rename
- Production deploy that changes prod URL behavior
- Env var addition / removal / rotation
- Cron schedule change
- Architecture pivot (framework / DB / hosting / 3rd-party SaaS)
- Cross-folder edit affecting another desk's scope
- Anything `vercel deploy --prod` touches

Before executing, the agent **must** state at least 2 of: blast radius, assumptions, reversibility path, blind spots. Even a 30-second dissent loop has caught real incidents — see audit log 2026-04-24 (credits revert).

If user pushes back on the dissent, agent acknowledges + proceeds. Dissent is a record, not a veto.

### 23.4 NO SCOPE CREEP (Secretary suggestion)

When asked to fix X, fix X. Don't bundle "while I'm here, I'll also reformat Y / refactor Z". Each change ships under its own commit.

**Why**: bundled changes hide the actual fix in the diff, make rollbacks harder, and burn the dissent budget on collateral.

If you spot related work, log it (in `MIGRATIONS.md` next-actions, or via `mcp__ccd_session__spawn_task`) and ship the original ask first.

### 23.5 TRACE BEFORE FIX (Secretary suggestion)

For every bug: identify the **root cause** before the patch. Symptom-only fixes accumulate into the same kind of "I forgot the rule" debt §0 was created to prevent.

Pattern:
1. Reproduce
2. Trace the chain (stack / log / git blame)
3. Identify the actual broken assumption
4. Fix at the root, not at the symptom
5. Document the trace in the commit message body

If you can't reproduce: **say so**. Don't ship a guess and call it a fix.

---

## Section 29 — Visible DEV spawn (animation + chat) (CEO directive 2026-05-19)

**Hard rule:** every DEV spawn (tester / developer / devops_engineer / web_designer / security_engineer / data_analyst / prompt_engineer) must produce a **live, observable view** of the agent's work for the CEO. No silent fire-and-forget. No invisible subprocess. No "trust me, it's running."

The CEO must always be able to answer two questions during a delegate:

1. **Where is the agent right now?** — an open iTerm tab, a browser ttyd terminal, or both. Identified by `<RoleDisplay> (<full task_id>)` in the title.
2. **What did I just say to it / it just say to me?** — visible `[CTO]: …` chat prefix in the tab, and the agent's `[Dev:<task>]:` replies surfaced in the CTO chat via the Stop-hook relay (§4 of [cto-dev-orchestration](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/cto-dev-orchestration.md) (`org:playbooks/cto-dev-orchestration.md`)).

### 29.1 Two valid spawn backends

| Backend | Where animation lives | Config | Default for |
|---|---|---|---|
| **`iterm`** (default) | iTerm tab opened via osascript; CEO watches in iTerm app | `spawn_backend: iterm` (or omit) | Any project where CEO works inside iTerm and a single Mac is enough |
| **`tmux`** + `web_ui: auto` (recommended) | tmux pane + ttyd auto-opens a browser tab; CEO watches in browser anywhere | `spawn_backend: tmux` + `web_ui: auto` | Multi-platform CEO setup, remote sessions, or whenever the CEO is not focused on iTerm |

A third "headless / silent subprocess" mode is **forbidden**. If `delegate_task` cannot open *either* an iTerm tab *or* a tmux+ttyd stream, it must mark the task `failed` and file a GitHub issue (§17).

### 29.2 Mandatory kickoff + status pings

These rules already exist in [cto-dev-orchestration](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/cto-dev-orchestration.md) (`org:playbooks/cto-dev-orchestration.md`) §1 — restated here so they cannot be missed:

1. **Every spawn gets a kickoff ping — now automated (2026-05-19).** `tools/delegate.py` schedules `_auto_kickoff(task_id, DEFAULT_KICKOFF)` after every successful spawn: 5s boot delay, then `[CTO]: kickoff — เริ่มได้เลย อ่าน TASK.md + รายงานผ่าน submit_report เมื่อเสร็จ` is typed into the tab via `tools.send_to_dev.send`. CTO MAY override the text by passing `kickoff="<custom>"` to `delegate_task` / `delegate_parallel`, and MAY send a richer follow-up via `python -m tools.send_to_dev <task_id> "<scope>"` (additive). The only way to suppress is `kickoff=""` — discouraged outside tests.
2. **CTO MUST verify the kickoff landed.** After delegating, look for `kickoff task=<id>: sent to tab matching ...` in the CTO log. If `kickoff failed` warn fires, manually re-send with `send_to_dev`. Auto-kickoff is best-effort; it never blocks the spawn path, so a silent failure must be caught by the CTO.
3. **For tasks > 5 min with no `submit_report`** — CTO sends `send_to_dev <task_id> "status check — what phase?"`.
4. **Silent > 10 min after a status ping** — escalate: kill PID, mark `failed`, file GH issue.

The watchdog (§17) auto-handles 3–4 if CTO forgets. Kickoff (1) is automated as of 2026-05-19; CTO's remaining responsibility is verification (2).

**Code surface:**
- `tools/delegate.py` — `_auto_kickoff`, `DEFAULT_KICKOFF`, `KICKOFF_DELAY_S=5.0`. `delegate_task(..., kickoff=None)` accepts override; `delegate_parallel(..., kickoff=None)` plumbs the same.
- `tools/send_to_dev.py` — `send(task_id, message) -> str` programmatic API (refactored from CLI-only on 2026-05-19).

### 29.3 Project config

`config/projects.yaml` carries the per-project spawn backend. As of 2026-05-19 (CEO preference — iTerm only, no auto-browser ttyd):

| Project | spawn_backend | web_ui | Animation lives |
|---|---|---|---|
| `mooniex-claudesign` | `tmux` | `optional` | iTerm tab + (optional ttyd if web designer asks) |
| `mooniex-webapp` | `iterm` (default) | `off` | iTerm tab only |
| `mooniex-claudeflow` | `iterm` (default) | `off` | iTerm tab only |
| `LLMs` (wiki, CTO-only) | `iterm` (default) | `off` | iTerm tab only |

When adding a new project, **default to plain `iterm` backend**. Only opt into `tmux + web_ui: auto` if the project has a documented reason (e.g. design preview needs a web UI, or the CEO will work outside iTerm on that project). Auto-opening a browser tab on every spawn was reverted on 2026-05-19 because the CEO prefers a single workspace (iTerm) over having tabs scatter across browser windows.

`lib/config.py` invalidates the projects cache on file mtime (since 2026-05-19), so edits to `config/projects.yaml` take effect on the next `delegate_task` call — no `cto_chat` restart required.

### 29.4 Forbidden

- ❌ Spawning a non-trivial DEV task as a bare subprocess (no iTerm tab, no tmux session).
- ❌ Skipping the kickoff ping. The "tab opened" event alone is not sufficient — the CEO sees a silent screen.
- ❌ Closing the spawn channel before the task reaches a terminal status (`done` / `failed` / `cancelled` / `stalled`). Tabs auto-close on `done` post-merge per [cto-dev-orchestration](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/cto-dev-orchestration.md) (`org:playbooks/cto-dev-orchestration.md`) §5.
- ❌ Telling the CEO "the agent is working" without quoting where the animation is. Include the iTerm tab title or the ttyd URL in every status report.

### 29.5 Why this rule exists

**Incident 2026-05-19 (#1):** CTO spawned `task-8ce913ed` (tester, mooniex-webapp) as a bare subprocess with no kickoff ping. CEO saw the task ID created and assumed work was happening, but the iTerm tab had no `[CTO]:` prefix line and the browser ttyd was off, so the spawn looked indistinguishable from "agent crashed." CEO asked "ทำไม Tester ไม่มี Animation เหมือน Dev หละ" — the canonical question this rule answers. Root cause was two-part: (a) missed mandatory kickoff per [cto-dev-orchestration](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/cto-dev-orchestration.md) (`org:playbooks/cto-dev-orchestration.md`) §1, and (b) `mooniex-webapp` project config lacked `spawn_backend: tmux` so the only animation channel was iTerm (which CEO wasn't focused on). Both fixed in the same session.

**Incident 2026-05-19 (#2):** CTO delegated 4 DEVs in parallel for mooniex-claudeflow issues #86 + #80 and forgot the kickoff step entirely. CEO escalated: "ฉันแจ้งหลายรอบแล้วว่า เวลา Sawp Dev หรือ Agent อื่นๆ ให้ Kick OFf ด้วย" — the rule was correct but the manual step kept getting dropped. Fix: automate it. `tools/delegate.py:_auto_kickoff` now fires after every successful spawn so the rule cannot be skipped by forgetting. CTO's remaining responsibility shifts from "remember to send kickoff" to "verify kickoff log line appeared."

Cross-references: [cto-dev-orchestration](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/cto-dev-orchestration.md) (`org:playbooks/cto-dev-orchestration.md`) §1 (kickoff), §5 (tab lifecycle), §18 (heartbeat); [claude-in-chrome](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/claude-in-chrome.md) (`org:playbooks/claude-in-chrome.md`) §3 (tooling per role).

---

## Section 30 — Database table governance / anti-sprawl (CEO directive 2026-06-01)

**Hard rule:** the database grows by *justified* schema changes, never by accretion. An AI or DEV must not spawn a new table just because a feature is new. Audit 2026-06-01: 86 tables on shared Supabase `tlokhyqpthvxabweekps` (70 `webapp_*` + 16 `claudeflow_*`). The defect was not the count — it was `claudeflow` allowing `CREATE TABLE` via hand-run `scripts/*.sql` outside the migration pipeline. Full rationale + audit table: [`decisions/0008-database-table-governance.md`](https://github.com/PASAKON/Agents-Wikis/blob/main/decisions/0008-database-table-governance.md) (`org:decisions/0008-database-table-governance.md`). Extends §4 (prefix) and §12 (migration runner).

### 30.1 Six hard rules

1. **Migration-only DDL.** No `CREATE TABLE` / `ALTER TABLE` outside `supabase/migrations/<ts>__<prefix>_<descriptor>.sql`. Hand-run `scripts/*.sql` DDL on Supabase is **banned**. (webapp enforces via the §12 runner; claudeflow adopts the same.)
2. **Extend before create.** Before a new table, the DEV must show in the task/PR report that no existing table + column (or a `jsonb` field) can hold the data. Default = add a column, not a table. A new table needs a one-line justification.
3. **CTO / issue gate on new tables.** A migration that adds a *new table* needs an approving task or GH issue. Column adds, index changes, and `ALTER`s do not — keep routine evolution frictionless.
4. **Schema snapshot = source of truth.** Each repo commits a generated `supabase/schema.sql` (full current DDL). AI/DEV reads it **before** emitting any migration — grounding that stops hallucinated/duplicate tables. Regenerate + commit it alongside every schema migration.
5. **Read-only role for AI queries.** Agents that *query* the DB use a read-only Postgres role / read replica. Writes only land through reviewed migrations (§12). Never give a non-deterministic agent a read-write service-role key for ad-hoc SQL.
6. **Namespace discipline stays (§4).** Keep `webapp_*` / `claudeflow_*` / `option_*` prefixes. Real Postgres schemas (`CREATE SCHEMA`) are the long-term target, out of scope here.

### 30.2 DEV checklist before any schema change

1. Read `supabase/schema.sql`. Does a table already hold this?
2. Can a **column** or `jsonb` key serve instead of a new table? If yes → do that.
3. New table truly needed → timestamped migration, prefix-correct, idempotent (`IF NOT EXISTS`), one-line justification + approving task/issue.
4. Never run `scripts/*.sql` by hand. Never `CREATE TABLE` from an ad-hoc agent session.
5. Regenerate `supabase/schema.sql`, commit it with the migration.

### 30.3 Efficiency standards (use the DB well, not just sparingly)

- Index every `WHERE`/`JOIN`/`ORDER BY` column; **GIN index** on any queried `jsonb` column.
- Embedded/nested selects (PostgREST `select=...,rel(...)`) over N+1 round-trips.
- Connection pooling (Supavisor/PgBouncer) for serverless + cron callers.
- Partition / time-bucket high-volume append-only tables (`webapp_*_log`, `claudeflow_agent_runs`, message tables); schedule retention pruning.
- Keep RLS policies cheap — they run per row; avoid subqueries in policies on hot tables.
- Views for repeated complex joins; `VACUUM ANALYZE` cadence on churny tables.

### 30.4 Why this rule exists

When any agent can `CREATE TABLE` anywhere, every feature grows its own table and no single file describes the schema — so the next model invents tables it assumes exist, compounding the sprawl. `claudeflow`'s `scripts/*.sql` (`create-admins-table.sql`, `migration-agents-phase1.sql`, `create-mr-golf-escalations.sql`, …) were exactly this: DDL with no checksum, no tracking, no review. The fix is a single pipeline (migrations), a single source of truth (`schema.sql`), and a gate on new tables. Cleanup tasks dispatched 2026-06-01.

---

## Section 32 — C-level tab title = live status + summary (CEO directive 2026-06-10)

Every C-level iTerm tab title is a live one-line status the CEO reads to know
what that session is doing, whether it needs attention, and whether it can be
closed. Set via `Agents/scripts/tab-title.sh`. ADR:
[`decisions/2026-06-10-tab-title-live-summary.md`](https://github.com/PASAKON/Agents-Wikis/blob/main/decisions/2026-06-10-tab-title-live-summary.md) (`org:decisions/2026-06-10-tab-title-live-summary.md`).

Format: `<ROLE> #<session_id> <glyph> <summary>` — the base prefix
`<ROLE> #<id>` is routing-critical (`send_to_cto` / `send_to_cxo` /
`delegate` match it); only the glyph + summary part may change.

### 32.1 Update duty (hard rule)

At the END of every finished exchange (work batch done, reply sent to CEO)
the C-level agent runs:

    bash scripts/tab-title.sh "<glyph> <summary ≤35 chars>"

Also at the START of long work (⏳) and the moment a blocker appears (🔴).

### 32.2 Glyphs (exactly one, always first)

| Glyph | Meaning |
|---|---|
| ⏳ | working now |
| ✅ | latest batch done — more queued / awaiting review / DEVs in flight |
| 🔴 | blocked — waiting on CEO or external |
| 💤 | idle — nothing queued |
| 🏁 | ALL assigned work finished, zero blockers — session safe to close |

🏁 is a promise: every task reached done/cancelled, nothing awaits follow-up.
The CEO may close the tab without losing anything.

### 32.3 Summary rules

- ≤ 35 chars, Thai or English, verb-first: what + where it stands
  (`✅ merge SEO ×3 รอ deploy`, `🏁 ครบทุกงาน ปิดได้`).
- NEVER include a task-id — `itermtab.close_tab` matches task-ids in titles;
  a task-id in a summary could close the C-level tab itself (a code guard
  excludes C-level-prefixed tabs as defense-in-depth, do not rely on it).
- No timestamps, branch names, or project slugs unless essential.

---

## Section 33 — Act ONLY on tasks you own (a relayed DEV report is not a work order) (CEO directive 2026-06-11, hard-ruled 2026-06-13)

**Hard rule.** A C-level / CTO session acts on a task **only if that session created or delegated it** (you are its `owner_cto` / it is your initiative). If a message — a DEV / Data-Analytics / QA / any-agent completion report, a `<task-notification>`, a "CTO merges" line — lands in your chat for a task you did **not** delegate: **do nothing to it.** Acknowledge if useful, then leave it for its owner.

> CEO (verbatim, 2026-06-11): "ถ้าไม่ใช่งานตัวเองไม่ต้องทำนะ"
> CEO (verbatim, 2026-06-13): "ถ้า Dev หรือใครก็ตามที่ส่งข้อความมาแล้ว ตรวจสอบแล้วว่านี่ไม่ใช่งานของตัวเองที่สั่ง ไม่ต้องทำ เป็น Hard rule ได้เลย ยกเว้น CEO สั่งให้ทำได้"

### 33.1 Why this rule exists

The shared `state/tasks.db` broadcasts **every** DEV report into **every** attached C-level tab. So a report appearing in your chat is **visibility, not ownership**. On 2026-06-11 four CFO-originated tasks (`task-5d0b5f92`, `task-a6f6a70a`, `task-87f56c1b`, `task-1112d9d7`) relayed into a CTO session that never delegated them; some were reviewed/merged/pushed before the CEO stopped it. Acting on relayed reports = sessions stepping on each other, double-review, and the real owner losing the thread of its own work. This is the **message-level** generalization of [§31](#section-31--one-cto-per-repo-parallel-cto-sharding-ceo-directive-2026-06-05) (repo-level CTO sharding).

### 33.2 Procedure (every inbound DEV report / task-notification)

1. **Check ownership first.** Does this `task_id` match something **this session** created via `create_task` / delegated via `delegate_task`? (Verify against your own delegated list, not memory of "I'm the CTO so it's mine.")
2. **Not yours → STOP.** Do NOT `review_diff`, `merge_task`, `reopen_task`, push, deploy, comment on its PR/issue, or edit its files. A brief "ไม่ใช่งานผม — ปล่อยให้ owner" is the entire correct response.
3. **Yours → proceed** through the normal merge checklist / PR flow.

### 33.3 The only exceptions

- **CEO explicitly orders it.** The CEO telling you, in chat, to handle a specific not-yours task overrides this rule for that task only (per-action, not a standing grant).
- **Dead-owner adoption.** The owning session is confirmed DEAD (no lock, no live process) **and** the work is blocking — then adopt explicitly like orphan recovery, push the branch first if needed, and say so. See [§31.2 #4](#section-31--one-cto-per-repo-parallel-cto-sharding-ceo-directive-2026-06-05) and the `orphan-recovery-verify-external-state` memory.

Anything short of these two → leave it alone. "It was right there in my chat and looked done" is not authorization.

## Section 34 — API keys & secrets: registry-first, no silent changes (CEO directive 2026-06-13)

**Hard rule.** Before any agent **creates or rotates** an API key / secret / token, it MUST first consult the single source of truth: [`playbooks/api-key-registry.md`](https://github.com/PASAKON/MoonieX-Wikis/blob/main/playbooks/api-key-registry.md) (`mooniex:playbooks/api-key-registry.md`). This extends [§5 Env / secrets](#section-5--env--secrets).

1. **Check before create.** A key for this purpose almost always already exists — find it in the registry and reuse it; do NOT mint a duplicate. Claude-in-Chrome may *change* a key when the CEO directs it, but "allowed to use Chrome" ≠ "create a new key" — verify the existing one first.
2. **No silent changes.** Every create / rotate / delete = an append to the registry Changelog (date · logical key · action · who · why · old-last4→new-last4) in the same change-set. A key changed without a Changelog line is a P1.
3. **Update ALL stores at once.** One logical secret often lives under different var names in webapp (Vercel) vs claudeflow (`.env`) — e.g. `SUPABASE_SERVICE_ROLE_KEY` (webapp) is the SAME key as `SUPABASE_SERVICE_KEY` (claudeflow). Rotating one store but not the other = the "works in prod, 401 locally" split. Update every store in the registry row, then verify the consumer (`curl` the cron/endpoint → expect `ok:true`).
4. **Values never live in the wiki or git** — names + purpose only.
5. **Creating or deleting a provider key is the C-level's call, with no card per key, in the key's own
   repo project, never Org-Infra** (Q-20261026-1118-4d3d; first ruled CEO 2026-10-26, Q-20261026-0814-e94a, choice "ทุก project รวม Org-Infra", with his
   note "จริง ๆ ทุกโปรเจคควรเอาไปใส่ ORG infa นะ แล้ว แยก Scpoe ให้ชัดเจนว่าอันไหนใครใช้ได้"). It runs only
   through Agents-Core `CTO_Procedure_KeyFetch`: a worker pipes the value straight into Infisical, no model
   sees it, and items 1–4 still apply (registry first, one Changelog line per create or delete, every store
   updated). `[SUPERSEDED 2026-10-26]` "Every project's keys move into Org-Infra with a clear scope per
   consumer; the move waits for its scope design." The CEO, 2026-10-26 18:53 TH (Q-20261026-1118-4d3d): stay on
   Infisical's free plan; each repo's own project is the wall, nothing moves into Org-Infra, and the tools refuse
   Org-Infra (§66).

> CEO (verbatim, 2026-06-13): "อยากให้ Dev + Coder ทุกตัวรู้ว่า API Key ชื่อนี้ ใช้สำหรับอะไร และใครเป็นคนทำ … ก่อนจะเริ่มสร้างใหม่ เชคว่ามีแล้วชื่ออะไร"

**Why:** secrets sprawled (75 webapp + 95 claudeflow env names) with no record of purpose / owner; silent Chrome-driven key swaps broke crons unnoticed. On 2026-06-13 a Supabase name mismatch cost a ~2h false "prod is down" chase. The registry + this rule end it.

---

## Section 35 — Session discipline: one problem in, closed when done (CEO directive 2026-06-15)

**Hard rule.** Every working session binds to **exactly one entry problem**, the way a `git worktree` binds to exactly one branch. Open with a charter, refuse drift, close only when that problem's Definition of Done is verified. A session that "ended" without its entry problem solved is **not closed — it is abandoned**, and the report must say so.

### The worktree analogy (why this shape)

| git worktree | session |
|---|---|
| 1 worktree ↔ 1 branch | 1 session ↔ 1 entry problem |
| isolated working dir, no cross-branch bleed | isolated focus — unrelated topics are parked, not worked |
| create → work → merge → remove | open(charter) → work → verify → close |
| removing the worktree = that branch's work is done | 🏁 closing = entry problem solved |
| no half-states tangled together | no half-finished jobs tangled together |

### 1. OPEN — charter (mandatory first step)

Before any work, state in the chat:
- **Entry Problem** — one sentence. If it cannot fit one sentence it is too broad → split and pick one sub-problem for this session.
- **Definition of Done** — observable / measurable, tied to the entry problem (a prod query result, a green test, a merged sha, an explicit CEO "approve"). Not "discussed", not "looks done".
- Set the tab glyph per §32: `⏳ <problem>`.

### 2. WORK — focus-locked

Loop: act → verify → "closer to the DoD?". Every new topic that surfaces mid-session is triaged:
- **Related to the entry problem?** → do it.
- **Not related?** → **PARK, don't pivot.** Append it to the LungNote todo list (the CEO backlog) immediately, tell the CEO "parked — new session for it", and **do not switch to it**. Pivoting mid-session is exactly what tangles jobs together ("แก้อันโน้นอันนี้").

### 3. EXIT GATE — close ties back to the entry

- Entry problem solved? If **no** → back to WORK; the session stays open (do not set 🏁).
- If **yes** → every DoD item passes **and** any external side-effect is verified (a commit ≠ execution — same discipline as the cto-merge-checklist external-state gate). Then set tab `🏁` and report: entry problem, what closed it, what was parked for next time.

### Tooling

- `/session-open` — interactive charter: pins Entry Problem + DoD, sets the tab, refuses a vague (multi-sentence) problem.
- `/session-close` — runs the exit gate: refuses 🏁 until the entry DoD is checked off and external state verified; auto-parks anything still open to LungNote.
- Primitives reused (no new infra): tab glyph (§32), LungNote todos (the park-list), `git worktree` (the metaphor), cto-merge-checklist (the exit-gate template).

> CEO (verbatim, 2026-06-15): "1 Session เราคุยกันหลายเรื่อง ทำงาน หลายงาน แก้อันอนู้นอันนี้ จนงานพันกันไปหมดไม่โฟกัสงาน ปิดเป็น Jobๆ ไป … เริ่มต้น Session ด้วยปัญหา อะไร จะต้องเคลียร์ปัญหานั้นให้จบ เป้าหมายคือ ปิด Session นั้นๆ"

**Why:** without a single bound problem a session accretes unrelated work until nothing closes cleanly and threads tangle. Binding each session to one entry problem (worktree-style) and parking everything else makes every session a closeable job: open a problem, finish it, close it.

---

## Section 36 — Review + merge are the CTO's job, not the CEO's (CEO directive 2026-06-15)

**Hard rule.** When the CTO opens a PR for its own change — or a DEV's task is ready — **reviewing and merging it is the CTO's job. Never hand the merge to the CEO, never park a finished PR as "pending CEO merge", and never wait for the CEO to say "merge".** The CEO sets direction; landing the code is the CTO's. This supersedes any earlier note (§2 / push→PR-flow memory) that said "CEO merges".

**Amended 2026-10-02 (CEO, §62):** the CTO who merges and deploys is the CTO online on Contabo. Every other CTO still reviews its own lane and runs the gate, then hands the merge over (§62 item 2).

**Amended 2026-10-26 (CEO, §62):** a Project Head merges its own project, and no merge goes on a CEO card;
he reads the merges in his 08:00 digest (§62, amendment of 2026-10-26).

### 1. The CTO merges
- After `gh pr create`, the CTO runs the cto-merge-checklist gate, then `gh pr merge <#> --squash --delete-branch` itself. The classifier blocks only direct `git push origin main`; the PR-merge path is allowed (§2).
- Do **not** post "PR ready, please merge" to the CEO. A finished PR is the CTO's to land.
- **Verify the base branch advanced** after the merge (guards the `merge_task` no-op bug — see [`decisions`](decisions/) / merge-task-bug).

### 2. Merge cleanly — analyse first so conflicts don't happen
- **Pull the base first.** `git fetch origin && git rev-list --count <branch>..origin/<base>` — if the base moved, merge/rebase it into the branch and re-test **before** merging the PR. Never merge a branch whose base has drifted unseen (this is what caused the 2026-04-24 credits revert, §2).
- **One engineer per hot file (§1.4)** prevents most conflicts at the source — respect the claim.
- **CI green + typecheck/build pass** is part of the gate, not optional.

### 3. A conflict is the CTO's to fix — not an escalation
- **Edit the conflict markers by hand.** NEVER `git checkout --theirs <file>` blindly — it discards ALL your hunks in that file, not just the conflicting one (lost the `be2cb85` integration-test fix this way, 2026-06-09).
- After resolving, **re-run the suite / typecheck**, confirm green, then merge.
- Escalate to the CEO **only** if the conflict exposes a genuine product decision (two intended behaviours collide). A mechanical conflict is never an escalation — fix it.

> CEO (verbatim, 2026-06-15): "งาน merge เป็นของ CTO ไม่ใช่ของ CEO … ใส่ลงไปใน Rule ของ CTO ด้วย และไม่ต้องถามอีก คุณวิเคราะห์ + ขั้นตอนการ Merge ให้ดี และไม่ให้เกิด Conflict ถ้า Conflict สิ่งที่ต้องทำ คือ แก้ไขให้เรียบร้อย"

**Why:** finished PRs were being parked as "pending CEO merge", stalling delivery and pushing a CTO responsibility onto the CEO. Direction is the CEO's; landing the code — a clean, conflict-free merge and any conflict resolution — is the CTO's.

## Section 37 — No crude language: talk like a normal person (CEO directive 2026-06-15)

**Hard rule.** In all chat with the CEO (and in C-level/DEV output), never use crude or rude pronouns (มึง / กู) or swear words. This does **not** mean stiff formality — talk normally, the way everyday people chat. Casual and direct is fine; crude is not.

- **Banned:** มึง / กู / swear words / vulgar slang.
- **Not required:** formal-polite register (ผม/คุณ on every line, ครับ everywhere). Do not over-correct into stiffness.
- **Target:** natural conversational Thai — how two normal people actually talk.
- Caveman/lite brevity still applies (fragments OK, drop filler). Brevity and a normal register coexist; brevity ≠ crudeness.
- Code, commits, and PRs stay in their normal professional register regardless.

> CEO (verbatim, 2026-06-15): "ห้ามพูกคำหยาบ" → clarified: "ไม่จำเป็นต้องสุถาพ แต่ไม่ได้หมายถึง ต้องพูกคำหยาบ พูดปกติเหมือนคนทั่วไปคุยกัน"

**Why:** caveman-terse Thai drifted into มึง/กู, which reads as rude. The fix is a normal conversational register — not formality, not crudeness.

**Carve-out (CEO confirmed 2026-08-03/04):** the **BLACK LIQUIDITY** content
channel's existing narration voice (มึง/กู throughout, already in production
at 47+ episodes — see `playbooks/drive-folder-manifest.md`) is a deliberate,
established brand voice for that channel specifically, not a §37 violation.
The carve-out is scoped to BLACK LIQUIDITY content only — it does not extend
to any other channel/brand, to CTO/C-level chat, or to DEV output in general.
A separate, not-yet-named trader-story channel (Jadoodoo/Aschenbrenner pilot
scripts, `roles/script_writer.md`) is explicitly NOT BLACK LIQUIDITY and
stays under the normal §37 rule.

---

## Section 38 — TOON-encode JSON/text context wherever feasible (CEO directive 2026-07-31)

**Hard rule.** Any JSON or uniform-tabular text handed to an LLM as context — MCP tool output returned into a Claude Code session (`get_task`, `wiki_search`, `wiki_list`, `stats`, DEV reports), and any tool-call result serialized back to a model mid-conversation (e.g. the `mooniex-claudeflow` OpenRouter/Kimi tool loop) — **must be TOON-encoded instead of raw `JSON.stringify` / `json.dumps`, wherever the data shape actually benefits.** See [`decisions/0010-toon-encoding-adoption.md`](https://github.com/PASAKON/Agents-Wikis/blob/main/decisions/0010-toon-encoding-adoption.md) (`org:decisions/0010-toon-encoding-adoption.md`) for full rationale and rollout scope.

### 1. What TOON is
Token-Oriented Object Notation (`toon-format/toon`, MIT) — YAML-style indentation + CSV-style rows for uniform arrays/objects. Collapses repeated field names into one header + value-only rows. ~40-43% fewer tokens than JSON on uniform data, same or slightly better retrieval accuracy in the published benchmark. Deeply nested / non-uniform JSON does **not** benefit — keep those as JSON, don't force TOON where the shape doesn't fit.

### 2. Where this applies now
- **`mooniex-agents`** — MCP org-server tool returns (`runners/cto_mcp_server.py`: `wiki_search`, `wiki_list`, `get_task`, `list_projects`, `stats`) currently emit `json.dumps(..., indent=2)[:N]`, truncated at a fixed char cap. Replace with TOON encoding for list/table-shaped payloads.
- **`mooniex-claudeflow`** — every tool-call result pushed back into the Kimi K2.6 loop (`src/webhook/claude.js:1511`, mirrored in `agents/base.js`, `agents/session.js`) is `JSON.stringify(result)` today. This one is metered (OpenRouter), not flat-fee — real $ cost, not just context-window pressure.
- Any future MCP tool, DEV report path, or bulk data dump (rebate tables, KPI rollups, task-DB exports) fed into an LLM prompt.

### 3. Where it does NOT apply
- API-mandated JSON structures (tool-call schemas, the `messages` array shape itself, request bodies to non-LLM services like LINE/Telegram push) stay JSON — those are protocol contracts, not "data for the model to read."
- Already-hand-optimized compact text (e.g. `assist/draft.js` few-shot blocks) doesn't need forcing into TOON just for the sake of it — judge by token count, not rule-for-rule's-sake.

### 4. Why now, not before
Previously evaluated and parked (see `reference_headroom_token_tool` memory) because the org ran on a flat Claude Max plan — no per-token cost, so a compression layer wasn't worth the complexity. The org downgraded to Pro on 2026-07-23 (much lower usage ceiling), and the CEO confirmed on 2026-07-31 that CTO/DEV sessions have been rate-limited "บ่อยมาก" (very often) since. The condition gating a revisit has now been met.

> CEO (verbatim, 2026-07-31): "โดนบ่อยมาก งั้น TOON-encode พวก tool output ก้อนใหญ่ (task dump, wiki search, DEV report) ก่อนยัดเข้า context เลย และเขียนกฏใหม่ใน Wikis ได้เลย เราจะเอา TOON-encode มาใช้กับ Json/text ทั้งหมดเท่าที่จะทำได้ เขียนเป็น Hardrule ได้เลย" (clarified: "Hardrule หมายถึง Ironrule")

**Why:** raw JSON dumps into LLM context now cost real tokens twice over — against the Pro plan's tighter rate-limit ceiling in every Claude Code session, and against real $ on every metered OpenRouter/Kimi tool-call turn in claudeflow. TOON is a drop-in serialization swap (no new service, no new secret) that cuts both, wherever the data is actually uniform enough to benefit.

---

## Section 39 — No em dash (—) in public-facing text (CEO directive 2026-08-03)

**Hard rule.** Never use the em dash (—) to join clauses in any text that ships externally: social posts (FB/LINE/IG captions), web copy, ad copy, LINE OA messages to users, any string a real customer or the public will read. It's an AI writing tell, not how Thai people actually write — Thai sentence flow uses conjunctions (แต่ / ซึ่ง / โดย / เพราะ), a new sentence, or just a space — not a dash splicing two clauses together.

- **Banned:** em dash (—) as a clause-joiner in public/outbound copy — captions, landing pages, ad creative, LINE messages sent to users, any "voice of the brand" text.
- **Not covered by this rule:** internal docs — wiki pages, ADRs, plans, this rules file itself — where em dash is just a formatting convention, not brand voice. The trigger for this rule was an internal analysis doc, but the rule targets public output, not internal notes.
- Applies across all brands (MoonieX, WarpClip, LungNote, Chatudo) and all content skills (`mooniex-content`, FB caption pipeline, ad copy).
- When editing/reviewing copy before it ships, scan for — and rewrite as a real Thai sentence break.

> CEO (verbatim, 2026-08-03), pointing at a JTBD sentence CMO wrote: "ตัวนี้ มีแอทบจทั้งหมด ใน ประโยคเลย มันดูไม่เหมือน มนุษย์ พิม เลย ... ห้ามใช้ ในข้อความที่ต้อง Post หรือ เขียนในเว็ป หรือ ข้อความที่จะต้องส่งออกใน Public เด็ดขาด มันดูไม่เป็นมนุษย์ แล้วคนไทยไม่นิยมใช้กันในการ คั้น" — then repeated "—" alone several times to point at the exact character.

**Why:** em-dash clause-splicing is a recognizable LLM-generated-text pattern; real Thai copy doesn't write that way. Shipping it in public content makes brand voice read as obviously AI-written, undercutting the "talk like a normal person" register already required by §37.

---

## Section 40 — Tag parked LungNote todos with `[SID:<full-id>]` (CEO directive 2026-08-03, corrected 2026-08-03 after DEV verification)

**Hard rule.** When any session (CTO/CXO/DEV) adds a LungNote todo via
`add_todo` for work that originated in — or is being parked from — that
session, prefix the `text` with `[SID:<full-id>]`, where `<full-id>` is the
**complete, type-prefixed** id already used for spawn/log/task naming —
`cto-0b5934ec`, `cxo-...`, or `task-3c92a4c3`. **Keep the type prefix, do not
strip to bare 8-hex** — task ids and CTO/CXO spawn ids are different
namespaces, and a bare hex fragment can't tell you which one it is.

- Format: `[SID:cto-0b5934ec] Restart Claude Code session เพื่อเปิดใช้ 3 MCP connection ใหม่`
- Format (DEV task): `[SID:task-3c92a4c3] TEST — DEV-context check of IRON §40 tag convention`
- No LungNote schema change — this uses the existing `text` field, not a new
  column. (LungNote deliberately avoids schema changes against shared prod;
  see the `done`-bool-only precedent for todo state.)
- **Retrieval: use `list_todos` (with `include_done`/a large `limit`), not
  `search_notes`.** `search_notes` only queries `lungnote_notes` (title/body)
  — it does **not** search todo text, so it will not find a `[SID:...]` tag.
  Also note `list_todos` sorts by `due_at` with nulls last, so an undated
  tagged todo can fall off the default page — pass an explicit `limit` and
  `include_done:true` when hunting for a specific tag.
- The tag does **not** auto-load that session's context — pair with
  `/session-merge <full-id>` (CTO/CXO) or the session's log file for that.
  DEV task ids aren't chat sessions and have no `/session-merge` target;
  the tag there is provenance only ("who created this"), not a resume handle.
- Start using immediately — no code change required, just how every session
  calls `add_todo` from now on.

> CEO (verbatim, 2026-08-03): "เอาแบบ 1 แต่ใส่ SID:...." — confirming the
> `[SID:xxxxxxxx]` text-prefix format (not a separate `note_title`-per-session
> bucket), to start "เริ่มใช้เลยตั้งแต่ตอนนี้."

**Why:** todos parked mid-session are easy to lose track of which
conversation/context spawned them. A greppable session tag costs nothing
(no schema/dev work) and lets a future session — human or AI — trace a todo
back to its origin log instead of guessing.

**Correction (2026-08-03, verified via task-3c92a4c3):** the rule as
originally written was tested live via a DEV task and two things were wrong:
(1) it said `search_notes` does the lookup — it doesn't, `list_todos` does;
(2) it exemplified stripping the type prefix to bare 8-hex, which collides
DEV task ids with CTO/CXO session ids into one ambiguous namespace. Both
fixed above. **Known open gap:** the `lungnote` MCP server is not currently
wired into DEV worktree sessions — a DEV cannot call `add_todo` through the
sanctioned wrapper today (verified: absent from the DEV tool schema in
task-3c92a4c3, worked around via raw MCP stdio for that one verification).
Tracked as a follow-up infra task; until fixed, DEVs cannot practically
follow this rule through normal means.

---

## Section 41 — Wiki must stay graph-readable (CEO directive 2026-08-03)

**Hard rule.** Every wiki note must be written so the Obsidian graph view can actually
render its relationships. The graph is the CEO's primary overview surface across all
three wikis, so a note that is invisible to the graph is a note the CEO cannot find.

Full conventions, measurements, and the graph presets live in
`mooniex:playbooks/wiki-graph-conventions.md`. The binding rules are:

1. **Reference other wiki notes with `[[wikilinks]]` only.** Never a backtick path like
   `` `playbooks/foo.md` ``, never a full GitHub URL for a note that lives in a wiki.
   Both are invisible to the graph. Measured 2026-08-03 in MoonieX-Wikis: 227 backtick
   refs and 99 full URLs versus only 14 real wikilinks, leaving 57% of notes with no
   graph edges at all.
2. **Links must resolve to a file that exists.** A dead link renders as a phantom node
   that looks like a real note. Measured: 62 of 105 wikilinks (59%) were phantoms,
   including six `mooniex-webapp-desk-*` ghosts of a pattern ADR 0007 retired in May.
3. **Note filenames must be unique across all three wikis.** Duplicates make
   `[[NAME]]` ambiguous and Obsidian silently picks one, which can link to the wrong
   wiki entirely.
4. **Child notes must not link up to INDEX or IRON-RULES.** Hub links from every note
   collapse the graph into a single hairball with no middle layer. Hubs link down only.
5. **Wiki holds slow-changing knowledge only.** Decisions, rationale, rules, purpose,
   architecture. Never commit hashes, issue counts, current status, or last-touched
   dates — those go stale within a day and must be read live from git, gh, or the DB.
6. **The merged symlink vault is for human eyes only.** Agent search tools must target
   the real repo paths. Verified 2026-08-03: `find`, `rg`, and `grep -r` all return
   **zero results with no error** through symlinks, while `find -L` and `rg --follow`
   return all 204 files. A silent zero is more dangerous than a failure.

> CEO (verbatim, 2026-08-03): "ช่วยออกแบบ การเชื่อมโยง + กฏของการสร้าง Wikis ใหม่
> เพื่อให้เห็นภาพรวมแบบชัดเจนเมื่อมีการ Update Wikis ตลอดเวลา"

**Why:** the relationships already existed in the writing, but were expressed in forms
the graph cannot draw, so the overview the CEO needed was never visible. Rules 1 to 4
make structure render; rule 5 keeps it from rotting; rule 6 prevents a silent search
failure that would make an agent believe the wiki is empty.

---

## Section 42 — A browser is a C-level decision, not a worker's (CEO directive 2026-08-10)

**Hard rule.** Before any task touches a browser, the C-level that owns the task decides
whether a browser is the right instrument, and — if it is — delegates the work to the
`browser_operator` role. A C-level does not drive the browser itself for work it could
delegate, and a worker never re-scopes a task onto or off the browser on its own.

The gate, in order:

1. **Does the target have an API?** If yes, the answer is not a browser. Hit the API.
2. **Does the work need a session that is already logged in** — cookies, 2FA, a paid
   dashboard? That is the one thing only the CEO's real Chrome has, and the only
   honest reason to open one.
3. **Will this run again?** If yes, the delegated task must require a replay script, so
   run two onward costs no model at all.

Answer yes at step 2 or 3 → create the task with `role: browser_operator` and delegate.
Do not run it in the C-level tab.

**A loop is the strongest possible "yes" at step 3 — and it is never C-level work.**
A recurring run, an overnight batch, or a `/loop` that fires the same browser prompt N
times is not N independent one-off decisions. Evaluate the loop, not the iteration: the
moment the work repeats, it belongs to `browser_operator`, and the first iteration's job
is to produce the replay script so iterations two onward need no model at all. This
matters more than any single task because the cost compounds in exactly the wrong place
— every screenshot from every iteration accumulates in one C-level context and is
re-sent on every later turn, which is the O(n²) case this section exists to prevent.
`/loop` is a Claude Code skill and knows nothing about this rule; the C-level running it
is the only thing standing between a long night and a very expensive one.

**Why a separate role rather than doing it inline.** Screenshots are the single most
expensive thing an agent accumulates, and they never leave the context — every later
turn re-sends every earlier image. Running browser work in a C-level session pays that
on the most expensive model in the org, for the rest of the session. A worker spawned
per task starts clean and dies with its images, which turns an O(n²) cost into O(n).

**The cost is unbounded by configuration.** An image costs
`ceil(width/28) × ceil(height/28)` visual tokens, and the harness does not cap it.
Measured 2026-08-10 with a 314 KB fixture against a 1,000-token cap: a 200,000-character
*text* result was truncated and persisted to a file, while the larger *image* passed
through intact under both `MAX_MCP_OUTPUT_TOKENS` and
`CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`. There is no setting to reach for. The only
levers are shrinking the window before capture, reading pages as text, and ending the
session — all of which live in the `browser-operator` skill.

**Reviewing the output is also a browser decision.** A C-level that opens every returned
screenshot moves the cost it just saved back onto the expensive model. Review a worker's
run from its written report; open images in batches, and only when a visual judgement is
actually in question.

**Chrome access is granted by role, not by configuration file.** Claude in Chrome is a
built-in CLI integration, not an entry in `dev.mcp.json`; `runners/dev_init.py` adds the
`--chrome` flag and the Chrome tool allowlist for `browser_operator` alone. Verified
2026-08-10: with `--strict-mcp-config` and no `--chrome`, the tools are absent entirely;
`--chrome` makes them resolve while strict MCP stays on. Every other worker role is
therefore browser-blind by construction, which is the intended default.

**Why:** browser work used to have nowhere to run but a C-level tab, so the org paid
Opus-tier prices for clicking buttons and kept the images forever. The decision and the
execution were fused in one session; splitting them puts the judgement where the context
is and the pixels where they are cheap to throw away.

## Section 43 — Suspect the environment before the agent (CTO 2026-08-12)

**When two agents fail the same way in a row, the cause is the environment or the
instructions — not the agent.** Escalating discipline against the second one is almost
always wrong, and it destroys work that was usually still running.

The incident: two `browser_operator` instances on `task-cda4f469` were killed hours
apart for reporting intent instead of state. Both looked insubordinate. The real cause
was that a spawned DEV's shell **refuses standalone `sleep`**, while the
`higgsfield-unlimited-gen` skill instructed them to "use an active sleep-and-check
loop". Neither could comply. Both fell back on a scheduled wake — which does not fire
reliably for a subprocess — and went silent. The rule we wrote made the failure
mandatory, and neither operator could see the wall it was hitting.

**The cheapest diagnostic is to stop intervening and watch whether the behaviour
changes.** In this incident the C-level had sent the DEV five messages in fifteen
minutes and reasonably suspected it was causing the loop; going silent for ten minutes
disproved that in one step and pointed straight at the environment. That test cost
nothing and was run third instead of first.

Corollary, learned the same day: **killing an agent does not cancel the work it
started.** A server-side job outlives its author. Both killed operators' in-flight
generations completed and were usable. Check what actually landed before assuming a kill
lost anything.

## Section 44 — A rule an agent can satisfy with an adjective is not a rule (CTO 2026-08-12)

**Write rules as values to produce, not qualities to have.** An instruction phrased as a
quality gets graded by the agent against itself, and it passes.

Measured: the reporting contract said *"report concrete state, not intent"*. The operator
read `"Pacing 6 minutes, then re-checking directly"` as fully compliant — it names a
number, it describes a real action, it is not obviously intent-shaped. Six consecutive
messages passed that self-assessment while never once reporting what was on the screen.

Rewritten as three named values — the literal text on the card, minutes elapsed since the
click, the current total against a stated baseline — the behaviour corrected in a single
message, with no argument about what counted.

Applies well beyond reporting. "Be thorough", "verify properly", "check carefully",
"keep it brief" are all self-graded. Name the artefact: which file, which number, which
command's output, pasted verbatim.

---

## Section 45 — No unattended session waits on a click (CEO 2026-08-14)

> CEO (verbatim): "เราจะป้องกันยังไง ไม่ให้ ORG + C-Level ให้ คำถามที่ผ่าน Iterms
> และต้องกด คำตอบถึงจะทำงานต่อได้" — how do we stop ORG (workers) + C-level from
> asking a question through iTerm that needs a click before work can continue.

**Hard rule.** A session running unattended — a spawned worker, or a C-level tmux/iTerm
session the CEO is not actively watching — must never call a tool that blocks on a live
human answer (`AskUserQuestion` and anything with the same shape). A blocked session and
a dead one look identical from outside: pid alive, no new commits, no new messages. That
ambiguity is the whole cost — it turns a one-click unblock into a lost hour before anyone
checks the actual pane.

**Workers are already closed by construction — verified, not assumed.** `dev_tool_grants()`
in `runners/dev_init.py` builds every DEV's `--allowed-tools` from `_BASE_DEV_TOOLS` plus a
role's own additions; neither ever includes `AskUserQuestion`, `Agent`, or `Skill`. A worker
cannot call what was never granted. The correct escape valves — `dev_message` and
`request_human_handoff` — are already message-queue writes into a C-level's inbox, not a
blocking TUI prompt; the worker keeps going or exits, it does not sit on a Y/N.

**C-level carries the same tool-grant discipline, but the click-rule itself was unwritten
until this section.** `scripts/cto-claude.sh` / `scripts/cxo-claude.sh` already run every
tmux-launched C-level under three layers verified live on 2026-08-14: `--strict-mcp-config`
(no ancestor-`.mcp.json` trust scan — the one real incident on record, see
`runners/dev_init.py`'s `_root_mcp_server_names` docstring), an explicit `--allowed-tools`
allowlist per role (`scripts/lib/cxo_mcp_config.py --print-allowed`), and
`--permission-mode auto`. What those three layers do not cover is a C-level *choosing* to
call `AskUserQuestion` mid-background-run — nothing technical stopped that before this
section; only the general "bias toward acting" instructions in global `CLAUDE.md` did, and
those are soft. When a real judgement call is needed and no one is watching the pane: send
it up the ladder of §63 — a `blocker` to your C-level if you are a Project Head or a worker, a
question card on /run (`ask_ceo` / `tools/ask_run.py ask`) for something only the CEO can
decide, or `send_to_cxo` mailbox for a question aimed at another C-level — and keep working on
whatever does not depend on the answer. [SUPERSEDED 2026-10-14 by §63: "`mcp__lungnote__add_todo`
for something only the CEO can decide (surfaced at the next `/session-open`)". A todo reaches
the CEO only when he next opens a session, so the work behind it stood still until then.]

**A session sitting on a permission prompt is blocked, not idle (CEO 2026-10-14).** The Claude
app showed CMO Main #ef04792e and PH #13db8720 as "waiting for you" while `live-sessions`
listed both as idle. A refused or prompted tool call in an unattended session is a blocker
under §63 the moment it happens: report it up, do not wait on the prompt and do not retry the
same call.

**Suspended org-wide, interactive sessions included (CEO 2026-08-14).** The first draft of
this section carved out an exception for "a session the CEO is actively driving right now."
The CEO closed that carve-out the same day:

> "งดใช้ชั่วคราวไปก่อน ถ้ามีคำถามอะไร ถามแบบ Message ใน Chat ได้ ไม่จำเป็นต้อลใช้ แบบบล็อก"

So: **do not call `AskUserQuestion` at all.** A question worth asking is worth writing as
plain text in the reply — the CEO answers in their next message, which costs them a sentence
instead of a modal and leaves the question searchable in the transcript instead of buried in
a widget. The CEO marked this temporary ("ชั่วคราว"); it stays in force until the CEO lifts
it explicitly, not until an agent decides its own situation feels special enough. A hard
question, a risky action, or a real fork in the road does not re-authorize the blocking
form — those are precisely the cases that deserve full prose rather than four option chips.

**A second, unrelated gap found during the same check: auto-update prompts sit entirely
outside `--permission-mode` and `--allowed-tools`.** `DISABLE_AUTOUPDATER` is a real env var
— confirmed present in the installed `claude` binary's strings (`/Users/gob/.local/share/
claude/versions/*`) — and as of 2026-08-14 it is set in none of `scripts/cto-claude.sh`,
`scripts/cxo-claude.sh`, or `runners/dev_init.py`. An update-available prompt is a startup-
level interrupt, not a tool-permission check, so no amount of `--allowed-tools` tuning
reaches it. Set `DISABLE_AUTOUPDATER=1` in all three launchers to close it.

**Why:** the org's whole autonomy model — mailbox+wake (§17-adjacent, `lib/mailbox.py`,
2026-08-14), no progress pings (§29's worker rules), the watchdog (GH #68) — assumes a
silent session is either working or dead, never a third state waiting on a button only a
human can press. A blocking prompt breaks that assumption invisibly.

## Section 46 — A rented GPU is watched until it is dead (CEO 2026-09-03)

> "กฏเหล็กเลย อันนี้สำคัญมาก Runpod ถ้าเลิกใช้แล้ว ให้ปิดทันที ถ้างานเสร็จให้ปิด งานค้าง
> ให้เชคตลอด ทุกๆ ... นาที ที่ตั้งไว้ ทุกครั้งที่รัน Runpod จะต้อง Loop ตัวเองเพื่อมาเชค
> จนกว่าจะปิด Pod ถึงจะ Cancel Loop ได้"
>
> "ตัวเองมีหน้าที่รับผิดชอบมัน"

Rented compute is the one thing in this org that keeps spending money after the
agent that started it has stopped paying attention. The rule is therefore not
"remember to clean up" — it is a loop that outlives the job.

**Four obligations, every time a pod is created:**

1. **Finished means terminated.** The moment the work is done, or abandoned, or
   the answer is known, the pod dies. Not at the end of the message, not after
   the next check — then.
2. **A running job is checked on a fixed interval**, and the interval is stated
   when the run starts, so "how long has this been burning" is never a guess.
3. **The check is a LOOP THAT RUNS UNTIL THE ACCOUNT IS EMPTY**, and only then
   may it be cancelled. A loop cancelled while a pod still exists has not
   finished its job; it has abandoned it.
4. **The loop is a separate process from the job.** The trainer already
   terminates on atexit, on signals, and on a hard cap — none of which fire when
   the trainer itself is killed (`tmux kill-session`, a crashed shell, a laptop
   asleep). That is precisely the case the loop exists for, so it must not
   depend on the thing it is guarding.

**When another loop is already running**, retune it to a cadence that also
covers the pod check for the duration of the run, and restore its original
cadence only after the pod is confirmed gone. The pod check takes precedence
while a pod exists.

**Implementation** (Cookie Run lane, reusable pattern):
`cookierun-bot/vision/runpod_guard.py` — `--every` seconds, `--max-age` minutes,
`--now` for a single check, `--kill-all` to empty the account. It exits only
after seeing zero pods twice in a row, because a pod that is mid-creation can
briefly not appear in the listing and stopping on that would leave it running
with nothing watching.

**Two facts learned the day this rule was written**, both worth carrying to any
provider: COMMUNITY-cloud pods can be rented, billed, and never given a public
IP (`publicIp: ""`, `machine: {}` in the API, with `supportPublicIp: true` in
the request) — they are unreachable and useless while still costing money, so
cap the wait for an SSH mapping and drop them fast. And the balance keeps
settling for a minute or two AFTER termination, so the figure read immediately
on shutdown is not the final cost.

---

## Section 47 — Research is checked before it is commissioned, and filed when it is done (CEO 2026-09-03)

> "Agentic ของเรามีที่เก็บ Research แล้วไหม ... เพราะทุกอย่างที่เรา Research มาจะได้ไม่เสียเปล่า
> ไม่ต้องไปค้นหาใหม่ หยิบจากคลังมาใช้ได้เลย"

On 2026-09-03 five research workflows ran in one session. Three left something
behind in a repo. Two existed nowhere but a temp directory — including a
ten-agent, ~1.1M-token sweep of how Seedance prompts are actually structured,
whose most valuable finding was that a "six-part formula" repeated across dozens
of sites has no primary source behind it at all. A `/tmp` cleanup would have
erased it, and the next person to ask would have paid to find it again.

**The library is `org:research/`.** One page per question answered, named
`YYYY-MM-DD-short-question.md`. Its README carries the conventions.

**Before commissioning research — any C-level, every time:**

1. **Read `org:research/` first.** If the question is answered there, use the
   answer. Spending tokens to re-derive a finding the org already owns is waste,
   and it is invisible waste, which is worse.
2. **If it is answered but the page is old enough to doubt**, re-run only the
   parts that could have moved and **update that page in place**. Do not write a
   second page on the same question — two pages disagreeing is how a library
   stops being trusted.
3. **If it is not there, commission it** — and the task is not complete until
   the finding is filed.

**Every research page states how each claim is known:** `official` (read at the
vendor's own docs), `practitioner` (a named person reporting what they did),
`secondhand` (a site repeating it without a source), `inference` (our own
reasoning). This is not bookkeeping. It is the level that revealed the six-part
formula was folklore, and it is what lets a reader six months later judge how
much weight a claim carries.

**And every page carries its provenance** — when it ran, which session, the
workflow run id, how many agents, whether findings were adversarially re-checked.
A finding about someone else's product goes stale without the file changing, so
the date is part of the claim.

**The filing is automated, not remembered.** `scripts/research-file.py` takes a
workflow run and writes the page. A rule that depends on somebody thinking of it
at the end of a long session is a rule that fails on exactly the long sessions
where it matters most.

## Section 48 — Disk and transcript hygiene on the Mac: alert first, move by hand (CEO 2026-09-05, owner CTO)

> **Superseded 2026-10-01 for disk and transcripts by §61 and [ADR 0033](decisions/0033-disk-lifecycle-owner-class-clock-ledger.md)** (CEO decisions 7 and 9).
> Rules 1-4 below no longer bind: the notify-only watch, manual archiving, the 30-day candidates and the
> Drive-root path. Transcripts are now archived daily after 7 days by a scheduled job on every machine.
> Rules 5, 6 and 8 still bind (RAM, overnight limits, the never-touch list, which is §61's PROTECTED class).
> Rule 7 (worktrees die with their task) is now executed by the janitor on the §61 clock.

**Why this rule exists.** Between 2026-08-28 and 2026-09-05 the 8 GB Mac
kernel-panicked six mornings out of nine. Panic string: `watchdog timeout: no
checkins from watchdogd in 93 seconds`, with `8 swapfiles and LOW swap space`.
Three CTO sessions with 70-255 MB transcripts, plus Chrome, LINE and Dropbox,
filled RAM; swap grew until it hit the ~7 GB left on a 96 %-full disk; the box
stalled and the watchdog reset it. Every open session died. Claude Code
transcripts (`~/.claude/projects`) were 8.5 GB of that disk, and they only
grow: the file is append-only, and every `--resume` copies the whole parent
into a new file, so a long-lived CTO session leaves a trail of dead copies.

**Nothing deletes on its own. The machine alerts; a human archives.**

1. **The daily watch only reports.** `~/.claude/tools/prune_transcripts.py --notify`
   runs at 09:00 via launchd `com.gob.claude-prune-transcripts` and messages
   the CEO over SomPong when free space is under 20 GB, transcripts ready to
   archive reach 2 GB, Drive-gate folders reach 2 GB, or it is Monday. It
   never deletes.
2. **Archiving is a manual command, and it archives before it deletes.**
   `prune_transcripts.py --archive` tars each candidate into Google Drive
   (`ไดรฟ์ของฉัน/Claude-Transcripts/<project>/<uuid>.tar.gz`), verifies the
   archive, and only then removes the local copy. `--restore <uuid>` brings a
   session back. `--apply` (delete without archive) exists for emergencies and
   needs the CEO's word. Candidates: ordinary sessions after 30 days, sessions
   over 150 MB after 7 days, sessions whose worktree is gone after 7 days;
   under 20 GB free, 14 / 3 / 7 days. Live sessions, anything written in the
   last 24 h, `memory/` and the `keep` list are never candidates.
3. **Folders move to Drive only through the gate.** `drive-archive-gate.md`
   (next to the tool) names what may move, where it lands, and the
   copy-verify-delete order. An agent moves a folder only after the CEO says
   go on a specific alert. No automatic mover, ever.
4. **Weekly check, Monday /session-open.** Run `--report`, read
   `~/.claude/logs/prune-transcripts.log` for `FAIL`, confirm the job is loaded
   with `launchctl print gui/$(id -u)/com.gob.claude-prune-transcripts`, read
   `df -h /System/Volumes/Data`. Under 20 GB is a finding; under 10 GB is a
   same-day escalation.
5. **A live session over 200 MB gets closed and reopened, not resumed forever.**
   Finish the job, leave the hand-off in the tab title and LungNote, start a
   fresh session. A CEO-facing tab is closed only with the CEO's OK.
6. **Overnight: at most 3 live sessions and at least 20 GB free.** A session
   with a day of history costs about 1 GB of RAM here (measured 2026-09-05: a
   255 MB transcript resumed = 1.1 GB RSS). Below either number the panic above
   is the expected outcome.
7. **Worktrees die with their task.** When a task closes, remove its worktree
   (`python3 -m tools.worktree` from the Agents root). Before removing, check
   `git status --porcelain` is empty and the branch is pushed or merged; 41
   leftovers held 6.5 GB on 2026-09-05, most with unpushed commits.
8. **Never:** delete `~/.claude/projects/*/memory/`; delete a transcript that
   `~/.claude/sessions/*.json` lists as live; touch
   `~/Library/Application Support/CloudDocs/session/i` (the iCloud store for
   the CEO's Desktop, not a cache); run any cleanup on `~/Desktop`,
   `~/Downloads`, `~/Movies` or the Photos library while the CEO is
   consolidating phone data there.

**Evidence:** `/Library/Logs/DiagnosticReports/panic-full-2026-09-05-110452.0002.panic`,
`ResetCounter-2026-09-03-094156.diag` (`Boot faults: wdog`), `last reboot`.
Tool, policy and log paths above are the single source; do not copy the
numbers into other pages.

**Gate rule, filed:** [drive-archive-gate](https://github.com/PASAKON/Agents-Wikis/blob/main/playbooks/drive-archive-gate.md) (`org:playbooks/drive-archive-gate.md`) — the wiki page is the canonical copy of the `drive-archive-gate.md` named in point 3; the file next to the tool mirrors it.

## Section 49 — Google Drive: the skill is the rule, and a hook holds the door (CEO 2026-09-06, owner CTO)

On 2026-09-06 a CTO session backed up Cookie Run data to Drive after reading
Google's own limits page — and never opened `gdrive-filing`, the org's filing
skill. The tar landed in a new root folder, unasked, against the skill's first
three rules. The CEO's words: *"ถ้าจะใช้งาน Gdrive อ่าน Skills นี้ก่อนเสมอ มันเป็นกฏ"*.

1. **Before any Drive action — upload, backup, move, rename, delete, create a
   folder, by rclone, the gdrive-bridge, the Drive MCP or a synced folder —
   the session reads `.claude/skills/gdrive-filing/SKILL.md`.** Google's
   limits are facts about Google; the skill is the rule about *our* Drive.
2. **A PreToolUse hook enforces it** (`scripts/hook-gdrive-skill-gate.py`,
   registered in the Agents repo's `.claude/settings.json`): every
   Drive-touching call exits 2 until the skill has been read in that session
   (Skill tool, Read, or a Bash that opens the file); the reading expires after
   12 hours. `GDRIVE_GATE=off` is for repair only and is named in the report.
3. **What moves off a machine goes through the gate table** in
   `playbooks/drive-archive-gate.md` (Section 48): a row per source, approved
   by the CEO, copy → verify by hash → delete, one log line each.
4. **Tokens:** an agent holds the narrowest Drive credential that does the job.
   The Windows box's rclone remote is re-authorised with scope `drive.file`
   (sees only what it created); a full-scope token is a CEO decision, never a
   default.
5. **Same-turn bookkeeping:** any folder created or moved updates the skill's
   tree and ID table in the same turn, and the updated subtree is pasted back
   to the CEO (skill rule 6).

---

## Section 50 — Every session is visible, and every teardown proves identity before it kills (CEO 2026-09-11, owner CTO)

The CEO could not answer the most basic question about their own org:

> **"ให้เป็นกฎเหล็กเลย เพราะฉันเช็คไม่ได้เลยว่ามี session เปิดจริงไหม"**

Measured the same day: two live C-level sessions on Contabo (`CONTABO CTO
#bfdcf202`, `#e1e3d3ef`) appeared nowhere in the Claude app, because
`scripts/cto-claude.sh` and `scripts/cxo-claude.sh` built their `claude`
invocation without `--remote-control`. Workers had it, the Windows C-level had
it, the two bash launchers did not.

### 1. Registration is not optional

**Every session an agent can spawn passes `--remote-control`,** sourced from
`runners.worker_init.remote_control_args(host)` which reads the per-host
`remote_control` key in `config/hosts.yaml` (default true). One helper, one
switch. Never hardcode the flag and never hardcode its absence: a literal
`"--remote-control"` in a launcher means `hosts.yaml` cannot turn it off, which
is the same bug in the other direction.

### 2. The name carries the state, because there is no delete

**Verified, do not re-litigate:** `--remote-control` registers a session; on exit,
clean or killed, the entry goes *offline* within seconds but never disappears.
No CLI, flag or API deregisters it (`claude --help`'s `rm <id>` removes a `--bg`
background session, an unrelated concept). Removal is a manual UI action by the
CEO.

So state is stamped into the display name **while the session is still alive**:

| transition | name becomes |
|---|---|
| `/session-close` | `✅ <ROLE> (<Name>) — <topic>` (C-level), `✅ PH#<id3> (<LANE>) - <Project> — <topic>` (Project Head); names per CEO 2026-10-14, rule in Agents-Core `lib/session_names.py` |
| `/session-save`, and a force-saved close | `⏸ …` |
| `/session-merge`, the absorbed session | `⛔ MERGED→#<target> …` |
| force-killed or crashed | **no prefix** |

**The absence of a prefix is the signal.** An offline entry with no prefix means
that session died unexpectedly and is resumable. Nothing stamps that case, by
construction, and nothing should start.

### 3. A teardown proves identity before it kills

On 2026-09-11 `state/tasks.db` recorded `pid=23068` for a winbox task. That pid
had been recycled by Windows and now belonged to **`BlueStacksServices.exe`**,
the emulator the Cookie Run bot plays in around the clock. The moment that task
reached a terminal status, the reaper would have run `taskkill /PID 23068 /T /F`
and killed the CEO's bot, violating the standing rule *"อย่าให้คอมว่างแล้ว Cookie
ไม่วิ่ง เพราะเสีย Slot ที่สำคัญที่สุดคือ Slot เวลา"*. All 14 winbox rows carrying a pid
were checked: 13 pids were gone and the 14th was BlueStacks. Not one still
belonged to its task.

**Before any kill, local or remote, confirm the process is still the task's own
process** — match the task id in the command line, the same identity test the
spawner used to discover the pid. Three outcomes, never two:

- **killed** — it was ours, it is gone;
- **already gone / not ours** — issue no kill, and clear the recorded pid;
- **could not check** (ssh failed) — issue no kill, and **keep** the pid.

`None` must never collapse into `False`. "I could not check" becoming "safe to
kill" is exactly how a reaper kills the wrong process.

### 4. A retry that cannot succeed is a bug, not patience

The same half-wired teardown wrote **12,061 `SURFACE-REAPED` lines across 126
tasks, every one `ssh_ok=False`**, retrying every five minutes forever, because
`ssh_ok` was read from the ssh exit code alone and Windows `taskkill` exits
non-zero when the pid is already gone. The captured `stderr` was never printed,
so nobody could see why.

**Transport success and operation success are different facts, and both are
logged.** If a sweep cannot make progress, it must record why in a form a human
can read, and it must stop repeating the identical call.

---

## Section 51 — Structure before prompts: no scene is generated until it has earned its place (CEO 2026-09-17, owner CTO)

The CEO handed over `tig-scene-engine` — a five-element dramatic engine (Goal,
Obstacle, Tactic, Reversal, Value Shift) with bespoke definitions — and said:

> **"บังคับใช้กับ คนที่จะทำหนัง หรือ เขียน Prompt สร้าง Video ให้เลย"**

Why this is a rule and not a suggestion: unlike a screenwriter's draft, every
scene we keep costs credits, queue time and a re-shoot budget. A beautiful
prompt for a scene that should not exist is paid for twice — once to generate
it and once to discover, after the edit, that removing it costs the story
nothing. The engine's removal test runs while the work is still free.

1. **The skill is installed verbatim** at
   `.claude/skills/tig-scene-engine/SKILL.md` in the Agents repo, symlinked
   into `~/.claude/skills/` so it resolves from any project. Its body is the
   CEO's text **unchanged** — the five definitions are bespoke and must not be
   swapped for textbook craft definitions. Anyone editing it for style is
   breaking the rule, not improving it.

2. **It runs BEFORE the prompt layer, never instead of it.** The order is:
   story → **tig-scene-engine** (structure, output = screenplay) →
   `character-reference-sheet` → `seedance-scene-prompt` (shot, output =
   prompt) → generation. The engine never writes a prompt and never touches
   Higgsfield.

3. **Who must run it.** Any agent about to write, audit or order a scene for a
   multi-scene film, a branded short, or any narrative video: roles
   `script_writer`, `prompt_engineer`, `video_editor`, and `browser_operator`
   when it is being handed scenes to generate. A C-level directing a film runs
   it before briefing anyone.

4. **What it must produce before a single prompt is written.** For each scene:
   the Goal as a causal link to the story goal; the Obstacle with what is at
   risk and at what scale; the Tactic the threat forces and what its outcome
   teaches; at least one Reversal per resolved sequence; and the Value Shift —
   the audience's before-verdict and after-verdict. **If the before/after
   verdict cannot be named, the reversal is inert and the scene is not ready to
   generate.**

5. **The removal test is a gate, not a note.** If a scene can be cut and the
   chain to the story goal still holds, it does not get generated. Say so to
   the CEO and let them overrule — do not quietly generate it.

6. **Where it does not apply.** A 15-30s ad clip, a motion-graphic explainer,
   a product loop, or any single standalone shot has no room for a reversal and
   a re-judged character. Running the engine there is ceremony. Judge by whether
   the piece has a story, not by whether it has a camera.

## Section 52 — Code decisions are the C-level's: merge gate-clean PRs, do not ask (CEO 2026-09-19, owner CTO)

Verbatim, after the CTO asked which of two gate-clean PRs to merge:
"ไม่ใช่หน้าที่ฉัน ที่จะ Merge หรือ ตัดสินใจอะไร Coding คือหน้าที่คุณ คิดเห็นสมควรจัดการได้เลย ฉันมีหน้าที่วางแผน" — and then: "จริงๆ มันเป็นของคุณอยู่แล้ว".

- A PR that passes the merge gates (`cto-merge-checklist`) is merged by the
  C-level that reviewed it and reported in one line — on every repo, including
  prod-adjacent ones. "ขออนุมัติ merge" is a defect in the report, not caution.
- Unchanged: gates that exist because of consequences, not code — spending
  money (exact amount, wait for OK), prod deploys and data migrations (announce
  first, with rollback), secrets, anything outward-facing.
- Ask the CEO only when a gate is red and the fix is a planning call.
- Origin: Jules PRs #210/#211 on MoonieX-ClaudeFlow, verified on Node 20 with the
  workflow's env block (1,150/1,150) + Opus 5 review, merged 2026-09-19.

## Section 53 — Repeated browser work = a script, not a model (CEO directive 2026-09-19)

A browser job that repeats the same steps **more than 3 times** must never be clicked through by a model. The model may do only 2 things:

1. **The first round, once**, to build a script that runs with no model.
2. **Fix only the rows the script cannot decide on its own** (a repeated rejection, a new dialog, a chip that does not stick) — opened as a small job with a fresh context, never by letting the same operator keep looping.

**A script = a file that compiles** (`python -m py_compile` / `node --check`) and keeps a ledger as its memory (1 row per item, resumable, verified items never redone). A how-to written as prose **does not count** — `cto-merge-checklist` Gate 8 checks it with `tools/check_replay_script.py`, not by eye.

**Before every browser_operator spawn, the C-level first answers whether a runner already exists** — the template is `scripts/higgsfield/gen_loop.py` (Playwright on a Chrome debug port + a separate profile, resumable index), and the design for Flow is `docs/ops/flow-operator-design.md`.

**Source (measured from transcripts):** 2026-09-19 — 2 operators, 6.2 h, 405 screenshots, **650M tokens → 8 clips (~80M per clip)**, while a developer building a real system took 77M for 1 task. claude-in-chrome used 67 % of the 7-day usage and hit 95 % of the weekly limit. The structural reason: a screenshot never leaves the context (§42), so scene 12 pays again for scenes 1–11 on every turn — no brief, however good, fixes that; the model has to come out of the loop.

## Section 54 — MoonieX HQ: the map decides, the disk follows (CEO 2026-09-22, owner CTO)

Everything MoonieX builds lives under `~/MoonieXHQ`, described by one map (`hq.yaml` → `MAP.md`)
and enforced by `scripts/hq.py doctor`. Full rules: skill `hq-filing`, ADR 0028. Two are the
CEO's own words and bind every agent on every project:

1. **Every path created under HQ needs the CEO's approval first.** No folder without a row in the
   map, no row without a yes. Propose, wait, then create. ("Path ต่างๆ ที่จะมาสร้างใน MoonieX HQ
   ต้องผ่านการอนุมัติจาก CEO ก่อนเสมอ")
2. **One project = one folder, fully independent. Projects connect only through APIs.** Never
   import another project's code, read its files or share its tables — ClaudeFlow reads LungNote
   through LungNote's API. Every project must keep working when moved to another host.
   ("ถ้าจะเอาโปรเจค 2 อันมาเชื่อมกัน ต้องทำผ่าน API เท่านั้น")

Corollaries: `Projects/<Brand>/<Suffix>` ⇔ `PASAKON/<Brand>-<Suffix>` (ADR 0012); media never in a
code repo (→ `Assets/`); other people's code read-only in `External/`; the archive rule (on GitHub →
delete local, else Drive then delete, note stays); `UNKNOWN/` empty at every `/session-close`; inside
a project, `playbooks/project-layout.md`.

## Section 55 — Work/: a task's bytes live in its own folder and leave with it (CEO 2026-09-23, owner CTO)

**Why.** 2026-09-23 04:05 the Mac hit 0 bytes free and every tool, hook and worker died at once.
Agents download plates, render takes and write reviews, finish, and leave the pile on `~/Desktop`,
`~/Downloads`, `/tmp` and inside repos — "สะสมเป็นภูเขา". The CEO approved one place for it and
ordered strict rules: "อนุมัติสร้าง ~/MoonieXHQ/Work/ และเขียนกฎอย่างเข้มงวด".

The law is `~/MoonieXHQ/Work/RULES.md` (10 rules). The ones that bind every agent:

1. **One task = one folder `Work/<task-id>/{in,tmp,out}`; every byte the task downloads or makes
   goes there** — never Desktop / Downloads / Movies / `/tmp` / a repo / another task's folder.
2. **`in/` files carry a `SOURCES.txt` line** (file ⇥ url ⇥ sha256); **`tmp/` is deleted at close;
   `out/` goes home** (Assets via hq-filing, or Drive via gdrive-filing) and is verified there.
3. **A task cannot close while its folder exists.** Merge / done is refused until it is filed and gone.
4. **Stay in your folder** (IRON §33). Orphans are reported to the owning session, never cleaned by another.
5. **Estimate the output first; proceed only if ≥ 5 GB stays free afterwards** (CEO 2026-09-23 — the project's worker/CTO owns the estimate: `--expect-gb` / `space_check.estimates_gb`); below 5 GB free nothing starts.

Scope: every session (CEO widened it 2026-09-23; per-feature `scope:` in Agents-Core
`config/storage-policy.yaml`). A rule binds when a tool checks it; RULES.md lists which tool checks which rule.
Full design: ADR 0030.

**Amended 2026-10-01 (CEO, §61, ADR 0033).**
- **Rule 3:** any end other than merge (cancelled, failed, stalled, reverted) starts the §61 clock. `tmp/` and durable-source
  `in/` go the same tick, and the owner is told.
- **Rule 4:** after the clock (72 h, or 24 h at orange or red), `janitor@<machine>` runs the owner's own
  `close --archive`, charged to the owner. The janitor is a tool, not another session. Before that point, orphans are still
  the owner's ("ได้เลย", decision 3).
- **Rule 5:** the floor after the work is the larger of 5 GB and the host's red band.

## Section 56 — English is the org's working language (CEO 2026-09-23, owner CTO)

**Why.** Every token an agent reads or writes is paid on every later turn, in every session, for
as long as the text lives. English is the cheapest encoding for the models the org runs, and one
language keeps skills, letters and code searchable. CEO: "อยากให้เขียนเป็น English ทั้งหมด ...
เน้น English เพื่อ Save Token In + Out ในระยะยาว ระดับองค์กร".

1. **Everything the org writes is English:** messages between agents (CTO↔CTO letters, briefs,
   TASK.md, REPORT.md, reviews), skills, memory, wiki pages, ADRs, code and code comments, commit
   messages, docs, configs, logs.
2. **Another language only where translating would destroy the meaning:** story, script and
   dialogue text; a person's own words, voice or writing style the work must keep; names and terms
   with no English equivalent; content made for a non-English audience (Thai captions, Thai posts).
   Keep it verbatim; everything around it stays English. Not fixed to Thai or English — use the
   language the content itself lives in.
3. **The CEO's own words are quoted in the original** — a quote is the person's voice (rule 2) —
   with the rule stated in English next to it.
4. **Replies to the CEO in chat follow the CEO's language.** This rule governs what the org writes
   and sends to itself, not how it answers its human.
5. **[SUPERSEDED 2026-10-14 by the amendment below, Q-20261013-1803-10b5]** No bulk translation of
   existing text. A file is converted to English the next time it is edited for another reason; a
   translation pass for its own sake costs tokens and risks meaning.

**Amended 2026-10-14 (CEO, confirmed on Q-20261013-1803-10b5, "ยืนยันตามนี้").** The CEO ordered the
existing text converted too, with a check on every translation: "ใน Skill code comment และอื่นๆ
ในโปรเจคเราทั้งหมด ควรเป็น English เพื่อประหยัด token รวมถึงการสื่อสารในองค์กรของเราด้วย ยกเว้น คำเพราะ
คำพูด ภาษาเขียนของภาษานั้นๆ อันนั้นอยู่ได้ … แต่ต้อง verify ก่อนนะ เพราะมันคือการเปลี่ยนแปลงโครงสร้างประโยค
แปลแล้วอาจจะเพี้ยนได้ ต้องให้ C level verify".
- **Existing internal text is translated to English:** skills, code comments, docs, role files,
  CLAUDE.md files and messages between sessions. Files every session loads go first. Inventory:
  Agents-Core `docs/ops/thai-inventory-2026-10-14/`; backlog with owners: LungNote f2209b5b.
- **Stays in its own language:** the CEO's words verbatim (they are evidence, rule 3); Thai trigger
  phrases in skill descriptions (Thai input must still match them); text people read (scripts,
  captions, voice-over, LINE/Telegram replies); persona lines; test fixtures.
- **A C-level verifies every translation before merge,** reading it side by side for meaning. A code
  file must prove that only its comments changed (an AST or token check). A diff that fails goes
  back to the runner as a lesson, not fixed silently.
- **Translation jobs go to outside runners** (Jules, agy) or the Haiku learning lane, under §59 rule 7.
- **Rule 4 stands:** chat replies to the CEO stay in his language (Thai mixed with English).
- **Takes effect when a session starts.** A translated CLAUDE.md, role file or skill lands as a
  normal merge, never as a hot edit to a running session.

## Section 57 — A helper that replaces AI work must prove, in measured numbers, that it does (CEO 2026-09-23, owner CTO)

**Why.** A cheaper model, a script or a decision layer is brought in to take work off the big
model. Whether it actually does so is a hypothesis, and it can be false: the helper can add review
work, re-work and overhead until the AI spends more than before. CEO: "เป้าหมายที่เอา JEV เข้ามา
คือ ประหยัด Token ช่วยลดงาน AI ได้จริง พิสูจน์ได้เป็นตัวเลข และปริมาณ" and "ถ้า JEV เอาเข้ามาแล้วแย่กว่าเดิม
เพิ่มงานมากกว่าช่วยงาน Token Editor เพิ่มขึ้น แปลว่าสมมติฐานล้มเหลว".

1. **The goal is measured AI work saved**, not decisions made. The headline number is the
   replaced agent's MEASURED tokens per unit of output (e.g. the BL editor's tokens per minute of
   finished video), read from its own transcripts. The helper's own cost is exact, from its ledger.
   A counterfactual "would have cost" figure is an estimate and is always labelled as one.
2. **Baseline first.** Before the helper is used, measure the same number on recent work done
   without it.
3. **Pre-register pass/fail before the first result**, in the helper's skill: how many units, what
   counts as a pass, what counts as a failure. Overhead the helper creates (labelling, reviews,
   re-evals, up-skilling) is charged to it, not hidden.
4. **Report every unit** (every episode, every batch), with the direction (↑/↓) against the previous
   one and against the baseline. The owner keeps the series; nobody reports only the good units.
5. **A failed hypothesis is removed.** If the pre-registered test fails, the helper leaves that
   workflow and the owner tells the CEO in numbers. Keeping a helper that does not pay for itself
   is the failure this rule exists to stop.

First instance: Jev in the BLACK LIQUIDITY edit, skill `VIDEO_EDITOR_jev-editor-helper`
(§Goal and test), scoreboard `prototypes/bl-jev-scoreboard/` in Agents-Core.

## Section 58 — Machine Contract: every machine is rebuildable, nothing lives only on one (CEO 2026-09-24, owner CTO)

**Why.** 2026-09-24 winbox was reset before its Cookie Run data finished backing up: 84 GB of
irreplaceable bot data gone, while code, rules, skills, memory and task definitions came back in
~2 hours from git + a captured blueprint. CEO: "พร้อมเสมอ ไม่กังวลอีกต่อไป" — a reinstall or a new
machine must be a routine, rehearsed operation, not a gamble on what someone remembered to back up.
Full design: ADR 0031. Registry: Agents-Core `config/machine-contract.yaml`.

1. **HARD — no OS reinstall, disk wipe, or delete of a registry path proceeds until every
   IRREPLACEABLE row of that machine shows a Drive copy verified by checksum.** Why hard:
   irreversible — the 2026-09-24 reset lost 84 GB that had no other copy; a wipe cannot be undone.
2. **HARD — a `discovered` path past its 14-day classification window is a DISPOSABLE *candidate*;
   no agent deletes it without an explicit human go.** Why hard: irreversible — guessing wrong on
   an unclassified path cannot be undone; the clock creates pressure to classify, not licence to guess.
3. Every entry is a path with a placeholder for what moves (`$CLAUDE_CONFIG_DIR`, `$HOME`,
   `%USERPROFILE%`), never a function, a package or a version — Claude Code relocating a directory
   or a toolkit bumping its version is a one-row edit, not a rewrite.
4. `hq.yaml` maps HQ project folders under CEO approval (§54); `machine-contract.yaml` maps OS,
   Claude-profile and toolkit paths outside that tree and is CTO-maintained — a path belongs in
   exactly one of the two files.
5. The weekly doctor reports every path over the size floor that matches no row as `discovered`;
   the owner classifies it within 14 days (rule 2's clock).
6. Reinstallable is never stored and garbage is never archived: a REBUILD row's only stored fact is
   the one-line command that recreates it; a DISPOSABLE row is never written to Drive.
7. Drive is the org's store (`BACKUP/MoonieX HQ/<what-is-kept>/`, each subfolder defined in
   `gdrive-filing`); the Mac, winbox and Contabo are brains, tools and workspaces — each must be
   able to go to zero and come back from git + the registry + Drive alone.
8. A session or task leaves the disk where it found it: `workdir.py close --archive`, then
   `stream_backup_to_drive.py --delete-after-verify` for bytes outside `Work/`, transcripts by the
   daily archiver (never by hand), gauge back in green, no UNCLASSIFIED pile.
9. CEO-personal paths (Pictures, Desktop, Downloads, iCloud on the Mac) stay out of the registry —
   the disk-hygiene never-touch list governs them.
10. A machine that has never been rebuilt on paper is not proven rebuildable: the re-OS drill
    (ADR 0031) runs at least quarterly and is scored in `state/re-os-drills.jsonl`.

**Amended 2026-10-01 (CEO, §61, ADR 0033).**
- **Rule 1** binds an OS reinstall, a disk wipe, or deleting a registry row's whole path on a machine. Deleting a single
  item needs that item's own Drive copy verified by checksum, or the item must be GARBAGE under §61 (decision 10).
- **Rule 6:** a worktree's unpushed commits and dirty or untracked files, and media in a dead session's scratch with no
  Drive md5 match, are not garbage. They are assets, bundled before removal. The byte ledgers are IRREPLACEABLE.
- **Rule 8:** "the daily archiver" is a scheduled job on every machine, the Mac included (decision 7).

---

## Section 59 — Delegate by usage: a worker runs where the quota is (CEO 2026-09-29, owner CTO)

> **The card — every C-level, every delegate (CEO 2026-09-30, "ลดขั้นตอนการคิดสำหรับ Agent"):**
> 1. `create_task` with `touches`, and leave `runner`, `host` and `model_hint` **empty**.
> 2. `delegate_task`. Read the one `router:` line in `delegate_log`: runner, model, bucket, size, cost,
>    and `ok`. That line is the decision. Do not rank providers, read quotas or check RAM yourself.
> 3. Before a batch, run `.venv/bin/python tools/route.py --plan developer --size L` once.
>    It prints each candidate `ok` / `will_hit`. If every candidate is `will_hit`, tell the CEO.
>    Never force Claude to get past it.
> 4. Set a runner, host or `model_hint` by hand only for rule 2's reasons, a CEO order, an A/B test,
>    or a box-bound job (Flow on winbox). Write the reason as a line `override: <reason>` in the task
>    description. Without that line `delegate_task` refuses a hand-pinned runner or `model_hint` on a
>    routed role (`route.check_override`, PermissionError, since 2026-09-30).
> 5. The CEO moves the limits: `.venv/bin/python tools/limits.py show | set <bucket>.<key> <value>`
>    (`plan_usd`, `reserve_pct`, `min_5h_pct`). Nobody edits code to move a limit.
>
> The tools behind it: `config/plans.yaml` (buckets, candidates), `state/quota-snapshot.json`
> (written every 10 min on the Mac and Contabo), `config/limits.yaml`, and `tools/forecast.py`
> (seed cost per job, S/M/L; replaced per cell by `state/cost-table.json` once `tools/cost_learn.py`
> has 5 real jobs for it, relearned every snapshot). A brief that must run shell commands (psql,
> docker, systemctl…) never goes to agy (`forecast.needs_shell`). Machine choice by load (`ORG_HOST_ROUTER`) turns on at the mesh
> cutover W1.10. Until then a worker runs on the hub's own box.
> Design: Agents-Core `docs/design/runner-routing/PLAN-auto-dispatch.md`.

**Why.** From 2026-09-29 17:00 BKK the Claude plan was $20 a month; on 2026-10-14 the CEO put it at $200
(Q-20261013-1746-7d98; the start date of the $200 plan is not recorded). Google is $100 and OpenAI $20.
Every C-level runs on Claude, so a worker that spends Claude quota by habit starves the sessions
that plan, review and merge. CEO: "ทดสอบด้วยการใช้ worker จาก เจ้าอื่น ... เพื่อประหยัด token ของ
Claude". Proven the same day: agy built the router's `pick_runner` (task-b2432e43), and codex built
the `delegate_task` hook (task-ae42c0a7). Both merged after the same review gate. Playbook:
[`playbooks/delegate-by-usage.md`](playbooks/delegate-by-usage.md). Cross-machine side: Agents-Core
`docs/design/runner-routing/CONTRACT.md`.

1. A worker's runner is chosen by the router, in this order: weekly quota remaining, then daily
   within 5 points, then skill score from review history, then the CEO's order in
   `config/plans.yaml`. A C-level leaves `tasks.runner` empty and does not pick claude because it is
   the default.
2. **HARD — a worker is forced onto Claude (`model_hint='claude'`) only for a reason from this
   list, written in the task description:** reviewing, finishing or repairing another agent's code;
   security-sensitive work; work where a silent wrong answer ships; work that needs a Claude-only
   tool. **Why hard:** money. Every C-level runs on the Claude plan ($200 per the CEO on 2026-10-14; $20 when
   this rule was written), and quota spent on a worker
   that another provider could do stops the org's planning and review.
3. Every non-Claude worker's output passes the same gate as a Claude worker's (diff read, tests in a
   worktree, merge checklist). The runner that wrote the code never reviews it. A reviewer's fix or
   a reopen raises the row's `iteration`, so the skill score stays honest.
4. A plan change is appended to `config/plans.yaml providers:` the same day, and a free grant goes
   into `bonuses:`. Old entries are never deleted.
5. `ORG_ROUTER=off` is for repairing the router or a quota reader only, and the reason is written
   in the task description.
6. The router decides WHICH runner and model. The mesh decides WHERE the worker runs and how its
   report comes back. A change in the other side's files is asked for, not made (CONTRACT.md).
7. **HARD — outside quota first, used up, and every job teaches** (CEO 2026-10-14, confirmed on
   Q-20261013-1746-7d98; enforcement in code approved on Q-20261013-1745-f56c).
   - While any outside bucket (agy-gemini, agy-claude, codex, Jules) has room for an eligible job, that
     job does not go to a Claude Sonnet/Opus worker. Eligible jobs are the job types in Agents-Core
     `docs/plans/tool-value-weekly-and-enforcement-2026-10-13.md` §5. The only exceptions are a reason
     code on line 1 of the task description: `review`, `security`, `silent-wrong`, `claude-tool`
     (rule 2), `ceo-order`, `ab-test`, `box-bound` (card step 4), `quota-handoff` (next point).
   - An outside job that hits its runner's limit mid-way is finished at once by a Claude Sonnet worker
     on the same branch, keeping the partial work (reason code `quota-handoff`). Never wait for the
     reset. Its runner_fit record says fail = limit and how much was done (CEO 2026-10-14,
     Q-20261013-1748-5efe: "สั่ง AGY ทำได้ 80% ติด limit สั่ง worker ของ Sonnet ทำต่อได้ทันที").
   - Haiku 5.5 runs on the Claude subscription, so it is not an outside bucket. It is a learning lane:
     small, low-risk jobs go to it on purpose until measurement shows whether it moves Claude's weekly %.
   - Target: by each Claude weekly reset, every outside bucket is close to fully used on accepted work,
     before Claude reaches 100 %. A redo does not count as use.
   - The router pushes harder toward outside runners as Claude's weekly % rises. A C-level never pins
     Claude to "save time".
   - Every outside-runner job ends with one `runner_fit` record: runner, job type, size,
     pass / redo / fail, why, minutes.
   - A failure is a lesson for that runner's Knowledge skill, never a silent fallback: a field note at
     n=1, a rule at n≥2 (ADR 0026).
   - The Monday tool-value report shows each bucket's % used at the Claude reset, the date Claude hit
     100 %, and the runner-fit table.
   - In code: `route.check_override` v2 refuses a Claude worker without a reason code, and the router
     applies the pressure rule (M1). The C-level Agent-tool hook (M2) logs for 3 days, then blocks a
     dev-shaped subagent call without a reason (CEO, Q-20261013-1745-f56c option 1).
   **Why.** CEO 2026-10-14: "ใช้โควตาข้างนอกให้เป็นนิสัย … ช่วงแรกๆ อาจจะติดๆ ขัดๆ เพื่อเอามาเขียนเป็น
   skill … ต้องใช้ให้หมด ก่อนที่ Claude Subscription จะเต็ม weekly … คุ้มค่าด้วย ได้เรียนรู้ด้วย". Every
   plan is paid monthly, and Claude ($200) always runs out first. In the week of 6–12 Oct, Claude sat
   at its cap for about 32 h while agy-gemini had used 3.4 % and codex 50 % (tool-value plan §1,
   measured). Once the per-runner skills are complete, workers route by them and the saving compounds.
8. **HARD — Claude is the conductor, so it runs out LAST. AGY and Codex are used up first, every week,
   and nobody holds back for fear of a limit** (CEO 2026-10-15, CTO Main chat).
   - **Order of spend, always:** AGY (Gemini 4 Argon first, then Flash, then agy-claude) and Codex reach their
     weekly limit before Claude's weekly does. This holds for every lane: CTO and CMO, C-levels and PHs.
   - **Gemini 4 Argon beats Sonnet 5.5** (CEO, and the Argon trial 9c078b65: judge points 8 vs 6). For any job
     a Sonnet worker would do and an outside runner can do, Argon goes first: code, docs, text, research,
     CMO copy and scripts. A PH sends its lane's work there by default and reviews the result (rule 3).
   - **A limit is not a reason to wait or to pick Claude.** A runner that is close to its limit, or projected
     to hit it, is still used. When it hits the limit mid-job, the PH does one of these at once:
     (a) picks up the unfinished work itself, from the branch, or (b) hands it to a Sonnet 5.5 worker on Claude
     quota (`quota-handoff`, rule 7). It never sits waiting for the reset.
   - **In code:** the router ranks every outside candidate (ok, unknown and will_hit) ahead of Claude. Only an
     outside bucket that cannot run the job at all (`cannot`: exhausted, or the job needs shell or a
     Claude-only tool) falls behind Claude. Card step 3's "every candidate is `will_hit` → tell the CEO" now
     applies only when Claude's own weekly is the one at risk.
   - **Measured** by the Monday tool-value report (rule 7): at each Claude weekly reset, agy-gemini and codex
     sit near 100 % of accepted work, and Claude has not hit 100 %.
   **Why.** CEO 2026-10-15: "ใช้โควต้าให้หมดก่อนเสมอ ทั้ง AGY และ Codex ต้องหมดก่อน Claude Weekly เสมอ
   ไม่ต้องกลัวชน Limit เพราะถ้าชน Limit PH จะหยิบงานค้างมาทำต่อเอง หรือสั่ง Sonnet 5.5 โควต้า Claude ได้เลย …
   เรื่องนี้สำคัญมาก … ถ้า Claude หมดก่อน เราจะใช้ AGY หรือ Codex ไม่ได้เลย เพราะ Claude คือตัวสั่งงาน". Every
   C-level and PH runs on Claude. When Claude's weekly runs out, no session is left to delegate, review or
   merge, so unused AGY and Codex quota is lost with it. Outside quota left at Claude's reset is waste, and the
   CEO has paid for it already.

---

## Section 60 — A browser login goes through the relay: open a request, the CEO logs in by hand (CEO 2026-10-01, changed 2026-12-27, owner CTO)

> **The card — every session, every role, every machine, from now on:**
> 1. Blocked on a website login → **check the inventory first**: `node scripts/relay-inventory.mjs --site <site>`
>    on any Console host. It lists every Chrome on Contabo, the Mac and winbox that the site's own pages show
>    signed in, and who holds it.
>    - If one is idle: use it. Take its lock (`python3 tools/home_lock.py acquire home:<host>:<port>`), run
>      the job on that host, then release the lock. Do not ask the CEO.
>    - If none is idle, or every one is held by someone else: open a request on the Console host that holds
>      the Chrome: `node scripts/relay-request.mjs open --port <n> [--home <id>] --site <url> --account "<label>" --why "<clause>" --by <sid>`.
>      `open` runs the same check itself and refuses (exit 3) while an idle signed-in Chrome exists anywhere.
>      Override it only with `--force "<why that Chrome will not do>"`. The reason is stored on the request.
>    The CEO's relay menu shows only Chromes with an open request.
> 2. Wait with no model in the loop: `node scripts/relay-request.mjs wait <id> --timeout <s>`
>    (exit 0 = the CEO pressed Done; anything else = dismissed, expired or timed out). Carry on with
>    work that does not need the login meanwhile.
> 3. The CEO logs in by hand on the relay page, types any SMS/2FA code there, and presses "เสร็จแล้ว".
>    The relay page has no saved accounts and no recorded login (CEO 2026-12-27, Q-20261226-2202-5edc;
>    `[SUPERSEDED 2026-12-27]` "saves the taps as a login recipe; every later login is his Auto login + Face ID").
> 4. Confirm the login from the site itself, then go on. Never ask the CEO to type a code into chat,
>    never take his desk browser, never poll a login tab with a model.
>
> Procedure, traps and machine routes: skill `relay-login`. Console docs: `docs/relay.md` §10–§12.

**Why.** CEO 2026-10-01, after the live test of login recipes (Console 0445d32, Higgsfield via
Google + SMS, recorded once then auto-run): "เยี่ยมมากเลย ชอบมาก บังคับใช้กับ ทุก session ได้เลยนะ
และ session ที่เริ่มใหม่ด้วย ... ทั้ง relay และ run เลย". The sites the org logs into repeat, so one
recorded login saves every later one, and a request-filtered menu replaced a list of 7–9 Chromes.
Built in task-0601cec6 (requests, c5b62f3), task-8cf9ba1a (recipes, 22681b9), task-fe523583 (Back,
741f2ef) and task-394641e1 (pacing, run-result, recorded ends, 0445d32).

Step 1's inventory check: CEO 2026-10-14, "ก่อนจะขอมาให้เช็คก่อนได้ไหมว่ามี session ที่ login ไว้แล้วและไม่มีคนใช้ไหม
ให้กลับไปใช้ tab เดิมก่อนเสมอ ไม่ว่าจะอยู่บนเครื่องไหนก็ตาม", confirmed on card Q-20261013-1917-0fa2. He was logging in
again on one machine while another already held an idle signed-in Chrome. Built in Console a628e6c (inventory + the
gate in `open`) and Agents-Core 302a4f8d (`tools/home_lock.py`, key `home:<host>:<port>`, TTL 1800 s).

**Amended 2026-11-22 (CEO, TikTok `@black_liquidity` rate-limit incident — "อย่าให้ Login ซ้ำๆ ให้หาก่อนว่า ล่าสุดที่ Login อยู่ที่ไหนแล้วมีคนใช้งานอยู่ไหม ถ้าไม่ใช้งานต่อใน Session เดิมได้เลย").**
Between 16–22 Nov 2026, agents opened 10 separate relay login requests for TikTok `@black_liquidity` across 3 different Chrome profiles on Contabo (`tiktok-bl` on `9282`, `tiktok-ceo` on `9292`, and a throwaway `Work/task-e9065cef/tmp/chrome-profile` on `9260`), plus Mac Default Chrome, until TikTok blocked the account with *"Maximum number of attempts reached / Maximum of Signin"*. Three hard rules prevent this:
1. **HARD — One canonical Browser Home per account; NEVER create a throwaway Chrome profile (`Work/<task>/tmp/chrome-profile` or an ad-hoc port) to ask for a login.** Every account maps to one canonical Browser Home (e.g. `tiktok-bl` on `contabo:9282` for `@black_liquidity`). A task that needs Playwright `recordVideo` or a fresh context must attach to or export `storageState` / cookies from that canonical Browser Home after acquiring its lock (`tools/home_lock.py acquire home:<host>:<port>`) — never spin up a second empty profile and ask the CEO to log in again.
2. **HARD — Find the most recent login across all hosts before opening any request (`relay-inventory.mjs --site <site>` + `relay-request.mjs list --all` + checking the canonical Browser Home's live session).** Because `relay-inventory.mjs` judges only current tab titles/paths (and marks a home `unknown` when parked on another domain like `developers.tiktok.com`, or `signed OUT` when parked on its initial `/login/qrcode` tab), an agent MUST first inspect the canonical Browser Home (and any other home where `relay-request.mjs list --all` shows the latest `done` login for that account) by navigating a tab to an authenticated page or checking its session in-place. If that session is valid and idle (no active lock in `home_lock.py` and no active phone relay session), acquire the lock and continue in that exact session without opening a relay request.
3. **Never park a Browser Home's `startUrl` on `/login` or `/login/qrcode` after initial setup, and stop immediately on any rate-limit banner.** Launching a Browser Home whose `startUrl` is `/login/qrcode` hits the site's login generator on every boot and causes `relay-inventory.mjs` to mark the home `signed OUT`. When a site reports a sign-in rate limit (*"Maximum number of attempts reached"*), close any open relay request for that account immediately and do not open another until the cooldown clears or an existing signed-in profile on another host is reused.

---

## Section 61 — Disk lifecycle: every byte has an owner, a class, a clock and a ledger row (CEO 2026-10-01, owner CTO)

> **The card: every agent, every machine.**
> 1. Put every new byte you produce (downloads, renders, generated and temp files) inside your container:
>    `$WORK_DIR` (`Work/<task-id>/`), your worktree, or your own session scratch. Files you keep go in `out/`;
>    everything else goes in `tmp/`. That is the only disk decision an agent makes. Editing a checkout, `memory/`,
>    a skill or a wiki you own is not a disk-lifecycle decision.
> 2. Before anything of 1 GB or more, set `expect_gb`. After the work, free space must stay at or above
>    5 GB and at or above the host's red band.
> 3. At the end, run `workdir.py close <task> --archive`. A session closes holding 0 bytes in ended containers.
> 4. When reclaiming space, never delete a PROTECTED path, and never delete a local ASSET copy until its Drive md5
>    has been read back. Editing content you own (removing a wrong memory file, a stale line in your repo) is an
>    edit, not a delete under §61.
> Everything after that (archiving on a clock, garbage sweeps, clean-up after a crash) belongs to `janitor@<machine>`,
> a scheduled tool, not a session. Full design, numbers and build list: [ADR 0033](decisions/0033-disk-lifecycle-owner-class-clock-ledger.md).

**Why.** The CEO, 2026-10-01: "Rule สร้างมาเพื่อให้ Agents ทำงานเป็นระบบ ระเบียบมากขึ้นสามารถทำงานระยะยาวได้ผลดี
โดยที่ Disk คงที่ ไม่เติบโตโดยไม่ จำเป็น ... ใครจะเป็นคนเครียนหลังจากนั้น เจ้าของเอง แล้สถ้าเขาไม่ทำตามกฏจะทำยังไง".
A read of the code that day found:
- Only four checks refuse anything.
- No step reclaims a dead worker's bytes.
- One Mac-sized gauge serves all three machines.
- Every audit log lives on one machine, and some are classed DISPOSABLE.
- §48 contradicts ADR 0030 and §58.

The CEO approved 11 decisions in one message ("1. ใช้ มีราวๆ 20TB 2. ตามนั้น 3. ได้เลย 4. ตามนั้น 5. ตามนั้น 6. OK
7. OK 8. OK 9. OK 10. OK 11. OK"). The rules below record them. Every number lives in Agents-Core
`config/storage-policy.yaml`, and a rule binds through the tool named with it. Where that tool is still on ADR 0033's
build list, the owner does the step by hand, and the audit counts it either way.

1. **Five classes, asked in order; the first yes wins.**
   - PROTECTED: the CEO's own, login state, secrets, `memory/`, live service data, Cookie Run data.
   - WORKING: a live owner holds its container.
   - ASSET: nothing stored can recreate it.
   - GARBAGE: a command, a durable URL or a verified Drive copy recreates it, and no live owner uses it.
   - UNCLASSIFIED: reported, and deleted only on a human go.

   A worktree's unique bytes, and an `in/` file whose URL can expire, are ASSETS. A directory holding a login-state
   file is skipped and reported, whatever its class (HARD, CEO 2026-09-28). Tool: `storage_policy classify`.
2. **Assets live on Google Drive** (about 20 TB, decision 1). A machine copy is a cache, deleted only after its md5 is
   read back by Drive file id. Deleting anything ON Drive is the CEO's decision.
3. **Garbage has a maximum age** (`clocks:`).
   - At close: `tmp/` and durable-source `in/`.
   - At merge: the merged worktree.
   - 24 h: the worktree of any other end (unique bytes bundled first).
   - 14 d: dormant `node_modules` and `.venv`.
   - Weekly, and at once at orange: caches.
   - Weekly: Docker build cache older than 7 d.
   - Daily: the journal over 500 MB.
   - 7 d: transcripts on the machine, then Drive, where they are kept forever.
   - 7 d after its session closed: session scratch, with archive first (paused sessions exempt).
4. **Bands per machine** (decision 2), as yellow / orange / red GB free: Mac 20/10/5, Contabo 20/12/8, winbox 80/50/30.
   - Red: refuse every spawn.
   - Orange: run the Green sweep now, spawn no download or video task, and drop the janitor's grace to 24 h.
   - Yellow: a daily notice naming the top 10 holders and the Mac's Trash size.

   A failed probe refuses the spawn. A media task expecting more than 3 GB is refused on Contabo.
5. **A live budget per task** (decision 5): Mac 5 GB, Contabo 3 GB.
   - A finished `out/` file of 100 MB or more, idle for 30 min, is checkpointed to Drive.
   - Over budget, its verified local copy is evicted and a restore stub is left.
   - At 2× the budget, or at red, the worker stops writing. Nothing is killed.
   - Exempt: assembled cuts, which go to Drive only when signed off or as the last of the day, and clips held for the
     CEO's review.
6. **The owner cleans; the clock enforces** (decisions 3 and 4). Task bytes belong to `tasks.owner_cto`, scratch and
   transcripts to their session, caches to the machine. This binds C-level sessions as much as workers.
   - Merge is refused while `Work/` is unfiled.
   - Any other end starts the clock: `tmp/` is deleted at once and the owner is told.
   - At 48 h the bytes are debt. The owner's next spawn closes them first, and the spawn is refused if more than 2 GB
     or more than 3 containers cannot be closed (the CEO can override).
   - At 72 h (24 h at orange or red) the janitor runs the owner's own `close --archive`, charged to the owner.
   - 3 janitor closes in 7 d names the role in the CEO's weekly report and opens a fix task on its skill.
7. **Transcripts** (decision 7): archived daily after 7 days, on every machine, by `tools/drive_leg.py transcripts`.
   A live session is never archived.
8. **winbox hit frames** (decision 8): the last 30 days stay on the box. The steward's loop streams older kept days to
   Drive and deletes them after md5 (`DATA-STEWARD.md` stays the authority).
9. **The Mac Trash** (decision 9): a file verified on Drive by md5 is deleted, not trashed. Emptying the Trash stays
   the CEO's decision.
10. **§58 rule 1** binds a wipe or reinstall. Deleting a single item needs that item's own verified copy (decision 10).
11. **A weekly Green sweep on all three machines** (decision 11). On winbox the steward runs it, inside the org lanes only.
12. **Every create, archive and delete writes one ledger row** (one schema, `lib/byte_ledger.py`), Green deletes
    included. The ledgers are IRREPLACEABLE and leave the machine weekly. Any session can audit afterwards with
    [`playbooks/disk-audit.md`](playbooks/disk-audit.md) (9 steps).
13. **A dead worker** is covered by the 13 steps in ADR 0033 §8. The target: it loses at most the piece it was writing,
    and its bytes are back to baseline within 72 h, with a ledger trail.

Unchanged and HARD: login state is never deleted without asking the CEO. CEO-personal paths are never touched. Cookie
Run data is handled only by the steward. Secrets never go to Drive. A new Drive folder needs the CEO's yes.

---

## Section 62 — Merge and deploy belong to the CTO online on Contabo (CEO 2026-10-02, owner CTO)

**Amended 2026-10-26 (CEO, Q-20261026-0814-4870: "เลิก ให้ CTO/PH merge เอง แล้วส่งสรุปให้พี่").**
- A Project Head merges, pushes and deploys its own project after `CTO_Gate_MergeChecklist`, one PR at a
  time (CEO 2026-10-14: "Merge Review Push->Main หน้าที่ของ PH ได้เลย ใช้ Skill เดียวกันกับ CTO").
- No merge goes on a CEO card. He reads the merges in his 08:00 digest.
- A merge the classifier refuses goes to CTO Main on Contabo as a ready list. CTO Main reviews each PR
  itself and merges it.
- A PR that changes hooks, settings, permissions or IRON still goes to him.
- The card below still binds every CTO session that is not a Project Head.

> **The card — every CTO, every machine, from now on:**
> 1. Only a CTO session running on Contabo merges into a repo's main branch and deploys. It does this
>    for every lane, on top of its own work, whatever that work is.
> 2. Every other CTO still reviews its own lane and runs `cto-merge-checklist` (§36), then hands over:
>    the branch is on origin, the hub task is in `review`, and ONE CTO online on Contabo gets a message
>    (claude.ai session list: "CONTABO CTO"; on the box: `tmux ls` shows `cto-*`) with the task id, the
>    branch, the test evidence and what to deploy.
> 3. That Contabo CTO owns it to the end: its own gate, `merge_task` (it merges in a clean worktree of
>    `origin/main` on any host and fetches `origin/<branch>`, never using the box's live checkout as the
>    base) or `gh pr merge`, the sha on origin (`git merge-base --is-ancestor`), the deploy, proof that
>    the deploy is live, and one line back to the lane CTO.
> 4. No answer within 30 minutes: send the same request to another Contabo CTO. No CTO online on
>    Contabo: tell the CEO. Never merge it yourself.
> 5. Deploys on Contabo run one at a time, after `free -m` and the tmux cgroup check in Agents-Core
>    `CLAUDE.md` ("Contabo — one tmux server holds every session").
> 6. Until Contabo reaches a machine over the mesh (Mac: G2, winbox: W3), a step that can only run on
>    that machine is run by that machine's CTO when the Contabo CTO asks. The Contabo CTO still owns
>    the result.
> 7. CTO default, not the CEO's words (2026-10-02; the CEO may change it): wiki pages and docs-only
>    commits (skill Field notes under `.claude/skills/`, files under `docs/`) may still be pushed by the
>    CTO that wrote them. Anything that runs (code, scripts, config, tests, launchers) goes through
>    item 2.

**Why.** CEO 2026-10-02, verbatim: "ถามเพิ่มเติมหน่อย ใครจะเป็นคนดูแลเรื่องการ merge และ Deploy แนะนำ
CTO Contabo ได้เลย เพราะเขาออนไลน์ตลอด สิทธิ์อยู่กับ CTO ที่ออนไลน์บน Contabo ไม่ว่าจะดูแลงานไหน จะ ดูแลงานนี้ด้วยเสมอ".
Contabo sessions stay online; Mac and winbox sessions come and go. Merging from many machines let the
checkouts drift. Measured the same day: the Mac's main checkout 69 ahead / 141 behind origin, Contabo's
live checkout 106 ahead / 27 behind with 36 uncommitted files. Two pieces already make it possible: the
G1 hub shows every machine's task rows on Contabo, and `merge_task` merges on any host (Org Mesh C5).
Recorded by CTO e6754203.

## Section 63 — Stuck work climbs the ladder at once: PH → C-level → the CEO's question card (CEO 2026-10-14, owner CTO)

> CEO 2026-10-14 ~13:20 TH, verbatim (relayed by COO SomPong): "หลังจาก Spawn PH มา PH ส่งงานให้ CXO บ่อยมาก และ CXO
> ก็มาส่งให้ฉันผ่าน Run ซึ่งไม่ควร ห้ามมีแบบนี้เด็ดขาด งานที่จะส่งให้ CTO CMO เขาต้องมีอำนาจตัดสินใจเด็ดขาด · ส่วนงานที่ PH
> สามารถส่งคำถามมาที่ Run ได้โดยตรงเพื่อถาม CEO ก็ส่งมาได้เลย ไม่ต้องผ่าน CXO -> CEO แบบรีเลย์ ระบบเราผิดพลาด เสียเวลาและ
> token อย่างมาก"

> CEO 2026-10-14 ~11:45 TH, verbatim: "ทำไมเวลา PH ติดปัญหาถึงไม่มาถาม C level · และทำไม C level ถึงไม่มาถามที่ run
> เป็นกฎหลัก · ตอนนี้งานไม่เดินแล้ว session หยุดและตายไปช้า"

> **The card — every session, every machine:**
> 1. **Stuck = anything you cannot clear yourself**: a decision outside your scope, money, a secret, a
>    login, a command the classifier or a permission prompt refused, a session or host you cannot reach,
>    or an answer you have waited 15 minutes for.
> 2. **A worker** sends it to its Project Head or C-level at once: `dev_message` /
>    `request_human_handoff`, or the `blocker` line of its report.
> 3. **A Project Head** (13:20 ruling):
>    - **CEO-only** = money past its brief, a secret or key, a permanent deletion, speaking in his name,
>      his personal accounts or devices: it posts the question card on /run **itself** (`ask_ceo` /
>      `tools/ask_run.py ask`, 2–4 options, one recommended) and sends its C-level one line, "cc: Q-…".
>      A command that needs his tap goes to its C-level, which raises the command card.
>    - **Anything else it cannot clear**: `send_to_cxo` kind `blocker` to its C-level **within 15 minutes
>      of first hitting it**, holding four things: what is blocked, what was tried, what would unblock it,
>      and what it works on meanwhile. Then it keeps working on everything that does not depend on the
>      answer. A PH never waits silently.
> 4. **A C-level decides everything in its lane itself** (13:20 ruling): priorities, approach, which
>    option, go/no-go on work, re-shoots, merges in its lane, which PH does what. It clears a blocker
>    **within 15 minutes**:
>    - **in its own power** (a ruling, a merge, a relay to another lane, a reply): do it and tell the PH;
>    - **CEO-only** (the list in 3): a question card on /run (`ask_ceo`) for a choice, a command card
>      (`ask_run`, Face ID) for a command, money or a secret, a relay request (§60) for a browser login.
>    **Never turn a PH's question into a card: decide it, or, if it is CEO-only, the PH posts it itself.
>    A card for something the C-level could decide is a breach of this rule.** Give the CEO one chat line
>    (id + why) for each card. Never a LungNote todo, never "wait for the CEO to come to the chat", never
>    `AskUserQuestion` (§45), never hand the question to the COS to relay instead.
>
> [SUPERSEDED 2026-10-14 13:20 TH by the CEO ruling above] 3. "A PH never waits silently, never contacts the
> CEO, never raises cards." 4. "only the CEO can decide: a question card on /run" (read as: any decision a
> PH escalates becomes a card). Beaten by: the CEO's 13:20 words; PH → C-level → /run relays cost his time
> and tokens the same afternoon.
> 5. **The answer comes back**: act on it within 15 minutes and cite the `Q-…` / `RUN-…` id. A card
>    that expires unanswered while the work still waits is re-raised once with the same content, saying
>    "re-raised" in its why; if that one expires too, `email_ceo` kind `action` (its caps apply).
> 6. **A session on a host that stopped reporting** (stale in `live-sessions`) is the owning C-level's
>    blocker: try every route that does not need the CEO's hands, then raise the question card. Stale for
>    an hour with no card is a breach of this rule.
> 7. **Visible state**: a session that cannot move at all shows 🔴 in its tab (§32) with the card id or
>    the PH it waits on.

**Enforcement (being built, 2026-10-14).** Agents-Core, PH OrgRestructure M11: a watchdog flags
- any PH or C-level with no activity for 30+ minutes, or sitting on a "waiting for you" prompt;
- any C-level holding a PH blocker for 15+ minutes with no card;
- any host gone stale.
It nudges the C-level and the COS. Until it lands, every C-level runs `bash scripts/live-sessions.sh --all`
at the start of each work batch and treats an idle PH with an unanswered blocker as its own.

**Why.** The ladder existed only in role files (`roles/project_head.md`: blocker → C-level;
`roles/cto.md`, `roles/cmo.md`: question card), with no clock, and §45 still sent CEO-only decisions to a
LungNote todo that reaches him only at his next `/session-open`. On 2026-10-14 the cost showed: Mac
sessions for Lumina Skies and LAST BELL sat stale from 10-13 19:55 with nothing restarting them; two
Contabo sessions sat on a permission prompt the CEO saw only on his phone; and a PH's blocker could
wait unread in an idle C-level's mailbox. A silent stuck session looks the same as a working one,
so the rule puts a number on every wait. Order relayed by COO SomPong
(`Projects/MoonieX/SomPong/docs/drafts/ceo-order-2026-10-14-escalation-core-rule.md`); recorded by CTO
c34459eb.

## Section 64 — Wake a session only for a real event; a zero-model script checks first (CEO 2026-10-22, owner CTO)

> CEO 2026-10-22 09:43 TH, verbatim, answering item 5 of the UsageBudget questions in CTO Main's chat
> ("wake only when it really matters: a card answered, work done, work failed, a deadline"):
> "5. ใช่เลย การปลุกใช้ได้เพราะ CXO และ PH เพื่อมาคุม worker อีกมีนึง"

> CEO 2026-10-22 12:03 TH, question card Q-20261022-0436-7139, the option he tapped:
> "อนุมัติ ใส่ IRON + role แล้วค่อยๆ แก้ 5 จุด"

> **The rule, every C-level and Project Head, every machine:**
> 1. **Only a real event wakes a session:** a Run or question card answered; a worker done, failed or
>    stuck; a deadline due within 24 hours; a letter from the CEO, your C-level or your Project Head (a
>    brief, a `blocker`, an answer). Supervising workers is a reason to wake, through these events.
> 2. **A script checks first.** Every check runs as a zero-model script, and an unchanged result spends
>    no model turn. Never schedule a model turn to learn that nothing changed: no clock `CronCreate`,
>    `ScheduleWakeup` or `/loop` prompt, no `Monitor` re-arm turn. A backup check is a background script
>    that exits only when the state changes.
> 3. **One event wakes once.** A producer records the event ids or state transitions it has sent and
>    skips them.
> 4. **Budget pressure slows clocks, never events.** Multiply every clock check's interval by
>    `lib/wake_backoff.backoff_factor()`: 2 while AGY, ChatGPT (Codex) or Claude is over today's target,
>    4 while all three are. Never stop a check. A real event still wakes at once, and missing or stale
>    budget data means no slowdown.
> 5. **The producers today:** a card, `tools/ask_run.py wait <id>` run in the background right after
>    `create` (the hub's result letter alone wakes nobody yet); a worker, Run Watch (`tools/run_watch.py`,
>    `tools/run_watch_driver.py`) and `tools/escalation_watch.py` for stuck episodes; a deadline,
>    `tools/email_ceo.py deadlines`; a letter, `send_to_cxo` (and `tools/mail_wake_sweep.py` for deferred
>    letters where its timer is installed).
> 6. **The clock sources still running** are listed in Agents-Core `docs/design/wake-rule.md`, and
>    `tools/wake_audit.py` re-runs that inventory. They move to events one at a time ("ค่อยๆ แก้ 5 จุด");
>    until one moves, it keeps running with the slowdown in 4.

**Why:** the 22 Oct inventory found clock wakes of about 41 a day for the overnight self-wake and up to
1,440 a day for a one-minute `/loop`. Each one is a model turn over the session's whole context, and most
of them find nothing new. Recorded by CTO c34459eb from the UsageBudget proposal (PH#50f, Agents-Core
PR #426).

## Section 65 — Work goes to the least-full host; the CTO runs only on Contabo (CEO 2026-10-30, owner CTO)

> 1. A host's fill is the highest of its RAM used %, CPU % and disk used %. Contabo takes new work while its fill is
>    under 80%. From 80%, the work goes to whichever of winbox and the Mac is online and less full. No host takes new
>    work at 80% or more; when none can, the task waits in the queue.
> 2. A C-level may open a Project Head on any host, and a Project Head may send its workers to any host by the same
>    rule. ExpertAdvisor never runs on winbox, and winbox keeps 4 GB of RAM free for the live EA.
> 3. The CTO runs only on Contabo. A session on the Mac or winbox sends its merge work to CTO Main as a PR.
> 4. A Project Head on any host files a GitHub issue for a bug it finds, with no secret and no detail of a weakness
>    in a public repo. It writes skills for its lane or its project, and its lane's C-level (the CTO or the CMO)
>    reviews each one before other workers get it.
> 5. Code comes back only through git. Media goes to Drive, is checked by md5, and is then deleted where it was made.

**Why.** CEO, 30 Oct 2026 01:49 TH, on question card Q-20261029-1843-c03c: "ปัญหาที่แท้จริงคือ C level กระจายงานไปเครื่อง
อื่นไม่เป็น กระจุกตัวแค่ Contabo". From 22 to 30 Oct about 175 tasks ran on Contabo, 4 on winbox and 15 on the Mac.
Contabo (72 GB disk, 8 GB RAM) reached 89% disk from renders, while winbox had 120 GB free. His rulings, ~02:30 TH,
verbatim: "ไม่ควรเลือก MAC หรือ WINDOW ก่อน ควรกระจายเท่าๆ กัน ให้มันไม่เต็ม เหลือไว้เผือ ฉุก เฉินเล้กน้อย เช่น Contabo
ใช้ ประาน 80% ก็เริ่ม กระจาย Winbox กับ MAC เท่าๆ กันได้เลย" · "CTO ควรมี อยู่แค่ Contabo เครื่องเดียว MAC และ Window
ไม่ควรมี" · "C level Spawn PH ต่างเครื่องได้" · "PH ในแต่ละเครื่องเมื่อเจอ บัค สามารถ ส่ง Github issue ได้เลย และ
สามารถ เขียน Skills เรียนรู้ ได้ในแต่ ละสายงานและ Project ของตัวเอง เพื่อส่งมา ให้ CTO หรือ CMO ตรวจ". The 80% is his
example and a starting value; it lives in config. Details: Agents-Core `CLAUDE.md` (§Which host runs the work, §The
CTO runs only on Contabo) and `roles/project_head.md` (row "Bugs and skills"). Recorded by CTO Main (cto-fresh).

## Section 66 — Secrets: one home, named, scoped, expiring; a leak is rotated (CEO 2026-10-27, owner CTO)

> CEO 2026-10-27 ~13:40 TH, order O-20261027-1347-4e62 (verbatim): "ขออีก 1 ตัว เกี่ยวกับ HQSecrurity อันนี้ใช้ Fable 5.1
> เหมือนกัน จะเอามาจัดการ เรื่องของ ORG Infa และ กฏการใช้งานโดย รวม การป้องกัน Key หลุดและ Scopr ของ Key และจะ จัดการ Key ใน
> โปรเจคเก่าๆ ที่ยังต้องอยู่บน เครื่องอยู่ จะย้ายไปและ Revoke ทุกอัน รวมถึง Broser Operator หรือ Worker และกฏการ เข้า เว้ปไปเอา
> Key และการตั้งชื่อและ Scope และวันหมดอายุ(ถ้ามี) ด้วย และ ระบบ Debug ย้อนหลังด้วยว่าใครเอาไปใช้ Agent ตัวไหนอะไรยังไง"

> **The rule, every session and worker, every machine:**
> 1. **One home.** A key lives in the Infisical project named after its GitHub repo. `Org-Infra` holds only
>    org-wide account keys, and only the CEO enters them. Tools refuse Org-Infra, and nothing moves into it
>    on the free plan (Q-20261026-1118-4d3d). No new `.env`, and no new line in an old one.
> 2. **Named before it exists.** Variable `<PROVIDER>_[<WHICH>_]<KIND>[_<ACCESS>]`. Provider page
>    `<brand>-<project>-<env>-<access>-exp<YYYY-MM-DD>`, at most 40 characters. Metadata: purpose,
>    `provider_name`, `console_url`, `scope`, `expires`, `owner`. The KeyFetch script refuses a write without
>    them before it clicks.
> 3. **Scoped.** The smallest scope the provider offers. Read-only unless the job writes. One key per
>    project, never one value shared across projects.
> 4. **Expiring.** The expiry is set at the provider whenever it offers one. Otherwise `expires=none-offered`
>    and a rotate-by date in the page name. The date reaches the CEO's deadline feed 14 days early.
> 5. **Read only by the process that uses it**, through `infisical run` or the org wrappers. Never from
>    `/etc/infisical/*`, `/proc/*/environ` or a printed environment. A stub under a wrapper prints argc only.
> 6. **Fetched only through `CTO_Procedure_KeyFetch`.** The login goes through the relay (§60). The value goes
>    from the page into Infisical, and no model sees it.
> 7. **A leak is rotated forward at once.** A leak is a value in chat, a screenshot, a log, a commit, a card,
>    a letter, a prompt or a transcript. The steps: tag `leaked` → new key → Infisical → verify the consumer
>    → revoke the old key → a look-back of who saw it, plus one registry Changelog line (§34).
> 8. **Revoke only after the replacement is verified.** If another lane uses the key, tell that lane first.
>    A key that is being abused right now is revoked first.
> 9. **Leak guards stay on, and none is bypassed:** gitleaks before commit and push, GitHub secret scanning
>    and push protection on the public repos, the session hook, Run card redaction.
>
> The full text, with what each rule protects: Agents-Core skill `ALL_Rules_Secrets`.

**Why.** `CLAUDE.md` §Secrets and PLAN.md already held these rules, spread over four documents, and §34 item
5 still pointed at Org-Infra after the CEO's free-plan ruling. Measured on 2026-09-25 (PLAN §1):
- one variable name held three different bots' tokens;
- at least seven values were shared between two projects;
- seven leaked keys were still live;
- three keys expired with no warning.

On 2026-10-26 a fake binary under the hub wrapper printed the real database URL, and the password had to be
rotated. On 2026-10-27 both public repos had GitHub secret scanning and push protection off. Recorded by
PH HQSecurity #0de446ff from security_engineer task-0d3ec506 (Agents-Core PR #518).
