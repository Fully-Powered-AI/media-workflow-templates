# Post-production bid comparison: an example

*Illustrative example with sample data.* The project, the vendors, the bids and every figure below are illustrative. The project is a 52-minute documentary episode, "Documentary episode Q", whose producer sent colour, sound and finishing out to bid. The vendors are named by letter. First come the inputs the producer supplied, in full, then the comparison the workflow template returned.

## The inputs

### 1. The scope and deliverables list (dated 30 January 2026)

```
item_id,area,item,quantity,unit,specification
C1,colour,Colour grade,3,days,Grade of the locked 52-minute cut in HDR
C2,colour,Client review session,1,session,Attended review in the grading suite
C3,colour,SDR version,1,pass,SDR version from the HDR grade
S1,sound,Dialogue edit,4,days,Dialogue edit and clean-up
S2,sound,Final mix,2,days,5.1 and stereo mix
S3,sound,Stems,1,set,Dialogue music and effects stems
S4,sound,Mix review session,1,session,Attended playback of the final mix
F1,finishing,Final masters,1,set,ProRes master and H.264 review file
```

### 2. The bid summary

```
vendor,bid_ref,bid_date,valid_until,stated_total,currency,areas
Vendor A,A-114,2026-02-02,2026-03-02,12450,USD,colour; sound; finishing
Vendor B,B-07,2026-02-03,2026-02-20,5350,USD,colour
Vendor C,C-2231,2026-02-04,2026-03-15,5200,USD,sound
```

### 3. The bid lines

```
vendor,bid_ref,area,line,item_id,quantity,unit,rate,amount
Vendor A,A-114,colour,Grading,C1,3,days,1200,3600
Vendor A,A-114,colour,Review session,C2,1,session,600,600
Vendor A,A-114,sound,Dialogue edit,S1,4,days,700,2800
Vendor A,A-114,sound,Mix,S2,2,days,1100,2200
Vendor A,A-114,sound,Stems,S3,1,set,400,400
Vendor A,A-114,finishing,Masters and review file,F1,1,set,1500,1500
Vendor A,A-114,general,Project management,,1,fee,900,900
Vendor B,B-07,colour,Grading,C1,2,days,1300,2600
Vendor B,B-07,colour,Review session,C2,1,session,650,650
Vendor B,B-07,colour,SDR trim,C3,1,pass,900,900
Vendor B,B-07,colour,Conform,,1,fee,1200,1200
Vendor C,C-2231,sound,Dialogue edit,S1,4,days,650,2800
Vendor C,C-2231,sound,Mix,S2,16,hours,150,2400
```

### 4. The bid notes

```
vendor,kind,item_id,text
Vendor A,assumption,C3,SDR version is included in the grade days
Vendor A,assumption,,Locked cut delivered as one EDL with source media on a single drive
Vendor A,term,,50% deposit on booking
Vendor B,assumption,C1,Two grading days are enough for a 52-minute documentary
Vendor B,exclusion,,Excludes archive footage restoration
Vendor C,exclusion,S3,Stems are quoted separately on request
Vendor C,term,,Cancellation within 48 hours of a booked session is charged in full
```

### 5. The settings

```
Project: Documentary episode Q
Scope list date: 30 January 2026
Decision date: 23 February 2026
For: the producer
```

## The output

**POST-PRODUCTION BID COMPARISON: Documentary episode Q, 3 bids against the scope list of 30 January 2026**

- **For:** the producer. Decision date: 23 February 2026. All amounts in USD as the bids state them.
- **Counts:** scope items 8. Bids 3. Bid lines 13. Questions 12 (Vendor A 5, Vendor B 3, Vendor C 4).

**Bids received**

- Vendor A, bid A-114 of 2 February 2026, valid until 2 March 2026. Asked: colour; sound; finishing. Stated total 12,450; lines add up to 12,000; difference 450.
- Vendor B, bid B-07 of 3 February 2026, valid until 20 February 2026, before the decision date of 23 February 2026. Asked: colour. Stated total 5,350; lines add up to 5,350; ties.
- Vendor C, bid C-2231 of 4 February 2026, valid until 15 March 2026. Asked: sound. Stated total 5,200; lines add up to 5,200; ties.

**Coverage by scope item**

- **C1 Colour grade (3 days):** Vendor A covered, 3 days, 3,600. Vendor B quantity differs, 2 days, 2,600.
- **C2 Client review session (1 session):** Vendor A covered, 1 session, 600. Vendor B covered, 1 session, 650.
- **C3 SDR version (1 pass):** Vendor A assumed, no line. Vendor B covered, 1 pass, 900.
- **S1 Dialogue edit (4 days):** Vendor A covered, 4 days, 2,800. Vendor C covered, 4 days, 2,800; line arithmetic differs.
- **S2 Final mix (2 days):** Vendor A covered, 2 days, 2,200. Vendor C unit differs, 16 hours, 2,400.
- **S3 Stems (1 set):** Vendor A covered, 1 set, 400. Vendor C excluded.
- **S4 Mix review session (1 session):** Vendor A not mentioned. Vendor C not mentioned.
- **F1 Final masters (1 set):** Vendor A covered, 1 set, 1,500.
- **Per vendor:** Vendor A: 6 covered, 1 assumed, 1 not mentioned. Vendor B: 2 covered, 1 quantity differs. Vendor C: 1 covered, 1 unit differs, 1 excluded, 1 not mentioned.

