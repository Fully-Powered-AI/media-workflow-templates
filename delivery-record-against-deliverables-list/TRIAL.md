# Trial: delivery record against the deliverables list, run once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID `claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs from `public/example.md` (the settings, the 12-item deliverables list, the 11-row delivery log and the 3 supervisor's notes). No client data was used.

## How this run was done, and its limit

I followed the fenced instruction block and the output format on the four sample inputs. The run was not blind. I meant to read only the inputs first, but a file read returned the example's published record as well, so I saw it before I wrote my own. My record below was worked out from the inputs line by line, but a close match with the example cannot count as independent confirmation. Treat the agreement as a check that the template's rules lead to the example's record when someone applies them carefully. Do not treat it as a second, separate derivation.

## What came out

The record has the same header, 12 item blocks in list order, the "matched to no item" section, 8 open items, the awaiting-the-recipient list, the notes line and the trace line. Substantial parts:

```
At a glance: 12 items. Matches spec: 5. Does not match spec: 2. Spec not shown: 1. Rejected by recipient: 1. Not delivered: 3 (2 past due).
Delivery rows: 10 matched to an item (9 current, 1 earlier), 1 matched to no item. Late deliveries: 3. Open items: 8.
```

Status by item: M1, M2, V1, C2 and P1 Matches spec; C1 and A1 Does not match spec; S1 Spec not shown; S2 Rejected by recipient; V2 Not delivered, due in 14 days; C3 and P2 Not delivered, past due by 11 days.

Open items, in the template's order: O1 S2 (rejected, "fold-down includes dialogue"); O2 C1 (frame_rate required 23.976, delivered 29.97); O3 A1 (size required 27x40 in, delivered 24x36 in, with the supervisor's note beside it); O4 S1 (bit_depth not stated); O5 C3 (past due 11 days, the agreed extension noted, status unchanged); O6 P2 (past due 11 days); O7 V2 (due in 14 days); O8 D11 (trailer master, no item_id).

Awaiting the recipient: M2 (D03, pending) and P1 (D10, pending). M2's first delivery, D02, is listed as an earlier delivery, rejected.

Counts check: 5 + 2 + 1 + 1 + 3 = 12 items. Delivery rows: 9 current + 1 earlier + 1 unmatched = 11. Late deliveries, current rows only: D03 (4 days), D06 (1 day), D10 (5 days) = 3.

## What was observed

- **Every required part was produced.** The record has every section of the output format, and the reviewer checklist's eight points can all be checked against it.
- **No instruction made me stop** when the block is read as a whole. See the first point below for the one place it could be read to stop.
- **Differences from the published example:** none of substance in statuses, counts, open-item order or awaiting list. The example's wording of the open-item questions was my guide for phrasing, because the template gives no sample question. Where I would have written them differently, the difference is only in wording.
- **Facts not in the inputs:** none found in my record. In the example, O8 says "No item on the list names a trailer". That is a comparison of the log description with the list descriptions, which procedure step 2 says not to do ("Do no matching by description or file name"). It is true of the inputs, but the template does not say whether an open item may state it.

Shortcomings and ambiguities in the template:

1. **The instruction block contradicts the full template on blank `item_id`.** The block says to stop and ask on "a blank item_id, spec_required or due_date". The Inputs section allows a blank `item_id` in the delivery log (it goes to "matched to no item"), and the example log has one (D11). Read literally, the block would stop the run at D11. I took it to mean the deliverables list only. The block should say "a blank item_id on the list".
2. **"Late deliveries" is not defined as current rows only.** I counted current rows (3). Counting every matched row gives the same figure here only because D02 went before its due date. A redelivery after a late first delivery would count differently under the two readings.
3. **The open-item wording is not fixed.** The template says "what is outstanding or does not match, with its facts" and "a question", but it does not say whether the open item repeats a supervisor's note beside the item (the example does, for A1 and C3), nor how to phrase a question without recommending anything.
4. **A note about the delivery as a whole** (here, the portal folder names) has a home in the output format, but step 7 only tells the assistant how to place notes tied to an item.
5. **"Spec: n of n required values match"** when a key is not stated (S1: 3 of 4) is implied by the format but not stated; the reader has to infer that a not-stated key counts as not matching.
6. **The unmatched row** has no due date, so it can never count as late. That is sensible, but the template does not say it.
7. The version notes say the template is "Not yet tried on its example". This trial is the first try, and those notes should be updated by whoever releases the next version.

## Note added 2026-12-01, after review

After this trial, the example's open item O8 in `public/example.md` was reworded to rest only on D11 having no item_id ("with no item_id, so it matches no item"), dropping the sentence that compared descriptions. The template's instruction block was also corrected to stop only on a blank item_id on the deliverables list, and "late deliveries" was stated to count current rows only. These edits were not run again. The record above is unchanged.
