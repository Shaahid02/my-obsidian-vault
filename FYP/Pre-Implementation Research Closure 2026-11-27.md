---
title: Pre-Implementation Research Closure
created: 2026-11-27
revised: 2026-11-29
status: current
written_against: "Vault working docs to 2026-11-26; fyp-poc at commit 9845346 (pulled 2026-11-29, fixes 0 to 14), reproduced independently; fyp-dataset extracted/ outputs built 2026-11-23 (regression suite 20 of 20 PASS); 59 review notes; targeted literature currency check run 2026-11-27"
tags:
  - working-doc
  - reconciliation
---

# Pre-Implementation Research Closure

> `[REVISED 29 NOVEMBER 2026]` The first version, 27 November, was written against `Claude outputs/PoC_after_review.zip`, which stopped at fix 13 (long and short positions). The repository now carries fix 14 (long-only positions, decided 24 November), which reverses the pilot's direction. Every PoC figure in this version comes from an independent re-run of commit 9845346, not from the report: on the same dataset outputs the 65 tests pass and `acceptance.txt` reproduces line for line. D1 to D5 are rewritten, and D9 and D10 are new.

## 0. What this note is

A sweep of the vault, the dataset repository and the PoC repository before the full implementation starts, to find what is still open on the research side, what has gone stale, and where two sources disagree. Filings and $A_F$ are out of scope, as asked.

**What was checked.**
- Every working document (Research Gap, Research Gap (Final Statement), Contribution to Knowledge, PoC Specification, PoC Build Plan, PoC Data Build, Dataset Reconciliation, the matrices status and audit notes, proposal notes 03 to 22), plus the two latest supervisor notes.
- The dataset README, DATA_CLEANING.md (DC-01 to DC-42) and every build and validation log, plus the three matrices as workbooks and all 59 review notes, by search.
- The PoC repository at 9845346, run end to end on the 15 dev counters: `run_agents.py`, then `run_arms.py` at five seeds with sweeps, plus a second full run at 112 bps.

Figures marked *recomputed* were computed independently, not copied from a log or report.

**What was not checked.** No review note was re-checked against its source paper. The literature check in D6 is targeted, not a sweep.

**How to read it.** Section 1 is where the pilot stands. Section 2 is the list of decisions to take before the build, each with its evidence and a proposal. Nothing in Section 2 is decided by this note. Sections 3 to 7 are conflicts, factual corrections, data risks and housekeeping, which are less a matter of judgement.

---

## 1. Where the pilot stands (reproduced)

Fifteen dev counters, three per float-adjusted quintile; 16 folds; the test span runs 2017-12-28 to 2026-06-30; five seeds; 50 bps per unit of position change; long-only. Figures are mean net return per fold.

| arm | net | gross | cost | turnover | hit | MCC | break-even cost (*recomputed*) |
|---|---:|---:|---:|---:|---:|---:|---:|
| $B_1$ equal weight | +0.156 | +0.794 | 0.638 | 128 | 0.533 | +0.067 | 62 bps |
| $B_2$ static learned | +0.129 | +1.032 | 0.903 | 181 | 0.531 | +0.068 | 57 bps |
| $B_3$ discounted inverse-MSE | +0.169 | +0.675 | 0.507 | 101 | 0.526 | +0.050 | 67 bps |
| $P$ state-conditioned | +0.172 | +1.001 | 0.829 | 166 | 0.536 | +0.069 | 60 bps |
| $O$ oracle | +0.236 | +0.951 | 0.715 | 143 | 0.534 | +0.063 | 67 bps |

**Rule.** FAIL on both halves. The median per-fold delta $P - B_1$ is +0.063, against a $B_1$ IQR of 0.486. On the daily P&L difference: HAC $p$ 0.845, bootstrap $p$ 0.858, per-fold $t$ $p$ 0.850. $P$ wins 9 of 16 folds.

**The position rule sets the direction.** The same code with long and short positions (fix 13) gives $P$ −0.231 against $B_1$ +0.175, with $P$ significantly below (HAC $p$ 0.016). The repository's FIXES.md discloses that long-only was adopted after a probe showed it reorders the arms in $P$'s favour, and concludes that the dev-universe long-only result is not confirmatory. I agree with that reading.

**One fold carries the aggregate.** These are per-fold deltas $P - B_1$ (*recomputed*):

| test start | $B_1$ | $P$ | $P - B_1$ |
|---|---:|---:|---:|
| 2017-12-28 | −0.298 | −0.320 | −0.022 |
| 2018-07-10 | +0.006 | +0.028 | +0.023 |
| 2019-01-14 | −0.086 | −0.098 | −0.012 |
| 2019-07-24 | +0.347 | +0.450 | +0.103 |
| **2020-01-29** | **+0.508** | **−0.470** | **−0.978** |
| 2020-09-24 | +1.102 | +0.748 | −0.354 |
| 2021-04-01 | +0.353 | +1.037 | +0.684 |
| 2021-10-08 | −0.003 | +0.142 | +0.146 |
| 2022-04-29 | +0.023 | +0.171 | +0.148 |
| 2022-11-04 | −0.443 | −0.477 | −0.034 |
| 2023-05-16 | +0.001 | +0.289 | +0.289 |
| 2023-11-16 | −0.119 | −0.013 | +0.106 |
| 2024-05-30 | +0.016 | +0.003 | −0.013 |
| 2024-12-03 | +0.619 | +0.465 | −0.155 |
| 2025-06-18 | +0.677 | +0.846 | +0.169 |
| 2025-12-19 | −0.211 | −0.047 | +0.164 |

