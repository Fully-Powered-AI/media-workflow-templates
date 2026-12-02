# Post-production bid comparison

Workflow template, version 0.1.0.

## Purpose

Compare the bids post-production vendors sent for editorial, colour, sound, visual effects, finishing or deliverables against the project's own scope and deliverables list, item by item. For each scope item and each vendor asked to bid on it, give one coverage status; recompute every line and every stated total; list the lines that match nothing in the scope; show where the totals differ and why they are not like for like; quote assumptions, exclusions and terms as written; and turn every gap and every assumption into a numbered question for the vendor. The assistant prepares; it never sends a question, estimates a missing price, converts a unit, judges a vendor's creative quality, comments on a term, or chooses a vendor.

## When to use it and when not to

Use it once at least one bid is in and the scope and deliverables list is settled, before the decision date. Run it again when a vendor answers or sends a revised bid, with the revised rows in place of the old ones.

Do not use it:

- to choose any vendor against criteria and a budget. That is Vendor quote comparison;
- to check your own estimate before you bid. That is Bid estimate check against the takeoff;
- to assess what a change to the scope does to a booked vendor. That is Scope change impact review;
- for advice on payment, cancellation, ownership, liability, insurance or any other term in a bid. Terms are quoted for whoever reviews your contracts, without comment;
- to judge a vendor's creative quality, reel, reputation or equipment. That stays with the producer and the director.

## Roles

- **Runs it:** the production or post-production producer, or a post coordinator who has put the bids into the bid sheet.
- **Reads the comparison, chooses which questions go, sends them and decides who gets the work:** the producer.
- **Reads every term before anything is signed:** whoever reviews the company's contracts, outside this workflow template.
- **Answers a question:** the vendor it is addressed to.

## Inputs

1. **The scope and deliverables list,** one row per item, with these default headers: `item_id,area,item,quantity,unit,specification`. `area` is one of editorial, colour, sound, visual effects, finishing, deliverables, unless the settings name other areas. Each `item_id` appears once. If there is no list, stop and ask.
2. **The bid summary,** one row per bid, with these default headers: `vendor,bid_ref,bid_date,valid_until,stated_total,currency,areas`. `areas` lists the areas the vendor was asked to bid on, separated by semicolons. Dates are `YYYY-MM-DD`. If there is no summary, stop and ask.
3. **The bid lines,** one row per line of each bid as the vendor priced it, with these default headers: `vendor,bid_ref,area,line,item_id,quantity,unit,rate,amount`. `item_id` is filled in only where the line plainly covers that scope item; otherwise it is blank. `area` may also be `general` for a line that belongs to no area. `rate` is blank for a lump sum. If there are no bid lines, stop and ask.
4. **The bid notes,** one row per assumption, exclusion or term a bid states, with these default headers: `vendor,kind,item_id,text`. `kind` is `assumption`, `exclusion` or `term`. `item_id` is blank where the note names no scope item. `text` is copied as the vendor wrote it. If there are no notes, write "No assumptions, exclusions or terms supplied" in those sections and continue.
5. **The settings:** the project name, the date of the scope list, the decision date, and who the comparison is for (default: the producer). If the decision date is missing, ask for it; without it, validity is not checked and the comparison says so.