**Lines not matched to the scope**

- Vendor A, Project management (general), 1 fee, 900: no scope item id.
- Vendor B, Conform (colour), 1 fee, 1,200: no scope item id.

**Arithmetic**

- Vendor C, Dialogue edit: 4 × 650 = 2,600; amount shown 2,800; difference 200. Totals use the amount as shown.
- Vendor A: stated total 12,450 against lines 12,000; difference 450.
- Lines with quantity, rate and amount: 12 of 13 agree. Stated totals: 2 of 3 tie.

**Where the totals differ**

- **By item:**
  - C1 Colour grade: Vendor A 3,600 (3 days), Vendor B 2,600 (2 days). Difference 1,000. Not like for like: quantity differs.
  - C2 Client review session: Vendor A 600 (1 session), Vendor B 650 (1 session). Difference 50.
  - S1 Dialogue edit: Vendor A 2,800 (4 days), Vendor C 2,800 (4 days). Difference 0.
  - S2 Final mix: Vendor A 2,200 (2 days), Vendor C 2,400 (16 hours). Difference 200. Not like for like: unit differs.
- **Priced by one vendor only:** C3 SDR version (Vendor B, 900). S3 Stems (Vendor A, 400). F1 Final masters (Vendor A, 1,500).
- **Priced by none:** S4 Mix review session.
- **By area:**
  - Colour: Vendor A 4,200 (items not priced: 1, C3); Vendor B 5,350 (items not priced: 0). Difference 1,150.
  - Sound: Vendor A 5,400 (items not priced: 1, S4); Vendor C 5,200 (items not priced: 2, S3, S4). Difference 200.
  - Finishing: Vendor A 1,500 (items not priced: 0). Only one bid.
- **General:** Vendor A 900.
- Not like for like while any item is unpriced or differs in quantity or unit.

**Assumptions and exclusions, as written**

- Vendor A, assumption, C3: "SDR version is included in the grade days".
- Vendor A, assumption, general: "Locked cut delivered as one EDL with source media on a single drive".
- Vendor B, assumption, C1: "Two grading days are enough for a 52-minute documentary".
- Vendor B, exclusion, general: "Excludes archive footage restoration". No scope item named; no question.
- Vendor C, exclusion, S3: "Stems are quoted separately on request".

**Terms for whoever reviews your contracts (quoted, no comment)**

- Vendor A: "50% deposit on booking".
- Vendor C: "Cancellation within 48 hours of a booked session is charged in full".

**Questions for vendors (for the producer to send)**

*Vendor A, bid A-114*

1. **C3 SDR version:** Your bid assumes "SDR version is included in the grade days". Please confirm SDR version (SDR version from the HDR grade) is included at no extra charge, or price it as a line.
2. **S4 Mix review session:** Your bid does not mention Mix review session (Attended playback of the final mix). Please confirm whether it is included, and price it if it is not.
3. **Line Project management:** Your bid includes Project management at 900, which we cannot match to our scope. Please say what it covers and whether it is needed.
4. **Stated total:** The lines of your bid add up to 12,000; the stated total is 12,450. Please explain the difference of 450, or send a corrected total.
5. **General assumption:** Your bid assumes "Locked cut delivered as one EDL with source media on a single drive". Please confirm it, and say what changes in the price if it does not hold.

*Vendor B, bid B-07*

6. **C1 Colour grade:** Your bid prices Colour grade at 2 days; our scope lists 3 days. Please price 3 days, or confirm what your price covers. Your bid assumes "Two grading days are enough for a 52-minute documentary". Please confirm it, and say what changes in the price if it does not hold.
7. **Line Conform:** Your bid includes Conform at 1,200, which we cannot match to our scope. Please say what it covers and whether it is needed.
8. **Validity:** Your bid is valid until 20 February 2026; our decision date is 23 February 2026. Please confirm whether you can hold it until then.

*Vendor C, bid C-2231*

9. **S1 Dialogue edit:** On the line Dialogue edit, 4 × 650 is 2,600, and the amount shown is 2,800. Please confirm the correct amount.
10. **S2 Final mix:** Your bid prices Final mix as 16 hours; our scope lists 2 days. Please confirm what 16 hours covers against 2 days, or price it in days.
11. **S3 Stems:** Your bid excludes Stems: "Stems are quoted separately on request". Please price Stems (Dialogue music and effects stems), or confirm you will not bid on it.
12. **S4 Mix review session:** Your bid does not mention Mix review session (Attended playback of the final mix). Please confirm whether it is included, and price it if it is not.

**Decisions for the producer**

- Which questions to send, to whom and when.
- Whether to ask for revised bids.
- Whether the scope and deliverables list should change: Vendor A's Project management and Vendor B's Conform may point to a missing item.
- Which vendor gets each area.
- Every term goes to whoever reviews your contracts before anything is signed.

Prepared for the producer from the bids as supplied. Nothing has been sent, no missing price has been estimated, no unit has been converted, and no vendor has been chosen or judged on creative quality.