The COVID fold, which opens 2020-01-29, is the single worst. With it, the mean delta is +0.017. Without it, the mean is +0.083 and the median +0.104. *My reading:* the regime where conditioning on measured state ought to help most is where the state-conditioned arm lost most. This is the regime decomposition note 14 promised, and it should be reported as a finding rather than smoothed into the aggregate.

**Cost.** At 112 bps, the CSE's statutory fee (see D3), every arm loses: $B_1$ −0.636, $B_3$ −0.460, $P$ −0.856. $P$ is then below $B_1$ on two of three tests (HAC $p$ 0.013), and $B_3$, the lowest-turnover arm, is best (*recomputed*, full run at five seeds). $P$ beats $B_1$ only below about 54 bps.

---

## 2. Decisions to take before the build

### D1. Declare a pre-registration v2 before the full run

> `[DECIDED 29 NOVEMBER 2026]` (a) to (e) adopted as one package. Written into [[07 Research Questions, Aim and Objectives]] Part 4A: pilot and confirmatory table, the 218-security confirmatory list, amendments register A1 to A7 (A4 to A7 and the ratification of A2 still PENDING), and the reporting commitments.

**Evidence.** The pilot has been run and seen, in both position rules. Fix 14, long-only, was adopted after a probe. The vault's pre-registration does not define the position rule at all: I found no long-only, long-short or short-selling rule in note 07, note 14 or the PoC Specification. *Market fact:* the CSE launched regulated short selling through stock borrowing and lending with effect from 6 November 2023, and only for listed companies meeting liquidity criteria. Short positions were therefore unavailable for most of the test span and restricted after it. Long-only has a reason independent of the probe, but the decision still post-dates it.

**The problem.** The full-universe run reuses the same 16 time windows. It is out of sample in the cross-section only, and CSE counters co-move, so the dev result is partly informative about the full result.

**Proposed.**
- (a) Call the 15-counter run the pilot.
- (b) Define the confirmatory set as the 218 candidates outside the dev universe.
- (c) Before any full run, freeze a "Pre-registration v2" block in note 07. It lists every change from v1 with its date and reason, tagged post-pilot: long-only, the $L_t$ recipe (D4), and anything taken from D3, D5, D9 and D10.
- (d) Report the v1 specification of $P$ on the confirmatory set beside any amended $P$.
- (e) Record the long-short pilot result beside the long-only one, as FIXES.md already does.

### D2. The margin half of the rule cannot be met at this effect size, whichever margin is used

**Evidence** (*recomputed*). The rule needs $\mathrm{median}_k(\Delta_k) > \mathrm{IQR}(R_{B_1,k})$. On the long-only pilot, $\mathrm{IQR}(R_{B_1,k}) = 0.486$, 3.1 times $B_1$'s own mean net return per fold. As a daily effect that is $0.486 / 125 = 3.9 \times 10^{-3}$, against a HAC standard error of $1.329 \times 10^{-4} / 0.196 = 6.8 \times 10^{-4}$: the margin needs about 5.7 standard errors, where the significance half needs about two. This is approximate, since the rule uses the median and the test uses the mean.

**My reading.** $B_1$'s fold-to-fold IQR is mostly common market variation across six-month windows, shared by both arms. It is therefore the wrong scale for a paired difference, and it does not shrink with more counters. The IQR of the paired deltas is 0.177. Under it the pilot still fails (median 0.063). So the choice does not rescue this result, which makes it a clean decision to take now. The supervisor raised the rule as High on 2 November.

**Options.** Keep the rule and report its power; scale the margin to the IQR of the paired deltas; or use a fixed economic margin. Any of these goes into D1's v2 block.

> `[DECIDED 29 NOVEMBER 2026]` **Fixed economic margin**, written into note 07 Part 4A as amendment A3. $P$ must beat $B_1$ by at least $\delta = 1.12\%$ a year in annualised excess net return on an equal-capital book: the daily mean per active counter, positions in $[0, 1]$, $P$ averaged over seeds. The HAC and stationary-bootstrap tests must also give $p < 0.05$. $\delta$ equals the CSE's statutory one-way fee, so it is set from the market, not from the pilot.
>
> **Correction to this note.** The 27 November version called the paired-delta IQR "a scale that fits the comparison". It does not. For roughly normal deltas, $\mathrm{median}(\Delta_k) > \mathrm{IQR}(\Delta_k)$ needs a per-fold effect above 1.35 standard deviations: a fold-level $t$ of about 5.4 over 16 folds, with no economic content. That is why it was not chosen.
>
> **Power** (*recomputed*): pilot HAC SE 1.34% a year at 11.7 active counters per day; pairwise correlation of per-counter differences 0.04; projected confirmatory SE about 0.86% a year; minimum detectable effect at 80% power about 2.4% a year. The pilot under the v2 rule: +0.13% a year (95% CI −2.50 to +2.77, $p$ 0.92) at 50 bps, and −4.02% a year ($p$ 0.005) at 112 bps. FAIL at both, the same verdict as v1.

### D3. The cost level decides the direction of the headline, so it has to be pre-registered from the CSE fee schedule