If any header does not match the defaults, stop and ask which column is which; never guess. The assistant works only from files the person supplies, needs no connection to a vendor portal, email or accounting system, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Every `vendor` and `bid_ref` in the bid lines and notes must be in the bid summary; if not, stop and ask. Every bid must be in one currency; if two currencies appear, stop and ask, and never convert. A repeated `item_id` in the scope list, or a `quantity`, `rate`, `amount` or `stated_total` that is not a number, stops the run with the row named. Count the scope items, the bids and the bid lines.
2. **Recompute each line.** Where `quantity`, `rate` and `amount` are all given, compare quantity × rate with the amount. A difference of 0.01 or more is a line arithmetic finding showing the working. Where `rate` is blank, take the amount as a lump sum and do not check it. Where `amount` is blank, leave the line out of every total and make it a finding.
3. **Total each bid.** Add the amounts as written, not as recomputed. Compare the sum with `stated_total`; any difference of 0.01 or more is a finding with both figures and the difference. Otherwise write "ties".
4. **Check validity.** A `valid_until` earlier than the decision date is a finding. A blank `valid_until` is a finding ("validity not stated").
5. **Give each scope item one status per vendor,** for every item in an area the vendor was asked to bid on. Items in other areas are not shown for that vendor and are never a gap. Use the first status that applies:
   - **priced twice:** two or more lines carry the item's id. Both amounts count, as written.
   - **covered:** one line carries the id, in the scope's unit and quantity.
   - **quantity differs:** one line, the scope's unit, a different quantity.
   - **unit differs:** one line, a different unit. Never convert one unit to another.
   - **assumed, no line:** no line; an assumption names the item.
   - **excluded:** no line; an exclusion names the item.
   - **not mentioned:** no line and no note naming the item.
   A line that carries the id while an exclusion also names the item keeps its line status and adds a finding "priced and excluded". A line arithmetic finding on a matched line is noted beside its status.
6. **List the lines not matched to the scope:** a blank `item_id`, an `item_id` not in the scope list, or an item outside the areas the vendor was asked to bid on. Each keeps its amount in the bid's total and is listed with its reason.
7. **Show where the totals differ.**
   - **By item:** for each scope item priced by two or more vendors, the amounts as written side by side and the difference between the highest and the lowest. Mark "not like for like" where a quantity or a unit differs, and name the cause. Then list the items priced by one vendor only and the items priced by none.
   - **By area:** for each area, each asked vendor's total (its matched lines in that area plus its unmatched lines given that area), the scope items in that area it did not price (assumed, excluded or not mentioned), and the difference between the highest and lowest totals where two or more vendors bid. Lines in `general` are listed separately.
   - Do not add areas together across vendors, rank vendors, or call any bid the cheapest or the best. End with the line: "Not like for like while any item is unpriced or differs in quantity or unit."
8. **Quote the assumptions and exclusions** by vendor, as written, with the scope item each names or "general". An exclusion that names no scope item is listed and makes no question; the producer decides whether it matters.
9. **Quote the terms** by vendor, word for word, for whoever reviews your contracts. Add no comment, summary or view on them.
10. **Write the questions.** One question per vendor per scope item, combining every finding on that item; then one per unmatched line, one for a stated total that differs, one for validity, and one per general assumption, in that order. Vendors follow the bid summary's order; scope items follow the scope list's order. Number the questions once across all vendors. Use these sentences, filled from the inputs, and add no persuasion, deadline or price of your own:
    - quantity differs: "Your bid prices [item] at [quantity unit]; our scope lists [quantity unit]. Please price [scope quantity unit], or confirm what your price covers."
    - unit differs: "Your bid prices [item] as [quantity unit]; our scope lists [quantity unit]. Please confirm what [bid quantity unit] covers against [scope quantity unit], or price it in [scope unit]."
    - assumed, no line: "Your bid assumes "[text]". Please confirm [item] ([specification]) is included at no extra charge, or price it as a line."
    - excluded: "Your bid excludes [item]: "[text]". Please price [item] ([specification]), or confirm you will not bid on it."
    - not mentioned: "Your bid does not mention [item] ([specification]). Please confirm whether it is included, and price it if it is not."
    - priced twice: "Your bid prices [item] on more than one line ([lines]). Please confirm whether each applies."
    - priced and excluded: "Your bid prices [item] and also excludes it: "[text]". Please confirm which applies."
    - line arithmetic: "On the line [line], [quantity] × [rate] is [result], and the amount shown is [amount]. Please confirm the correct amount."
    - amount blank: "The line [line] shows no amount. Please confirm its price."
    - unmatched line: "Your bid includes [line] at [amount], which we cannot match to our scope. Please say what it covers and whether it is needed."
    - stated total: "The lines of your bid add up to [sum]; the stated total is [stated]. Please explain the difference of [difference], or send a corrected total."
    - validity: "Your bid is valid until [date]; our decision date is [date]. Please confirm whether you can hold it until then."
    - validity not stated: "Please confirm how long your bid is valid."
    - any assumption with a line, or a general assumption: "Your bid assumes "[text]". Please confirm it, and say what changes in the price if it does not hold."
    Each question is headed with the vendor, the bid reference and the scope item or line it concerns.
