# Walkthrough: demo walkthrough

Walkthrough is **not deployed**. It is a portfolio build (build-log #29) on **synthetic data only**: the demo orgs,
accounts and inspections are invented, and nobody uses it. This walkthrough runs on a laptop against a local
database. It describes `main` at `8b74c65` (PR #8 merged 19 Nov 2026).

## At a glance

- **Who it's for:** a small field-service shop.
  - **Technicians** run inspection checklists on a phone in basements, attics and rural areas with no signal. They take
    photos and get a customer signature, all offline.
  - **The office** (owners and admins) builds checklist templates, creates and assigns inspections, and gets the PDF
    report.
- **What was decided:**
  - **Nothing is lost and nothing is silently overwritten.** Every answer is an entry in an append-only log. When two
    devices change the same answer offline, both values are kept and the inspection shows "to resolve" until someone
    picks one (PRD WT-01 to WT-03; D-09, D-10).
  - The sync engine is hand-built rather than a CRDT library, because the merge logic is the thing being shown (D-02).
  - The server fixes the template version when an inspection is created; a device can't change it (D-15, Shane's call).
  - A customer signature records which answers it covered. If an answer changes later, the next report says so in red
    (D-41).
  - A technician sees only the inspections assigned to them; anyone else gets the same "not found" as a missing id
    (WT-05, D-16).
- **What was left out:**
  - native apps, real-time co-editing and video (PRD "Out of scope");
  - cloud photo storage: photos live on local disk, and a deployed copy would refuse uploads until a storage adapter is
    written (D-30);
  - a visual template builder: a template is a JSON definition in a text box (D-17);
  - a way for the office to pick a conflict value on its own page: it opens the field app to do it (D-47);
  - customer and address fields, so the mockups' sample customers never ship (D-53);
  - a dark theme (D-45).
- **The complete journey:** the office builds a template → creates an inspection and assigns it → the technician opens
  the field app once online → goes offline, answers, photographs, gets a signature → reconnects and everything syncs →
  any two-device conflict is picked by a person → "Finish and make report" → the office sees the stored PDF.
- **Why come back in week three:**
  - The office inspections list flags every inspection with answers "to resolve" and shows which have a report.
  - A template can move on to version 2, 3, ... while every open inspection keeps the version it started on (WT-04).
  - A change after the report makes the next report (report 2), and the first one stays as it was (D-32).
  - Honest caveat: the demo seed creates no inspections (an item "Left open" in `NEXT.md`), so in a demo the third week
    has to be built by hand.
- **Design:** the Claude Design artboards in `docs/design/`, sharing Truckroll's navy and amber look (D-48).
  - One stylesheet, no UI library, no web font, so the offline app keeps its look (D-44).
  - Every status is a word first; the glyph and colour only repeat it (DX-01).
  - Field controls at least 44 px tall and usable at 390 px wide (DX-07). Light theme only (D-45).

## Before you start

```bash
npm ci && npm run db:setup && npm run seed:demo && npm run dev   # db:setup writes DEMO_MODE=1 into .env.local
```

Needs Node 22 and a local Postgres 17 (README). Open `http://localhost:8200/demo`. "Sign in" there is one button per
seeded account; no email is sent.

The seed is the template's: two orgs, three accounts each, **and no Walkthrough templates or inspections**. You make
those in stops 2 and 3.

| Account | Role | What it can do in Walkthrough (D-16) |
|---|---|---|
| `owner@acme.demo.test` | owner of Acme Studio (`/o/acme`) | office: templates, inspections, every inspection |
| `admin@acme.demo.test` | admin of Acme Studio | office, same as the owner |
| `member@acme.demo.test` | member of Acme Studio | **technician**: only inspections assigned to them |
| `owner@globex.demo.test` etc. | Globex Labs (`/o/globex`) | a second org, to show that nothing crosses between orgs |

To see the field app at phone width on a laptop, use the browser's device toolbar at 390 px.

## How the stops were checked

"Verified by" names a test in this repo. Those tests passed on CI for `main` at `8b74c65` (GitHub Actions run
44542563270, job `ci (off)`: vitest 516 passed and 28 skipped; Playwright 22 passed). Every Walkthrough Playwright test
(`walkthrough`, `field-offline`, `field-photos` and `design-pass` specs) uses **`owner@acme.demo.test` as both the
office user and the assigned technician**. The technician-only view (a member)
is covered by integration tests that call the server code directly, not by a browser test.

**None of these stops has been clicked through by Shane yet.**

## Stops

1. **Sign in as the office.** `/demo`, as `owner@acme.demo.test`.
   - The "Your orgs" page lists Acme Studio. Click it. On a new org, the home page says "Nothing here yet" with three
     steps: create a template, invite your team, create an inspection (D-50).
   - Verified by `e2e/demo.spec.ts` "demo sign-in lands a seeded owner in their org". The "Nothing here yet" steps are
     not checked by a test that names them; the template's `e2e/onboarding.spec.ts` lands on that page.

2. **Build a checklist template.** `/o/acme/templates`, as the owner.
   - The form starts from an example: a Roof section (pass/fail/N/A condition, a required photo) and an HVAC section
     (supply air temperature 40 to 80 °F, notes, a customer signature).
   - Give it a name and click "Create template". The template page shows "Version 1 · published". Published versions
     never change (D-17).
   - Try a broken definition: the error says why, and what you typed stays in the box (DX-05).
   - Verified by `e2e/walkthrough.spec.ts` "template → inspection → pinned version survives a new template version"
     and `e2e/design-pass.spec.ts` "a refused template keeps the name and the definition the admin typed (DX-05)".

3. **Create an inspection and assign it.** `/o/acme/inspections`, as the owner.
   - Fill in a title, pick the template, pick the technician, click "Create inspection". The page shows
     "<template>, version 1 (pinned when the inspection was created)".
   - For the technician stops, assign one to `member@acme.demo.test`. For the offline stops below as tested, assign
     one to `owner@acme.demo.test`.
   - Verified by `e2e/walkthrough.spec.ts` (same test as stop 2, with the owner as technician) and
     `tests/walkthrough/inspections.int.test.ts` "the create action writes the server pin as op seq 1 for the latest
     version, before any device op".

4. **Publish version 2; the inspection stays on version 1.** The template's page, as the owner.
   - Paste a new definition and click "Publish new version": "Version 2 · published". Go back to the inspection: it
     still says version 1 and still shows the Roof section (WT-04).
   - Verified by `e2e/walkthrough.spec.ts` (same test) and `tests/walkthrough/inspections.int.test.ts` "a template
     published after creation does not move the inspection: download, page and new ops stay on v1".

5. **The technician's view.** `/o/acme/inspections`, as `member@acme.demo.test`.
   - The heading is "My inspections" (not checked by a test) and the page lists only what is assigned to the member. An inspection assigned to someone
     else gets the same 404 as one that doesn't exist (WT-05). The templates page tells a technician, in plain words,
     that templates are for managers (DX-06).
   - Verified by `tests/walkthrough/access.int.test.ts` "lists: the assignee sees their inspection, the other
     technician sees none, the manager sees all" and "the unassigned technician gets the nonexistent-id 404 on GET and
     POST, and stores nothing", and `tests/walkthrough/design-pass.int.test.ts` "a technician gets the managers-only
     page on the list and on a template; a manager gets the templates". **Not covered by a browser test; not yet
     clicked through by Shane.**

6. **Open the field app once, online.** "Open the field app" (`/field?org=acme`), as the technician.
   - The app installs its offline cache and downloads the assigned inspections. The status reads "Synced".
   - Verified by `e2e/field-offline.spec.ts` "installable; opens offline from its cache; offline answers survive a
     reload and sync on reconnect (B4–B6)".

7. **Go offline and answer.** `/field?org=acme`.
   - Click "Go offline" in the header (the demo toggle; the mode reads "Offline (demo toggle)"), or turn off the
     network. Open the inspection, mark Roof condition "Pass", type a temperature and press Enter. The counter reads
     "2 changes waiting to sync". Reload the page: the answers are still there.
   - Verified by `e2e/field-offline.spec.ts` (B4–B6, with the browser truly offline) and "the Go offline toggle makes
     no network calls; turning it off syncs (B8)".

8. **Photos and a signature, offline.** Same inspection, still offline.
   - "Take or add a photo" under "Photo of the roof"; the photo is shrunk on the phone before it is stored. The customer signs on
     the pad, or "Type name instead" and types their name; then "Save signature". The upload counter shows photos
     waiting. "Finish and make report" stays disabled until there is a connection.
   - Verified by `e2e/field-photos.spec.ts` "photos and a signature captured offline sync after reconnect; the finished
     report is stored and linked (C6, C10, C12)" and `e2e/design-pass.spec.ts` "a typed signature saves like a drawn
     one, and focus follows the controls (DX-03, DX-04)".

9. **Reconnect.** Click "Go online" (or turn the network back on).
   - The answers go first, then the photos in small chunks; both counters go to 0. The server holds byte-identical
     copies (checked by content hash in the test).
   - Verified by `e2e/field-photos.spec.ts` (same test as stop 8).

10. **Make a conflict on purpose.** Two browser windows (one normal, one private), both signed in as the assigned
    technician, both with the field app open on the same inspection.
    - Go offline in both. Answer Roof condition "Pass" in one and "Fail" in the other. Go online in both and press
      "Sync now".
    - Both show "Resolve Roof condition" with both values offered and **neither chosen**; "Pick a value first" is
      disabled (the test checks this in one window). **Before you click Keep, do stop 11.** Then pick one, click "Keep Fail" (or "Keep Pass"). Sync the other window: the conflict is gone there too.
    - Verified by `e2e/field-offline.spec.ts` "two devices answer one field offline: both see the conflict, resolving on
      one clears it on both (B7)".

11. **The office sees the conflict.** `/o/acme/inspections` and the inspection page, as the owner, in a third window,
    while stop 10's conflict is still open (before "Keep").
    - The list shows "◆ 1 to resolve". The inspection page shows each kept value with who sent it and when the server
      received it (in UTC), and a "Resolve in the field app" link; the report button is locked with the reasons
      listed (D-47).
    - Partly verified: the list badge comes from the same conflict data as `tests/walkthrough/sync.int.test.ts` "two
      technicians answering one field offline both survive as a visible conflict (WT-03), resolved by a later write",
      and the locked report by `tests/walkthrough/report.int.test.ts` "a conflict blocks the report until it is
      resolved (WT-03: no silent pick)". `tests/walkthrough/inspections.int.test.ts` "the page renders the pinned version and shows a stale
      client's off-template answer with the resolve badge (D-14)" renders this page with a conflict and checks the
      banner and a kept value. **No test checks who/when, the "Resolve in the field app" link, the list badge or the
      sync history, and no browser test covers this page; not yet clicked through by Shane.**

12. **Finish and get the report.** In the field app, online, with nothing in conflict and everything required
    answered.
    - "Finish and make report", then "Open report 1 (PDF)". The PDF has every section and answer, the photos, the
      signature marked "Signed", and a result line. On the office page the report is listed as "Report 1 (PDF)".
    - The cited tests check that a PDF is stored and linked and holds the photo and the signature; "Signed" is checked
      by the stop 13 test. **"Every section" and the result line are not checked by a test.**
    - Verified by `e2e/field-photos.spec.ts` (C6, C10, C12) and `tests/walkthrough/report.int.test.ts` "ready → report
      1 stored and linked, the inspection completed and audited; the PDF holds the photo and signature".

13. **Change an answer after signing.** Change any answer and generate the report again (field app, or "Answers
    changed since report 1: generate report 2" on the office page).
    - Report 2 prints "ANSWERS CHANGED AFTER SIGNING" in red. Report 1 is unchanged (D-41, D-42).
    - Verified by `tests/walkthrough/report.int.test.ts` "report 1 is "Signed"; an answer changed after completion is
      stored and report 2 says the signature no longer covers it" and "nothing changed → the same report; a later
      answer → report 2, and report 1 is still there unchanged".

14. **Link out to Truckroll.** "Open this day in Truckroll" on the inspection page or in the field app.
    - It opens Truckroll's day board for the day the inspection was created (America/Chicago), at
      `http://localhost:7800`, Truckroll's local port, until Truckroll has a deployed URL (D-33). It only works if
      Truckroll runs locally too.
    - Verified by `tests/walkthrough/truckroll.unit.test.ts` "points at the org day board on Truckroll" and "uses the
      Chicago calendar day, not UTC", and the link check in `e2e/field-photos.spec.ts`.

## Known rough edges (from `NEXT.md`, "Left open")

- Times show in UTC everywhere.
- A template error names a path like `sections.0.items.2`, not the item.
- "Publish" with no changes still makes a new version.
- The PDF prints internal ids and links, has no two-column answer grid and no org name in the band.
- The office header is tall on a phone.
- The accessibility checks (axe) ran once at review time, not in CI (D-57).
