---
status: current
created: 2026-12-12
tags:
  - working-doc
  - implementation
---
# Data mask decisions, 12 December 2026

The decisions the data masks need before Part 4A is frozen. For each one: the problem, how many rows it touches on the pilot and on the 218, the options, what each option does in `fyp-poc`, and a recommendation. **Nothing here is decided until the project owner decides it.** Decided items go into note 07 Part 4A as amendment A12 and into [[Implementation Handoff, A3 to A8 2026-12-01]], "Before the confirmatory run".

`[DECIDED 12 DECEMBER 2026]` The project owner took every recommendation below. Recorded as A12 in note 07 Part 4A, under "The data masks (A12)". A12 also settles three details this sheet left open, all on decision 5: the stale-close rule applies in the training-window searches that fit A8's band and A4's equalising band, as well as in the test window; it holds the position under either exposure policy; and the sale that ends each book on its window's last row (fyp-poc fix 29) is unchanged.

Sources: [[Pre-Implementation Research Closure 2026-11-27]] §5; the handoff note's scoping of 12 December; the dataset's `DATA_CLEANING.md` (DC-29, DC-30, DC-32, DC-37, DC-41). Every count below is a property of the data over the test span, 2017-12-28 to 2026-06-30, read without writing to the dataset. No run output was read for them.

## Summary

| # | Decision | Recommended | Pilot (15) | Confirmatory (218) |
|---|---|---|---|---|
| 1 | Approximate ex-dates, including the rights from 2022 | Mask the outcome, ±3 market days, material events only | 2 events, 14 rows | 64 events, 442 rows |
| 2 | Factors the dataset's own records dispute, including YORK 2018 | Mask the outcome, same window | 1 event, 4 rows | 18 events, 82 rows |
| 3 | Adjusted moves above 35% | No mask | 5 moves | 187 moves |
| 4 | Block-transfer days | Leave them out of the turnover inputs | 0 days | 21 days |
| 5 | Stale official closes | No position change on a stale row | 2,572 rows (10.4%) | 24,159 rows (6.2%) |
| 6 | Dividend ex-dates | No mask | 70 | 1,355 |
| 7 | Whether masks 1 and 2 also reach the agents' inputs | Not now; a stated limitation | | |
| 8 | Whether $P_{v1}$ runs with the masks | Data masks on, stale-close rule off | | |

Decisions 1 and 2 together remove 18 of the pilot's 24,802 traded test rows (0.07%) and 496 of the 218's 386,706 (0.13%). Already decided, 12 December: the January 2021 tick-size break is a stated limitation, not a mask (handoff note).

## Where a mask can act in `fyp-poc`