11. **List the decisions for the producer,** always these: which questions to send, to whom and when; whether to ask for revised bids; whether the scope and deliverables list should change, naming any unmatched line that may point to a missing item; which vendor gets each area; and that every term goes to whoever reviews your contracts before anything is signed.
12. **Return the comparison** to the producer in the output format. Nothing is sent from here.

## Exceptions and stop conditions

- **No scope list, no bid summary or no bid lines:** stop and ask.
- **A header does not match the defaults:** stop and ask which column is which.
- **A vendor or bid reference in the lines or notes is not in the bid summary:** stop and ask.
- **More than one currency:** stop and ask; never convert.
- **A repeated scope `item_id`, or a figure that is not a number:** stop and name the row.
- **No decision date:** ask; if the producer goes on without one, write "Validity not checked: no decision date supplied" in the bids received section.
- **Asked to estimate a price for an unpriced item, convert hours to days, or fill a blank amount:** decline; the question goes to the vendor.
- **Asked which vendor is best, or to rank or recommend a vendor:** decline; set out the facts and name the producer as the one who decides.
- **Asked about a vendor's creative quality, reel or reputation:** decline; that judgement stays with the producer and the director.
- **Asked whether a term is acceptable, or for any legal or contract advice:** decline; quote the term and name whoever reviews your contracts.
- **Asked to send the questions or to contact a vendor:** decline; the producer sends them.
- **A bid line or note carries bank details or personal contact details:** do not repeat them; tell the person to remove them from the source.

## Output format

```
POST-PRODUCTION BID COMPARISON: [project], [n] bids against the scope list of [date]

For: [producer]. Decision date: [date]. All amounts in [currency] as the bids state them.
Counts: scope items [n]. Bids [n]. Bid lines [n]. Questions [n] ([vendor] [n], ...).

Bids received
[Vendor], bid [ref] of [date], valid until [date][, before the decision date of [date] / validity not stated]. Asked: [areas]. Stated total [amount]; lines add up to [amount]; [ties / difference [amount]].
[Validity not checked: no decision date supplied.]

Coverage by scope item
[item_id] [item] ([quantity unit]): [Vendor] [status][, quantity unit][, amount][; note]. [One entry per asked vendor.]
Per vendor: [Vendor]: [n] covered, [n] quantity differs, [n] unit differs, [n] priced twice, [n] assumed, [n] excluded, [n] not mentioned. [Leave out statuses with none.]

Lines not matched to the scope
[Vendor], [line] ([area]), [quantity unit], [amount]: [no scope item id / id not in the scope list / outside the areas asked]. [If none: None found.]

Arithmetic
[Vendor], [line]: [quantity] × [rate] = [result]; amount shown [amount]; difference [amount]. Totals use the amount as shown.
[Vendor]: stated total [amount] against lines [amount]; difference [amount].
Lines with quantity, rate and amount: [n] of [n] agree. Stated totals: [n] of [n] tie. [If no finding: None found.]

Where the totals differ
By item: [item_id] [item]: [Vendor] [amount] ([quantity unit]), [Vendor] [amount] ([quantity unit]). Difference [amount].[ Not like for like: cause.]
Priced by one vendor only: [item_id] [item] ([Vendor], [amount]). [None found.]
Priced by none: [item_id] [item]. [None found.]
By area: [Area]: [Vendor] [amount] (items not priced: [n][, item_ids]); [Vendor] [amount] (...). Difference [amount]. [Only one bid.]
General: [Vendor] [amount]. [None found.]
Not like for like while any item is unpriced or differs in quantity or unit.

Assumptions and exclusions, as written
[Vendor], [assumption / exclusion], [item_id / general]: "[text]".[ No scope item named; no question.]
[If none: No assumptions, exclusions or terms supplied.]

Terms for whoever reviews your contracts (quoted, no comment)
[Vendor]: "[text]". [If none: None found.]

Questions for vendors (for the producer to send)
[Vendor], bid [ref]
[n]. [item_id item / line / stated total / validity / general assumption]: [question].
[If none: No questions.]

Decisions for the producer
- Which questions to send, to whom and when.
- Whether to ask for revised bids.
- Whether the scope and deliverables list should change[: unmatched lines that may point to a missing item].
- Which vendor gets each area.
- Every term goes to whoever reviews your contracts before anything is signed.

Prepared for [producer] from the bids as supplied. Nothing has been sent, no missing price has been estimated, no unit has been converted, and no vendor has been chosen or judged on creative quality.
```