> `[DECIDED 29 NOVEMBER 2026]` (a) to (c) adopted; written into note 07 Part 4A as A4. The primary cost is 112 bps per side. The sweep is 0, 50, 112, 137, 162 and 212 bps. Trade-count-equalised comparisons are reported, not deciding. The test span appears to sit under one equity rate: the 2025 cess order keeps 0.072% on the first Rs 100 million, and the 2024 brokerage change applies only at Rs 1 billion and above. The equity rate in the January 2023 cess order is still to be checked. (d), cost inside the objective, was split out as A8 and decided the same day (see below). `[CHECKED 29 NOVEMBER 2026]` The 2023 cess order's text could not be obtained, but CSE and broker guides list the equity cess at 0.072% inside the 1.12% total both before it and after the 2025 order, so the test span is treated as under one rate, with the residual risk named in note 07.

**Evidence.**
- The CSE publishes a transaction cost of 1.12% for equity transactions up to Rs 100 million, with effect from 27 June 2017, stepping down above that. That is 112 bps per side, before spread or impact.
- The schedule changed inside the window. Press reports give a 0.82% total after a share transaction levy was removed, so one number for 2012 to 2026 is not right either.
- The vault commits to a cost sweep, but I have not found the levels fixed in any working document. The PoC's 50 bps primary is an in-build choice.

**What the reproduction shows** (*recomputed*):
- Every arm breaks even between 57 and 67 bps per side, so none earns money at the statutory fee.
- $P$ beats $B_1$ below about 54 bps and loses above it, significantly at 112 bps.
- At 112 bps $B_3$, the lowest-turnover arm, is best.

So the answer to RQ1 flips inside the plausible cost range. The sweep is not a robustness strip on this market; it is the result. Separately, note 14 commits to equalising trade counts before comparing arms, and the PoC does not: $P$'s turnover is 30% above $B_1$'s.

**Proposed.**
- (a) A dated fee schedule from CSE sources as the statutory floor, with the pre-June-2017 schedule sourced before use.
- (b) Primary cost = statutory fee; spread and impact proxies on top as the sweep; 50 bps kept as a reported sensitivity.
- (c) The trade-count-equalised comparison note 14 promised.
- (d) A decision on C4, cost inside the decision objective (PoC Specification §6.5). The pilot is the strongest argument for it so far, and `Orchestrator.propose` already returns the hook. Building it after the pilot is a v2 amendment.

### D4. $L_t$: ratify the recipe deviation, and settle EDGE's role

> `[DECIDED 29 NOVEMBER 2026]` As proposed; note 07 Part 4A, A2 ratified. $L_t$ is the equal-weight composite, with `L_pca` as robustness. EDGE and CHL are descriptive series under DC-38 only: out of the state vector, the agents and the cost model. C4's screening rule stands unchanged.

**Evidence.** Pre-registration (note 07 Part 4, Research Gap (Final Statement), Research Matrices Status) defines $L_t$ as PC1 of Amihud, turnover ratio, zero-return frequency and the high-low range. The PoC deviated twice and records both deviations (fix 1):
- The range was removed: built as a 20-day Parkinson range, it correlated at 1.0 with $V_t$.
- PC1 was replaced by the equal-weighted mean of signed expanding z-scores: 389 of 1,495 refits loaded a "higher means worse" input negatively, so $L_t$ flipped sign.

**$L_t$'s ablation sign is not stable.** Removing $L_t$ from the regressors:
- long-short: improves $P$ by +0.053;
- long-only: worsens it by 0.051;
- long-only with `L_pca`: improves it by +0.033.

The one stable liquidity effect is the coupling on $A_T$: removing it costs 0.022 long-only and 0.026 long-short. *My reading,* scoped to 15 counters: SQ1's mechanism, liquidity discounting trust in the price-derived agent, holds its sign across both position rules. $L_t$ as a general softmax regressor does not.

**The EDGE conflict.** Research Gap (Final Statement), Contribution C4 and PoC Specification Part 1 demote EDGE to last resort, under a screening rule: do not adopt a measurement whose output cannot be checked on the market it is applied to. DC-38 (6 November, later) adopts EDGE on the cleaned layer as the main spread run, and the PoC config names EDGE or CHL as a candidate $L_t$ input. These cannot all stand.

**Proposed.**
- Ratify the equal-weight $L_t$ in v2, with `L_pca` as robustness.
- Keep EDGE and CHL as descriptive series under DC-38 and out of the state vector, which keeps C4's screening rule true.
- D9 is the larger $L_t$ question.

### D5. Abstention is exercised for one agent only; $\phi$ and the exposure policy are not open

> `[DECIDED 29 NOVEMBER 2026]` (a) to (c) adopted. Written into note 07 Part 4A as A5.
> - **(a)** $\phi = 0.05$ and hold are recorded as the v1 values. PoC Specification Part 10 (rows for $\phi$, exposure and the volatility estimator, with pointers on the margin, $L_t$ and universe rows) and Part 13 (items 1 and 2) are corrected, as is the "Still open" list in the fyp-poc FIXES.md.
> - **(b)** $A_V$ and $A_L$ abstain when they do no better than their own naive benchmark over a trailing window. For $A_L$: loss ratio $\ge 1$ against a coin flip over 125 calls. For $A_V$: rolling QLIKE no better than trailing historical variance over 250 days. On the pilot they would abstain on 43% and 39% of their rows, and the system on 8.4%.
> - **(c)** $U2 \ge 1$ is unchanged in v1 and v2, and its pilot behaviour is reported as a finding.

