# Walkthrough: executive brief

**Status: not deployed.** Walkthrough is a portfolio build (build-log #29) on synthetic data only. Nobody uses it, and
it has no users, customers or results to report. This brief describes `main` at `8b74c65` (19 Nov 2026).

## At a glance

- **Who it's for:** a small field-service shop. Technicians inspect homes and equipment in places with no phone signal;
  the office sets up the checklists, assigns the work and needs a clean report at the end.
- **What was decided:**
  - A technician's answer is never lost and never silently overwritten. If two phones change the same answer while
    offline, both answers are kept and a person picks one (D-09, D-10).
  - The office fixes the checklist version when it creates an inspection; a phone can't change it (D-15, Shane's call).
  - A customer's signature records exactly which answers it covered. Change one later and the next report says so
    (D-41).
  - Technicians see only their own assignments (D-16).
- **What was left out:** native apps, real-time co-editing, video, cloud photo storage (D-30), a visual checklist
  builder (D-17), customer and address fields (D-53), a dark theme (D-45).
- **The complete journey:** the office builds a checklist → assigns an inspection → the technician works fully
  offline, with photos and a signature → reconnects and it all syncs → a person settles any clash → a PDF report is
  stored and linked.
- **Why come back in week three:** the office list shows which inspections need a decision and which have a report;
  checklists can change without disturbing open work; a late change produces a second report and keeps the first.
  The demo data does not include any inspections yet, so this is shown by building them by hand.
- **Design:** the same navy-and-amber look as Truckroll, Walkthrough's dispatch companion (D-48). Status is always a
  word, never colour alone, with large tap targets on phones.

## The idea in one paragraph

Most "offline mode" features quietly pick a winner when two people edited the same thing: the last one to reconnect
wins, and the other person's work disappears without anyone knowing. In an inspection that answer may be the one a
customer signed. Walkthrough treats every answer as an entry in a log that only grows. It can tell "I saw your answer
and changed it" (a normal edit) from "we both answered without seeing each other" (a clash that a person must settle).
The clash is shown, never hidden.

## Why it holds

- **The rules are tests.** The promises (nothing lost, everyone ends up seeing the same thing, clashes always shown)
  are checked by property tests that replay thousands of random sequences of edits, dropped connections and duplicate
  deliveries (2,000 runs per property by default, fixed seed 29; Phase 1 plan). The same three properties run again
  against the real database endpoint, 100 runs by default (`tests/walkthrough/sync.db.property.test.ts`).
- **Browser tests drive it truly offline.** Playwright switches the browser's network off, reloads, answers,
  photographs and signs, then reconnects and checks the server holds byte-identical photos
  (`e2e/field-offline.spec.ts`, `e2e/field-photos.spec.ts`).
- **Independent reviews changed the design.** Reviews after Phase 4 found a way a photo could be silently dropped and a
  way one technician could reach another's photo; both were fixed with tests (D-39, D-40). The design pass had three
  separate reviewers (design, UX, accessibility); every must-fix was fixed (D-58).
- **Built on a shared foundation** (saas-foundation, now v1.7.0) for sign-in, roles, audit log and per-org database
  isolation, kept current through three security releases (PRs #5 to #7).

## What it would cost

**Nothing has been measured, because nothing runs anywhere.** `docs/COST.md` has the detail.

| Item | Figure | Source |
|---|---|---|
| AI model calls | none: Walkthrough makes no model calls | by construction (no model client in `src/lib/walkthrough`, `src/lib/sync`, `src/lib/field`) |
| Hosting, database, photo storage | not chosen and not priced | D-30: no cloud storage adapter exists |
| CI time per push to `main` | 3 min 43 s for the full test job, 1 min 23 s for the second job | GitHub check runs on `8b74c65`, measured |

## What's next

From `NEXT.md` ("Left open", 18 Nov 2026), none of it started:

1. **Demo seed with a technician's assigned inspections**, so the demo opens with real-looking work instead of an
   empty org.
2. **Accessibility checks in CI** (axe): needs one new development dependency, which is Shane's call (D-57).
3. **Times in local time**: every time is shown in UTC today.
4. **Plainer template errors**: name the item, not `sections.0.items.2`.
5. "Publish" with no changes still makes a new template version.
6. The office header is too tall on a phone.
7. **PDF polish**: a two-column answer grid, the org's name in the header band, and no internal ids or links printed.

Also open in the decisions log: a cloud storage adapter before any deployment (D-30); a "clear this device" control
for shared phones (D-26, D-37); an office-side way to settle a clash without opening the field app (D-47).

Shane has not yet clicked through `docs/DEMO.md`.

## Numbers in this brief

Every figure here comes from the repository or from GitHub records read on 3 Dec 2026: the 2,000 runs and seed 29
from the Phase 1 plan and test defaults; CI durations from the check runs on `8b74c65`. None of them is a benchmark or
a user result.
