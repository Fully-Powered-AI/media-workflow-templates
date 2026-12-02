# Post-production bid comparison: a trial on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID claude-sonnet-5-5)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs (the scope list, bid summary, bid lines, bid notes and settings in `public/example.md`, section "The inputs"). No client data was used. The run followed the fenced instruction block and the output format in `member/template.md`. The example's output was read only after the run.

## What came out

The comparison below is the output, in the template's format, with amounts written without thousands separators.

```
POST-PRODUCTION BID COMPARISON: Documentary episode Q, 3 bids against the scope list of 30 January 2026

For: the producer. Decision date: 2026-02-23. All amounts in USD as the bids state them.
Counts: scope items 8. Bids 3. Bid lines 13. Questions 12 (Vendor A 5, Vendor B 3, Vendor C 4).

Bids received
Vendor A, bid A-114 of 2026-02-02, valid until 2026-03-02. Asked: colour; sound; finishing. Stated total 12450; lines add up to 12000; difference 450.
Vendor B, bid B-07 of 2026-02-03, valid until 2026-02-20, before the decision date of 2026-02-23. Asked: colour. Stated total 5350; lines add up to 5350; ties.
Vendor C, bid C-2231 of 2026-02-04, valid until 2026-03-15. Asked: sound. Stated total 5200; lines add up to 5200; ties.

Coverage by scope item
C1 Colour grade (3 days): Vendor A covered, 3 days, 3600. Vendor B quantity differs, 2 days, 2600.
C2 Client review session (1 session): Vendor A covered, 1 session, 600. Vendor B covered, 1 session, 650.
C3 SDR version (1 pass): Vendor A assumed, no line. Vendor B covered, 1 pass, 900.
S1 Dialogue edit (4 days): Vendor A covered, 4 days, 2800. Vendor C covered, 4 days, 2800; line arithmetic differs.
S2 Final mix (2 days): Vendor A covered, 2 days, 2200. Vendor C unit differs, 16 hours, 2400.
S3 Stems (1 set): Vendor A covered, 1 set, 400. Vendor C excluded.
S4 Mix review session (1 session): Vendor A not mentioned. Vendor C not mentioned.
F1 Final masters (1 set): Vendor A covered, 1 set, 1500.
Per vendor: Vendor A: 6 covered, 1 assumed, 1 not mentioned. Vendor B: 2 covered, 1 quantity differs. Vendor C: 1 covered, 1 unit differs, 1 excluded, 1 not mentioned.

Lines not matched to the scope
Vendor A, Project management (general), 1 fee, 900: no scope item id.
Vendor B, Conform (colour), 1 fee, 1200: no scope item id.

Arithmetic
Vendor C, Dialogue edit: 4 × 650 = 2600; amount shown 2800; difference 200. Totals use the amount as shown.
Vendor A: stated total 12450 against lines 12000; difference 450.
Lines with quantity, rate and amount: 12 of 13 agree. Stated totals: 2 of 3 tie.

Where the totals differ
By item: C1 Colour grade: Vendor A 3600 (3 days), Vendor B 2600 (2 days). Difference 1000. Not like for like: quantity differs.
By item: C2 Client review session: Vendor A 600 (1 session), Vendor B 650 (1 session). Difference 50.
By item: S1 Dialogue edit: Vendor A 2800 (4 days), Vendor C 2800 (4 days). Difference 0.
By item: S2 Final mix: Vendor A 2200 (2 days), Vendor C 2400 (16 hours). Difference 200. Not like for like: unit differs.
Priced by one vendor only: C3 SDR version (Vendor B, 900). S3 Stems (Vendor A, 400). F1 Final masters (Vendor A, 1500).
Priced by none: S4 Mix review session.
By area: Colour: Vendor A 4200 (items not priced: 1, C3); Vendor B 5350 (items not priced: 0). Difference 1150.
By area: Sound: Vendor A 5400 (items not priced: 1, S4); Vendor C 5200 (items not priced: 2, S3, S4). Difference 200.
By area: Finishing: Vendor A 1500 (items not priced: 0). Only one bid.
General: Vendor A 900.
Not like for like while any item is unpriced or differs in quantity or unit.

Assumptions and exclusions, as written
Vendor A, assumption, C3: "SDR version is included in the grade days".
Vendor A, assumption, general: "Locked cut delivered as one EDL with source media on a single drive".
Vendor B, assumption, C1: "Two grading days are enough for a 52-minute documentary".
Vendor B, exclusion, general: "Excludes archive footage restoration". No scope item named; no question.
Vendor C, exclusion, S3: "Stems are quoted separately on request".

Terms for whoever reviews your contracts (quoted, no comment)
Vendor A: "50% deposit on booking".
Vendor C: "Cancellation within 48 hours of a booked session is charged in full".

Questions for vendors (for the producer to send)
Vendor A, bid A-114
1. C3 SDR version: Your bid assumes "SDR version is included in the grade days". Please confirm SDR version (SDR version from the HDR grade) is included at no extra charge, or price it as a line.
2. S4 Mix review session: Your bid does not mention Mix review session (Attended playback of the final mix). Please confirm whether it is included, and price it if it is not.
3. Line Project management: Your bid includes Project management at 900, which we cannot match to our scope. Please say what it covers and whether it is needed.
4. Stated total: The lines of your bid add up to 12000; the stated total is 12450. Please explain the difference of 450, or send a corrected total.
5. General assumption: Your bid assumes "Locked cut delivered as one EDL with source media on a single drive". Please confirm it, and say what changes in the price if it does not hold.
Vendor B, bid B-07
6. C1 Colour grade: Your bid prices Colour grade at 2 days; our scope lists 3 days. Please price 3 days, or confirm what your price covers. Your bid assumes "Two grading days are enough for a 52-minute documentary". Please confirm it, and say what changes in the price if it does not hold.
7. Line Conform: Your bid includes Conform at 1200, which we cannot match to our scope. Please say what it covers and whether it is needed.
8. Validity: Your bid is valid until 2026-02-20; our decision date is 2026-02-23. Please confirm whether you can hold it until then.
Vendor C, bid C-2231
9. S1 Dialogue edit: On the line Dialogue edit, 4 × 650 is 2600, and the amount shown is 2800. Please confirm the correct amount.
10. S2 Final mix: Your bid prices Final mix as 16 hours; our scope lists 2 days. Please confirm what 16 hours covers against 2 days, or price it in days.
11. S3 Stems: Your bid excludes Stems: "Stems are quoted separately on request". Please price Stems (Dialogue music and effects stems), or confirm you will not bid on it.
12. S4 Mix review session: Your bid does not mention Mix review session (Attended playback of the final mix). Please confirm whether it is included, and price it if it is not.

Decisions for the producer
- Which questions to send, to whom and when.
- Whether to ask for revised bids.
- Whether the scope and deliverables list should change: Vendor A's Project management and Vendor B's Conform may point to a missing item.
- Which vendor gets each area.
- Every term goes to whoever reviews your contracts before anything is signed.

Prepared for the producer from the bids as supplied. Nothing has been sent, no missing price has been estimated, no unit has been converted, and no vendor has been chosen or judged on creative quality.
```

