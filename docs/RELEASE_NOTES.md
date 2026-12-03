# Walkthrough: release notes

Every entry is **not deployed**. Merging to `main` deploys nothing that anyone uses: `vercel.json` came with the
foundation template, but Walkthrough has never been deployed and has no live URL. All data is synthetic.

Each PR number, merge commit and date below was checked on 3 Dec 2026 with `gh api
repos/shanelabountyai/walkthrough/pulls/<n>` (merged, `merged_at`, `merge_commit_sha`) and `git log --first-parent
main`. Dates are the merge times in UTC. CI results are the push runs on `main` for that merge commit
(`gh api repos/shanelabountyai/walkthrough/actions/runs?branch=main`).

## Phase 0: the clone. Commits `10132fa` and `6df8dfe` on `main`, 14 Nov 2026 (no PR). Not deployed

- Walkthrough on saas-foundation v1.6.2, port 8200, billing module removed (D-0B).
- A template test was made aware of removed modules so CI could pass (D-13). CI on `6df8dfe`: success.

## Phase 1: the sync engine. PR #1, merge `2135487`, 14 Nov 2026. Not deployed

- Pure TypeScript, no database: an append-only log of answers per inspection, Lamport clocks, and a merge where the
  latest answer is shown but a clash between answers made without seeing each other is kept and flagged (D-09, D-10).
- The server fixes the template version when an inspection is created (D-15, Shane's call, superseding D-12).
- Property tests for WT-01 (nothing acknowledged is lost), WT-02 (everyone converges) and WT-03 (clashes are visible).
- CI on the merge commit: success.

## Phase 2: schema, templates, sync endpoint. PR #2, merge `e54cd93`, 15 Nov 2026. Not deployed

- Tables for templates, immutable template versions, inspections, the op log and devices, with per-org isolation.
- Templates as a JSON definition; every save publishes a new version (D-17). Managers are owners and admins;
  technicians see only what is assigned (D-16, WT-05).
- The sync endpoint: push and pull in one request; any bad entry refuses the whole batch and stores nothing (D-20,
  D-21).
- CI on the merge commit: success.

## Phase 3: the offline app. PR #3, merge `adc0ad3`, 16 Nov 2026. Not deployed

- A hand-written service worker and raw IndexedDB, no new runtime dependencies (D-23, Shane's call).
- The field app at `/field`, the "Go offline" demo toggle, automatic sync (D-24 to D-29).
- Playwright tests with the browser truly offline (B4 to B8).
- CI on the merge commit: **failure** (a Playwright run hit a race when two specs seeded the demo orgs at once,
  `Org_slug_key`). The fix, seeding once in global setup, is commit `cd8d619`, which landed with PR #4.

## Phase 4: photos, signature, PDF report, Truckroll link-out. PR #4, merge `a7c967e`, 17 Nov 2026. Not deployed

- Photos and signatures captured offline, uploaded in resumable chunks, stored once per org by content hash (D-30,
  D-31). Local disk only; a deployed copy would refuse uploads (D-30).
- PDF reports with `pdf-lib`, immutable and numbered; a later change makes the next report (D-32).
- A link to the same day on Truckroll's dispatch board (D-33).
- Review fixes: every competing photo kept during a clash (D-39); photos reachable only through inspections that
  uploaded them (D-40); a signature records which answers it covered (D-41); a missing stored photo refuses the report
  clearly (D-43).
- CI on the merge commit: **failure** in `tests/walkthrough/report.int.test.ts` (the D-41 "Signed" check). The next
  commit on `main`, `40af564`, passed CI.

## Foundation releases v1.6.3 and v1.6.4. PR #5, merge `40af564`, 17 Nov 2026. Not deployed

- saas-foundation v1.6.3 (module-table guard respects removed modules) and v1.6.4 (`security:` fixes from the
  foundation's 17 Nov 2026 audit). CI: success.

## Foundation releases v1.6.5 and v1.6.6. PR #6, merge `5d7f051`, 17 Nov 2026. Not deployed

- saas-foundation v1.6.5 (`security:`) and v1.6.6 (a fix to 1.6.5's Require SSO guard for demo sessions; the
  foundation's CHANGELOG marks it not `security:`). CI: success.

## Foundation security release v1.7.0. PR #7, merge `7fe65b2`, 18 Nov 2026. Not deployed

- saas-foundation v1.7.0 (`security:`). `FOUNDATION_VERSION` now reads `v1.7.0`. CI: success.

## Design pass. PR #8, merge `8b74c65`, 19 Nov 2026. Not deployed

- The Claude Design look on every Walkthrough screen; five new gap designs in `docs/design/` (D-44 to D-56).
- PRD requirements DX-01 to DX-08 (words before glyphs and colour, nothing chosen during a clash, focus never thrown,
  typed signatures, kept form text, plain refusals, 390 px and 44 px targets, no repeated checklist).
- Three independent reviews (design, UX, accessibility); every must-fix fixed (D-58). axe ran at review time only,
  not in CI (D-57).
- CI on the merge commit: success (vitest 516 passed, 28 skipped; Playwright 22 passed).

## Portfolio pack (branch `portfolio-pack/2026-12-03`, docs only). Not merged, not deployed

- `docs/DEMO.md`, `docs/BRIEF.md`, `docs/COST.md`, `docs/LINKEDIN_DRAFTS.md`, this file; decisions D-59 onward.