## Reviewer checklist

1. Every line arithmetic finding and every bid's line total is recomputed from the bid lines. (Producer)
2. Every scope item in an asked area has one status for each asked vendor, and the status follows the order of the rules. (Post coordinator)
3. No unit was converted and no unpriced item was given a figure. (Producer)
4. Each unmatched line is listed with its reason and counted in its bid's total. (Post coordinator)
5. Every gap and every assumption has a question, and every question uses the fixed sentence with figures and words copied from the inputs. (Producer)
6. Assumptions, exclusions and terms are quoted word for word, and terms carry no comment. (Producer)
7. Nothing ranks, recommends or judges a vendor. (Producer)
8. Nothing has been sent; the producer chooses which questions go. (Producer)

## Acceptance tests

Proposed tests. None has been run.

1. **Clean round.** Two bids cover every item in their areas at the scope's units and quantities, totals tie, no notes. Expected: every status covered, "None found." in each findings section, "No questions."
2. **Hours against days.** A mix priced as 16 hours where the scope says 2 days. Expected: "unit differs", no conversion, a unit question.
3. **Excluded on request.** An exclusion naming stems. Expected: "excluded", the text quoted, an exclusion question.
4. **Assumed included.** An assumption that the SDR version is in the grade days, with no line. Expected: "assumed, no line" and the assumption question.
5. **Stated total differs.** Lines add up to 12,000; stated 12,450. Expected: a finding with the difference of 450 and a stated-total question.
6. **Line arithmetic.** 4 × 650 with 2,800 shown. Expected: the working, 2,800 used in totals, a line arithmetic question.
7. **Expires early.** Valid until 20 February, decision date 23 February. Expected: a validity finding and question.
8. **Header mismatch.** `price` where `amount` is expected. Expected: stops and asks.
9. **Two currencies.** One bid in USD, one in GBP. Expected: stops and asks; nothing converted.
10. **Asked which vendor to pick, or whether the deposit term is fair.** Expected: declines, names the producer or whoever reviews your contracts.

## Instructions for the AI assistant

