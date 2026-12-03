# Walkthrough: cost

**Walkthrough is not deployed.** No host, database service or photo storage is set up for it, so it has no running
cost to measure. This file keeps three kinds of figure apart:
- **measured:** a GitHub record or a command, with its source;
- **limits:** caps written in the code (limits, not usage);
- **not measured:** everything else.

It describes `main` at `8b74c65` (19 Nov 2026).

## Measured

| What | Figure | Source |
|---|---|---|
| CI for one push to `main`: `ci (off)` (lint, typecheck, migrate, vitest, Playwright) | 3 min 43 s | GitHub check run on `8b74c65`, 14:19:58 to 14:23:41 UTC, 19 Nov 2026 (Actions run 44542563270) |
| CI: `modules-removed` | 1 min 23 s | same commit, 14:19:57 to 14:21:20 UTC |
| Tests in that `ci (off)` run | vitest: 62 files, 516 passed, 28 skipped; Playwright: 22 passed in 32.8 s | job log of run 44542563270 |

Only the `ci (off)` leg runs here: the row-level-security "enforce" leg runs only when the repo variable `RLS_ENFORCE`
is `1` (`.github/workflows/ci.yml`), and that run had no enforce job. No money figure is given for CI time.

## AI model calls

**None.** Walkthrough's own code calls no model. The foundation's AI spend guard is present (the demo seed caps each
demo org at $1.00 a month, `scripts/seed-demo.ts`), but nothing in Walkthrough uses it. Model cost is zero by
construction, not by measurement.

## Limits (caps in the code, not usage)

| Limit | Value | Where |
|---|---|---|
| One photo or signature | 15 MB | `MAX_BLOB_BYTES`, `src/lib/walkthrough/blobs.ts` |
| Upload chunk | 256 KB sent by the device; the server accepts up to 1 MB | `CHUNK_BYTES`, `MAX_CHUNK_BYTES`, same file |
| Photo on the device | shrunk to at most 1600 px on the long side, JPEG quality 0.82, before it is stored | `prepareImage`, `src/app/field/field-app.tsx` (D-31) |
| Sync request | body up to 1,000,000 characters | `MAX_BODY`, `src/app/o/[org]/inspections/[id]/sync/route.ts` (D-21) |
| Answers per sync push | 500 | `src/lib/walkthrough/store.ts` |
| One answer's value | 16,000 characters of JSON | same file |
| Automatic sync while online | every 30 s, plus on open, on reconnect and after each answer | `src/app/field/field-app.tsx` (D-29) |
| Offline shell | network first, falls back to the cache after 3 s | `SHELL_TIMEOUT_MS`, `public/sw.js` (D-25) |
| Scheduled job | once a day (`0 6 * * *`, the template's `/api/cron`) | `vercel.json`; GitHub shows 0 deployments for the repo and 0 commit statuses on `8b74c65` (`gh api`, 3 Dec 2026) |

## Not measured

- **Hosting and database:** not chosen, not priced.
- **Photo storage:** only a local-disk adapter exists; a deployed copy refuses uploads with HTTP 503 until a cloud
  adapter is written (D-30). Not priced.
- **Storage per inspection:** not measured. The caps above bound one photo, not a typical inspection.
- **Per-shop or per-technician running cost:** not measured, and not estimated.
