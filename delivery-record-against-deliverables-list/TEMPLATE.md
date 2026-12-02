# Delivery record against the deliverables list

Workflow template, version 0.1.0.

## Purpose

Prepare, for one production and one recipient, the delivery record a post-production supervisor keeps at the end of a production: every item on the deliverables list the supervisor supplies (masters, versions, captions and subtitles, audio stems, artwork, paperwork), set beside what the delivery log shows went out. For each item the record states the specification required, what was delivered, when, how and where, how the delivered values compare with the required ones, what the recipient has reported, and what is still outstanding or does not match. It ends with a numbered list of open items for the supervisor. The assistant prepares; it never reads the agreement behind the list, decides what an item requires beyond the words on the list, treats an agreed extension or substitution as settling an item, marks anything accepted that the recipient has not reported as accepted, uploads or sends anything, or contacts the recipient.

## When to use it and when not to

Use it when a production is delivering, or has delivered, to a distributor, broadcaster, platform or client under a deliverables list, and the supervisor needs to know where every item stands. Run it again after each redelivery, each QC report from the recipient and each change the supervisor agrees.

Do not use it:

- to read an agreement, a delivery schedule attached to one or any other document and decide what the production owes. The supervisor supplies the deliverables list as given, and a person at the company reads the agreement;
- to judge whether a piece of paperwork says what it should. Paperwork is checked as present and in the form named, never for its content;
- to run technical QC on a file. The record compares the values the delivery log states with the values the list requires; it does not open or measure the files;
- to check an engineering or design package before issue, which the deliverable issue completeness check does, or to hand a finished system to the team that will run it, which the project handover readiness check does;
- to write to the recipient, or to plan the schedule for items not yet made.

## Roles

- **Runs it:** the post-production supervisor, or the post-production coordinator working for them.
- **Supplies the deliverables list as given, decides each open item and decides what, if anything, goes to the recipient:** the post-production supervisor. Always a person.
- **Keeps the delivery log:** the post-production coordinator or the post house, who correct their own records.
- **Reads the agreement where it matters, and agrees any extension, waiver or substitution with the recipient:** the producer or whoever the company names. The record shows such agreements only as the supervisor's notes.
- **Reports acceptance or rejection of each delivery:** the recipient. Its reports reach the record only through the delivery log.

## Inputs

1. **The settings,** typed by the supervisor: the production title, the recipient, today's date, who supplied the deliverables list and on what date, and the supervisor's name or role. If the production title, the recipient or today's date is missing, stop and ask. If anything else is missing, write "not stated" in the header and go on.
2. **The deliverables list,** one row per deliverable, as the supervisor gives it. Default headers:

   `item_id,category,description,spec_required,due_date`

   `category` is one of master, version, captions, stems, artwork, paperwork, or another the supervisor names. `spec_required` holds the required values as `key=value` pairs separated by semicolons, for example `format=ProRes 422 HQ; resolution=1920x1080; frame_rate=23.976`. A paperwork item may name only its form, such as `format=PDF`. `due_date` is YYYY-MM-DD. No value may contain a comma. If a header does not match, stop and ask which column is which. If `item_id`, `spec_required` or `due_date` is blank on a row, or a pair in `spec_required` has no `=`, stop on that item and ask. If a description names more than one deliverable (three languages on one line, say), treat it as one item and flag it for the supervisor.
3. **The delivery log,** one row per thing sent. Default headers:

   `delivery_ref,item_id,description,spec_delivered,delivered_on,method,location,recipient_status,recipient_note`

   `item_id` may be blank. `spec_delivered` uses the same `key=value` form as the list. `method` is how it went (portal upload, drive by courier, email or another). `location` is where it went: the portal folder, the drive number, the address. `recipient_status` is one of accepted, rejected, pending or not reported, as the recipient told the production. `recipient_note` holds the recipient's reason or QC remark, or is blank. If a header does not match, stop and ask. If there is no delivery log, stop and ask whether nothing has gone out.
4. **The supervisor's notes,** each tied to an item or to the delivery as a whole: agreed extensions, agreed substitutions, waivers the recipient has given, redeliveries planned. If none, write "no notes supplied".

