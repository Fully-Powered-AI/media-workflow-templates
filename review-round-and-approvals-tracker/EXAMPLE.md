# Review round and approvals tracker: an example

*Illustrative example with sample data.* The production, the people, the versions, the notes and the messages below are all illustrative and describe nothing that happened. The production is an illustrative one-hour documentary in its edit; people are named by their role and a letter. First come the inputs the post-production coordinator supplied, in full, then the tracker the workflow template returned.

## The inputs

### 1. The version log

```
version,date_issued,cut_stage,issued_by,note
v1,2026-03-02,Assembly,Editor A,First assembly
v2,2026-03-09,Rough cut,Editor A,
v3,2026-03-16,Fine cut,Editor A,Includes new ending
```

### 2. The approvers list

```
name,role,required_for_next_round,may_sign_for
Director A,Director,yes,
Producer B,Producer,yes,
Executive Producer C,Executive producer,yes,
Assistant D,Producer's assistant,no,Producer B
Commissioning Editor E,Commissioning editor,no,
```

### 3. The review notes

```
note_id,version,from,date,timecode,note
N1,v2,Director A,2026-03-10,00:02:10:00,Trim the opening interview by about ten seconds.
N2,v2,Producer B,2026-03-11,00:14:30:12,Check the spelling of the town name in the lower third.
N3,v3,Director A,2026-03-17,00:21:04:05,Hold the wide shot longer before the cut to the workshop.
N4,v3,Producer B,2026-03-18,00:21:05:20,Cut to the workshop sooner; the wide shot drags.
N5,v3,Producer B,2026-03-18,00:31:00:00,Archive caption at the top of part two needs the correct year.
N6,v3,Executive Producer C,2026-03-19,00:44:12:00,Music under the closing interview is too loud.
N7,,Commissioning Editor E,2026-03-19,00:50:00:00,Can the credits run faster?
```

### 4. The editor's notes log

```
note_id,addressed_in,editor_comment
N1,v3,Opening interview trimmed by 9 seconds.
N2,v2,Checked.
N3,not done,Waiting on a decision; see N4.
N5,v4,Year corrected in the project; will be in v4.
N8,v3,Removed the duplicate shot.
```

### 5. The approval messages

```
from,date,version,message
Director A,2026-03-10,v2,Approved. Happy for this to go to the fine cut.
Director A,2026-03-17,v3,Signed off on v3.
Producer B,2026-03-18,v3,Approved subject to the archive caption fix at the top of part two.
Assistant D,2026-03-18,v3,Executive Producer C has approved this cut.
Commissioning Editor E,2026-03-19,v3,Love the new ending. Nearly there.
```

### 6. The settings

```
Production: Documentary D
Today's date: 2026-03-20
Coordinator: Post-production coordinator
Next round: Picture lock review
A note the editor marks not done is decided by: Director A and Producer B
Timecode tolerance: 2 seconds (the default)
Sign-off words and condition words: the defaults
Open notes block the next round: yes (the default)
```

## The output

**REVIEW ROUND TRACKER: Documentary D, as at 2026-03-20**

- **For:** Post-production coordinator. Notes the editor marks not done are decided by: Director A and Producer B.
- **Prepared from** the version log (3 versions), the approvers list (5 people, 3 required for the next round), 7 review notes, the editor's notes log (5 lines), 5 approval messages and the settings.
- **Latest version:** v3, Fine cut, issued 2026-03-16. **Next round:** Picture lock review.

**Versions issued**

- v1 | 2026-03-02 | Assembly | Editor A | First assembly
- v2 | 2026-03-09 | Rough cut | Editor A | -
- v3 | 2026-03-16 | Fine cut | Editor A | Includes new ending
- Planned, not yet issued: v4, from the editor's notes log.

**Sign-off on v3**

- **Director A** (Director; required): signed off on 2026-03-17. Last sign-off on an earlier version: v2, 2026-03-10.
- **Producer B** (Producer; required): approved with conditions on 2026-03-18: "subject to the archive caption fix at the top of part two". No earlier sign-off.
- **Executive Producer C** (Executive producer; required): not signed off; waiting 4 days since v3 was issued. No earlier sign-off.
- **Assistant D** (Producer's assistant; not required; may sign for Producer B): no sign-off recorded. No earlier sign-off.
- **Commissioning Editor E** (Commissioning editor; not required): no sign-off recorded. No earlier sign-off.
- **Required sign-offs on v3:** 1 of 3.

**Notes on v3**

- N3 | Director A | 00:21:04:05 | "Hold the wide shot longer before the cut to the workshop." | needs a decision; editor: "Waiting on a decision; see N4."
- N4 | Producer B | 00:21:05:20 | "Cut to the workshop sooner; the wide shot drags." | open
- N5 | Producer B | 00:31:00:00 | "Archive caption at the top of part two needs the correct year." | open (planned for v4, not yet issued); editor: "Year corrected in the project; will be in v4."
- N6 | Executive Producer C | 00:44:12:00 | "Music under the closing interview is too loud." | open

**Notes from earlier versions**

Still open or needing a decision:

- N2 | v2 | Producer B | 00:14:30:12 | "Check the spelling of the town name in the lower third." | open; editor: "Checked."

Addressed:

- N1 | v2 | Director A | "Trim the opening interview by about ten seconds." | addressed in v3; editor: "Opening interview trimmed by 9 seconds."

Notes: 6 counted (4 open, 1 needing a decision, 1 addressed); 1 left out (see Queries).

**Same moment, more than one note**

- v3: N3 (Director A, 00:21:04:05) "Hold the wide shot longer before the cut to the workshop." and N4 (Producer B, 00:21:05:20) "Cut to the workshop sooner; the wide shot drags." No view is given on whether they agree.

**What is blocking Picture lock review: 5**

1. Executive Producer C, required, has not signed off v3; waiting 4 days since v3 was issued on 2026-03-16. Acts: Executive Producer C.
2. Producer B, required, approved v3 with conditions: "subject to the archive caption fix at the top of part two". Acts: Producer B.
3. Note needing a decision: N3. Acts: Director A and Producer B.
4. Open notes: N2, N4, N5, N6. Acts: Editor A.
5. Query 1 concerns Executive Producer C's sign-off. Acts: Executive Producer C.

**Queries: 5**

1. **Relayed approval.** Assistant D wrote on 2026-03-18 about v3: "Executive Producer C has approved this cut." Assistant D may sign for Producer B only, so this is not counted. Ask: Executive Producer C.
2. **Comment, not a sign-off.** Commissioning Editor E wrote on 2026-03-19 about v3: "Love the new ending. Nearly there." It holds no sign-off word, so it is not counted as a sign-off. Ask: Commissioning Editor E.
3. **Note with no version.** N7 from Commissioning Editor E, 2026-03-19, 00:50:00:00: "Can the credits run faster?" Left out of every count. Ask: Commissioning Editor E.
4. **Addressed in a version not later than the note's own.** N2 was given on v2, and the editor's notes log records it as addressed in v2: "Checked." Shown as open. Ask: Editor A.
5. **Editor's line for an unknown note.** N8 is in the editor's notes log, addressed in v3: "Removed the duplicate shot." There is no N8 in the review notes. Ask: Editor A.

Draft for the Post-production coordinator. Built only from the records supplied. No view has been given on the edit or on any note, and nothing has been sent, posted or changed.
