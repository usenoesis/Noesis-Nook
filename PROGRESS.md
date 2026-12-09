# PROGRESS - Nook

Current phase: P0   Branch: phase/0-foundations
Context policy: soft 40%, hard 50% of window
Last handoff: none
NEXT ACTION: run /run

| ID | Phase | Title | Agent | Review | Human | Deps | Writes | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1 | P0 | Write CLAUDE.md (stack lock, naming, commands, the 50% rule pointer) | none |  |  | - | `CLAUDE.md`, `docs/adr/001-stack.md` | DONE | Shipped with kit |
| 0.2 | P0 | Scaffold pnpm workspaces | mechanic |  |  | 0.1 | repo root, `apps/*`, `packages/*` | TODO |  |
| 0.3 | P0 | Migration runner and 0001_identity.sql from the PRD Data model | mechanic |  |  | 0.2 | `packages/db/migrations/0001_identity.sql`, `packages/db/run.ts` | TODO |  |
| 0.4 | P0 | Roles and RLS plumbing | builder | yes |  | 0.3 | `packages/db/rls.ts`, `packages/db/migrations/0002_roles_rls.sql`, tests | TODO |  |
| 0.5 | P0 | OTP auth | builder | yes |  | 0.4 | `apps/api/src/auth/*`, tests | TODO |  |
| 0.6 | P0 | Mailer | mechanic |  |  | 0.2 | `apps/api/src/mail/*` | TODO |  |
| 0.7 | P0 | Login UI | mechanic |  |  | 0.5 | `apps/web/src/auth/*` | TODO |  |
| 0.8 | P0 | CI | mechanic |  |  | 0.2 | `.github/workflows/ci.yml` | TODO |  |
| 0.9 | P0 | Gate review by Opus reviewer; write handoff/GATE-P0.md | reviewer |  |  | 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8 | `handoff/GATE-P0.md` | TODO |  |
| 1.1 | P1 | ADR isolation | builder | yes |  | 0.9 | `docs/adr/002-isolation.md` | TODO |  |
| 1.2 | P1 | DDL | mechanic |  |  | 0.9 | `packages/db/migrations/0003_nook.sql` | TODO |  |
| 1.3 | P1 | Provisioner | builder | yes |  | 1.2 | `apps/api/src/provision/*` | TODO |  |
| 1.4 | P1 | SQL allowlist guard | builder | yes |  | 1.2 | `packages/sqlguard/*` | TODO |  |
| 1.5 | P1 | Gateway core | builder |  |  | 1.3, 1.4 | `apps/gateway/src/*` | TODO |  |
| 1.6 | P1 | Isolation CI suite | builder | yes |  | 1.5 | `tests/isolation/*` | TODO |  |
| 1.7 | P1 | Gate review | reviewer |  |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 | handoff | TODO |  |
| 2.1 | P2 | Zod manifest schema (tables, auth, email, cron, env) with validation e | builder |  |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | `packages/manifest/*` | TODO |  |
| 2.2 | P2 | Control-plane API keys (hashed, scoped, rotatable) and encrypted secre | builder | yes |  | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | `apps/api/src/keys/*` | TODO |  |
| 2.3 | P2 | CLI | builder |  |  | 2.1, 2.2 | `packages/cli/*` | TODO |  |
| 2.4 | P2 | Vercel adapter | builder |  |  | 2.2 | `apps/api/src/deploy/vercel.ts` | TODO |  |
| 2.5 | P2 | App templates (3) with manifests | mechanic |  |  | 2.1 | `templates/*` | TODO |  |
| 2.6 | P2 | Client SDK | mechanic |  |  | 2.1 | `packages/sdk/*` | TODO |  |
| 2.7 | P2 | Gate review | reviewer |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6 | handoff | TODO |  |
| 3.1 | P3 | End-user OTP plane for hosted apps, separate from the Noesis plane; pe | builder | yes |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | `apps/api/src/appauth/*` | TODO |  |
| 3.2 | P3 | Per-app mailer with daily caps and templates | builder |  |  | 3.1 | `apps/api/src/mail/app.ts` | TODO |  |
| 3.3 | P3 | Cron from manifest via pg_cron into signed gateway calls | builder |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | `apps/api/src/cron/*` | TODO |  |
| 3.4 | P3 | Usage metering | mechanic |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | `apps/api/src/usage/*` | TODO |  |
| 3.5 | P3 | Gate review | reviewer |  |  | 3.1, 3.2, 3.3, 3.4 | handoff | TODO |  |
| 4.1 | P4 | Migration plan | builder | yes |  | 3.1, 3.2, 3.3, 3.4, 3.5 | `docs/adr/003-progressify-migration.md` | TODO |  |
| 4.2 | P4 | Copy script and verification, dry run on a staging copy | builder |  |  | 4.1 | `scripts/migrate-progressify/*` | TODO |  |
| 4.3 | P4 | Check: approve production cutover after dry-run report | human |  | check | 4.2 | none | TODO |  |
| 4.4 | P4 | Dashboard | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5 | `apps/web/src/features/*` | TODO |  |
| 4.5 | P4 | Per-app backup and restore (logical export of prefixed tables) | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5 | `apps/api/src/backup/*` | TODO |  |
| 4.6 | P4 | Second app from template, deployed end to end | mechanic |  |  | 4.4 | `apps/examples/*` | TODO |  |
| 4.7 | P4 | Gate review | reviewer |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6 | handoff | TODO |  |
| 5.1 | P5 | Security pass | builder | yes |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | `docs/security-review.md` | TODO |  |
| 5.2 | P5 | Load test the gateway at 5 apps | builder |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | `tests/load/*` | TODO |  |
| 5.3 | P5 | Decide: plan limits at 5 or more apps, and second-project trigger | builder |  | decision | 5.2 | `docs/adr/004-limits.md` | TODO |  |
| 5.4 | P5 | Runbooks and alerts | mechanic |  |  | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7 | `docs/runbooks/*` | TODO |  |
| 5.5 | P5 | Final gate, docs/RETRO.md | reviewer |  |  | 5.1, 5.2, 5.3, 5.4 | handoff, docs | TODO |  |

Open human decisions: see EXECUTION_PLAN.md section 3.
