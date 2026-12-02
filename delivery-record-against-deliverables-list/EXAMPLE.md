# Delivery record against the deliverables list: an example

*Illustrative example with sample data.* The production, the recipient, the post house, the files, the specifications and every date below are illustrative. Production A has finished a feature film, called Feature A here, and is delivering it to Distributor B. Post House C keeps the delivery log. The post-production supervisor runs the record and decides every open item. People are referred to by role.

The inputs come first, in full, so the workflow template can be run on them. The record follows.

## The inputs

### 1. Settings (typed by the post-production supervisor)

```
Production title: Feature A
Recipient: Distributor B
Today: 2026-12-01
Deliverables list supplied by: the post-production supervisor, on 2026-11-03
Supervisor: the post-production supervisor
```

### 2. The deliverables list (as the supervisor gives it)

```
item_id,category,description,spec_required,due_date
M1,master,UHD HDR feature master,format=IMF; resolution=3840x2160; frame_rate=23.976; colour=HDR10,2026-11-20
M2,master,HD SDR feature master,format=ProRes 422 HQ; resolution=1920x1080; frame_rate=23.976; colour=Rec.709,2026-11-20
V1,version,Textless elements,format=ProRes 422 HQ; resolution=1920x1080,2026-11-20
V2,version,Airline edit,format=ProRes 422 HQ; resolution=1920x1080; runtime=01:48:00,2026-12-15
C1,captions,English closed captions,format=SCC; frame_rate=23.976,2026-11-20
C2,captions,French subtitles,format=SRT; language=fr,2026-11-20
C3,captions,Spanish subtitles,format=SRT; language=es,2026-11-20
S1,stems,5.1 printmaster stems,channels=5.1; stems=DX/MX/FX; sample_rate=48kHz; bit_depth=24,2026-11-20
S2,stems,5.1 music and effects mix,format=WAV; channels=5.1; sample_rate=48kHz,2026-11-20
A1,artwork,Key art,format=PSD layered; size=27x40 in,2026-11-20
P1,paperwork,Music cue sheet,format=PDF,2026-11-20
P2,paperwork,Dialogue and continuity list,format=PDF,2026-11-20
```

### 3. The delivery log (kept by Post House C)

```
delivery_ref,item_id,description,spec_delivered,delivered_on,method,location,recipient_status,recipient_note
D01,M1,UHD HDR IMF package,format=IMF; resolution=3840x2160; frame_rate=23.976; colour=HDR10,2026-11-18,portal upload,Distributor B portal / Feature A / Masters,accepted,
D02,M2,HD SDR master,format=ProRes 422 HQ; resolution=1920x1080; frame_rate=23.976; colour=Rec.709,2026-11-18,portal upload,Distributor B portal / Feature A / Masters,rejected,audio drift in reel 4
D03,M2,HD SDR master redelivery,format=ProRes 422 HQ; resolution=1920x1080; frame_rate=23.976; colour=Rec.709,2026-11-24,portal upload,Distributor B portal / Feature A / Masters,pending,
D04,V1,Textless elements,format=ProRes 422 HQ; resolution=1920x1080,2026-11-19,portal upload,Distributor B portal / Feature A / Versions,accepted,
D05,C1,English closed captions,format=SCC; frame_rate=29.97,2026-11-19,portal upload,Distributor B portal / Feature A / Captions,not reported,
D06,C2,French subtitles,format=SRT; language=fr,2026-11-21,portal upload,Distributor B portal / Feature A / Captions,accepted,
D07,S1,5.1 printmaster stems,channels=5.1; stems=DX/MX/FX; sample_rate=48kHz,2026-11-20,drive by courier,Drive D-02 to Distributor B operations,pending,
D08,S2,5.1 M&E mix,format=WAV; channels=5.1; sample_rate=48kHz,2026-11-20,drive by courier,Drive D-02 to Distributor B operations,rejected,fold-down includes dialogue
D09,A1,Key art,format=PSD layered; size=24x36 in,2026-11-17,email,Distributor B marketing inbox,not reported,
D10,P1,Music cue sheet,format=PDF,2026-11-25,portal upload,Distributor B portal / Feature A / Paperwork,pending,
D11,,Trailer master,format=ProRes 422 HQ; resolution=1920x1080,2026-11-22,portal upload,Distributor B portal / Feature A / Marketing,not reported,
```

### 4. The supervisor's notes