**Evidence.**
- Coverage is 1.000 in every arm, because only $A_T$ has an abstention rule. C3, the abstention channel, is therefore untested beyond $A_T$, and the exposure policy has no effect in the pilot.
- The one rule that exists removes the most accurate channel: $A_T$ abstains on about 53% of usable rows under $U2 \ge 1$, with a hit rate of 0.5345 on those rows, above $A_V$ (0.4992) and $A_L$ (0.5109) on all of theirs.

**A conflict that resolves in the pre-registration's favour.** PoC Specification Part 10 (revised 1 November) says no value for $\phi$ exists anywhere in the vault, and the PoC's FIXES.md still lists $\phi$ and the exposure policy as OPEN. That is not right: PoC Build Plan §3 (18 October) and note 07 Part 4 fix $\phi = 0.05$ as the pre-registered primary and the exposure as **hold**, both before any run. The PoC used 0.05, so the pilot ran at the pre-registered value. On the long-only run the knee of the $\phi$ sweep also falls at 0.05.

**Proposed.**
- (a) Record $\phi = 0.05$ and hold as v1 values. Correct PoC Specification Part 10 and the PoC's open-items list.
- (b) Pre-register abstention rules for $A_V$ and $A_L$ in v2, so that C3 is tested at all.
- (c) Keep $U2 \ge 1$ in the v1 arm; any changed $A_T$ rule is a declared v2 arm.

### D6. The gap statement needs updating for post-cutoff work, and one claim conflicts with two review notes

> `[CLOSED 29 NOVEMBER 2026, NOT PURSUED]` By decision: no further updates to the gap statement on the basis of literature or papers. Research Gap (Final Statement) and Contribution to Knowledge are not edited from this section, and the gap statement may instead change with implementation results.
>
> **Known and deliberately not acted on**, recorded so that nothing is dropped silently:
> 1. Sub-gap 1 claim 4 ("No allocation system puts cost inside the objective") conflicts with the Guo et al. and FreQuant review notes. Under the project rule, the notes win where they conflict.
> 2. Market Regime Council (arXiv 2605.24490, 2026) bears on the main gap's "nothing adapts influence to measured conditions" sentence.
>
> Both should be in view when the gap statement is next revised after implementation.
>
> **Moved to the deferred write-up list below**, because they come from the v2 design decisions, not from literature: the C4 restatement (A8), the C1 lineage sentence (A7), and the line 108 trust premise (D9 diagnostic).
>
> The rest of this section is kept as the record of what was found.

**Post-cutoff literature.** The gap statement carries a 2026-03-09 cutoff and asks to be re-checked. A targeted check found one paper close to the main claim.

**Market Regime Council** (Pei, Ge, Zheng and Cartlidge, arXiv 2605.24490, 2026):
- *Paper's design:* three specialist LLM agents on separate information channels, all on one Qwen3-VL backbone. Per-period Shapley credit, mixed with a uniform prior. Each agent's weight is multiplied by a regime scalar, interpolated from a continuous price momentum-to-volatility score, with hand-set bull, neutral and bear anchors. One shared portfolio, with equal weight as a baseline.
- *Evidence:* 13 crypto assets, 2023-03 to 2025-12. Sharpe 1.51 against equal weight's 1.14 at 0 bps, narrowing to 1.23 against 1.13 at 10 bps.
- *My reading:* the sentence "Nothing in the literature I have covered adapts an agent's influence ... as a function of measured conditions outside the agent" no longer holds. What separates this project, stated as clauses rather than novelty:
  - methodological heterogeneity, against one shared backbone;
  - a learned $f$, against hand-set anchors;
  - a multi-variable conditioning set, against one price score;
  - structural confidence;
  - a cost-aware equity evaluation, against a 0 bps crypto primary.

  It is also a second instance of an edge over equal weight shrinking as cost is charged, which is this pilot's pattern too (D3).

**Near neighbours on the performance-reactive side**, read at summary level only:
- a CSI 300 hierarchical system (arXiv 2510.21147, October 2025) whose PPO weights four agents on agent-performance state only;
- Agent4Crypto (arXiv 2611.12269), with a PPO gate over trader styles.

Both are published instances of the $B_3$ class. That matters more now, since $B_3$ is the strongest arm at the statutory fee.

**Conflict with review notes.** Research Gap (Final Statement), Sub-gap 1 claim 4 reads "No allocation system puts cost inside the objective. Every one deducts it afterwards." The Guo et al. note records the cost term entering the objective linearly, and the FreQuant note records fee-adjusted rewards. The notes win. What survives: in the reviewed set, cost enters objectives as a constant rate, and I have not found a state- or depth-dependent cost inside an allocation objective. Contribution C4 already says this; the gap statement contradicts it.

**A premise the pilot does not support** (`[ADDED 29 NOVEMBER 2026]`, from the D9 diagnostic). Research Gap (Final Statement) line 108 argues "one measurement, two uses": in a thin market the price series feeding $A_T$ is noisier, so liquidity should lower trust in it. On the pilot, $A_T$'s directional accuracy is higher on thinner counters and on days liquidity is worse than usual (15 counters, development data). The "two uses" argument can stand, but its trust half should be restated as a hypothesis to be tested, not a mechanism to be assumed, and scoped: thinness may raise apparent accuracy through stale-price runs while lowering what can be traded at that price. The confirmatory run's $A_T$ hit rate by $L_t$ and $\Lambda_t$ tercile (note 07 Part 4A, A6) is the test.