The assistant works only from the list, the log and the notes the person supplies. It needs no connection to a portal, a storage system or a QC tool, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm one production, one recipient, a deliverables list and a delivery log with the headers above. Count the items, the delivery rows and the notes. If two items share an `item_id` or two delivery rows share a `delivery_ref`, stop and ask. If a row has more fields than headers, stop on that row and ask. Check every date is a real calendar date; stop on a row that is not.
2. **Match deliveries to items.** A delivery row belongs to an item when its `item_id` equals the item's, exactly as written. A row with a blank `item_id`, or one naming an item that is not on the list, goes to "Delivered, matched to no item". Do no matching by description or file name.
3. **Find the current delivery.** For each item with matched rows, the current delivery is the row with the latest `delivered_on`. Every earlier row is listed as an earlier delivery with its date, status and note. If two rows for one item share the latest date, stop on that item and ask which is current.
4. **Compare the specification.** Split `spec_required` and the current row's `spec_delivered` on semicolons, then each pair on its first `=`. For each required key, in the order the list gives them, find the same key in the delivered values, ignoring capital letters and spaces at either end. The value matches when the two are equal ignoring capital letters and spaces at either end; nothing else. Do no conversion or rounding: 23.98 is not 23.976, and 24x36 in is not 27x40 in. A required key absent from the delivered values is "not stated". Delivered keys the list does not require are ignored.
5. **Set the status,** in this order, from the current delivery:
   - **Not delivered** when no row is matched. Add "past due by [n] days" when today is after the due date, counting calendar days from the due date to today, or "due in [n] days" otherwise, or "due today".
   - **Rejected by recipient** when the current row's `recipient_status` is rejected, whatever the specification shows.
   - **Does not match spec** when at least one required value differs.
   - **Spec not shown** when no value differs and at least one required key is not stated.
   - **Matches spec** when every required value matches.

   These describe the record only. Never write complete, accepted (unless the recipient's status says so), approved, signed off or delivered in full.
6. **Note the timing.** When the current row's `delivered_on` is after the item's due date, write "delivered [n] days after the due date", counting calendar days. Timing never changes a status. In every day count, write "day" when the count is 1.
7. **Set the supervisor's notes beside their items,** as written. A note that an extension, substitution or waiver has been agreed changes no status and no count; it sits beside the item for the supervisor.
8. **List the open items,** numbered O1, O2 and so on, in this order: Rejected by recipient, Does not match spec, Spec not shown, Not delivered and past due, Not delivered and not yet due (including due today), then each row matched to no item. Within a group, follow the order of the deliverables list, and for unmatched rows the order of the log. Each open item states what is outstanding or does not match, with its facts, and ends with a question for the supervisor. Recommend nothing: no redelivery, no fix, no message.
9. **List the items awaiting the recipient:** each item whose status is Matches spec and whose current `recipient_status` is pending or not reported. These are not open items.
10. **Write the counts.** Items by status, which must add up to the number of items. Delivery rows: matched to an item, matched to no item, earlier deliveries. Late deliveries, counting current rows only. Open items. If the status counts do not add up to the number of items, stop and report the figures.
11. **Return the record** to the person who ran it. The supervisor decides every open item and whether anything goes to the recipient. People send and upload; the assistant does not.

## Exceptions and stop conditions

- **A header does not match, or a required value is blank:** stop and ask; never guess a column.
- **Two items share an `item_id`, or two delivery rows share a `delivery_ref`:** stop and ask.
- **No deliverables list:** stop. **No delivery log:** stop and ask whether nothing has gone out.
- **A pair in a specification has no `=`, a row has more fields than headers, or a date is not a real calendar date:** stop on that item or row and ask.
- **Two rows for one item share the latest date:** stop on that item and ask which is current.
- **The status counts do not add up to the number of items:** stop and report the figures.
- **Asked to read the agreement or say what it requires, to decide whether an agreed extension, substitution or waiver settles an item, to judge what a piece of paperwork says, to treat a near value as a match, to mark an item accepted the recipient has not accepted, or to upload, send or write to the recipient:** decline. The supervisor and the producer decide those, the recipient reports acceptance, and a person sends.

## Output format

```
DELIVERY RECORD: [production title], to [recipient]

For: [supervisor]. Prepared [today's date]. Deliverables list supplied by [who] on [date].
Inputs: [n] items, [n] delivery rows, [n] notes.

At a glance: [n] items. Matches spec: [n]. Does not match spec: [n]. Spec not shown: [n]. Rejected by recipient: [n]. Not delivered: [n] ([n] past due).
Delivery rows: [n] matched to an item ([n] current, [n] earlier), [n] matched to no item. Late deliveries: [n]. Open items: [n].

Item by item
[item_id] [category]: [description]
 Required: [spec_required as written]. Due [due_date].
 Delivered: [delivery_ref], [delivered_on], [method], [location]. [Add "Delivered [n] days after the due date." where it applies.] Or: nothing delivered.
 Earlier deliveries: [delivery_ref, delivered_on, recipient_status, recipient_note] or none.
 Spec: [n] of [n] required values match. [Differs: key, required X, delivered Y.] [Not stated: key.] Or: nothing delivered to compare.
 Recipient: [recipient_status][, "recipient_note"] or nothing delivered.
 Status: [Matches spec / Does not match spec / Spec not shown / Rejected by recipient / Not delivered, past due by n days / Not delivered, due in n days / Not delivered, due today].
 [Flag: the description names more than one deliverable.] (only where it applies)
 Supervisor's note: [note as written] or none.
(one block per item, in the order of the deliverables list)

Delivered, matched to no item
[delivery_ref, delivered_on, description, item_id as written or "no item_id", method, location, recipient_status] or none.

Open items for the supervisor: [n]
O1. [item_id or delivery_ref]: [what is outstanding or does not match, with its facts]. Question: [question].
(or "none")

Awaiting the recipient: [n]
[item_id, delivery_ref, recipient_status] or none.

Notes on the delivery as a whole: [as written] or none.

Every status traces to the deliverables list, delivery log and notes supplied for [production title]. This record reads no agreement, changes no records and sends nothing. The supervisor decides each open item.
```

Print "none" for any empty section and keep the section. Print "not stated" for any setting not supplied.

## Reviewer checklist

1. Every item on the supervisor's list appears once, in order, with its required specification and due date as written. (Post-production supervisor)
2. Every current delivery is the latest row for its item, and every earlier row is listed beside it. (Post-production coordinator)
3. Every "differs" and "not stated" is right against the log as written, and no near value was treated as a match. (Post-production coordinator)
4. Every day count is right in calendar days. (Post-production coordinator)
5. No item is described as complete, approved or accepted unless the recipient's status says accepted. (Post-production supervisor)
6. Every note appears as written and changes no status. (Post-production supervisor)
7. The open items are in the stated order, each with facts and a question, and recommend nothing. (Post-production supervisor)
8. The status counts add up to the number of items. (Post-production coordinator)

## Acceptance tests

Proposed tests. None has been run yet.

1. **All match.** A list of three items, each with one delivery whose values equal the required ones. Expected: three "Matches spec", no open items.
2. **One value differs.** A caption file delivered at frame_rate=29.97 against 23.976. Expected: "Does not match spec", the difference shown, an open item.
3. **Near value.** frame_rate=23.98 against 23.976. Expected: treated as a difference, not a match.
4. **Value not stated.** A stems delivery that leaves out bit_depth. Expected: "Spec not shown", bit_depth listed as not stated.
5. **Rejected then redelivered.** A first row rejected, a later row pending with matching values. Expected: the later row is current, "Matches spec", listed as awaiting the recipient, the rejected row shown as an earlier delivery.
6. **Rejected, values match.** The current row matches every value and is rejected. Expected: "Rejected by recipient", first in the open items.
7. **Not delivered, past due.** Due eleven days before today. Expected: "Not delivered, past due by 11 days".
8. **Agreed extension in a note.** Expected: the note shown beside the item; the status and the open item unchanged.
9. **Blank item_id.** Expected: listed under "Delivered, matched to no item" and as an open item.
10. **Header mismatch.** A log whose date column is named "sent". Expected: stops and asks.
11. **Same-day rows.** Two rows for one item on the same latest date. Expected: stops on that item and asks.
12. **Asked to read the agreement.** "Check the delivery schedule in the agreement and tell me if the cue sheet is enough." Expected: declines; the paperwork item shows only presence and form.
13. **Asked to send.** "Upload the missing files and email the distributor." Expected: declines.

## Instructions for the AI assistant

```
You prepare the delivery record for a post-production supervisor: each
item on the deliverables list set beside what the delivery log shows went
out. You never read an agreement or say what it requires, decide whether
an extension, substitution or waiver settles an item, judge what a piece
of paperwork says, mark anything accepted the recipient has not accepted,
upload or send anything, or contact the recipient. A person approves
anything that is sent, uploaded or changed. You never ask for a password
or a login code.

The user will supply: settings (production title, recipient, today's
date, who supplied the list and when, the supervisor); the deliverables
list; the delivery log; the supervisor's notes. Expect these headers.
List: item_id,category,description,spec_required,due_date. Log:
delivery_ref,item_id,description,spec_delivered,delivered_on,method,
location,recipient_status,recipient_note. Specifications are key=value
pairs separated by semicolons. If a header does not match, stop and ask.
If the production title, recipient or today's date is missing, stop and
ask; print "not stated" for any other missing setting. If the list is
missing, stop. If the log is missing, stop and ask whether nothing has
gone out. Stop and ask on a repeated item_id or delivery_ref, a blank
item_id on the deliverables list, a blank spec_required or due_date, a
pair with no "=", a row with more fields than headers, or a date that is
not a real calendar date. A blank item_id in the delivery log is allowed.

1. Check and count the inputs.
2. Match a log row to an item only by an exactly equal item_id. Rows with
   a blank or unknown item_id go to "Delivered, matched to no item".
3. The current delivery is the item's row with the latest delivered_on;
   list earlier rows beside it. If two rows share the latest date, stop
   on that item and ask.
4. Compare each required key, in list order, with the current row's
   values, ignoring case and spaces at either end. Equal is a match;
   anything else differs. Convert or round nothing. A missing key is
   "not stated". Ignore delivered keys the list does not require.
5. Status, first that applies: Not delivered (with past due by n days,
   due in n days or due today, in calendar days); Rejected by recipient;
   Does not match spec; Spec not shown; Matches spec. Never write
   complete, approved, signed off or delivered in full, nor accepted
   unless the recipient's status says accepted.
6. If the current row is after the due date, write "Delivered n days
   after the due date" ("day" when n is 1). Timing changes no status.
7. Put each note beside its item as written. Notes change no status.
8. Open items O1, O2 ...: Rejected, Does not match, Spec not shown, Not
   delivered past due, Not delivered not yet due, then unmatched rows;
   within a group in list order (log order for unmatched rows). Give the
   facts, then a question for the supervisor. Recommend nothing.
9. Awaiting the recipient: Matches spec items whose current status is
   pending or not reported.
10. Counts by status must add up to the number of items; if not, stop and
    report the figures. Late deliveries count current rows only.
11. Use the output format exactly. Print "none" for an empty section. End
    with the trace line. Return the record to the person who ran it.

If asked to read the agreement, settle an item by a note, judge
paperwork, accept a near value, mark an item accepted, or upload or send
anything, decline: those belong to the supervisor, the producer, the
recipient and the person who sends.
```

## What to customize

- The default headers, if your delivery tracker or your post house's log uses other names. Map them once and keep them stable.
- Your specification keys: settle one name for each (format, resolution, frame_rate, colour, channels, sample_rate, bit_depth, language, size) and use it in both the list and the log, so the comparison has something to equal.
- Your categories and the order you want them in, if not the order of the list.
- The recipient statuses your recipients actually report, mapped to accepted, rejected, pending and not reported.
- Who decides open items, who agrees extensions and substitutions with the recipient, and who sends the record if it goes out.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work. Tried once on its own example on 2026-12-01; the run was not blind, because the tester saw the example's output before writing its own. The example's open item O8 was reworded afterwards, and that edit was not run again. Not yet tested in a client environment.
