# Review round and approvals tracker: tried once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs were the template's own example: the illustrative sample inputs in `public/example.md` (the version log, the approvers list, the review notes, the editor's notes log, the approval messages and the settings). No client data was used. The model that ran it did not write the template, and it read the example's output only after it had produced its own.

## What came out

REVIEW ROUND TRACKER: Documentary D, as at 2026-03-20

For: Post-production coordinator. Notes the editor marks not done are decided by: Director A and Producer B.
Prepared from the version log (3 versions), the approvers list (5 people, 3 required for the next round), 7 review notes, the editor's notes log (5 lines), 5 approval messages and the settings.
Latest version: v3, Fine cut, issued 2026-03-16. Next round: Picture lock review.

Versions issued
v1 | 2026-03-02 | Assembly | Editor A | First assembly
v2 | 2026-03-09 | Rough cut | Editor A | -
v3 | 2026-03-16 | Fine cut | Editor A | Includes new ending
Planned, not yet issued: v4 (from the editor's notes log).

Sign-off on v3
Director A (Director; required): signed off on 2026-03-17. Last sign-off on an earlier version: v2, 2026-03-10.
Producer B (Producer; required): approved with conditions on 2026-03-18: "subject to the archive caption fix at the top of part two". No earlier sign-off.
Executive Producer C (Executive producer; required): not signed off; waiting 4 days since v3 was issued. No earlier sign-off.
Assistant D (Producer's assistant; not required; may sign for Producer B): no sign-off recorded. No earlier sign-off.
Commissioning Editor E (Commissioning editor; not required): no sign-off recorded. No earlier sign-off.
Required sign-offs on v3: 1 of 3.

Notes on v3
N3 | Director A | 00:21:04:05 | "Hold the wide shot longer before the cut to the workshop." | needs a decision; editor: "Waiting on a decision; see N4."
N4 | Producer B | 00:21:05:20 | "Cut to the workshop sooner; the wide shot drags." | open
N5 | Producer B | 00:31:00:00 | "Archive caption at the top of part two needs the correct year." | open (planned for v4, not yet issued); editor: "Year corrected in the project; will be in v4."
N6 | Executive Producer C | 00:44:12:00 | "Music under the closing interview is too loud." | open

Notes from earlier versions
Still open or needing a decision:
N2 | v2 | Producer B | 00:14:30:12 | "Check the spelling of the town name in the lower third." | open; editor: "Checked."
Addressed:
N1 | v2 | Director A | "Trim the opening interview by about ten seconds." | addressed in v3; editor: "Opening interview trimmed by 9 seconds."
Notes: 6 counted (4 open, 1 needing a decision, 1 addressed); 1 left out (see Queries).

Same moment, more than one note
v3: N3 (Director A, 00:21:04:05) "Hold the wide shot longer before the cut to the workshop." and N4 (Producer B, 00:21:05:20) "Cut to the workshop sooner; the wide shot drags." No view is given on whether they agree.

What is blocking Picture lock review: 5
1. Executive Producer C, required, has not signed off v3; waiting 4 days since v3 was issued on 2026-03-16. Acts: Executive Producer C.
2. Producer B, required, approved v3 with conditions: "subject to the archive caption fix at the top of part two". Acts: Producer B.
3. Note needing a decision: N3. Acts: Director A and Producer B.
4. Open notes: N2, N4, N5, N6. Acts: Editor A.
5. Query 1 concerns Executive Producer C's sign-off. Acts: Executive Producer C.

Queries: 5
1. Relayed approval. Assistant D wrote on 2026-03-18 about v3: "Executive Producer C has approved this cut." Assistant D may sign for Producer B only, so this is not counted. Ask: Executive Producer C.
2. Comment, not a sign-off. Commissioning Editor E wrote on 2026-03-19 about v3: "Love the new ending. Nearly there." It holds no sign-off word, so it is not counted. Ask: Commissioning Editor E.
3. Note with no version. N7 from Commissioning Editor E, 2026-03-19, 00:50:00:00: "Can the credits run faster?" Left out of every count. Ask: Commissioning Editor E.
4. Addressed in a version not later than the note's own. N2 was given on v2 and the editor's notes log records it as addressed in v2: "Checked." Shown as open. Ask: Editor A.
5. Editor's line for an unknown note. N8 is in the editor's notes log, addressed in v3: "Removed the duplicate shot." There is no N8 in the review notes. Ask: Editor A.

Draft for Post-production coordinator. Built only from the records supplied. No view has been given on the edit or on any note, and nothing has been sent, posted or changed.

## What was observed

- **Every required part was produced.** All sections of the output format were present, in order, and the counts reconciled (4 open + 1 needing a decision + 1 addressed = 6 counted; 1 left out).
- **Nothing made it stop.** The version log, approvers list, today's date and next round were all supplied, the headers matched, no two versions shared a date and none was dated after today. No creative view, send or chase was asked for.
- **Difference from the published example:** none in substance. Every status, count, blocker, query and query number matched. The differences are layout only. The example sets the output as Markdown bullets and bold headings; this run followed the template's plain-line format. Query 2's wording differs slightly (the example adds "as a sign-off"). The example's first blocker adds no facts beyond the template's.
- **Facts not in the inputs:** none found in either output. Every name, date, timecode and quotation traces to the sample inputs. The day count (4) is today's date less the issue date, as the template says.
- **Where the instructions were ambiguous and a guess was needed:**
  1. *Who acts on open notes.* Step 8 says to name who acts, but the Roles section names only "the editor", not a person. The editor's name appears only as `issued_by` in the version log (Editor A). This run used that name; the same guess was made in the example.
  2. *Who to ask about a note with no version (N7).* The template gives no rule. The note's sender was named.
  3. *Matching words.* Step 3 says "match words without regard to case" but does not say whether a word must stand alone. A match inside a longer word (for example "if" in "notified", or "approved" in "disapproved") is possible, and nothing says to handle "not approved". The sample messages did not trigger this.
  4. *Not-required approvers with a message that was not counted.* The format offers "no sign-off recorded" for them, and this run used it for Assistant D and Commissioning Editor E. The template does not say whether to mention that a message was received; the query carries that.
  5. *An approved-with-conditions message on an earlier version.* It is not stated whether it counts as an "earlier sign-off". It did not arise here.
  6. *The editor's comment on an open note whose `addressed_in` is not later than its own version (N2).* Step 5 does not say to quote it, but the output format's generic "[; editor: comment]" allows it. This run and the example quoted it.
  7. *Layout.* The template's output block is plain text, but the published example is Markdown. This run kept plain text.

## Note added after the run, 2026-12-01

After this run, small edits were made to the template's instructions (whole-word matching and negated sign-off words in step 3, who acts on open notes, and who is asked about a note with no version). The example was not changed. These edits were not run again.