**Proposed.**
- Add MRC to Prior Work Contrast and to the main-gap tables in Research Gap (Final Statement) and Contribution C1.
- Restate line 108's trust premise as above.
- `[ADDED 29 NOVEMBER 2026]` Restate Contribution C4 per A8. It becomes "a fee-aware, liquidity-conditioned execution layer, fitted on net return and shared across arms". The nonlinear depth-conditioned cost in Guo et al.'s transaction remainder factor and the participation-rate sweep move to future work, conditional on a validated spread measurement. This also removes the tension between C4 and its own screening rule.
- Restate Contribution C1's FFORMA lineage sentence per A7: the loss changed, not the feature-to-weight map.
- Restate the main gap in clause form, revisit the self-rated 4 / 5, and move the cutoff to 2026-11-27, stated as targeted.

### D7. Persistence: run PoC-B or formally descope C5

> `[DECIDED 29 NOVEMBER 2026]` **Run it.** Pre-registered in PoC Specification Part 3, B.4, before any data was loaded. It has four arms on the source paper's Allocation 1: unscaled, the paper's 50-day EWMA, GARCH(1,1) and FIGARCH(1, $d$, 1), with the last two on the same 21-day forecast horizon. GARCH is added as a control, so the persistence claim rests on FIGARCH against GARCH. 10 bps is the primary cost. A reproduction gate comes first. Gate 0.1 (quantile AR(1) on $L_t$) is recorded as dropped. **Blocked on data:** this workspace cannot download market data, so daily adjusted closes for VTI, AGG and DBC and the VIX index level, 2006-01-01 to 2020-04-30, have to be supplied.

PoC-B, the four-ETF reproduction that would turn Sub-gap 2 from a hypothesis into a result, has not been run. RQ3 was withdrawn on 24 October. In the pilot, removing $P_t$ moves $P$ by +0.0005, and the stability of $\hat d$ over rolling windows is not reported. Gate 0.1 (quantile AR(1) on $L_t$) was never run. **Proposed:** schedule PoC-B as a bounded task, or move C5 to future work in Contribution to Knowledge. Record Gate 0.1 as dropped either way.

### D8. Return basis: DC-41 supersedes five vault notes

> `[DECIDED 29 NOVEMBER 2026]` Done as proposed. Six lines in notes 11, 12 (the benchmark callout and open question 3), 14, 17 and `_Proposal Notes Index` (B5) are marked `[SUPERSEDED 29 NOVEMBER 2026]` with DC-41's decision and reasons. The earlier reasoning is kept as record, not deleted.

DC-41 (6 November) makes price-only `adj_close` against the ASPI primary, with `tr_close` against ASTRI as robustness. The PoC follows it. Notes 11, 12 (line 152), 14 and 17 and `_Proposal Notes Index` (line 234) still say `tr_close` against ASTRI. **Proposed:** record DC-41 in those notes, keeping their reasoning as superseded text.

### D9. $L_t$ measures "less liquid than usual for this counter", not "thin"

> `[DECIDED 29 NOVEMBER 2026]` Both components; written into note 07 Part 4A as A6. $L_t$ stays as the within-counter deviation and keeps the coupling on $A_T$. A new as-of cross-sectional level $\Lambda_t$ is the mean percentile rank of the three liquidity inputs over a trailing 250-day window, across every equity security with at least 60 traded days in that window, centred to $[-0.5, 0.5]$. It enters $x_t$ as a fifth regressor, taking $P$ from 11 to 13 parameters. SQ1's wording is unchanged.

