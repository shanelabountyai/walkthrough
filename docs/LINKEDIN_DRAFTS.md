# Walkthrough: LinkedIn drafts

**Status: Drafted, unposted.** Both are for Shane to edit in his own voice before anything goes out. Each one rests on
one recorded decision in `docs/walkthrough/DECISIONS.md`. Walkthrough is a sample build on synthetic data, not
deployed, with no users. The drafts say so and claim no results.

Bracketed notes are for Shane to fill with a true detail or cut. No anecdote from his past work was invented.

Rules these drafts follow:
- no founder-journey framing;
- no metrics invented about Walkthrough;
- the only background lines used are the two approved ones;
- no former employer is named.

---

## Draft 1: "who saw what" decides the clash (built on D-10)

**Status: Drafted, unposted.**

> Most "offline mode" features have a quiet rule: whoever syncs last wins.
>
> The other person's work just disappears. Nobody is told.
>
> I built a sample field-inspection app with Claude Code to test that rule: technicians answering checklists in
> basements with no signal, on made-up data, not live. The first question was how to tell two kinds of edit apart.
>
> One: I saw your answer and changed it. That's a normal edit.
> Two: we both answered without seeing each other. That's a clash.
>
> Timestamps can't tell those apart. So every answer in Walkthrough carries a short note of the answers its writer
> had already seen. If the new answer covers the old one, it's an edit. If it doesn't, both values are kept, the
> inspection shows "to resolve", and a person picks. That's decision D-10 in the project's log.
>
> I led a remote, global team of 26 across four disciplines, so I've seen the human version of this: two people
> updating the same plan from different time zones. [Shane: add one true sentence from that work, or cut this line.]
>
> My take: the fix is rarely a smarter tie-breaker. It's recording who saw what, then letting a person decide.
>
> Where does your team's tooling pick a winner without telling anyone?
>
> #marketingoperations #processdesign #ai #workflow

---

## Draft 2: a signature that doesn't say what it covered (built on D-41)

**Status: Drafted, unposted.**

> An approval that doesn't record what it approved is decoration.
>
> I governed a $100M+ marketing budget through a three-person governance model, so sign-offs are familiar ground for
> me. [Shane: add one true sentence from that work, or cut this line.]
>
> I hit the same problem in a sample build: a field-inspection app on synthetic data, not live, where the customer signs
> at the end.
>
> The first version stored the signature as an image. A review caught the gap: the PDF could print "Signed" over answers
> that changed after the customer signed.
>
> So the signature now carries a fingerprint of every answer the customer was shown. When the report is made, the
> fingerprint is checked again. Same answers: "Signed". Anything different: the report prints "ANSWERS CHANGED AFTER
> SIGNING" in red. That's decision D-41 in the project's log. The earlier report stays exactly as it was.
>
> We didn't block the change: refusing it would strand a technician's offline answers on the phone for good (D-42).
> We just made it impossible to hide.
>
> Where in your process does a sign-off outlive the thing it signed?
>
> #marketingoperations #governance #approvals #martech

---

Before posting, read each one out loud. Check every claim about Walkthrough against `docs/walkthrough/DECISIONS.md`
(D-10, D-41, D-42) and `docs/BRIEF.md`.