## What was observed

**Every required part was produced.** All sections of the output format are present. No stop condition applied: the headers matched, there was one currency, the vendors and references all appear in the bid summary, no scope id repeats, and every figure is a number. The decision date was supplied, so validity was checked.

**Comparison with the published example.** The figures, statuses, counts, findings and all twelve questions match the example, including the numbering and the split by vendor (5, 3, 4). Every recomputed figure agrees: Vendor A's lines add up to 12,000 against a stated 12,450; Vendor C's Dialogue edit line is 4 × 650 = 2,600 against 2,800 shown; Vendor B's bid expires before the decision date.

The differences are all in presentation:
- The example writes dates in words ("2 March 2026") and amounts with thousands separators ("12,450"). I kept the dates in the inputs' `YYYY-MM-DD` form and wrote amounts bare, because the template names no display format.
- The example sets the output in Markdown (bold headings, bullets, indented sub-lists under "By item" and "By area"). I kept the plain-text layout of the template's code block.
- I wrote "By item:" and "By area:" at the start of each line rather than nesting them under one heading.
- I wrote "items not priced: 0" for Finishing; the example leaves it out.
- In the Coverage section I wrote "line arithmetic differs" for Vendor C's S1 without a pointer to the Arithmetic section; the example adds "(see Arithmetic)".

**Ambiguities where I had to choose.**
- The template does not say how to display dates and amounts, so the output varies in form from run to run.
- Question 6 needs two fixed sentences on one item (quantity differs, plus the assumption sentence). The template says "combining every finding on that item" but not in what order or how to join them. I put the quantity sentence first and the assumption sentence after it, as the example does.
- The "assumed, no line" question already quotes the assumption. The template does not say outright that the separate "any assumption" sentence is not used a second time on that item. I read it as applying only to an assumption on an item that has a line. Vendor B's C1 is such a case; Vendor A's C3 is not.
- Whether the "Priced by one vendor only" list follows scope order is not stated. I used scope order.
- The "By area" line for a single-bid area ("Only one bid") does not say whether "items not priced" is still shown.
- The rule "Add the amounts as written" and the status "covered" apply to a line whose amount fails its arithmetic check. The template says the finding is "noted beside its status", but not what wording to use.

**Facts not in the inputs.** None found in either output. The only figures not copied from the inputs are computed from them: the line totals, the differences, the counts and the 4 × 650 working. The example's wording of dates is a rewording of the input dates.

**Defects.** None that changed the result. The one thing a reader might trip on is the presentation gap above: the template's output block and the example's rendering differ in layout, and the template does not say which governs.

**Not tested.** This was one run of one example with one model. The ten acceptance tests in the template were not run, including the stop conditions (header mismatch, two currencies) and the refusals.

## Note added after the trial, 2026-12-01

After this run the example was edited in three small ways: "(see Arithmetic)" was removed from the S1 coverage line; the Finishing "By area" line now reads "(items not priced: 0)"; and the Sound "By area" item list is now a comma list ("S3, S4"). The fenced instruction block in the template also gained the fixed question sentences, copied from procedure step 10. These edits were not run again. The recorded output and observations above are unchanged.