1. **The outcome.** Each row's outcome is `fwd_ret`, the return to the next traded close (`panel.load_panel`). A row without it is not usable, so it leaves everything at once: the orchestrator's fit, the conviction scales, $B_2$, $B_3$'s warm-up, the band's fit, the scoring, and every arm's book. Every arm keeps the same rows, as A5 requires. A position held across a masked interval earns nothing for it, and a change of position is charged on the next usable row. This is one place in the code, and the agents are untouched.
2. **The inputs.** The agents compute their own returns from `adj_close`: $A_T$ for its features and the labels it fits on, $A_V$ for its GARCH fit and QLIKE record, $A_L$ for its record. $L_t$'s Amihud and $P_t$'s GPH estimate do the same. Masking here changes all three agents and two state inputs, and each needs its own rule for a gap ($A_V$'s GARCH needs a contiguous series).
3. **Execution.** `evaluate.arm_returns` decides when a position can change. An abstained row already holds its position.

Two properties hold for every recommendation below.
- **Rules come from records, not from realised prices.** A rule that masks a return because it was large, or because the price did not move as the adjustment expected, selects on the outcome being scored. Each rule here is defined by the event table, the dataset's own flags, or same-day data.
- **The same for every arm.** For $P_{v1}$, see decision 8.

## 1. Approximate ex-dates

**Problem.** DC-29 sets each scrip and rights ex-date from a documented date that is not itself an ex-date. For events from 2022, the price drop was found 2 days before, 1 day before, on, or 1 day after the documented date (rights: −1 in 13 of 40 events, −2 in 11 of 41, +1 in 3 of 40; scrip: 0 in 16 of 33, +1 in 8 of 33). A factor applied on the wrong day leaves the real drop in the series and adds a spurious jump of the same size (DC-29). Every rights event from 2022 is in this group, so the closure note's rights item is part of this decision. BLUE.N0000 on 2023-04-24, an adjusted +81% day with no move in the official price, is one of them.

**Exposure.** Material events (|log factor| ≥ 0.03, the dataset's own threshold for an event that should show in prices): pilot 2 (VONE scrip 2021-03-04, SFIN rights 2025-09-01), confirmatory 64. Below 3%: pilot 1, confirmatory 79.

**Options.**
- **a.** Mask the outcome on every row whose forward interval overlaps the 3 market days either side of the recorded ex-date. This removes 14 pilot test rows and 442 confirmatory ones.
- **b.** As a, and mask the inputs too (decision 7).
- **c.** Leave them.

**Window.** Measured from the date the dataset records, ±3 market days covers every offset at which DC-29 found a drop. It also matches the dataset validator's own matching tolerance. Defining it on the market calendar, with "overlaps", also catches the return across the event on a thin counter that does not trade inside the window.

**Below 3%.** A misplaced factor under 3% adds a jump of under 3%, within the range of an ordinary day's move on these counters. Masking those events costs rows for little.

**Recommended: a, material events only, ±3 market days.**

## 2. Disputed factors

**Problem.** Here the ex-date is right but the factor may not be. YORK 2018 is the pilot's case: DC-30 applies the consolidation as 16:1, from items 16 and 21. The price (×9.04) and TradingView (×10.01) suggest 10:1, and on 16:1 the adjusted price falls 43.5% on 2018-02-21, in fold 0's test window.

**Rule, from the dataset's own records:** a material capital change whose stated ratio differs from its factor (the `check` column), a split added from a price jump (DC-30), or a share roll-forward off by more than 5% in its year (`share_count_check.csv`).

**Exposure.** Pilot 1 (YORK). Confirmatory 18: 9 added from price jumps, 8 with the roll-forward off by more than 5%, and 3 with a differing stated ratio (some events have more than one flag). BLUE's 2023 rights issue qualifies here too, with a roll-forward off by 12.6%.

**Options.**
- **a.** Mask the outcome, with the same window as decision 1. This removes 4 pilot rows and 82 confirmatory ones.
- **b.** Leave the dataset's judgement as it stands.

**Recommended: a.**

## 3. Adjusted moves above 35%

**Exposure.** Pilot 5 (EXPO and UAL on 27 and 28 April 2022, HUNT 2022-01-12, YORK 2018-02-21 and 2026-01-13). Confirmatory 187: 60 above Rs 1, and 127 at Rs 1 or less.

**Finding.** Of the 60 above Rs 1, 56 have the raw price moving as much with no capital change within 5 traded days. These are moves in the published prices, not adjustment errors. The 127 at Rs 1 or less carry the dataset's `low_price` flag (DC-32), which $A_T$ already reads. Any move caused by an event falls under decision 1 or 2 if that event qualifies; YORK's 2018 move does, under 2.

**Options.**
- **a.** No mask.
- **b.** Winsorise returns. This is a modelling choice, not a data correction: it selects on the size of the outcome and changes what is scored.

**Recommended: a.**

## 4. Block-transfer days

**Problem.** These are days with crossing-stripped turnover above 20% of shares outstanding: a negotiated transfer of a block, not order-book trading.
- The turnover ratio enters $L_t$ as a 20-day mean of an asinh-scaled value, and $\Lambda_t$ as a 250-day raw mean.
- On a block day the ratio has a median of 0.276, against a median traded-day ratio across securities of about 0.0001. So one block day dominates a security's $\Lambda_t$ turnover input for a year.
- That day's Amihud uses the same turnover.

**Exposure.**
- Pilot: no block days.
- Confirmatory: 21 days in 18 securities.
- Through $\Lambda_t$'s ranks: at most 12 securities at once (median 2) hold a block day inside their 250-day window. That moves a pilot counter's $\Lambda_t$ by under 0.015 with 273 or more securities eligible.

**Options.**
- **a.** Leave block days out of the turnover inputs: the day's turnover ratio and Amihud are treated as missing wherever the data layer serves them, so $L_t$, $\Lambda_t$ and $A_L$ all see the change.
- **b.** Cap the day's ratio at 0.20.
- **c.** Leave them.

**Recommended: a.** It avoids choosing a cap value, and the 20% threshold is the closure note's own definition. It uses same-day data only. Pilot figures move slightly, through $\Lambda_t$'s ranks.

## 5. Stale official closes

**Problem.** DC-37 finds that a close outside the day's high-low range is, in 99.9% of cases, the previous close carried forward on a day whose trade was elsewhere. The dataset keeps these closes, a decision taken on 2026-11-06 for spread estimation. In `fyp-poc` they matter in two ways:
- The return series carries a zero on each stale day and a catch-up when the close updates. KZOO in 2016 is an example: −19% on the reset after weeks at 2,600.10.
- The book assumes it trades at the close, so on a stale row it can change position at a price nobody traded at that day.

**Exposure.**
- Pilot: 2,572 of 24,817 traded rows (10.4%), on all 15 counters.
- Confirmatory: 24,159 of 386,924 (6.2%), in 212 securities.
- After a run of stale closes, the first in-range return exceeds 10% in 122 pilot cases and 920 confirmatory ones.
- In the thinnest quintile, 17.2% of rows are stale (DC-37).

**Options.**
- **a.** Leave them.
- **b.** An execution rule: on a row whose close lies outside the day's range, the position does not change; the book holds, as on an abstained row. Every row and every return stays. Only trading at a price nobody traded at stops, and the rule is the same for every arm.
- **c.** Drop stale rows, DC-37's robustness variant. This removes 10.4% of the pilot's rows and 17.2% of the thinnest quintile's, the counters the study is about.

**Recommended: b.** It is an execution rule rather than a data mask, so its amendment sits with A8's execution layer. The published return series stays as it is, and whoever holds through a catch-up earns it, as they would. Whether the current book trades on stale rows more than chance would predict, and with what effect, was not checked, since checking would read pilot results. Of the eight decisions, this one is the most likely to move the pilot's figures.

## 6. Dividend ex-dates

**Exposure.** Pilot 70, confirmatory 1,355. Price-only outcomes fall mechanically on each ex-date. The benchmark is price-only (DC-41), and the drop enters every arm's return alike.

**Options.**
- **a.** No mask.
- **b.** Total-return outcomes (`tr_close`). This changes the outcome Part 4 defines, so it would be a specification change.

**Recommended: a.**

## 7. Masking the agents' inputs

The question is whether masks 1 and 2 also reach the returns the agents and the state compute for themselves (place 2 above).

**Recommended: not now, and stated as a limitation.** The outcome mask protects what is fitted and scored, and the agents' outputs are the same input to every arm (A5). Masking the inputs would change all three agents and $P_t$, each with its own rule for a gap. The cost of leaving them: each masked event's spurious return still shapes the agents' signals and the state for a while after it (through $A_V$'s GARCH and $A_T$'s fit window). That can move $P$'s weights differently from $B_1$'s, and is not ruled out.

## 8. $P_{v1}$ and the masks

$P_{v1}$ is defined as every post-pilot amendment off (`config.PV1`), and A12 would be post-pilot.

**Options.**
- **a.** The data masks (decisions 1, 2 and 4) apply to $P_{v1}$ too. The stale-close rule (5b) is off for it, so it keeps the pilot's execution.
- **b.** Everything is off for $P_{v1}$.

**Recommended: a.** The masks correct the data, not the method. $P_{v1}$ and $P_{v2}$ are then compared on the same data, and $P_{v1}$ stays the pilot's method.

## If the recommendations are taken

- **A12, one amendment**, covering:
  - the rules for decisions 1, 2, 4 and 5;
  - the decisions not to mask (3, 6 and 7);
  - the treatment of $P_{v1}$.

  "Pilot seen": yes. The pilot had been seen up to `s9-report`. The figures here are data properties, and no pilot result was used to set them.
- **The build** goes in `fyp-poc`'s data layer, panel and execution, never in the dataset, with each mask behind a switch. Each step has:
  - synthetic tests, since the pilot touches few of these events;
  - a test in `tests/test_causality.py` that each mask reads only the event table and same-day fields;
  - a rebuilt agent cache;
  - an archived run;
  - a `FIXES.md` entry with the pilot's before-and-after.
- **Expected change on the pilot:**
  - small for decisions 1 and 2 (18 rows) and 4 (through $\Lambda_t$'s ranks);
  - larger for 5, which touches 10.4% of the pilot's rows.

## Not covered here

- The 10 securities outside the candidates with unexplained TradingView steps. They enter only $\Lambda_t$'s ranks, and were not checked (handoff note).
- Re-estimating A3's power projection. Part 4A says to re-estimate it "once the confirmatory panel is assembled", but its inputs include the pilot's HAC standard error and the pairwise correlation of counters' daily results, which would need the arms run. What it may use from the 218 before the freeze needs settling separately.
