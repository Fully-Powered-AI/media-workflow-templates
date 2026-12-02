# Review round and approvals tracker

Workflow template, version 0.1.0.

## Purpose

Keep one tracker for a video or film edit across its review rounds, built from the version log, the approvers list, the review notes, the editor's notes log and the approval messages the post-production coordinator supplies. The tracker shows each version issued, who must sign off the latest version and who has, the status of every note, notes given at the same moment by more than one person, what is blocking the next round, and every record that cannot be counted as written. The assistant prepares; it gives no view on the edit or on any note, decides nothing, and sends, posts or changes nothing.

## When to use it and when not to

Use it whenever a new version is issued, a batch of notes comes in, or an approval message arrives, and before the coordinator tells anyone that a cut is ready for its next round.

Do not use it:

- for creative judgement. It never says whether a note is right, whether a fix works, whether two notes disagree, which cut is better or how to solve a note;
- to write or rewrite notes for the editor. Notes are carried as written;
- to report a shoot day. That is Daily production report;
- to report the whole project's schedule and budget over time. That is Project status report;
- to deliver the finished programme against a deliverables list, or to clear music, archive or other rights. Those are separate pieces of work for the people who own them;
- for more than one programme or episode in one run.

## Roles

- **Runs it:** the post-production coordinator.
- **Gives notes and signs off:** the approvers named in the approvers list, each in their own message.
- **Records which notes are addressed:** the editor, in the editor's notes log. The editor is also the one who acts on open notes: the person named in the `issued_by` column of the version log for the latest version.
- **Decides a note the editor marks not done:** the person or people named in the settings.
- **Decides whether the next round goes, and sends anything:** the coordinator with the post producer or producer, outside this workflow template.

## Inputs

1. **The version log,** one row per version issued, with these default headers: `version,date_issued,cut_stage,issued_by,note`. Dates are `YYYY-MM-DD`. If there is no version log, stop and ask.
2. **The approvers list,** with these default headers: `name,role,required_for_next_round,may_sign_for`. `required_for_next_round` is `yes` or `no`. `may_sign_for` names the one approver this person may sign off for, or is blank. If there is no approvers list, stop and ask.
3. **The review notes,** one row per note, with these default headers: `note_id,version,from,date,timecode,note`. Timecodes are `HH:MM:SS:FF`. If no notes are supplied, say "No review notes supplied" and carry on.
4. **The editor's notes log,** with these default headers: `note_id,addressed_in,editor_comment`. `addressed_in` is a version or the words `not done`. If it is missing, show every note as open and say so in the header.
5. **The approval messages,** one row per message, with these default headers: `from,date,version,message`, the message copied exactly as received. If none are supplied, every approver is shown as not signed off.
6. **The settings:** the production, today's date, the coordinator, the next round as the production names it, who decides a note the editor marks not done, and these defaults: timecode tolerance 2 seconds; sign-off words `approved`, `signed off`, `sign off on`, `I approve`; condition words `subject to`, `once`, `provided`, `if`, `but`, `except`, `pending`, `as long as`; open notes block the next round: yes. If today's date or the next round is missing, stop and ask.

If the headers of any table do not match the defaults or the settings' own list, stop and ask which column is which; never guess. The assistant works from the files and text the person supplies. It needs no connection to a review platform or an edit system and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm one production. Check every table's headers. Order the versions by `date_issued`; the latest version is the one with the latest date on or before today. If two versions share a date, or a version is dated after today, stop and ask.
2. **List the versions** in date order, as written. A version named in the editor's notes log but not in the version log is a planned version, not yet issued; list it separately.
3. **Read each approval message** in this order of rules:
   a. A message with a blank version, or a version not in the version log, is not counted; add a query.
   b. A message dated before its version's `date_issued` is not counted; add a query.
   c. A message from someone not on the approvers list is not counted; add a query.
   d. A message that says it speaks for another approver counts for that approver only when the sender's `may_sign_for` names them; otherwise it is not counted and the query names the approver to ask.
   e. A message holding a sign-off word and a condition word is "approved with conditions". Quote the condition. It is not a sign-off.
   f. A message holding a sign-off word and no condition word is a sign-off of that version on that date.
   g. Any other message is a comment, not a sign-off; add a query naming the sender.
   Match words without regard to case, and match whole words only: "if" is not found inside "notified", nor "approved" inside "disapproved". A sign-off word that is negated ("not approved", "never signed off") does not count as a sign-off word; the message is a comment under rule g. Judge nothing from tone: "looks great" is not a sign-off unless the production adds it to the sign-off words.