**Evidence** (from the PoC's second review, *recomputed*). $L_t$ is z-scored within each counter's own expanding history. Across the 15 dev counters, the correlation between trading frequency and mean $L_t$ is −0.37. HUNT, traded on 61% of days, averages −0.21; SFIN, traded on 99%, averages the same −0.21. The orchestrator is fitted pooled across counters.

**Why it is a research decision.** Research Gap (Final Statement) and SQ1 argue about thin counters: weight the price-derived agent down where the book is thin. The state variable as built mostly measures time variation inside a counter. Read as it stands, the pilot tests "is this counter quieter than its own normal", which is a different question.

**Options.**
- Keep $L_t$ as a within-counter deviation and restate SQ1 accordingly.
- Add an as-of cross-sectional level next to it, for example the counter's expanding pooled rank on Amihud across the candidate set at $t$.
- Condition on the float-adjusted stratum, which DC-36 already builds, though it uses whole-sample medians and would need an as-of version.

Whichever is chosen goes into v2. It changes what SQ1 can claim more than any other open item.

> `[DIAGNOSTIC, 29 NOVEMBER 2026]` Pilot data, development use only. This is $A_T$'s directional hit rate on its voting and abstaining rows (25,536 scored rows, 15 counters), against the next traded close:
> - **By within-counter $L_t$ tercile:** 0.530 when more liquid than usual, 0.546 mid, 0.553 when less liquid than usual.
> - **By as-of liquidity level:** the trailing 250-day traded fraction, in terciles: 0.556 thin, 0.546 mid, 0.527 liquid.
> - **Linear probability model with both standardised, standard errors clustered by counter:** within-counter deviation +1.1 points per SD (SE 0.3); level −0.7 points per SD (SE 0.4). The two correlate at −0.10.
>
> *My reading:* the premise in Research Gap (Final Statement), that a thin market's price series is noisier and so deserves less trust, is not what the pilot shows for directional accuracy. $A_T$ is more accurate where and when liquidity is worse. That fits stale prices on thinly traded counters moving in predictable runs, which a technical agent can forecast but usually cannot trade at the stale price. If so, thinness raises apparent accuracy and raises cost at the same time, and a state vector with only the within-counter component cannot represent that trade-off. Fifteen clusters, so a direction, not a result.

### D10. The orchestrator's objective and penalty shape the result

> `[DECIDED 29 NOVEMBER 2026]` Note 07 Part 4A, A7.
> - State inputs are standardised on the training window. The before-and-after effect is reported from the first implementing run.
> - The objective becomes the squared error of the combined view, with the same target, `LOSS_SCALE`, conviction scales, floor and parameters. *Reason:* FFORMA's weighted sum of individual losses equals the combined error plus the agents' weighted disagreement (the ambiguity decomposition, checked numerically). Minimising it therefore penalises disagreement and drives the fit to corners.
> - An entropy-regularised form was not chosen, because it adds a second penalty to tune.
> - $P_{v1}$ with the linear objective is reported beside $P_{v2}$.
> - Deferred write-up item (see the list after Section 7): Contribution C1's FFORMA lineage sentence should note that the loss changed, not the feature-to-weight map.

**Evidence** (second review, not re-run here).
- The FFORMA objective is linear in the weights, so its optimum is a corner held back only by $\phi$ and the L2 penalty. $P$ puts more than 0.8 on one agent on 52% of rows. In the long-short run its combined forecast has a higher squared error than $B_1$'s (0.640 against 0.550).
- The state inputs are not standardised before the L2 penalty: training standard deviations are 1.05 for $L$, 0.24 for $V$ and 0.14 for $P$. In a long-short probe, standardising moved $O$ from −0.109 to +0.109 and $P$ from −0.231 to −0.209. So the oracle gap, the project's own "estimation cost" figure, is partly an artefact of the penalty.

**Proposed.**
- Standardise the state inputs as a correctness fix, declared in v2 with its before-and-after effect.
- Decide in v2 whether the objective stays linear, recorded as a finding about FFORMA on this market, or becomes a squared-error or entropy-regularised form. That is a design change and needs the same declaration.

---

## 3. Conflicts found, and which source wins

| Item | Source A | Source B | Resolution |
|---|---|---|---|
| Cost inside the objective | Research Gap (Final Statement) Sub-gap 1 claim 4: no allocation system does it | Guo et al. note (cost enters the objective linearly); FreQuant note (fee-adjusted rewards) | **Notes win.** Rescope, see D6 |
| Main gap, "nothing adapts influence to measured conditions" | Research Gap (Final Statement), cutoff 2026-03-09 | Market Regime Council, 2026 | Rescope to clauses, see D6 |
| Position rule | Vault: not defined | PoC fix 14: long-only, decided 24 November after a probe | Record in v2, see D1 |
| $\phi$ and exposure policy | PoC Specification Part 10 and the PoC's FIXES.md: open | PoC Build Plan §3 and note 07 Part 4: 0.05 and hold | **Build Plan and 07 win** (earlier and explicit). See D5 |
| Volatility estimator | PoC Specification Parts 10 and 13: to fix | Note 07 Part 4, Build Plan §3, PoC: Parkinson, frozen | Parkinson. Update Part 10 |
| $L_t$ recipe | Note 07, Research Gap (Final Statement), Matrices Status: PC1 incl. high-low range | PoC fix 1: equal-weight z-mean, no range | Ratify as a declared deviation, see D4 |
| What $L_t$ measures | Research Gap (Final Statement), SQ1: thinness | PoC: within-counter deviation | See D9 |
| EDGE | Research Gap (Final Statement), C4, PoC Spec Part 1: last resort, screening rule | DC-38: main spread run; PoC config: candidate $L_t$ input | See D4 |
| Return basis | Notes 11, 12, 14, 17, Index: `tr_close` vs ASTRI | DC-41: `adj_close` vs ASPI | DC-41 (later, user decision). **Recorded in all five notes, 29 November** |
| Conformal depth constraint | Note 07 Part 4 table: "no longer constrained" | Same note's thin-strata section; PoC Spec Part 10: depth threshold | Depth threshold, as the PoC implements it |
| Trade-count equalisation | Note 14: equalised before comparison | PoC: not equalised | Implement, see D3 |
| Data-build decisions 1, 4 and 8 | PoC Data Build §8: open or unmarked | DC-37, DC-38; PoC fixes 6 and 11 (traded-day returns) | Mark decided |
| FIXES.md | `Claude outputs/FIXES.md` (23 November, to fix 13) | Repository FIXES.md (to fix 14 and the second review) | Repository wins. **Replaced 29 November** |

---

## 4. Factual corrections

**Per-counter depth is span, not trading days.** The vault's "median roughly 3,400 days, 10th percentile 1,081" (note 12, PoC Specification, PoC Build Plan) matches `window_aligned_days`, the calendar span: median 3,442 and p10 1,081 over the 355 core (*recomputed*). Days actually traded are lower: median 2,723 and p10 900, with 71 core securities under 1,250. For the 233 candidates it is median 3,130 and p10 2,241, and none is under 1,250 by the window end. So inside the experiment the conformal depth threshold bites only as-of on early rows. The "thin end" framing also has to be scoped to what the candidate screen keeps: counters trading on at least 60% of days.

**The 46 against 359 residual closes.** The API scrape has 334 per-security files: 292 .N, 21 .X, 17 .R, 2 .P and 2 .U (*recomputed*). So 313 voting and non-voting securities are shared, each matching an official symbol. 46 of 359 equity securities (12.8%) are absent from the API, and 44 of the 357 in-window (12.3%); the other two are HDEV and SUGA, which last traded in 2011. Five of the absent still trade in 2026. The D22 breakdown "283 .N, 21 .X, 2 .P, 17 .R" is wrong: 323 is the company count in `all_companies.json`, not the file count.

**Contribution K5 still describes D22** (323 securities, 829,070 observations). Since 24 October the panel is D27: 355 core, 233 candidates, 853,535 universe rows.

**Dataset Reconciliation §7, D17 profiling "not computed".** It is computed: `extracted/liquidity/strata.csv` and `extracted/profile/security_profile.csv`.

**Free float has local measurement now.** Research Gap (Final Statement) infers thin float from an ownership study. Item 17 measures it: median float 24.5% over 350 core securities, 51% under 25% (*recomputed*; DC-36).

**Test span.** The first test day is 2017-12-28, not "roughly mid-2018". The COVID fold runs 2020-01-29 to 2020-09-23 (*recomputed*).

**Forecast combination dead zone.** The review note computes the $O(T^{-1/4})$ zone as about 0.23 at 374 days. At the 1,250-day training window it is about 0.17. With three agents equal weight is 0.33. The note's conclusion, that the comparison should move to the index track, no longer follows.

**PoC README.**
- ~~Line 70 still lists the high-low range as an $L_t$ input.~~ Fixed 29 November, see Section 6.
- ~~Line 80 gives the $\phi$ knee as 0.02; the long-only report gives 0.050.~~ Fixed 29 November.
- ~~The $L_t$ comment in `config.py` still describes PC1 (also on the repository's own list).~~ Fixed 29 November.

---

## 5. Data risks the build has to carry

**Solid.**
- The regression suite passes 20 of 20, and the calendar matches the official count on 17 of 17 years.
- Close agreement with the API is 99.93% over 817,322 rows, and 516 of 516 corporate-action events are mapped.
- Shares outstanding are within 1% of item 16 on 96.4% of security-years.
- The universes reproduce: 359 equity, 355 core, 233 candidate.

**Risks**, counted over the 233 candidates in the test span (*recomputed*):
- **146 corporate actions with approximate ex-dates** (101 scrip, 45 rights). The README advises dropping or flagging a few days around them; the PoC does neither.
- **Rights from 2022 are over-adjusted on thin counters.** The adjustment reduces the jump in only 18 of 37 material events, and the median absolute log return rises from 0.049 raw to 0.100 adjusted. Mask these rather than trust them.
- **192 adjusted moves above 35%** in 55 candidates, 65 of them above Rs 1. The PoC has no jump flag or winsorisation.
- **169 TradingView steps with no matching event**, in 17 securities: possible missing corporate actions. Check those 17 before they enter the confirmatory set.
- **Block transfers:** 93 traded days with stripped turnover above 20% of shares outstanding. $L_t$'s turnover input does not winsorise them.
- **The tick-size break of January 2021** is structural under DC-38, but the methodology does not list it. It affects the high-low range, $V_t$ and any spread estimate.
- **1,425 dividend ex-dates** enter price-only labels as mechanical drops. Low priority, since they are paired across arms.

**PoC defects already on the repository's list**, worth carrying into the build plan because two of them touch causality:
- $A_V$'s signal at $t$ uses the variance forecast for $t$ rather than $t+1$.
- On thin counters the last training row can resolve inside the test window (no purge gap).
- `build_state`'s `ret_adj` binding can stop an `--all` run.
- A5 prints PASS unconditionally.

---

## 6. Housekeeping

**Done 29 November 2026.** Each item as listed on 27 November, then what was done.

| Item | Done |
| --- | --- |
| The 374-day figure in six review notes | Revised in place with `[CORRECTED 29 NOVEMBER 2026]` markers, own-reading sections only; no paper claim or evidence changed. Current figures: 233 candidates, median about 3,130 traded days, p10 about 2,241, 71 of 355 core counters never reaching 1,250, index track about 3,900 days. Two readings changed with the numbers: the dead zone is about 0.17 at 1,250 days, so the case for moving the comparison to the index track no longer follows, and the adaptive conformal recipe transfers per row once a counter has 1,250 traded days |
| The 12 mirrored cells in the Literature Survey sheet | Corrected in both `Literature Survey Matrix.xlsx` and `Consolidated Research Matrix.xlsx`, with inline markers and a dated amendment in the Read Me. No row recoloured, so the colour key stays true. Two further cells in the Consolidated workbook's Research Gap Analysis sheet (K2, M2) carried the 3,400-day span as traded days and now carry a marker too. P35's "374,000 shares" is a share count and was left alone |
| Em dashes | Removed from all ten files listed. Clause breaks became commas, colons or brackets by context, headings take a colon, and empty table cells read "none" or "n/a". No heading that changed is the target of a link anywhere in the vault |
| `_Corpus Index` | The 37 dashes were the generator's placeholder for an empty property, against the index's own rule that a blank cell means unfilled. Regenerated from the notes' properties with blanks; the coverage counts are unchanged. One row's link now uses the note's exact title case |
| Absolutes in the two gap documents | "nobody designed and nobody analysed" now reads "the paper does not set out to design and does not analyse", in both. A wording fix under the language rule only; no claim changed, consistent with D6 |
| Coherence audit | Closed, with a dated callout; the body is kept as the record of 18 October |
| Two gap documents both `status: current` | `Research Gap.md` is now `status: working-record`, with a callout naming the Final Statement as the document note 07 is written against |
| PoC Specification Part 10 universe row | Done earlier the same day. The $L_t$ row's "A2, ratification pending" now reads ratified, and note 07 Part 4A carried the same stale phrase, also fixed |
| PoC README and `config.py` (from Section 4) | README: $L_t$ inputs row drops the high-low range and names the equal-weight composite; the primary-metric row says hold, not "held flat"; the $\phi$ paragraph says both values were pre-registered and gives the knee as 0.050. `config.py`: comments only (the parse tree is unchanged), for the $L_t$ recipe, the ~3,400-day span and the two OPEN markers |
| Vault `Claude outputs/FIXES.md` (from Section 3) | Replaced with the repository version (fix 14, the second review and the 29 November correction to "Still open") |

Still stale in the PoC README, deliberately: the margin-rule row describes the v1 rule the code still runs. It changes when A3 to A8 are implemented, not before.

---

## 7. Suggested order

1. ~~D1 and D2 first.~~ Done 29 November: note 07 Part 4A. Every later decision goes into its amendments register.
2. ~~D3 and D9 next.~~ Done 29 November: note 07 Part 4A, A4 and A6. C4 (cost inside the objective) is split out as A8 and still open.
3. ~~D4, D5 and D10.~~ Done 29 November: note 07 Part 4A, A2, A5 and A7. A8 decided the same day: a shared fee-aware no-trade band widened by $\Lambda_t$. **Nothing is pending in note 07 Part 4A; it is ready to freeze** once the PoC implements A1 to A8, and before any confirmatory run. D8 and the Section 3 table are corrections that need no decision.
4. ~~D6~~ closed 29 November, not pursued. ~~D7~~ decided 29 November: PoC-B runs, pre-registered in PoC Specification B.4, waiting on ETF data. ~~D8~~ done 29 November.

**Status, 29 November: D1 to D10 are all decided or closed.** What remains is build work, not research decisions:
- implement A3 to A8 and the two causality fixes, then freeze note 07 Part 4A with a date;
- run PoC-B once its data is supplied;
- the Section 5 data masks;
- the Section 6 housekeeping;
- the deferred write-up items, after implementation.
5. The Section 5 masks and the two causality defects before the confirmatory run. Section 6 alongside the build.

The agent set and the conditioning set remain provisional throughout, and the pilot does not change that.

### Deferred write-up items, to revisit after implementation

`[ADDED 29 NOVEMBER 2026]` These follow from the v2 design decisions, not from literature. They are held until implementation results are in, since the wording may change with them. No working document has been edited for them.

| Item | Source | What would change |
|---|---|---|
| Contribution C4 | A8 | From "depth-conditioned execution cost inside the allocation objective" to a fee-aware, liquidity-conditioned execution layer shared across arms; the nonlinear cost curve and the participation sweep become future work |
| Contribution C1, FFORMA lineage | A7 | The loss changed (combined squared error); the feature-to-weight map did not |
| Research Gap (Final Statement) line 108, the trust premise | D9 diagnostic | "Thin means noisier, so trust less" restated as a hypothesis the confirmatory run tests, since on the pilot $A_T$'s directional accuracy was higher where liquidity was worse |
| The January 2021 tick-size break, as a stated limitation `[ADDED 12 DECEMBER 2026]` | Section 5; checked and decided 12 December 2026 (Implementation Handoff, "Before the confirmatory run") | The methodology's limitations state the break, which the methodology does not list at present: on 2021-01-08 the tick above Rs 100 went from Rs 0.10 to Rs 0.25, and it stayed Rs 0.10 at or below Rs 100. The break is not masked. $V_t$'s estimator (and $A_T$'s `range_20`, the same estimator) showed no shift beyond the ordinary variation between periods: against securities whose tick did not change, +0.088 in log $V_t$ relative to close-to-close volatility with 120 traded days either side and +0.043 with 60, inside the range at 7 placebo dates. An effect of that size is not ruled out. Scoped to counters priced above Rs 100 (on the pilot, HUNT, SOY and UAL; YORK straddled it). This item follows from a data check, not from a v2 design decision |

---

**Sources outside the vault.**
- Colombo Stock Exchange, Transaction Costs. https://www.cse.lk/pages/transaction-costs/transaction-costs.component.html
- EconomyNext, on the removal of the 0.3% share transaction levy. https://economynext.com/sri-lanka-share-trading-costs-still-high-volumes-low-3589/
- Daily Mirror, CSE to introduce regulated short selling via stock borrowing and lending from 6 November 2023. https://www.dailymirror.lk/print/business-news/CSE-to-introduce-regulated-short-selling-via-stock-borrowing-and-lending-from-Nov-6/273-270014
- Pei, Ge, Zheng and Cartlidge, Market Regime Council, arXiv 2605.24490. https://arxiv.org/abs/2605.24490
- Hierarchical AI Multi-Agent Fundamental Investing, arXiv 2510.21147. https://arxiv.org/abs/2510.21147
- Agent4Crypto, arXiv 2611.12269. https://arxiv.org/abs/2611.12269

**Related notes.** [[Research Gap (Final Statement)]], [[Contribution to Knowledge]], [[PoC Specification]], [[PoC Build Plan]], [[Dataset Reconciliation 2026-11-01]], [[07 Research Questions, Aim and Objectives]], [[14 Evaluation and Experimental Design]], [[02-11-2026]]; fyp-poc `FIXES.md` and `acceptance.txt` at 9845346.
