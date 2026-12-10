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

## Open pull requests at setup (2026-12-10): 5

| PR | State | Updated | Branch | Title |
| --- | --- | --- | --- | --- |
| #37 | draft | 2026-11-05 | `codex/firstlight-timezone-sync-20261105` | Keep account time intent and reconcile Tasks with Calendar safely |
| #36 | draft | 2026-11-03 | `codex/firstlight-capture-reliability-20261103` | Fix account-day task views and reliable capture recovery |
| #23 | open | 2026-10-03 | `codex/fl-logic-review-20261003` | Fix FL calendar correctness and help new users start with real tasks |
| #14 | draft | 2026-09-12 | `feat/personal-gm-workspace` | Add personal GM desk and fix daily scope, timezone and note-search logic |
| #6 | open | 2026-07-11 | `fix/hide-ungated-ai-affordances` | ux: hide AI affordances when tier-off or capped, instead of erroring |

## Runs

### 2026-12-10 setup
- Created this log and the `claude/ops-log` branch. No product code changed.
- Next run: start with the open pull request queue above.

## Earlier runs

None yet.