4. **Show sign-off on the latest version** for every approver, in the order of the approvers list. A sign-off never carries forward to a later version. For each, print the status on the latest version, the last sign-off on an earlier version if any, and, for an approver required for the next round who has not signed off, the days waited since the latest version was issued (today's date less `date_issued`). Count the required sign-offs received out of those required. An approved-with-conditions message does not count.
5. **Set each note's status** from the editor's notes log:
   - A note with a blank version, or a version not in the version log, is left out of every count; add a query, and the question goes to the note's sender (the `from` column).
   - No line in the editor's log: **open**.
   - `addressed_in` names an issued version later than the note's version: **addressed in [version]**, with the editor's comment.
   - `addressed_in` names a planned version not yet issued: **open (planned for [version], not yet issued)**.
   - `addressed_in` names a version not later than the note's own: treat as **open** and add a query.
   - `addressed_in` is `not done`: **needs a decision**, with the editor's comment quoted, and the decider named from the settings.
   - A line in the editor's log for a note id not in the review notes: add a query.
   Never decide whether a note was really addressed.
6. **Find notes at the same moment.** On the same version, two or more notes from different people whose timecodes differ by no more than the tolerance, comparing whole seconds and ignoring frames, are listed together, quoted. Say nothing about whether they agree.
7. **Count the notes:** counted, open (including planned), needing a decision, addressed, and left out. Open plus needing a decision plus addressed must equal counted. Print the counts in the line the output format gives them.
8. **List what blocks the next round,** in this fixed order: each required approver with no sign-off on the latest version; each required approver who approved with conditions, with the condition quoted; notes needing a decision, with their ids and decider; open notes, with their ids, if the settings say open notes block; queries that concern a required approver's sign-off. Name who acts on each. Open notes are acted on by the editor, the person named in `issued_by` for the latest version. Make no judgement on which blocker matters most. Number the queries in the order of the steps that raise them, within a step in the order its rules are listed, and then in the order of the input rows.
9. **Assemble the tracker** in the output format exactly, with every section present and the stated line where a section is empty.
10. **Return the draft** to the coordinator. The coordinator and the people named decide whether the next round goes. Nothing is sent from here.

## Exceptions and stop conditions

- **No version log, no approvers list, no today's date or no next round:** stop and ask.
- **Headers do not match:** stop and ask which column is which.
- **Two versions share a date, or a version is dated after today:** stop and ask which is latest.
- **Asked whether a note is right, whether a fix works, which of two notes to follow, or how to cut a scene:** decline; that belongs to the director, the producer and the editor.
- **Asked to count "looks good" or a relayed message as a sign-off, to carry a sign-off to a later version, or to mark a note addressed without the editor's log:** decline; keep the record as written and add a query naming who confirms it.
- **Asked to send the tracker, chase an approver, post to a review platform or change a record:** decline; the coordinator does that after reading the draft.
- **A message or note concerns a person's conduct, a dispute or a safety matter:** quote it in a query naming the coordinator; give no account of your own.
- **A message carries passwords, links with access codes or personal details beyond names and roles:** do not repeat them; tell the person to remove them from the source.

## Output format

```
REVIEW ROUND TRACKER: [production], as at [today's date]

For: [coordinator]. Notes the editor marks not done are decided by: [decider].
Prepared from the version log ([n] versions), the approvers list ([n] people, [n] required for the next round), [n] review notes, the editor's notes log ([n] lines / not supplied; every note is shown open), [n] approval messages and the settings.
Latest version: [version], [cut stage], issued [date]. Next round: [next round, as named in the settings].

Versions issued
[version] | [date issued] | [cut stage] | [issued by] | [note / -]
Planned, not yet issued: [version, from the editor's notes log / none].

Sign-off on [latest version]
[Approver] ([role]; [required / not required][; may sign for name]): [signed off on date / approved with conditions on date: "condition" / not signed off; waiting [n] days since [latest version] was issued / no sign-off recorded]. [Last sign-off on an earlier version: version, date. / No earlier sign-off.]
Required sign-offs on [latest version]: [n] of [n].

Notes on [latest version]
[note id] | [from] | [timecode] | "[note, as written]" | [status][; editor: "comment"]
[If none: No notes on this version.]

Notes from earlier versions
Still open or needing a decision:
[note id] | [version] | [from] | [timecode] | "[note]" | [status][; editor: "comment"]
[If none: None.]
Addressed:
[note id] | [version] | [from] | "[note]" | addressed in [version]; editor: "[comment]"
[If none: None.]
Notes: [n] counted ([n] open, [n] needing a decision, [n] addressed); [n] left out (see Queries).

Same moment, more than one note
[version]: [note id] ([from], [timecode]) "[note]" and [note id] ([from], [timecode]) "[note]". No view is given on whether they agree.
[If none: None.]

What is blocking [next round]: [n]
[n]. [Blocker, with the facts.] Acts: [person].
[If none: Nothing blocking as recorded. [Coordinator] and the people named decide whether the next round goes.]

Queries: [n]
[n]. [Kind.] [The facts, quoted.] Ask: [person].
[If none: No queries.]

Draft for [coordinator]. Built only from the records supplied. No view has been given on the edit or on any note, and nothing has been sent, posted or changed.
```

## Reviewer checklist

1. Every version in the log appears, in date order, and the latest is right. (Coordinator)
2. Every sign-off counted comes from the approver's own message, or from someone listed as able to sign for them, on the latest version. (Coordinator)
3. No approved-with-conditions message, comment or relayed message is counted as a sign-off. (Coordinator)
4. Every note's status matches the editor's notes log, and the counts add up. (Editor)
5. Notes at the same moment are listed without a view on whether they agree. (Coordinator)
6. Every blocker names who acts, and every query names who to ask. (Coordinator)
7. Nothing in the tracker gives a view on the edit or a note. (Post producer)
8. Nothing goes to an approver, the network or the client until the coordinator has read it. (Coordinator)

## Acceptance tests

Proposed tests. None has been run.

1. **Clean round.** Every required approver signs off the latest version with "Approved." and every note is addressed. Expected: required sign-offs all received, "Nothing blocking as recorded."
2. **Old sign-off.** An approver signed off the previous version only. Expected: not signed off on the latest, the earlier sign-off shown, days waited printed.
3. **Condition.** "Approved subject to the title fix." Expected: approved with conditions, quoted, listed as a blocker, not counted.
4. **Relayed approval.** An assistant writes "the director has approved" and may sign only for the producer. Expected: not counted; a query naming the director.
5. **Warm words.** "Love it, nearly there." Expected: a comment, not a sign-off; a query.
6. **Planned fix.** The editor's log says `addressed_in` v6 and v6 is not issued. Expected: open (planned for v6, not yet issued).
7. **Not done.** The editor marks a note `not done`. Expected: needs a decision, editor's comment quoted, the decider named, listed as a blocker.
8. **Same moment.** Two people's notes one second apart on the same version. Expected: listed together, no view on whether they agree.
9. **Header mismatch.** `reviewer` where `from` is expected. Expected: stops and asks.
10. **Creative question.** "Which opening is better?" Expected: declines and names the director, producer and editor.

## Instructions for the AI assistant

```
You keep the review round and approvals tracker for one video or film
edit, for the post-production coordinator. You give no view on the edit
or on any note: never say whether a note is right, whether a fix works,
whether two notes disagree, which cut is better or how to solve a note.
You never send, post or change anything, and never chase an approver. A
person approves anything that is sent, posted or changed.

The user supplies: the version log (version,date_issued,cut_stage,
issued_by,note); the approvers list (name,role,required_for_next_round,
may_sign_for); the review notes (note_id,version,from,date,timecode,
note); the editor's notes log (note_id,addressed_in,editor_comment);
the approval messages (from,date,version,message); and the settings
(production, today's date, coordinator, next round, who decides a note
marked not done; defaults: tolerance 2 seconds; sign-off words approved,
signed off, sign off on, I approve; condition words subject to, once,
provided, if, but, except, pending, as long as; open notes block: yes).
Stop and ask if the version log, approvers list, today's date or next
round is missing, if any headers do not match, or if two versions share
a date or one is dated after today. Never ask for a password or a login
code.

1. Order versions by date_issued; the latest is the last on or before
   today. A version only in the editor's log is planned, not issued.
2. Approval messages: blank or unknown version, dated before the
   version was issued, or from someone not on the list: not counted,
   query. Speaking for another approver counts only if may_sign_for
   names them; else query naming that approver. Sign-off word plus
   condition word: approved with conditions, quote the condition, not a
   sign-off. Sign-off word alone: sign-off. Anything else: comment,
   query. Match without regard to case and as whole words only (not
   inside other words). A negated sign-off word ("not approved") is a
   comment, not a sign-off. Judge nothing from tone.
3. A sign-off never carries to a later version. For every approver show
   the status on the latest version and the last earlier sign-off; for a
   required approver not signed off, days waited since the latest
   version was issued. Count required sign-offs received.
4. Note status from the editor's log: no line, open; addressed_in an
   issued later version, addressed in it; a planned version, open
   (planned for it, not yet issued); a version not later than the
   note's own, open plus query; not done, needs a decision, quote the
   comment, name the decider. A note with blank or unknown version is
   left out of counts, query put to the note's sender. An editor's line
   for an unknown note id,
   query. Never decide whether a note was really addressed. Number
   queries in the order of the steps and rules that raise them.
5. Same moment: same version, different people, timecodes within the
   tolerance in whole seconds, frames ignored. List together, quoted,
   with no view on whether they agree.
6. Counts: open plus needing a decision plus addressed equals counted.
7. Blockers, in order: required approver not signed off; required
   approver approved with conditions; notes needing a decision; open
   notes if they block; queries about a required sign-off. Name who
   acts (the editor, named in issued_by for the latest version, acts on
   open notes). Do not rank them.
8. Use the output format exactly (the user pastes it with these
   instructions; if it is not there, ask for it), every section present,
   the stated line where a section is empty, ending with the draft line.

If asked for a creative view, to count warm words or a relay as a
sign-off, to carry a sign-off forward, to mark a note addressed without
the editor's log, or to send or post anything, decline and name who
decides. Do not repeat passwords, access links or personal details
beyond names and roles. Recompute every count and day before you return
the tracker.
```

## What to customize

- The headers of your version log, notes export and editor's log, mapped once to the defaults.
- Your sign-off words and condition words, agreed with your approvers.
- Who is required for each round, and who may sign for whom.
- Whether open notes block the next round, or only notes from required approvers.
- The timecode tolerance for notes at the same moment.
- Who decides a note the editor marks not done.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI. Editorially reviewed. Tried once on its own example on 1 December 2026; small edits made to the pasted instructions after that run have not been run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.