```
C3: Distributor B agreed by email on 2026-11-19 to take the Spanish subtitles by 2026-12-05.
A1: Distributor B's marketing team asked for the 24x36 in version on 2026-11-10.
Delivery: Distributor B confirmed the portal folder names on 2026-11-12.
```

## The record

```
DELIVERY RECORD: Feature A, to Distributor B

For: the post-production supervisor. Prepared 2026-12-01. Deliverables list supplied by the post-production supervisor on 2026-11-03.
Inputs: 12 items, 11 delivery rows, 3 notes.

At a glance: 12 items. Matches spec: 5. Does not match spec: 2. Spec not shown: 1. Rejected by recipient: 1. Not delivered: 3 (2 past due).
Delivery rows: 10 matched to an item (9 current, 1 earlier), 1 matched to no item. Late deliveries: 3. Open items: 8.

Item by item
M1 master: UHD HDR feature master
 Required: format=IMF; resolution=3840x2160; frame_rate=23.976; colour=HDR10. Due 2026-11-20.
 Delivered: D01, 2026-11-18, portal upload, Distributor B portal / Feature A / Masters.
 Earlier deliveries: none.
 Spec: 4 of 4 required values match.
 Recipient: accepted.
 Status: Matches spec.
 Supervisor's note: none.

M2 master: HD SDR feature master
 Required: format=ProRes 422 HQ; resolution=1920x1080; frame_rate=23.976; colour=Rec.709. Due 2026-11-20.
 Delivered: D03, 2026-11-24, portal upload, Distributor B portal / Feature A / Masters. Delivered 4 days after the due date.
 Earlier deliveries: D02, 2026-11-18, rejected, "audio drift in reel 4".
 Spec: 4 of 4 required values match.
 Recipient: pending.
 Status: Matches spec.
 Supervisor's note: none.

V1 version: Textless elements
 Required: format=ProRes 422 HQ; resolution=1920x1080. Due 2026-11-20.
 Delivered: D04, 2026-11-19, portal upload, Distributor B portal / Feature A / Versions.
 Earlier deliveries: none.
 Spec: 2 of 2 required values match.
 Recipient: accepted.
 Status: Matches spec.
 Supervisor's note: none.

V2 version: Airline edit
 Required: format=ProRes 422 HQ; resolution=1920x1080; runtime=01:48:00. Due 2026-12-15.
 Delivered: nothing delivered.
 Earlier deliveries: none.
 Spec: nothing delivered to compare.
 Recipient: nothing delivered.
 Status: Not delivered, due in 14 days.
 Supervisor's note: none.

C1 captions: English closed captions
 Required: format=SCC; frame_rate=23.976. Due 2026-11-20.
 Delivered: D05, 2026-11-19, portal upload, Distributor B portal / Feature A / Captions.
 Earlier deliveries: none.
 Spec: 1 of 2 required values match. Differs: frame_rate, required 23.976, delivered 29.97.
 Recipient: not reported.
 Status: Does not match spec.
 Supervisor's note: none.

C2 captions: French subtitles
 Required: format=SRT; language=fr. Due 2026-11-20.
 Delivered: D06, 2026-11-21, portal upload, Distributor B portal / Feature A / Captions. Delivered 1 day after the due date.
 Earlier deliveries: none.
 Spec: 2 of 2 required values match.
 Recipient: accepted.
 Status: Matches spec.
 Supervisor's note: none.

C3 captions: Spanish subtitles
 Required: format=SRT; language=es. Due 2026-11-20.
 Delivered: nothing delivered.
 Earlier deliveries: none.
 Spec: nothing delivered to compare.
 Recipient: nothing delivered.
 Status: Not delivered, past due by 11 days.
 Supervisor's note: Distributor B agreed by email on 2026-11-19 to take the Spanish subtitles by 2026-12-05.

S1 stems: 5.1 printmaster stems
 Required: channels=5.1; stems=DX/MX/FX; sample_rate=48kHz; bit_depth=24. Due 2026-11-20.
 Delivered: D07, 2026-11-20, drive by courier, Drive D-02 to Distributor B operations.
 Earlier deliveries: none.
 Spec: 3 of 4 required values match. Not stated: bit_depth.
 Recipient: pending.
 Status: Spec not shown.
 Supervisor's note: none.

S2 stems: 5.1 music and effects mix
 Required: format=WAV; channels=5.1; sample_rate=48kHz. Due 2026-11-20.
 Delivered: D08, 2026-11-20, drive by courier, Drive D-02 to Distributor B operations.
 Earlier deliveries: none.
 Spec: 3 of 3 required values match.
 Recipient: rejected, "fold-down includes dialogue".
 Status: Rejected by recipient.
 Supervisor's note: none.

A1 artwork: Key art
 Required: format=PSD layered; size=27x40 in. Due 2026-11-20.
 Delivered: D09, 2026-11-17, email, Distributor B marketing inbox.
 Earlier deliveries: none.
 Spec: 1 of 2 required values match. Differs: size, required 27x40 in, delivered 24x36 in.
 Recipient: not reported.
 Status: Does not match spec.
 Supervisor's note: Distributor B's marketing team asked for the 24x36 in version on 2026-11-10.

P1 paperwork: Music cue sheet
 Required: format=PDF. Due 2026-11-20.
 Delivered: D10, 2026-11-25, portal upload, Distributor B portal / Feature A / Paperwork. Delivered 5 days after the due date.
 Earlier deliveries: none.
 Spec: 1 of 1 required values match.
 Recipient: pending.
 Status: Matches spec.
 Supervisor's note: none.

P2 paperwork: Dialogue and continuity list
 Required: format=PDF. Due 2026-11-20.
 Delivered: nothing delivered.
 Earlier deliveries: none.
 Spec: nothing delivered to compare.
 Recipient: nothing delivered.
 Status: Not delivered, past due by 11 days.
 Supervisor's note: none.

Delivered, matched to no item
D11, 2026-11-22, Trailer master, no item_id, portal upload, Distributor B portal / Feature A / Marketing, not reported.

Open items for the supervisor: 8
O1. S2: Rejected by recipient. D08 went on 2026-11-20 on Drive D-02; all 3 required values match as recorded, and Distributor B rejected it: "fold-down includes dialogue". Question: how is the rejection of the 5.1 music and effects mix to be handled?
O2. C1: Does not match spec. D05 records frame_rate 29.97; the list requires 23.976. Distributor B has not reported on it. Question: was the English closed captions file delivered at the wrong frame rate, or is the log wrong?
O3. A1: Does not match spec. D09 records size 24x36 in; the list requires 27x40 in. Your note records that Distributor B's marketing team asked for the 24x36 in version on 2026-11-10; the record counts nothing from the note. Question: how is the size difference on the key art to be handled?
O4. S1: Spec not shown. D07 does not state bit_depth; the list requires 24. Distributor B's status is pending. Question: what bit depth went on Drive D-02?
O5. C3: Not delivered, past due by 11 days. Your note records Distributor B's email of 2026-11-19 agreeing to take the Spanish subtitles by 2026-12-05; the status is unchanged by the note. Question: where do the Spanish subtitles stand?
O6. P2: Not delivered, past due by 11 days. No note. Question: where does the dialogue and continuity list stand?
O7. V2: Not delivered, due in 14 days (2026-12-15). Question: where does the airline edit stand?
O8. D11: Trailer master, delivered 2026-11-22 to Distributor B portal / Feature A / Marketing, with no item_id, so it matches no item. Question: which item, if any, does D11 belong to?

Awaiting the recipient: 2
M2, D03, pending.
P1, D10, pending.

Notes on the delivery as a whole: Distributor B confirmed the portal folder names on 2026-11-12.

Every status traces to the deliverables list, delivery log and notes supplied for Feature A. This record reads no agreement, changes no records and sends nothing. The supervisor decides each open item.
```

## How the counts add up

- Items by status: 5 Matches spec (M1, M2, V1, C2, P1) + 2 Does not match spec (C1, A1) + 1 Spec not shown (S1) + 1 Rejected by recipient (S2) + 3 Not delivered (V2, C3, P2) = 12, the number of items. Not delivered and past due: C3 and P2, both due 2026-11-20, 11 calendar days before 2026-12-01; V2 is due 2026-12-15, 14 days after.
- Delivery rows: 11 in the log. 10 name an item on the list (D01 to D10): 9 are current, one for each delivered item, and 1 (D02) is an earlier delivery of M2, superseded by D03. 1 (D11) has no item_id.
- Late deliveries count current rows only: D03 (2026-11-24, 4 days after 2026-11-20), D06 (2026-11-21, 1 day after) and D10 (2026-11-25, 5 days after) = 3. D02 went before the due date.
- Open items: 7 items whose status is not Matches spec (S2, C1, A1, S1, C3, P2, V2) + 1 row matched to no item (D11) = 8.
- Awaiting the recipient: of the 5 Matches spec items, M2 and P1 are pending; M1, V1 and C2 are accepted.
