# First Light agent run log

Durable memory for scheduled Claude runs on `anytime-sync/anytime`. It lives on the `claude/ops-log` branch only, so it persists whether or not any pull request is merged. This branch is never merged into main and never deploys.

> This repository is public. Never write secrets, credentials, personal data, recipient details or private business information in this file.

Rules for every run:

1. Read this file first, together with `docs/OPERATIONS.md` and `docs/BACKLOG.md` on main (and `CLAUDE.md` if present).
2. Append one entry at the top of "Runs" before finishing. Keep entries short: what was checked, what changed, evidence, what is blocked on Aaron.
3. Keep "Standing facts" current. Correct a fact in place when it changes; do not leave contradicting lines.
4. When "Runs" exceeds 30 entries, roll the oldest 20 into a dated summary under "Earlier runs".

## Standing facts

- Release gate: on 2026-12-10 Aaron gave standing approval for runs to merge LOW-RISK pull requests themselves (copy, content, styling, presentational changes, static assets, docs, tests) once CI and local checks pass, at most 2 per run, each followed by a production check and an immediate revert if it breaks. Everything else still needs Aaron's explicit approval: auth, payments and tiers, database and SQL, API and cron routes, email, user-data writes, dependencies, CI and config. Runs never push directly to main and never touch production data, mail, schedules, credentials or paid services. The exact test is in the scheduled task's MERGE AUTHORITY section; this overrides the 'explicit approval for every merge' wording in docs/OPERATIONS.md for the low-risk class only.
- Existing draft pull requests were opened by earlier Codex sessions. Do not push to those branches; review them and report a verdict.
- `docs/OPERATIONS.md` refers to `/workspace/.cloud-setup/activate.sh`. That path belongs to the earlier Codex environment and does not exist in Claude runs; use the repository's own install and check commands instead and record any check that cannot run.
- Queue limit: while more than 4 pull requests are open, a run reviews the queue and starts no new feature branch.
- Check setup that works in Claude runs: `npm ci`, then `npm run test:smoke`, `npm test -- --maxWorkers=2 --minWorkers=1`, `npm run typecheck`, `npm run lint`. The browser suites under `scripts/qa/` need `playwright-core`, which is not a project dependency: install the version matching the pre-installed Playwright into a scratch directory outside the repository, point `NODE_PATH` at it and set `PW_EXE` to the pre-installed Chromium. The production build is not run (needs app environment values).
- #37 contains #36 and depends on a hosted migration that has not been applied; #36 must land first. Neither is low-risk.
- The signup migration `stop_seeding_tutorial_tasks_on_signup.sql` exists only on #23's branch, where it is described as applied to production on 2026-10-03. It is not on main.
- Tasks API (`/api/v1/tasks`) on main pages with `id < cursor` while ordering by due date; only #23 carries a fix.

## Open pull requests (2026-12-11): 5

| PR | State | Verdict (date, head) | Branch | Title |
| --- | --- | --- | --- | --- |
| #36 | draft | READY TO MERGE, needs Aaron (2026-12-11, `b776816`) | `codex/firstlight-capture-reliability-20261103` | Fix account-day task views and reliable capture recovery |
| #37 | draft | NEEDS AARON'S DECISION: migration approval and order (2026-12-11, `ca69523`) | `codex/firstlight-timezone-sync-20261105` | Keep account time intent and reconcile Tasks with Calendar safely |
| #23 | open | SUPERSEDED, recommend close after salvage (2026-12-11, `5a86ebb`) | `codex/fl-logic-review-20261003` | Fix FL calendar correctness and help new users start with real tasks |
| #14 | draft | not yet reviewed; conflicts with main, 49 behind | `feat/personal-gm-workspace` | Add personal GM desk and fix daily scope, timezone and note-search logic |
| #6 | open | not yet reviewed; conflicts with main, 58 behind | `fix/hide-ungated-ai-affordances` | ux: hide AI affordances when tier-off or capped, instead of erroring |

## Runs

### 2026-12-11
- Checked: main `dfa303b` unchanged since setup, CI green; 5 pull requests open, none merged or closed since setup. Queue above 4, so review only (path A).
- Merged: nothing. No open pull request is in the low-risk class.
- #36 READY TO MERGE (not low-risk: task and list writes, `package.json` script). Head `b776816`, clean on main. Smoke 212, full 477, typecheck clean, lint 0 errors, Chromium capture 18 and onboarding 7 passed. Diff read in full; no schema change. Noted for Aaron: capture now waits for server confirmation before clearing the input.
- #37 NEEDS AARON'S DECISION. Head `ca69523`, clean on main. Smoke 245, full 638 (also under Asia/Taipei and America/Los_Angeles), typecheck and lint clean, Chromium capture 18, onboarding 7, worldwide-calendar 8. Migration read in full, checksum matches the description, not applied. Code needs the migration applied before merge; the app on main stays compatible after it.
- #23 SUPERSEDED. Head `5a86ebb`, 40 behind, 13 of 28 files conflict in a trial merge; own checks pass at its head (91 tests). Most content already on main via #26, #31, #32 or carried by #37. Unique leftovers: tasks API cursor pagination fix, the signup migration file, three-task onboarding (FL-09), opt-in usage measurement.
- Verdict comments posted on #36, #37 and #23.
- Not run: production build; anything against production, a hosted database or Google.
- Blocked on Aaron: approve #36; decide on #37's migration and release order; close #23 or not; whether to open small pull requests for the pagination fix and the missing migration file.
- Next run: review #14 and #6. If the queue drops to 4 or fewer, start the backlog (FL-03 and FL-07 need read access this environment may lack; FL-05 design is the likely first item).

### 2026-12-10 setup
- Created this log and the `claude/ops-log` branch. No product code changed.
- Next run: start with the open pull request queue above.

## Earlier runs

None yet.
