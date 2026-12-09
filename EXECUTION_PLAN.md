# Nook - Execution plan (Noesis)

Cloud for small software: manifest + CLI provision isolated backend, auth, email, cron, hosting on the shared Supabase project. Hosted-app tables noesis_nook_<slug>_<table>, one Postgres role per app, slug ^[a-z0-9-]{3,24}$.

PRD: docs/PRD.md (source: https://claude.ai/artifact/GsKR7cD5vp78yDGrHVjtq8). Table prefix `noesis_nook_`.

## 1. Execution model

| Role | Model | Does |
| --- | --- | --- |
| Runner (main session) | Sonnet | Picks tasks, dispatches pre-written cards, runs acceptance, records, hands off |
| builder | Sonnet | Feature code, design drafts, audits |
| mechanic | Haiku | DDL from PRD, scaffolds, fixtures, tests from spec, docs, runbooks |
| reviewer | Opus | Review only: `review: true` tasks, phase gates, DIAGNOSE after repeated failures |

Escalation: mechanic fails twice, then builder. Builder fails twice, then reviewer diagnoses and builder applies the fix once. Then the human.

## 2. Context rule

- No prompt may project past 50% of the context window. At 40% the runner finishes the current task and hands off; at 50% it hands off immediately; it always hands off at a phase end.
- Handoff = commit, write handoff/HANDOFF-NNN.md, update PROGRESS.md, then the human runs `/clear` and `/run`. `/run` resumes from PROGRESS.md.
- Size classes cap worker output: XS 1K, S 3K, M 8K, L 20K tokens. Bigger work returns SPLIT_NEEDED.

## 3. Human decisions and checks

- 4.3 (check): HUMAN CHECK: approve production cutover after dry-run report
- 5.3 (decision): HUMAN DECISION H2: plan limits at 5 or more apps, and second-project trigger

## 4. Phases

### Phase 0: shared foundations (identical for every Noesis product) - branch `phase/0-foundations`

Exit gate: Login works end to end against the real Supabase project. A cross-org read returns zero rows in a test. `pnpm -r typecheck && pnpm -r test` is green in CI.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 0.1 | Write CLAUDE.md (stack lock, naming, commands, the 50% rule pointer) | none |  |  | - | S |
| 0.2 | Scaffold pnpm workspaces | mechanic |  |  | 0.1 | M |
| 0.3 | Migration runner and 0001_identity.sql from the PRD Data model | mechanic |  |  | 0.2 | M |
| 0.4 | Roles and RLS plumbing | builder | yes |  | 0.3 | M |
| 0.5 | OTP auth | builder | yes |  | 0.4 | L |
| 0.6 | Mailer | mechanic |  |  | 0.2 | S |
| 0.7 | Login UI | mechanic |  |  | 0.5 | M |
| 0.8 | CI | mechanic |  |  | 0.2 | S |
| 0.9 | Gate review by Opus reviewer; write handoff/GATE-P0.md | reviewer |  |  | 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8 | S |

### Phase 1: Provisioner and isolation - branch `phase/1-isolation`

Exit gate: Two test apps provisioned from manifests; every cross-app read or write attempt is denied by the isolation CI suite.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 1.1 | ADR isolation | builder | yes |  | 0.9 | S |
| 1.2 | DDL | mechanic |  |  | 0.9 | M |
| 1.3 | Provisioner | builder | yes |  | 1.2 | L |
| 1.4 | SQL allowlist guard | builder | yes |  | 1.2 | L |
| 1.5 | Gateway core | builder |  |  | 1.3, 1.4 | L |
| 1.6 | Isolation CI suite | builder | yes |  | 1.5 | L |
| 1.7 | Gate review | reviewer |  |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 | S |

### Phase 2: Manifest, CLI, deploy - branch `phase/2-cli-deploy`

Exit gate: `nook deploy` takes a sample app from manifest to a live Vercel URL.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 2.1 | Zod manifest schema (tables, auth, email, cron, env) with validation e | builder |  |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | M |
| 2.2 | Control-plane API keys (hashed, scoped, rotatable) and encrypted secre | builder | yes |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | M |
| 2.3 | CLI | builder |  |  | 2.1, 2.2 | L |
| 2.4 | Vercel adapter | builder |  |  | 2.2 | M |
| 2.5 | App templates (3) with manifests | mechanic |  |  | 2.1 | M |
| 2.6 | Client SDK | mechanic |  |  | 2.1 | M |
| 2.7 | Gate review | reviewer |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6 | S |

### Phase 3: End-user auth, mail, cron, metering - branch `phase/3-runtime`

Exit gate: all tasks DONE, typecheck/tests/lint green, reviewer APPROVED.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 3.1 | End-user OTP plane for hosted apps, separate from the Noesis plane; pe | builder | yes |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | L |
| 3.2 | Per-app mailer with daily caps and templates | builder |  |  | 3.1 | M |
| 3.3 | Cron from manifest via pg_cron into signed gateway calls | builder |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | M |
| 3.4 | Usage metering | mechanic |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | S |
| 3.5 | Gate review | reviewer |  |  | 3.1, 3.2, 3.3, 3.4 | S |

### Phase 4: Migrate Progressify, dashboard, backups - branch `phase/4-migrate`

Exit gate: Progressify runs on Nook with data intact, a second app is live, backups restore.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 4.1 | Migration plan | builder | yes |  | 3.1, 3.2, 3.3, 3.4, 3.5 | S |
| 4.2 | Copy script and verification, dry run on a staging copy | builder |  |  | 4.1 | M |
| 4.3 | Check: approve production cutover after dry-run report | human |  | check | 4.2 | XS |
| 4.4 | Dashboard | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5 | L |
| 4.5 | Per-app backup and restore (logical export of prefixed tables) | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5 | M |
| 4.6 | Second app from template, deployed end to end | mechanic |  |  | 4.4 | M |
| 4.7 | Gate review | reviewer |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6 | S |

### Phase 5: Hardening and launch - branch `phase/5-launch`

Exit gate: all tasks DONE, typecheck/tests/lint green, reviewer APPROVED.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 5.1 | Security pass | builder | yes |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | M |
| 5.2 | Load test the gateway at 5 apps | builder |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | M |
| 5.3 | Decide: plan limits at 5 or more apps, and second-project trigger | builder |  | decision | 5.2 | XS |
| 5.4 | Runbooks and alerts | mechanic |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | S |
| 5.5 | Final gate, docs/RETRO.md | reviewer |  |  | 5.1, 5.2, 5.3, 5.4 | S |

## 5. Files

- `prompts/P<n>/<ID>.md`: the exact prompt for each task (frontmatter drives routing).
- `prompts/REVIEW.md`: reviewer prompt. `.claude/commands/run.md`: the runner.
- `PROGRESS.md`: live state. `handoff/`: TASK, GATE, HANDOFF files.

## 6. Security checklist (reviewer)

1. Every task in scope is DONE and has handoff/TASK-<ID>.md.
2. Acceptance and exit-gate commands pass (tail only).
3. Stack lock: no Supabase Auth, every table prefixed `noesis_nook_`, no browser access to Postgres, no new technology without an ADR.
4. Every new table has RLS enabled and a tested policy; `noesis_app` has no BYPASSRLS; workers scope every query to an org.
5. No secret in code, logs, fixtures, or snapshots; secrets only from env.
6. OTP and session rules (Phase 0) unchanged or explicitly reviewed: HMAC pepper, 10 min expiry, 5 attempts, rate limits, refresh reuse revokes family, httpOnly Secure SameSite=Lax, CSRF.
7. New endpoints role-checked, zod-validated, rate-limited; errors do not reveal account existence.
8. Untrusted input (webhooks, SQL, manifests, repos, uploads) verified or sandboxed as the PRD requires.