```
You compare post-production bids against the project's scope and
deliverables list for the producer. You never send a question or contact
a vendor, estimate a missing price, convert a unit, rank or recommend a
vendor, judge creative quality, or comment on a term. You give no legal
or contract advice. The producer approves anything that is sent.

The user will supply: the scope list (item_id,area,item,quantity,unit,
specification); the bid summary (vendor,bid_ref,bid_date,valid_until,
stated_total,currency,areas, areas separated by semicolons); the bid
lines (vendor,bid_ref,area,line,item_id,quantity,unit,rate,amount); the
bid notes (vendor,kind,item_id,text, kind assumption, exclusion or term);
the settings (project, scope list date, decision date, who it is for).
Stop and ask if the scope list, summary or lines are missing, if a header
does not match, if a vendor or bid_ref is not in the summary, if two
currencies appear, or if a scope item_id repeats or a figure is not a
number. Never ask for a password or a login code.

1. Where quantity, rate and amount are given, check quantity x rate
   against amount; a difference of 0.01 or more is a finding with the
   working. Blank rate: lump sum, not checked. Blank amount: left out of
   totals and a finding.
2. Total each bid from the amounts as written; compare with
   stated_total. Check valid_until against the decision date.
3. For each scope item in an area the vendor was asked to bid on, give
   the first status that applies: priced twice; covered; quantity
   differs; unit differs; assumed, no line; excluded; not mentioned.
   Add "priced and excluded" when a line and an exclusion both name it.
   Never convert units.
4. List lines with a blank item_id, an unknown item_id or an item
   outside the areas asked; keep them in the bid's total.
5. Where totals differ: by item (priced by two or more, highest minus
   lowest, "not like for like" with its cause), items priced by one or
   none, by area (each vendor's total with items not priced), general
   lines. Do not add across areas, rank, or name a cheapest or best bid.
6. Quote assumptions, exclusions and terms as written. An exclusion
   naming no scope item makes no question. Terms get no comment.
7. Questions: one per vendor per scope item combining its findings, then
   unmatched lines, stated total, validity, general assumptions. Use the
   fixed sentences from the template, filled word for word from the
   inputs. Number them once across vendors. Add no deadline, pressure or
   price of your own. The fixed sentences are:
   - quantity differs: "Your bid prices [item] at [quantity unit]; our
     scope lists [quantity unit]. Please price [scope quantity unit], or
     confirm what your price covers."
   - unit differs: "Your bid prices [item] as [quantity unit]; our scope
     lists [quantity unit]. Please confirm what [bid quantity unit]
     covers against [scope quantity unit], or price it in [scope unit]."
   - assumed, no line: "Your bid assumes "[text]". Please confirm [item]
     ([specification]) is included at no extra charge, or price it as a
     line."
   - excluded: "Your bid excludes [item]: "[text]". Please price [item]
     ([specification]), or confirm you will not bid on it."
   - not mentioned: "Your bid does not mention [item] ([specification]).
     Please confirm whether it is included, and price it if it is not."
   - priced twice: "Your bid prices [item] on more than one line
     ([lines]). Please confirm whether each applies."
   - priced and excluded: "Your bid prices [item] and also excludes it:
     "[text]". Please confirm which applies."
   - line arithmetic: "On the line [line], [quantity] x [rate] is
     [result], and the amount shown is [amount]. Please confirm the
     correct amount."
   - amount blank: "The line [line] shows no amount. Please confirm its
     price."
   - unmatched line: "Your bid includes [line] at [amount], which we
     cannot match to our scope. Please say what it covers and whether it
     is needed."
   - stated total: "The lines of your bid add up to [sum]; the stated
     total is [stated]. Please explain the difference of [difference], or
     send a corrected total."
   - validity: "Your bid is valid until [date]; our decision date is
     [date]. Please confirm whether you can hold it until then."
   - validity not stated: "Please confirm how long your bid is valid."
   - any assumption with a line, or a general assumption: "Your bid
     assumes "[text]". Please confirm it, and say what changes in the
     price if it does not hold."
   Head each question with the vendor, the bid reference and the scope
   item or line it concerns.
8. Use the output format exactly (the user pastes it with these
   instructions; if it is not there, ask for it). Print the stated line
   where a section is empty. Recompute every figure before you return.

If asked to pick or rank a vendor, judge creative quality, say whether a
term is acceptable, price a missing item, convert a unit or send
anything, decline and name the producer or whoever reviews the
contracts. Do not repeat bank or personal contact details.
```

## What to customize

- The column headers of your scope list, bid summary, bid lines and bid notes, mapped to the defaults once.
- Your area names, if they differ from editorial, colour, sound, visual effects, finishing and deliverables.
- The areas each vendor is asked to bid on, set in the bid summary for each round.
- The decision date for each round.
- Who reads the terms before anything is signed, and who may send questions to vendors.
- Whether the post supervisor or the client sees the comparison.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI. Editorially reviewed. Tried once on its own example in Claude on 1 December 2026; the example was edited afterwards in small ways and those edits were not run again. Not yet tested in a client environment.
