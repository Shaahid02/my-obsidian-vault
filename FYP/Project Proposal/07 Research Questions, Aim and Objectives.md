---
status: current
created: 2026-10-23
revised: 2026-11-29
written_against: "[[Research Gap (Final Statement)]]; [[Contribution to Knowledge]]; [[PoC Specification]]; [[29-09-2026]]; [[Week 4]]; [[Pre-Implementation Research Closure 2026-11-27]]; fyp-poc 9845346"
tags:
  - working-doc
  - proposal
---
*Created 23 October 2026, for slide 7 of the PP live presentation template. The aim, research questions and objectives have been outstanding since 20 September and were rated 1.0 in two separate audits. Nothing here is new research: every question below already exists somewhere in the vault as a candidate wording, and this note selects, sharpens and connects them. Proposed values are marked provisional and can be overruled. Sentiment is out of scope throughout.*

---

## Why this note exists

The research record is strong and the chain that the rubric actually assesses is not. [[29-09-2026]] §11.3 sets the gate as **Gap → RQ → Objective → Requirement → Data → Acceptance/Evaluation fully traceable**, and the first two links have never been written down. Everything downstream, the requirements note and the evaluation protocol in particular, traces back to this note, so it goes first.

> [!NOTE]
> Candidate wordings existed in five places: [[13-09-2026]] §4.3 and §6.9, [[20-09-2026]] §6.2, [[29-09-2026]] §7.1, and [[Week 4]] §2.4. The job here was choosing between them and scoping each one to what the planned experiments can actually answer.

---

## Part 1. The aim

One sentence, build and evaluate. **Approved 24 October, with one word changed.**

> **To design, implement and evaluate a market-state-conditioned orchestration operator that continuously varies the influence of methodologically heterogeneous financial agents over a single shared decision, and to establish, on Colombo Stock Exchange data under a cost-aware and regime-decomposed protocol, under what conditions it earns its place against fixed, static learned and performance-reactive weighting.**

Three things it is doing deliberately. It names an artefact, so the software engineering spine has something to attach to. It names the comparison rather than claiming an improvement, so a null is inside the aim rather than outside it. And it scopes the evidence to one market and one protocol, which is what the language rule requires.

**The word that changed, and why.** It previously read *"to establish ... whether that conditioning earns its place"*. An aim is not a research question, so *whether* broke no rule, but it sat oddly beside a main question framed as *how* and *under what conditions*, and that is the kind of inconsistency an examiner notices without being able to name. *Under what conditions* costs one word and removes it. The same change is made to the project goal in [[03 Problem, Goal and Outcomes]] Part 4.

---

## Part 2. Research questions

> [!important]
> **Restructured 24 October against the supervisor's formatting guideline.** Two rules apply. There is **one main research question** and the rest support it. And **no question, main or supporting, may be answerable yes or no**: each has to admit investigation of how something can be achieved, under what conditions it works, what has to be overcome, and what follows if the initial approach does not succeed. A negative finding is a legitimate contribution provided the question was not framed so that a negative answer ends the inquiry.
>
> The previous RQ1 failed that rule. It read *"Does continuously varying the influence ... produce better decisions than ..."*, which resolves to yes or no. It is reframed below. The previous RQ2 already passed, because it was taken in the supervisor's own wording from [[29-09-2026]] §7.1 and begins *"How should ..."*.

### The main research question

> **MRQ. How should the influence of methodologically heterogeneous financial agents be adapted to measured market state when those agents resolve to a single shared decision, and under what market conditions does such adaptation earn its place against fixed, static learned and performance-reactive weighting?**

| | |
|---|---|
| **Where it comes from** | [[13-09-2026]] §4.3 and §6.9, sharpened by the surviving claim in [[29-09-2026]] §3.1, and independently converged on by the panel in [[Week 4]] §2.4 |
| **How it is answered** | The five-arm comparison, $B_1$ equal weight, $B_2$ static learned, $B_3$ discounted inverse-MSE with no market state, $P$ the proposal, $O$ oracle, run over byte-identical cached agent outputs, with one ablation per state input |
| **What counts as an answer** | A specified weighting form with its functional choices justified, plus a cost-adjusted decision-level comparison against $B_1$ at a pre-registered margin, with class balance and Matthews correlation on the same row, HAC-adjusted and bootstrap tested, and attributable per-input deltas |
| **Why it is not binary** | The first clause asks for a design and its justification, which has to be answered whatever the comparison shows. The second clause asks **under what conditions**, not whether, so a result that holds only in stressed regimes or only above a liquidity threshold is an answer rather than a failure |
| **What the investigation does if adaptation does not earn its place** | Four routes, each pre-specified. The per-input ablations identify which state inputs carry signal and which do not. The oracle gap separates a wrong hypothesis from a hard estimation problem. The quiet against stressed decomposition establishes whether the mechanism is regime-specific rather than inert. The agent error correlation establishes whether the pool was heterogeneous enough for any weighting to matter. Each of those is a reportable finding |
| **The arm that threatens it most** | $B_3$. If reacting to recent agent performance does as well as conditioning on measured exogenous state, then state conditioning is not earning its place on this market, and establishing that is a result |

### Supporting questions

Two, each supporting the main question by establishing a mechanism the main question then evaluates.

> **SQ1. How should a multi-agent decision system alter both execution behaviour and the influence of price-derived agents when market liquidity deteriorates?**

| | |
|---|---|
| **Where it comes from** | [[29-09-2026]] §7.1 verbatim, with §7.4 supplying the coupling $C'_{T,t} = C_{T,t} \cdot g(L_t)$. The supervisor framed it deliberately to move the question away from cost modelling and back into decision systems |
| **How it supports the main question** | Liquidity is one of the four state inputs, and it is the input with the clearest local evidence. This question establishes the mechanism by which that input acts, which the main question then evaluates |
| **How it is answered** | The A3 sensitivity sweep, freezing a date and sweeping $L_t$ over its observed range to record $\partial w / \partial L$, plus the two separating ablations $P - \text{LiquidityReliability}$ and $P - \text{CostObjective}$, plus the participation-rate sweep |
| **Why it is not binary** | It asks how the system should alter two distinct behaviours, so the answer is a specification plus a measured sensitivity, and the separating ablations attribute any effect to the trust channel, the execution channel, or both |
| **What the investigation does if the coupling adds nothing** | The two ablations distinguish an inert trust channel from an inert cost channel. The proxy limitation below bounds what could have been detected at all, which is itself a reportable constraint on the method rather than on the hypothesis |
| **The honest limit** | The cost term rests on proxies for illiquidity rather than on a measurement of what a trade pays, because no validated spread measurement exists for this market. State it in the same breath |

> **SQ2. How can the confidence of architecturally unlike agents be estimated from the structure of their outputs and placed on a common scale, so that it can enter a single shared weighting decision?**

| | |
|---|---|
| **Where it comes from** | [[Contribution to Knowledge]] C2 and K2, which already state comparability across unlike architectures as an open question. The negative evidence is strong enough to motivate it on its own: one reviewed system declares a confidence field in its output contract, puts it in a figure, and never computes with it, while another feeds three model-authored expected returns straight into an exact optimiser with no calibration |
| **How it supports the main question** | $C_{i,t}$ is one of the four inputs to the weighting function. If four agents' confidences are not on a common scale, the operator is combining incommensurable quantities and the main question cannot be answered cleanly, whatever the comparison shows |
| **How it is answered** | Four per-agent mechanisms computed from output structure rather than self-report: whether the extracted program parses and whether every argument traces to a retrieved figure, with step count as a difficulty proxy; realised conformal interval width at target coverage; Theil's $U2$ against the random walk; and a rolling loss ratio against a fixed benchmark. Then one common transform, each raw score mapped through its own empirical accuracy-at-threshold curve on a rolling validation window. Evaluated by the per-agent calibration curves and the $C_{i,t}$ ablation |
| **Why it is not binary** | It asks **how** confidence can be estimated and placed on a common scale, so the deliverable is a method plus a measured comparison of four mechanisms on one agent pool. That comparison exists whatever the calibration quality turns out to be |
| **What the investigation does if comparability is not achieved** | The per-agent calibration curves still establish which mechanisms are well calibrated and which are not, which is a result about the mechanisms rather than about the project. The $C_{i,t}$ ablation establishes whether the term carries signal at all. And a demonstration that four backward-looking competence estimates cannot be made comparable is a direct answer to a question the literature itself lists as open |
| **The honest limit** | All four are backward-looking estimates on rolling windows, so comparability here is empirical rather than theoretical. Having four mechanisms is progress on the problem rather than a solution to it, and that is stated as the position rather than discovered under questioning |

### The third question, withdrawn

A persistence question was carried until 24 October. It read *"Does conditioning the post-shock exposure-restoration schedule on measured volatility persistence improve risk-adjusted outcomes relative to the exponential decay an EWMA half-life assumes?"*

**Withdrawn for two reasons.** It was binary in form, and the experiment that would answer it was cut from the 25 October gate in [[PoC Build Plan]] §6, so it would have stood in the deck with no outcome on slide 3 and no contribution on slide 6.

**What persistence remains as.** A named sub-hypothesis inside the main question's state vector, where $P_t$ is one of the four conditioning inputs and carries its own ablation, plus a pre-registered experiment with the baseline identified and the environment chosen. It runs on a published paper's own four-ETF setup and needs no CSE data, which is why it is off the critical path rather than abandoned.

There is local feasibility evidence that the quantity is estimable on this sample. [[PoC Data Build]] §7 reports GPH at $m = 58$ on the ASPI from 2012 to 2026 giving $\hat{d} = 0.408$ on absolute returns and $0.365$ on squared returns, against $-0.085$ on returns themselves as a negative control, with asymptotic standard error $0.084$. That is a feasibility result on one index and one sample and should be scoped to it.

---

## Part 3. Objectives

Six, each mapped to a research question and to a technical contribution. The mapping is the point: an objective that serves no question does not belong, and a question with no objective cannot be answered.

| # | Objective | Serves | Contribution |
|--:|---|---|---|
| **O1** | Build a data layer enforcing point-in-time correctness through a single as-of cursor shared by all four channels, over a corporate-action-aware CSE panel | MRQ, SQ1 | C6 |
| **O2** | Implement four methodologically heterogeneous agents behind one output contract, each emitting a structurally computed confidence rather than a self-report | MRQ, SQ2 | C2 |
| **O3** | Construct the state vector, the liquidity composite $L_t$, the volatility level $V_t$ and the persistence $P_t$, from measured market quantities | MRQ, SQ1 | C1 |
| **O4** | Implement the orchestration operator as a low-capacity form, with an abstention channel that shrinks an absent agent toward a floor rather than to zero | MRQ | C1, C3 |
| **O5** | Evaluate the operator against four comparison arms over identical agent outputs, with one ablation per state input and the pre-registered diagnostics | MRQ, SQ1 | K1 |
| **O6** | Produce a CSE baseline set under a walk-forward, cost-aware, regime-decomposed protocol, with the liquidity screen reported as a statistic in its own right | MRQ | K3, K5 |

O1 is first for a reason that is not sequencing. Lookahead is the one thing in this project that cannot be retrofitted, so building agents before the cursor exists would compromise every result above it.

---

## Part 4. Success criteria

Two layers. The build criteria already exist as A1 to A6 in [[PoC Specification]] Part 0 and are restated here because the slide needs them. The measurement criteria are the pre-registration items, and those were blank.

### Build criteria, unchanged

| # | Check | Evidence |
|--:|---|---|
| A1 | One ticker-date passes end to end with no manual step | Saved run artefact |
| A2 | The weight vector is not constant over time | Weight trace plus entropy series $H_t$ |
| **A3** | **The weight vector responds to $L_t$ specifically, holding the rest fixed** | **Sensitivity sweep, $\partial w / \partial L$** |
| A4 | At least one decision flips sign between the equal-weight arm and the state-conditioned arm | Disagreement count with dates |
| A5 | Five arms run on identical data and identical agent outputs | Byte-identical agent outputs across arms |
| A6 | Four ablations run, each producing an attributable delta | Ablation table |

A2 can be satisfied by noise. **A3 is the mechanism**, and [[PoC Build Plan]] §4 moves it to Friday deliberately so there is a weekend left to respond if the weights turn out inert.

### Measurement criteria, proposed

> [!WARNING]
> Every value in this table is **provisional, proposed 23 October 2026**. What matters for attributability is that these were fixed before the run, not which values they are. Overrule any of them, but overrule them now rather than after seeing numbers.

| Item | Value | Reasoning |
|---|---|---|
| **Primary metric** | **Cost-adjusted return over the full window, abstained days held flat.** Fixed 24 October | [[Week 4]] §2.7 is explicit that prediction accuracy alone will not support a claim about investment decisions, so the primary has to be decision-level. The full-window form is chosen over per traded day because [[Contribution to Knowledge]] C3 warns that confidence concentrating on small-move days is exactly what makes a high-accuracy selective rule lose to buy-and-hold, and a per-traded-day primary conceals that |
| Return per traded day | Reported alongside, not primary | Still required by C3 element 4, and it is the figure that shows whether selectivity is paying for itself |
| Secondary metrics | Sharpe, maximum drawdown, recovery profile, turnover | Carried as fixed columns, not chosen after the fact |
| Reported on every directional row | Class balance, Matthews correlation, cost-adjusted return | The local example of why: accuracy 0.5837 at MCC 0.1493 |
| **Minimum margin over $B_1$** | `[DEFINED 1 NOVEMBER 2026]` **The median per-fold difference must exceed the interquartile range of $B_1$'s own per-fold returns across the 16 walk-forward folds.** Fixed 24 October, defined 1 November | An absolute number picked now would be arbitrary. Scaling the margin to the baseline's own dispersion is defensible, and it is still fixed in advance, which is what attributability requires. **What was missing until 1 November was the distribution**, which [[24-10-2026]] §7 flagged as High. Full definition below |
| Significance test | HAC-adjusted paired test plus stationary bootstrap, $\alpha = 0.05$ | Part 9. Note the standing warning that standard errors for a combined forecast are nontrivial because the weights are random and correlated with the forecasts |
| Seeds and windows | Five seeds across the **16** walk-forward folds, dispersion reported | Dispersion is reported rather than the best run. The fold protocol is defined below |
| Volatility estimator | **Parkinson**, frozen | Garman-Klass carries a $(\ln C/O)^2$ term and on a thin counter the open is often stale or auction-set. Already decided in [[PoC Build Plan]] §3 |
| Abstention floor $\phi$ | **0.05** as the pre-registered primary, swept as a robustness strip if time allows | Already decided in [[PoC Build Plan]] §3 |
| Abstained-day exposure | **Hold**, not flat | The flat option carries a round-trip cost each time, which contaminates the abstention economics |
| Unchanged-price handling | Excluded from the directional metric, retained in the economic metric with the position held flat | On this market an unchanged close often means no trade, so it is a liquidity observation rather than a forecasting failure |
| $L_t$ composite inputs | Amihud, turnover ratio, zero-return frequency, high-low range, with $\tau_t$ as a candidate, signed so higher means worse, z-scored, first principal component over an expanding window | Turnover and trade count are held across the full span, confirmed 18 October, so the composite is stronger than the 13 October spec assumed |
| Experimental universe | `[CORRECTED 27 OCTOBER 2026]` Candidate set of **233** voting securities trading on at least 60% of aligned days with at least 2,000 aligned days, from a core universe of **355**, after DOCK was dropped on 24 October. The superseded figures were 234 and 357. PoC runs on roughly nine, stratified three high, three mid, three thin | Selecting the ten most liquid counters leaves $L_t$ with little variation and A3 with nothing to detect |
| Conformal window treatment | No longer constrained | The 1250-day requirement was withdrawn on 18 October because the archive clears it on both tracks |

**Decide now that a null is an acceptable outcome.** Fifty years of forecast-combination evidence says equal weights are hard to beat and that sophisticated schemes usually lose to estimation error. The review that documents this states plainly that there is no comprehensive quantitative guidance on when to choose which, so an answer on a thin frontier market is worth having even if the answer is that equal weights win, provided the margin and the test were written down first.

### The walk-forward protocol, settled 1 November 2026

`[SETTLED 1 NOVEMBER 2026]` Specified because the success criterion depends on it: **a margin scaled to dispersion across folds cannot be defined before the folds are.** [[24-10-2026]] §7 raised the undefined margin as a High item, and this is the parameter underneath it. Nothing in the vault previously fixed a fold.

| Parameter | Value | Why |
|---|---|---|
| Design | **Rolling window, fixed size.** Not expanding | An expanding window trains each fold on more data than the last, so the folds are not comparable, and the IQR of $B_1$ across them would mix the baseline's own variability with the effect of growing training size. **The margin rule requires comparable folds**, so the metric constrains the protocol rather than the other way round |
| Training window | **1250 trading days**, about five years | The calibration window the adaptive conformal inference method behind $C_{V,t}$ is specified on. Below it, the confidence input does not work as claimed |
| Test block | **125 trading days**, about six months | |
| Step | **125 days**, non-overlapping test blocks | |
| Folds | **16** | 3,443 trading days are recorded from 2012-01-01 to 2026-06-30 and the study window starts 2012-07-01, leaving roughly **3,324**. After the first training window, $(3324 - 1250)/125 \approx 16$ |
| Refit | **Periodic, at each fold boundary** | |
| Test span | Roughly mid-2018 to mid-2026 | The Easter attacks, COVID and the 2022 crisis all fall inside **test** blocks rather than in training, so the regime decomposition has something to decompose |

**Sixteen is a precedent rather than a convenience.** A reviewed portfolio framework runs 16 folds under the same tests and finds no significant mean-return outperformance anywhere. It is both the comparator for the fold count and a standing reminder of the prior this project works against.

> **`[WITHDRAWN 1 NOVEMBER 2026]` "Adaptive retraining" is withdrawn as a description.** It appeared in several notes as a label borrowed from the strong work surveyed in [[05 Critical Literature Landscape]], and **no trigger was ever defined for it**. What this protocol does is a periodic refit at each fold boundary. Calling it adaptive without implementing a drift trigger would be presenting planned work as completed work, which is the rule [[24-10-2026]] §2.1 sets.

### What 1250 days costs the thin strata

The 10th-percentile counter carries **1,081 trading days**, less than one training window, so the thinnest counters cannot supply a full conformal calibration at all. They are also the stratum this contribution is most about, so the position is declared rather than left to emerge.

**Counters below the 1250-day threshold are evaluated without the conformal confidence input**, with $C_{i,t}$ falling back to the remaining mechanisms for the affected agents, and the count reported by liquidity stratum. **They are not excluded.** Excluding them would bias the universe toward the liquid end, which is the opposite of what this project needs, and it is the same reasoning that kept the close-outside-range rows in on 24 October.

### The success criterion, defined

`[SETTLED 1 NOVEMBER 2026]` §7 asked for a coherent primary estimand, statistical test and decision rule. Three parts doing three different jobs.

| | Definition |
|---|---|
| **Primary metric** | Cost-adjusted return over the **full window**, abstained days held flat, computed once across the whole test span rather than per fold. This is the headline and it is what the claim is about |
| **Estimand for the margin** | The per-fold difference $\Delta_k = R_{P,k} - R_{B_1,k}$ in cost-adjusted return, for each of the 16 folds |
| **Reference distribution** | $B_1$'s own fold-to-fold spread: the interquartile range of $\{R_{B_1,k}\}$ across those same 16 folds. **This is the quantity §7 said was unnamed** |
| **Decision rule** | $P$ earns its place when $\mathrm{median}_k(\Delta_k) > \mathrm{IQR}(\{R_{B_1,k}\})$ **and** the paired difference clears the HAC-adjusted test and the stationary bootstrap at $\alpha = 0.05$ |

**Both halves are required, and neither alone is enough.** Significance on its own can certify an effect too small to matter. A margin on its own can certify noise. Requiring the improvement to exceed the baseline's own fold-to-fold variability is what makes "earns its place" mean something: **if $P$ beats $B_1$ by less than the amount $B_1$ moves around by itself between windows, nothing has been shown.**

**The median rather than the mean** of $\Delta_k$, so one extreme fold cannot carry the decision. Both are reported; the median decides.

**The separation that makes this defensible.** The full-window figure and the per-fold distribution answer different questions, and these notes previously blurred them. The full window gives the magnitude of the claim. The folds supply the dispersion the margin is scaled against. A 125-day test block produces a noisy return on its own, which is exactly why it is used for dispersion rather than as the headline.

**The caution that travels with the significance half**, already on record: standard errors for a combined forecast are nontrivial because the weights are random and correlated with the forecasts. That bites on the test and not on the margin, which is a further reason the two are reported separately.

> `[29 NOVEMBER 2026]` The decision rule above is **v1**. It stays on the page and its outcome is reported on every run. Since 29 November the confirmatory decision is taken under the v2 rule in Part 4A (amendment A3).

---

## Part 4A. Pre-registration v2, after the pilot

> [!IMPORTANT]
> `[ADDED 29 NOVEMBER 2026]` Opened because the 15-counter PoC run has been executed and its results seen, under both position rules. Every change from Part 4 made after that point is listed in the amendments register below, with its date, its reason, and whether a pilot result was seen before it was decided. Decided on 29 November: the pilot and confirmatory split, including every reporting commitment below ([[Pre-Implementation Research Closure 2026-11-27]] D1), the v2 decision rule (D2), the cost specification (D3), the two-component liquidity state (D9), the abstention rules (D5), the $L_t$ recipe and the role of EDGE (D4), the orchestrator's objective and inputs (D10), and the execution layer (A8). Rows marked **PENDING** must be resolved, and this block frozen with a date, **before any confirmatory run**. Part 4 is v1 and stays as written.
>
> `[FROZEN 13 DECEMBER 2026]` **Part 4A is frozen as of 13 December 2026**, with amendments A1 to A13 in force and none pending. No confirmatory run had been made and no confirmatory return had been read. The PoC that implements it is fyp-poc at commit `ad405e2` on branch `data-masks`; its last code change is `b6495fd`, and its pilot baseline is run `s11-power`. The commit carries the annotated tag `part4a-frozen-2026-12-13`. A change after this date is a new dated amendment in the register, which then also records whether any confirmatory result had been seen. `[RUN 13 DECEMBER 2026]` The confirmatory run was made on 13 December 2026 from `ad405e2`, with no code change: fyp-poc run `c1-confirmatory` (fix 38), archived in `eac6e80` on branch `confirmatory`, its four implementation readings confirmed in `e550491`. Its result has been seen, so an amendment from here records that. The result is in the status row of "Pilot and confirmatory runs" below.

### Pilot and confirmatory runs

| | Pilot | Confirmatory |
|---|---|---|
| Universe | 15 dev counters, three per float-adjusted quintile, chosen by `poc.universe.dev_universe`: YORK, HUNT, SOY, PMB, RCH, EMER, GSF, MASK, KGAL, UAL, SFIN, WATA, BRWN, EXPO, VONE (all `.N0000`) | The **218 candidates not in the pilot**: the 233 candidate-universe securities in `security_master.csv` minus the 15. The list is below |
| Time windows | 16 folds, 1,250-day training windows, 125-day test blocks; test span 2017-12-28 to 2026-06-30 | The same 16 folds |
| Status | Run and seen: long and short (fix 13), long-only (fix 14), fyp-poc commit 9845346 | Not run. Runs only after this block is frozen. `[FROZEN 13 DECEMBER 2026]` The block is frozen; not yet run. `[RUN 13 DECEMBER 2026]` Run and seen: fyp-poc `c1-confirmatory` from `ad405e2` (fix 38), 218 counters, 1,999 test dates, 187.2 counters a date. v2 rule FAIL: $\bar d$ +1.196% a year (95% HAC interval −0.315 to +2.706), economic half PASS, HAC $p$ 0.1206 and bootstrap $p$ 0.1970, statistical half FAIL. Inside A13's band, so reported as inconclusive, not as evidence that conditioning does nothing. v1 rule FAIL |
| Role | Development and diagnosis. No confirmatory claim is made from it | The test of the main research question's decision rule |

**What the confirmatory run is out of sample in.** The cross-section only, since the time windows are shared with the pilot. CSE counters co-move, so the pilot is partly informative about the confirmatory result. In the pilot, per-counter daily differences between $P$ and $B_1$ had a mean pairwise correlation of 0.04. My reading is that the confirmatory cross-section adds real information, while the market-wide component of each fold is common to both runs.

### Amendments register

| # | Change from v1 | Date | Status | Reason | Pilot seen before the decision? |
|---|---|---|---|---|---|
| A1 | Positions are long-only, $\max(\text{view}, 0)$. The view stays signed for hit rate and MCC | 24 Nov 2026 | Decided; implemented (fyp-poc fix 14). `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc commit `c821b15`, on `main` before the v2 build; in every v2-build run from `s0-baseline` | Regulated short selling through stock borrowing and lending started on the CSE on 6 November 2023, for eligible counters only, while the test span starts 2017-12-28. Part 4 did not define a position rule | **Yes.** Adopted after a probe showed it reorders the arms in $P$'s favour (fyp-poc FIXES.md, disclosure under fix 14) |
| A2 | $L_t$ is the equal-weighted mean of signed, expanding-z-scored Amihud, turnover ratio and zero-return frequency. The high-low range is removed. PC1 is kept as `L_pca` for robustness | 23 to 24 Nov 2026 | Implemented (fix 1). **Ratified 29 Nov 2026** (closure note D4), with EDGE and CHL kept out of the state vector, see below. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` Fix 1a, fyp-poc commit `c821b15`, on `main` before the v2 build. `L_pca` reported beside on every run from fix 32 (`5b634f7`). EDGE and CHL withdrawn by A11 | The range input correlated at 1.0 with $V_t$; PC1 loaded an input with the wrong sign on 389 of 1,495 refits | Yes |
| A3 | Decision rule replaced by the v2 rule below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fix 31, commit `4f38f7c`; first archived run `s8-a3` | The v1 margin could not be met by an effect that would plausibly occur, see below | Yes |
| A4 | Cost: the statutory CSE fee of 112 bps per side, per unit of position change, is the primary cost. A sweep is reported; trade-count-equalised comparisons are reported. Details below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fixes 26 and 27, commits `0544b89` and `a4e14da`; first archived runs `s6-a4` and `s6b-gross` | At 50 bps, the pilot's primary, the direction of $P$ against $B_1$ reverses inside the plausible cost range: every arm breaks even between 57 and 67 bps per side | Yes |
| A8 | A shared, fee-aware no-trade band, widened by liquidity level $\Lambda_t$, applied identically to every arm. It replaces the full C4 form (nonlinear depth-conditioned cost and participation sweep), which moves to future work. Details below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fix 28, commit `c2ac9f0`; first archived run `s7-a8`. Each book sold on its window's last row from fix 29 (`7641096`, an implementation reading); $h_0$'s grid as A10 | At the statutory fee every arm's gross return is consumed by trading; SQ1's execution half had no mechanism to answer it; the full C4 form needs spread or impact inputs that A2's screening rule excludes | Yes |
| A5 | $A_V$ and $A_L$ gain abstention rules, on the same principle as $A_T$'s: abstain when the agent does no better than its own naive benchmark. $A_T$'s $U2 \ge 1$ is unchanged. Details below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fix 25, commit `2df75bc`; first archived run `s5-a5` | Only $A_T$ could abstain, so coverage was 1.000 in every arm, the exposure policy never applied, and C3 was untested beyond one agent | Yes |
| A6 | The liquidity state has two components: $L_t$, the within-counter deviation as in A2, plus a new as-of cross-sectional level $\Lambda_t$. Details below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fixes 23 and 24, commit `9657441`; first archived run `s4-a6` | $L_t$ is z-scored within each counter, so it cannot separate thin counters from liquid ones under a pooled fit (correlation of trading frequency with mean $L_t$: −0.37 on the pilot). SQ1's execution half and the cost channel depend on the level | Yes, including a development diagnostic on $A_T$'s accuracy (closure note D9) |
| A7 | State inputs standardised before the L2 penalty; the orchestrator fitted on the squared error of the combined view instead of FFORMA's weighted sum of individual losses. Details below | 29 Nov 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fixes 21 and 22, commit `cfced45`; first archived run `s3-a7` | Unstandardised inputs were penalised unequally; the linear objective drove $P$ to corners, putting more than 0.8 on one agent on 52% of rows | Yes |
| A9 | $\Lambda_t$'s eligible set leaves out DOCK.N0000, the one equity security the dataset excludes under DC-33. Every other equity security in `security_master.csv` is ranked as A6 says. Details under A6 | 2 Dec 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` With A6: fyp-poc fix 23, commit `9657441`; first archived run `s4-a6` | A6 says "every equity security in `security_master.csv`", and DOCK is one, but DC-33 drops it from the PoC universes (a December 2025 capital change, probably a rights issue the corporate-action data does not list, that cannot be adjusted) and the dataset writes no liquidity file for it. With 273 to 297 securities eligible on each date from 2013-01-11, when $\Lambda_t$ starts, one fewer moves a percentile rank, and so $\Lambda_t$, by at most about $1/n$, under 0.004. [CORRECTED 9 DECEMBER 2026: this read "267 to 297 ... from 2012", the step 4 data check's count over dates before $\Lambda_t$ is defined; as built, $\Lambda_t$ needs a full 250-day window inside the analysis window and starts on 2013-01-11 (fyp-poc fix 23). The bound is unchanged.] | Yes. The pilot had been seen up to fyp-poc run `s3-a7`. No $\Lambda_t$ had been computed; the decision rests on which data files exist |
| A10 | A8's grid for $h_0$ is extended to $\{0, 0.02, 0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50, 0.70, 1.0\}$. The grid for $\kappa$, the tie-break, the objective and the rest of A8 are unchanged. Details under A8 | 11 Dec 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fix 30, commit `48524a3`; first archived run `s7c-a10` | On the pilot, $h_0 = 0.30$, the top of A8's grid, was chosen in 15 of 16 folds, and in those 15 $B_1$'s training-window net was still rising from 0.20 to 0.30. The top of the grid, not a maximum inside it, set the band's width. The new top comes from the position range, not from a pilot figure: targets lie in $[0, 1]$, so at $h_0 = 1$ a book that starts flat never trades, and the search then runs from no band to no trading. 0.40, 0.50 and 0.70 fill the gap between 0.30 and 1.0 | **Yes.** The pilot's banded results had been seen up to fyp-poc run `s7-a8`, on A8's grid. No net for any $h_0$ above 0.30 had been computed when this was decided |
| A11 | EDGE and CHL are not computed. A2's commitment to compute them under DC-38 as descriptive series and report them is withdrawn, and both move to future work with the full C4 form (A8). The rest of A2 is unchanged. Details under A2 | 12 Dec 2026 | **Decided**. `[IMPLEMENTED, RECORDED 12 DECEMBER 2026]` Needs no code, since nothing is built; recorded in fyp-poc `FIXES.md` fix 32, commit `31e90ce` | Under A2 neither series enters the state vector, any agent or the cost model, so no arm, position, cost or decision depends on them. C4's screening rule, the reason they were made descriptive, also means their output cannot be checked against anything observable on this market, so a reported value could not support a claim; SQ1's honest limit (Part 2) already states that no validated spread measurement exists here. The full C4 form, the one use a spread input would have, is already future work "conditional on a validated spread measurement" (A8). DC-38's protocol (two estimators, two open sources, a stale-close variant, windows clear of the January 2021 tick-size break and of open gaps) is a build that would compete with the data masks, which touch every figure | **Yes.** The pilot had been seen up to fyp-poc run `s9-report`. No EDGE or CHL value had been computed for any counter, in fyp-poc or in the dataset, so the withdrawal cannot select on their values |
| A12 | Data masks, defined from the dataset's own records and same-day fields rather than from realised returns, and applied in fyp-poc without writing to the dataset. (1) The outcome is masked on every row whose forward interval overlaps the 3 market days either side of a material capital change (absolute log factor at least 0.03) whose ex-date is approximate. (2) The same mask around a material capital change whose factor the dataset's own records dispute. (3) On a block-transfer day, the turnover ratio and Amihud are treated as missing. (4) The position does not change on a row whose official close lies outside the day's range, an addition to A8's execution layer. Adjusted moves above 35%, dividend ex-dates and the agents' inputs are not masked. (1) to (3) apply to $P_{v1}$; (4) does not. Details under "The data masks (A12)" | 12 Dec 2026 | **Decided**. Not yet implemented; fyp-poc builds it before the freeze, each rule behind a switch. `[RULE 1 IMPLEMENTED, RECORDED 12 DECEMBER 2026]` fyp-poc fix 33, commit `ce2c10d`; first archived run `s10-a12-r1`, with `s10-a12-off` (rule 1 off) reproducing `s9-report`. `[RULE 2 IMPLEMENTED, RECORDED 13 DECEMBER 2026]` fyp-poc fix 34, commit `60bd457`; archived run `s10-a12-r2`, with `s10-a12-r1only` (rule 1 alone) reproducing `s10-a12-r1`. `[RULE 3 IMPLEMENTED, RECORDED 13 DECEMBER 2026]` fyp-poc fix 35, commit `02978ca`; archived run `s10-a12-r3`, with `s10-a12-r3off` (rule 3 off) reproducing `s10-a12-r2`. `[RULE 4 IMPLEMENTED, RECORDED 13 DECEMBER 2026]` fyp-poc fix 36, commit `395e0a8`; archived run `s10-a12-r4`, with `s10-a12-r4off` (rule 4 off) reproducing `s10-a12-r3`. All four rules are implemented | Closure note §5's data risks act on the outcome every arm is scored on, or on inputs every arm shares. DC-29 sets scrip and rights ex-dates from documented dates that are not ex-dates, and for events from 2022 found the real drop from 2 market days before to 1 after the recorded date; a factor on the wrong day leaves the real drop in the series and adds a spurious jump of the same size (BLUE.N0000, 2023-04-24: +81% adjusted, with no move in the official close). DC-30 applies YORK's 2018 consolidation as 16:1 where the price and TradingView suggest 10:1, which puts an adjusted −43% day in fold 0's test window. One block-transfer day dominates a security's $\Lambda_t$ turnover input for a year. A stale close (DC-37) lets the book change position at a price nobody traded at that day. Options and counts in [[Data Mask Decisions 2026-12-12]] | **Yes.** The pilot had been seen up to fyp-poc run `s9-report`. The 0.03 threshold is the dataset's own, and the ±3-day window comes from DC-29's measured offsets and the dataset validator's tolerance. The counts behind each rule are data properties over the test span, read without run output. No arm had been run under any of the rules, and whether the pilot's books trade on stale rows more than chance would predict was not checked, since that would read pilot results |
| A13 | A3's power paragraph takes the re-estimated projection: a standard error of about 0.61% a year on the confirmatory run, so the statistical half needs $\bar d$ of roughly 1.2% a year and the minimum detectable effect at 80% power is about 1.7%. The inconclusive band becomes zero to about 1.7% a year, from about 2.4%. $\delta$, $\alpha$, the two tests and the rule are unchanged. Details under "The v2 decision rule (A3)" | 13 Dec 2026 | **Decided**. `[RECORDED 13 DECEMBER 2026]` Needs no code, since no run reads the projection; the re-estimate is fyp-poc fix 37 (commits `b6495fd`, `6ae1a18`), its readings confirmed in `af752a3`, and the adoption recorded in `ad405e2`; runs `s11-power` and `s11-power-projection` | A3 asked for its projection to be "re-estimated, not re-tuned, once the confirmatory panel is assembled". The 1.34% it rested on was the pilot's HAC standard error before the v2 build and A12 changed the books it is measured on; on `s11-power` it is 1.025%. The method was fixed, and its six readings coded, before any re-estimated figure existed, and it reads only the 218's trading dates, no confirmatory return | **Yes.** The pilot had been seen up to fyp-poc run `s11-power`, and the re-estimated figures up to `s11-power-projection`. No confirmatory return had been read, and no agent, state or arm had been built for the 218 |

### The cost specification (A4)

- **Primary cost: 112 bps per side**, charged on every unit of position change. It is the CSE's published equity transaction cost of 1.12% for transactions up to Rs 100 million, in force since 27 June 2017 (brokerage 0.640%, CSE 0.084%, CDS 0.024%, SEC cess 0.072%, share transaction levy 0.30%). The position sizes in this experiment sit below the Rs 100 million step-down. This is a floor: it carries no spread and no market impact.
- **The schedule is dated, but the test span sits under one rate.** Every test day falls after 27 June 2017. The cess order effective 1 August 2025 keeps 0.072% on the first Rs 100 million of a rupee share trade, and the 31 March 2024 change, which made brokerage negotiable, applies only to transactions of Rs 1 billion and above. `[CHECKED 29 NOVEMBER 2026]` The cess order of 26 January 2023 (Gazette Extraordinary 2316/32) could not be obtained, but the equity rate is the same on both sides of it: the CSE's investor guide lists SEC cess at 0.072% inside the 1.12% total, and so do the 2025 gazette and current broker guides. I treat the test span as under one equity rate. The residual risk, a temporary change between January 2023 and August 2025, is named here rather than assumed away. Costs enter only the test-window P&L, so the pre-June-2017 schedule (0.82% total after the levy was removed, per press reports) is needed only if A8 brings cost into training.
- **The sweep, reported but not deciding:** 0 bps (gross), 50 bps (the pilot's primary, kept for comparability), 112 bps (primary), and 137, 162 and 212 bps, which add 25, 50 and 100 bps to the statutory floor as stand-ins for spread and impact. A per-counter spread estimate from EDGE or CHL is not used as a cost input: under A2 both are descriptive series only, because of the screening rule in Contribution C4. `[AMENDED 12 DECEMBER 2026]` From A11 neither is computed.
- **Trade-count equalisation, reported alongside.** Note 14 commits to comparing arms at equal trading. The higher-turnover arm is passed through a no-trade band on position changes. The band's width is chosen on each training window so that the arm's training-window turnover matches $B_1$'s, then frozen for the test window. The A3 decision is taken on the unequalised comparison, because how much an arm trades is part of what it chooses, and the cost charges for it. The equalised comparison shows whether an edge comes from direction or from trading.

### The liquidity state (A6)

**Two components, two questions.** $L_t$ asks "is this counter less liquid than its own normal?", which is SQ1's *when liquidity deteriorates*. $\Lambda_t$ asks "how thin is this counter against the market today?", which sets what a trade costs and what the price series means.

- **$L_t$, within-counter deviation.** Unchanged from the pilot: the equal-weighted mean of signed, expanding-z-scored Amihud, turnover ratio and zero-return frequency (A2, ratified 29 November). The liquidity-to-reliability coupling $g(\cdot)$ on $A_T$ stays on $L_t$, as in the pilot, where it was the one liquidity effect that kept its sign under both position rules.
- **$\Lambda_t$, as-of cross-sectional level.** On each date $t$:
  1. The eligible set is every equity security in `security_master.csv` with at least 60 traded days in the trailing 250 trading days ending at $t$. It is deliberately not the candidate universe, which was defined on whole-window criteria and would leak future information into the ranking. `[AMENDED 2 DECEMBER 2026]` DOCK.N0000 is left out (A9): the dataset excludes it under DC-33 and has no liquidity file for it.
  2. For each eligible security, compute the three $L_t$ inputs over the same trailing window, using the same input definitions: Amihud (median over traded days), turnover ratio (mean) and zero-return frequency.
  3. Rank each input across the eligible set as a percentile, oriented so that higher means less liquid: high Amihud, low turnover, high zero-return frequency.
  4. $\Lambda_t$ is the mean of the three ranks minus 0.5, so it lies in $[-0.5, 0.5]$.

  Only data up to $t$ is used, under the same as-of cursor as every other state input. The ranking is computed over the whole eligible set, so the pilot and the confirmatory runs both need every equity security's liquidity file, not only the counters being traded.
- **How it enters.** $\Lambda_t$ is a fifth regressor in $x_t$. $P$ goes from 11 to 13 identified parameters. The `build_state` collinearity guard (no input above 0.95 absolute correlation with $V_t$) applies to it. Standardisation before the penalty follows A7.
- **What is reported for SQ1.** The A3 sensitivity sweep for both $L_t$ and $\Lambda_t$; the ablations $P - L$ and $P - \Lambda$; and $A_T$'s hit rate by tercile of each, so that the pilot diagnostic below is either confirmed or overturned on the confirmatory set.

**Why both, in the order the evidence came.** Development diagnostic on the pilot only (closure note D9; 15 counters, standard errors clustered by counter). $A_T$'s directional hit rate rose with within-counter deterioration (+1.1 points per SD, SE 0.3) and was, if anything, higher on thinner counters (−0.7 points per SD of liquidity level, SE 0.4); the two components correlate at −0.10. *My reading:* stale prices on thinly traded counters move in predictable runs, which raises apparent accuracy while raising cost and lowering how tradable the signal is. A within-counter $L_t$ alone cannot represent that trade-off under a pooled fit. This is a direction from 15 counters, not a result, and it is what the confirmatory run tests.

### The abstention rules (A5)

**One principle for every agent: an agent abstains on a row when, over a trailing window of its own resolved calls, it has done no better than the naive benchmark for what it forecasts.** The thresholds are the break-even points, 1 for a ratio and 0 for a loss difference, so no new tuned value is introduced. Each window ends at $t - 1$, so only outcomes resolved by $t$ are used.

| Agent | What it forecasts | Naive benchmark | Abstains when | Window |
|---|---|---|---|---|
| $A_T$ | Next traded return | Random walk ("tomorrow is like today") | Theil's $U2 \ge 1$. **Unchanged from v1** | 125 resolved forecasts (`AT_U2_WINDOW`) |
| $A_L$ | Direction of the next traded return | A coin flip, error rate 0.5 | Rolling loss ratio $\ge 1$: its directional error rate is at or above a coin flip's. This is the quantity already computed as its raw confidence | 125 resolved calls (`AL_LOSS_WINDOW`), at least 40 |
| $A_V$ | Next day's variance, behind its exposure brake | Trailing 250-day historical variance of traded-day returns, information to $t - 1$ | The rolling mean QLIKE loss of its forecast, minus that of the benchmark, is $\ge 0$: the GJR-GARCH (or EWMA fallback) forecast does no better than historical variance | 250 resolved traded days, at least 60, as for the QLIKE fallback |

**What is unchanged.**
- Abstention routes as in the pilot: an abstaining agent gets the floor $\phi = 0.05$ and leaves the softmax share; `unparseable` and `no_data` still take a hard zero.
- When no agent is `ok`, the system abstains and the existing position is held.
- Each agent's confidence mechanism for $C_{i,t}$ (SQ2) is untouched. The rule reads the same competence measure; it does not replace the confidence score.

**$U2 \ge 1$ stays, in v1 and in v2.** The pilot finding is reported as a finding about the criterion, not acted on: $A_T$ abstained on about 55% of its rows, yet had a hit rate of 0.5345 on those rows, above $A_V$ and $A_L$ on all of theirs. My reading is that $U2$ scores the size of the return forecast against a random walk, while the vote uses only its sign. A forecast can lose on size and still be right on direction. Any $A_T$ rule built on that would be a further declared amendment, run as a separate arm, and none is registered.

**What the rules do on the pilot** (development data, estimated outside the PoC code):
- $A_L$ would abstain on 43% of its `ok` rows, and $A_V$ on 39%.
- $A_V$ abstains on most rows of the thinnest counters: RCH 100%, HUNT 88%, SOY 78%. That fits GARCH struggling where trading is intermittent.
- No agent would be `ok` on 8.4% of rows with evidence, so the hold policy now matters, and the C3 evaluation of abstention economics has rows to work on.

These are descriptions of how often the rules fire, not results, and they are not used to tune the rules.

### The $L_t$ recipe and the spread series (A2, ratified)

- **$L_t$** is the equal-weighted mean of signed, expanding-z-scored Amihud, turnover ratio and zero-return frequency (asinh de-skewed, as in fix 1). The rolling-PC1 composite `L_pca` is reported as robustness on every run. $\tau_t$ stays a candidate, not a member.
- **EDGE and CHL** are computed under DC-38 as descriptive series and reported, but they enter neither the state vector, nor any agent, nor the cost model. This keeps the screening rule in Contribution C4 true: a measurement whose output cannot be checked against anything observable on this market is not adopted as an input. The PoC config's note naming them as candidate $L_t$ inputs is withdrawn. `[AMENDED 12 DECEMBER 2026]` EDGE and CHL are not computed (A11). They move to future work with the full C4 form, conditional on a validated spread measurement. They entered nothing, so no arm, cost or decision changes.

### The orchestrator's objective and inputs (A7)

**1. State inputs are standardised.** Each input in $x_t$ ($L_t$, $\Lambda_t$, $V_t$, $P_t$) is centred and scaled by its training-window mean and standard deviation, then frozen for the test window, the same treatment fix 12 gave $A_T$'s features.
- *Why:* the L2 penalty acts on coefficient size, so inputs with training standard deviations of 1.05 ($L$), 0.24 ($V$) and 0.14 ($P$) were penalised unequally.
- *Size of the effect:* in the second review's long-short probe, standardising moved $O$ from −0.109 to +0.109 and $P$ from −0.231 to −0.209. Part of the pilot's oracle gap is therefore an artefact of the penalty.
- *Status:* a correctness fix, declared because it changes results. Its before-and-after effect on the pilot is reported from the first run that implements it, before the confirmatory run.

**2. The objective is the squared error of the combined view.** v1, the FFORMA form used in the pilot, minimises $\sum_t \sum_i w_{i,t}\, \ell_{i,t} + \lambda \lVert\theta\rVert^2$ with $\ell_{i,t} = (\tilde s_{i,t} - \tilde y_t)^2$, where $\tilde s$ is each agent's conviction-rescaled signal and $\tilde y_t = \mathrm{clip}(r_{t+1}/0.02, -1, 1)$. v2 minimises

$$\sum_t \Big( \sum_i w_{i,t}\, \tilde s_{i,t} - \tilde y_t \Big)^2 + \lambda \lVert\theta\rVert^2$$

with the same target, the same `LOSS_SCALE` of 0.02, the same conviction scales, the same floor $\phi$, the same abstention routing and the same parameters.

**Why this form.** The weighted sum of individual losses splits exactly into the combined forecast's error plus the agents' weighted disagreement:

$$\sum_i w_i (\tilde s_i - \tilde y)^2 = \Big(\sum_i w_i \tilde s_i - \tilde y\Big)^2 + \sum_i w_i (\tilde s_i - \bar s_w)^2, \qquad \bar s_w = \sum_i w_i \tilde s_i$$

(the ambiguity decomposition). Minimising the left-hand side therefore penalises disagreement between agents. That penalty vanishes only when all the weight sits on one agent, so the v1 fit was pulled towards corners: on the pilot, $P$ put more than 0.8 on one agent on 52% of rows, and its combined forecast had a higher squared error than $B_1$'s (0.640 against 0.550, long-short, seed 0). v2 scores the quantity the decision actually uses, the combined view. It also keeps the diversification that equal weighting gets for free, which is the forecast-combination literature's reason $B_1$ is hard to beat.

**Why not the alternatives.** An entropy-regularised objective would also pull weights off the corners, but it adds a second penalty strength to tune beside $\lambda$, which the pilot has already been seen against. Keeping v1's linear form unchanged in v2 would record a known artefact as the method.

**What the change costs the lineage.** FFORMA remains the ancestor of the feature-to-weight map, $w_{i,t} = \mathrm{softmax}$ of a linear score in state features. What changes is the loss it is trained on, from FFORMA's weighted average of individual losses to the loss of the combination. Contribution C1's lineage sentence should say so.

**Reported.** $P_{v1}$, with the linear objective, unstandardised inputs and `L_pca`, sits beside $P_{v2}$ on every run (reporting commitment 1), so the effect of A7 is visible on the confirmatory set. `LOSS_SCALE` keeps its value of 0.02, and a sweep of it is reported as robustness, since it sets the target scale in both objectives and has not yet been swept.

### The execution layer (A8)

**What it is.** A rule between the arm's target position and the position actually held. On each row, $v_{i,t} = \max(\text{view}, 0)$ is the arm's target and $p_{i,t-1}$ yesterday's position. The position held is

$$p_{i,t} = \mathrm{clip}\big(p_{i,t-1},\; v_{i,t} - h_{i,t},\; v_{i,t} + h_{i,t}\big), \qquad h_{i,t} = h_0\,\big(1 + \kappa\,\tilde\Lambda_{i,t}\big), \qquad \tilde\Lambda_{i,t} = \Lambda_{i,t} + 0.5 \in [0, 1]$$

then floored at 0 and capped at 1.
- **Inside the band, nothing trades.** If yesterday's position is within $h$ of today's target, it is held.
- **Outside the band, the position moves only to the band's edge**, not all the way to the target. This is the standard shape of the optimal policy under proportional costs.
- **The band is wider on thinner counters** when $\kappa > 0$.
- On rows where the system abstains, the position is held, as before (A5).
- `[AMENDED 12 DECEMBER 2026]` On a row whose official close lies outside the day's high-low range, the position is held too, whatever the target, the band and the exposure policy (A12, rule 4). Off for $P_{v1}$.

**How it is fitted, and why identically for every arm.** $h_0$ and $\kappa$ are chosen once per fold by grid search, maximising net return at the primary cost of 112 bps (A4) on **$B_1$'s training-window positions**, then frozen and applied unchanged to all five arms in the test window.
- *Why $B_1$:* it is the one arm with no fitted weights, so its training-window positions are not in-sample fits.
- *Why one band for every arm:* the execution layer is then byte-identical across arms. P against $B_1$ still differs only in the weighting, which is what A3 decides on and what the fairness rule in PoC Specification Part 7 requires.
- *Pre-registered grids:* $h_0 \in \{0, 0.02, 0.05, 0.10, 0.15, 0.20, 0.30\}$ and $\kappa \in \{0, 0.5, 1, 2, 4\}$. $h_0 = 0$ reproduces the pilot's behaviour, and $\kappa = 0$ gives a band that ignores liquidity. Both are inside the search, so neither is assumed away. `[AMENDED 11 DECEMBER 2026]` $h_0 \in \{0, 0.02, 0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50, 0.70, 1.0\}$ (A10); $\kappa$'s grid is unchanged. Targets lie in $[0, 1]$, so at $h_0 = 1$ a book that starts flat never trades, and the search runs from no band to no trading. On the pilot, the old top, 0.30, was chosen in 15 of 16 folds with $B_1$'s training net still rising there.
- *Ties:* broken toward the smaller $h_0$, then the smaller $\kappa$.

**Why this form, against the alternatives considered on 29 November.**
- Every input can be checked: the published fee, and traded-volume ranks through $\Lambda_t$. No spread or impact estimate enters, so the C4 screening rule and A2 stand.
- The fee is inside the fitted objective, because the band is chosen on net return at 112 bps. Cost is not merely deducted after the decision.
- Leaving execution unchanged would have left SQ1's execution half without a mechanism.
- The full C4 form (a nonlinear depth-conditioned cost substituted into Guo et al.'s transaction remainder factor, plus a participation-rate sweep) would need an impact or spread input the screening rule excludes, and a rupee book size the equal-capital book does not have. It moves to future work, with the §6.5 hook kept.

**What it answers.** The fitted $\kappa$ across the 16 folds is SQ1's execution result. Consistently positive means the system should trade less as the book thins; zero or unstable means the depth conditioning adds nothing at the fee level. Either is reportable.

**What is reported.**
- Every arm with and without the band. This is the "$P - \text{CostObjective}$" ablation of PoC Specification §8.1, run for all arms.
- The fitted $(h_0, \kappa)$ per fold.
- Turnover, exposure time and holding period with and without the band.
- As robustness, bands fitted separately on each arm's own training positions.
- **The A3 decision is taken on the banded arms**, since that is the system as built under v2. The unbanded comparison is reported beside it, and $P_{v1}$, as run in the pilot, has no band. The execution layer adds two parameters per fold, shared by every arm; $P$'s weighting still has 13.

**What changes in the claims.** Contribution C4 is restated from "depth-conditioned execution cost inside the allocation objective" to **a fee-aware, liquidity-conditioned execution layer, fitted on net return and shared across arms**. The nonlinear cost curve and the participation sweep are recorded as future work, conditional on a validated spread measurement for this market. The wording change is deferred until implementation results are in (closure note, deferred write-up items); Contribution to Knowledge is not edited now.

Unchanged from v1 and not amendments: $\phi = 0.05$ as the primary floor, abstained days held at the existing position, and the Parkinson volatility estimator (Part 4 table).

### The data masks (A12)

`[ADDED 12 DECEMBER 2026]` Decided by the project owner on 12 December, taking the recommendations in [[Data Mask Decisions 2026-12-12]], which sets out the options considered and the counts behind each rule.

**Where they act.** In fyp-poc, on what it reads from the dataset. The dataset is not changed: its adjusted series and its judgements stay as published, and the masks act on its own records of where those judgements are uncertain.

**One principle.** Each rule is defined by the corporate-action table, the dataset's flags or same-day fields. None is defined by the size of a return, or by whether a price moved as an adjustment expected, since such a rule would select on the outcome being scored. Each applies to every arm alike.

**1. Approximate ex-dates (outcome mask).**
- *Events:* every capital change in `corporate_actions.csv` (any action other than a dividend) with $|\log f| \ge 0.03$ and `ex_date_basis` "approximate". These are the scrip and rights events whose ex-date DC-29 set from a documented date that is not itself an ex-date, every rights issue from 2022 among them. 0.03 is the dataset's own threshold for an event that should show in prices.
- *Rows:* let $E$ be the recorded ex-date, or the next market day if it is not one. Row $t$ is masked when its forward interval, the market days after $t$ up to and including the next traded day, overlaps $[E - 3, E + 3]$ in market days.
- *Why ±3:* for events from 2022, DC-29 found the drop between 2 market days before and 1 after the recorded date, and ±3 is also the dataset validator's own matching tolerance. Overlap on the market calendar also catches the return across the event on a counter that does not trade inside the window.
- *Under 0.03:* not masked. A misplaced factor that small adds a jump within an ordinary day's range on these counters.

**2. Disputed factors (outcome mask).** The same rows, around a capital change with $|\log f| \ge 0.03$ whose factor the dataset's own records dispute, meaning any of:
- its `check` column records that the stated ratio differs from the factor;
- its `ex_date_basis` is "price jump", a split added from a price jump (DC-30);
- `share_count_check.csv` shows the share roll-forward for its year (the year of `date_listed`, else of the ex-date) off by more than 5%.

YORK's 2018 consolidation qualifies (DC-30 applies it as 16:1), and so does BLUE's 2023 rights issue (roll-forward off by 12.6%), which is also approximate.

**What a masked row does.** It is treated as a row without an outcome, as any such row is now. It leaves the orchestrator's fit, the conviction scales, $B_2$, $B_3$'s warm-up, the band's fit, the scoring and every arm's book together, so every arm keeps exactly the same rows ([[PoC Specification]], acceptance criterion A5). A position held into a masked interval earns nothing across it, and a change of position is made and charged on the next usable row. The mask decides which outcomes are fitted and scored. It is not an input to any decision at $t$, and it reads the event table and the dataset's flags only, not a price.

**3. Block-transfer days (input rule).** A traded day whose `turnover_ratio` (turnover with crossings stripped, over shares outstanding) is above 0.20, the closure note's own definition of a block transfer: a negotiated transfer, not order-book trading. On such a day the `turnover_ratio` and `amihud` fields are treated as missing wherever the PoC's data layer serves them, so $L_t$, $\Lambda_t$ and $A_L$ see the change together, and each trailing statistic is taken over the window's other days. The day stays a traded day, and its return and zero-return flag are unchanged. Same-day data only.

**4. Stale official closes (execution rule, added to A8).** On a row whose official close lies outside that day's high-low range (the dataset's `close_outside_range` flag; DC-37 finds 99.9% of these are the previous close carried forward), the position does not change: the previous row's position is held, whatever the arm's target, the band and the exposure policy. Every row and every return stays, so a book that holds through a catch-up earns it.
- It applies wherever a book is simulated: in the test window, and in the training-window searches that fit A8's band on $B_1$'s positions and A4's equalising band, so that each band is fitted under the execution it is applied with.
- The sale that ends each book on its window's last row (fyp-poc fix 29) is unchanged.
- Same-day data only: the flag at $t$ is known at $t$'s close.
- DC-37's robustness variant, dropping stale rows, is not adopted. It would remove 10.4% of the pilot's rows and 17.2% of the thinnest quintile's, the counters the study is about.

**Not masked.**
- *Adjusted moves above 35%.* Of the 60 confirmatory moves above Rs 1 in the test span, 56 have the raw price moving as much with no capital change within 5 traded days: moves in the published prices, not adjustment errors. The 127 at Rs 1 or less carry DC-32's `low_price` flag, which $A_T$ already reads. A move caused by an event is masked under rule 1 or 2 when that event qualifies, as YORK's 2018 move is. Winsorising would select on the size of the outcome.
- *Dividend ex-dates.* The outcome and the benchmark are both price-only (DC-41), and the drop enters every arm's return alike. Total-return outcomes would change the outcome Part 4 defines.
- *The agents' inputs.* Rules 1 and 2 act on the outcome only. The agents, $L_t$'s Amihud and $P_t$'s GPH estimate still read returns across a masked event. **Stated as a limitation:** a masked event's spurious return still shapes the agents' signals and the state for a while after it (through $A_V$'s GARCH fit and $A_T$'s fit window), and that can move $P$'s weights differently from $B_1$'s. It is not ruled out.

**$P_{v1}$.** Rules 1 to 3 apply to $P_{v1}$ as to $P_{v2}$. They correct the data, not the method, so the two are compared on the same rows and inputs. Rule 4 is off for $P_{v1}$, which keeps the pilot's execution, as it keeps the pilot's lack of a band.

**Size, as data properties over the test span.** Counted without run output; these describe the data and are not targets.

| Rule | Pilot (15) | Confirmatory (218) |
|---|---|---|
| 1. Approximate ex-dates | 2 events, 14 rows | 64 events, 442 rows |
| 2. Disputed factors | 1 event (YORK 2018), 4 rows | 18 events, 82 rows |
| 1 and 2 together | 18 of 24,802 rows with a next traded day (0.07%) | 496 of 386,706 (0.13%) |
| 3. Block-transfer days | None; reaches the pilot only through $\Lambda_t$'s ranks | 21 days in 18 securities |
| 4. Stale closes | 2,572 of 24,817 traded rows (10.4%), on all 15 counters | 24,159 of 386,924 (6.2%), in 212 securities |

**Reported.** Each rule's before-and-after on the pilot, from the run that implements it and before the confirmatory run, as for A7; rule 4 is the one most likely to move the pilot's figures. On the confirmatory set, the number of rows each rule touches.

### Reporting commitments

1. **$P$ is reported twice on the confirmatory set.** $P_{v1}$ is the pilot configuration before any post-pilot amendment: `L_pca`, signed positions, and the v1 rule. $P_{v2}$ carries every amendment in force when this block is frozen. Each arm table, test and ablation is reported for both. `[AMENDED 12 DECEMBER 2026]` Except A12's rules 1 to 3, which correct the data rather than the method and apply to $P_{v1}$ too, so that both run on the same rows and inputs. A12's rule 4, the stale-close execution rule, does not apply to $P_{v1}$.
2. **Both decision rules are reported** on every run: the v1 rule (Part 4) and the v2 rule (A3). The v2 rule decides.
3. **The pilot stays on record under both position rules**, with fold-level figures. At 50 bps, long-only: $P$ +0.172 against $B_1$ +0.156 per fold, HAC $p$ 0.845. Long and short: $P$ −0.231 against $B_1$ +0.175, HAC $p$ 0.016 with $P$ below.
4. **Every arm is reported whatever the outcome**, together with the per-fold deltas and the COVID fold (test start 2020-01-29), in which $P$ trailed $B_1$ by 0.978.

### The v2 decision rule (A3)

**Estimand.** The excess net return of $P$ over $B_1$ on an equal-capital book, where each counter holds one unit of capital and its position is the fraction invested. For each test date $t$:

$$d_t = \frac{1}{n_t} \sum_{i} \left( \mathrm{net}_{P,i,t} - \mathrm{net}_{B_1,i,t} \right)$$

where $n_t$ is the number of usable counter rows on date $t$, and $\mathrm{net}$ is the position times the next traded return, minus cost at the level fixed under A4. $P$'s daily net is the mean over its five seeds. The headline is the mean $\bar d$ over the full test span, annualised by 237.4 trading days a year (3,443 trading days over the 14.5 years from 2012-01-01 to 2026-06-30).

**$P$ earns its place when both halves hold.**

1. **Economic half.** The annualised $\bar d \ge \delta = 1.12\%$ a year.
2. **Statistical half.** Two tests on the series $\{d_t\}$, both at $p < 0.05$ with $\bar d > 0$: a HAC paired test (Newey-West, Bartlett kernel, lag $\lfloor 4 (n/100)^{2/9} \rfloor$, $t$ reference with $n - 1$ degrees of freedom), and a stationary bootstrap (mean block length 20, 2,000 draws). These are v1's two tests, unchanged.

**Reported alongside, not deciding:** the 95% HAC confidence interval for $\bar d$; the per-fold paired $t$; the outcome with $\delta = 0$; the table of per-fold $\Delta_k$ with its median; the range of $\bar d$ when each fold is left out in turn; and the v1 rule's outcome.

**Why this rule.**
- **It keeps v1's structure and v1's primary metric.** Significance alone can certify an effect too small to matter, and a margin alone can certify noise, so both halves stay. The economic half is now judged on the full-window cost-adjusted return, which Part 4 already names as the primary metric, so the headline and the decision are about the same quantity.
- **The v1 margin was not attainable.** On the pilot, $\mathrm{IQR}(R_{B_1,k}) = 0.486$ per fold, 3.1 times $B_1$'s mean, and as a daily effect it needs about 5.7 HAC standard errors. $B_1$'s fold-to-fold spread is mostly market variation shared by both arms, so it is the wrong scale for a paired difference, and it does not shrink as counters are added.
- **The other proposed scale is not attainable either.** With roughly normal fold deltas, $\mathrm{median}(\Delta_k) > \mathrm{IQR}(\Delta_k)$ requires a per-fold effect above 1.35 standard deviations, which over 16 folds is a fold-level $t$ of about 5.4. It is also a signal-to-noise criterion with no economic content, so it would repeat the statistical half.
- **Equal-capital units carry across universes.** v1's per-fold returns are sums over counters, so a margin set on 15 counters would mean something different on 218. A daily mean per active counter does not depend on how many counters are in the run.
- **The value of $\delta$ comes from the market, not from the pilot.** It equals the CSE's statutory fee of 1.12% for equity transactions up to Rs 100 million, in force since 27 June 2017. In words: $P$'s extra net return has to pay for at least one more full one-way trade per counter per year at the exchange's own fee. It does not move with the cost level chosen under A4.
- **The mean, not the median.** v1 chose the median so that one fold could not carry the decision. The pilot shows a single fold can dominate (the COVID fold). v2 decides on the full-window mean because that is the primary metric, and the per-fold table and the leave-one-fold-out range are reported so that a result carried by one fold is visible rather than hidden.

**Power, stated before the confirmatory run.** `[AMENDED 13 DECEMBER 2026, A13]` Re-estimated before the freeze, as this paragraph asked, in fyp-poc fix 37 (run `s11-power-projection`). On the pilot (`s11-power`, with every amendment through A12) the HAC standard error of $\bar d$ is 1.025% a year, with 11.7 active counters per day, and the mean pairwise correlation of the counters' daily differences is 0.039. On the confirmatory set the dataset gives 193.4 securities a test date with a close and a later one, and 182.5 once each fold loses the share of rows the pilot lost before scoring. Scaled to those counts, the projected standard error is about 0.61% a year. The statistical half therefore needs $\bar d$ of roughly 1.2% a year or more to clear $p < 0.05$, and the minimum detectable effect at 80% power is about 1.7% a year. The statistical half is still expected to bind, narrowly, since 1.2% is just above $\delta$; $\delta$ would bind if the counters' correlation were below about 0.03. **An estimate between zero and about 1.7% a year will be reported as inconclusive, not as evidence that conditioning does nothing.** The projection assumes the 218 are as variable, as correlated with each other and as autocorrelated as the 15 pilot counters. It rests mostly on the correlation, which comes from 105 pairs, so it is a planning figure, not a property of the confirmatory run. Before A13 this paragraph gave the pilot's standard error as 1.34% a year at 11.7 counters, a projected standard error of about 0.90% a year at 100 active counters and 0.86% at 180, a threshold of roughly 1.7% a year, a minimum detectable effect of about 2.4%, and an inconclusive band from zero to about 2.4% a year.

**The pilot under the v2 rule** (seed 0; illustrative only, since the pilot is not confirmatory):

| Cost | $\bar d$ (% a year) | 95% HAC CI | HAC $p$ | Outcome |
|---|---:|---|---:|---|
| 50 bps | +0.13 | −2.50 to +2.77 | 0.92 | FAIL, both halves |
| 112 bps | −4.02 | −6.82 to −1.22 | 0.005 | FAIL; $P$ significantly below $B_1$ |

The verdict is the same as under the v1 rule at both cost levels.

> [!note]- The 218 confirmatory securities (all `.N0000`; SHA-256 of the comma-joined full symbols begins 1014c3b933f28410)
> AAF, AAIC, ABAN, ABL, ACAP, ACL, ACME, AEL, AFSL, AGAL, AGST, AHPL, AHUN, AINS, ALHP, ALLI, ALUF, ALUM, AMSL, APLA, ASCO, ASHO, ASIR, ASIY, ASPH, ATL, ATLL, AUTO, BALA, BBH, BERU, BFL, BFN, BIL, BLI, BLUE, BOGA, BOPL, BPPL, BRR, BUKI, CABO, CALF, CARE, CARG, CARS, CCS, CDB, CERA, CFI, CFIN, CFLB, CFVF, CHL, CHMX, CHOT, CIC, CIND, CINS, CINV, CITH, CITW, CLC, CLND, COCO, COCR, COLO, COMB, COMD, CONN, CRL, CSD, CSF, CTBL, CTC, CTEA, CTHR, CTLD, CWM, DFCC, DIAL, DIMO, DIPD, DIST, DPL, EAST, ECL, EDEN, ELPL, GEST, GHLL, GLAS, GRAN, GREG, GUAR, HAPU, HASU, HAYC, HAYL, HDFC, HEXP, HHL, HNB, HOPL, HPFL, HPWR, HSIG, HUNA, HVA, IDL, JINS, JKH, JKL, KAHA, KCAB, KDL, KFP, KHC, KHL, KOTA, KVAL, KZOO, LALU, LCEY, LDEV, LFIN, LGL, LHCL, LHL, LIOC, LION, LITE, LLUB, LMF, LOFC, LOLC, LVEN, LWL, MADU, MAL, MARA, MBSL, MEL, MELS, MFL, MGT, MHDL, MRH, MULL, NAMU, NDB, NEST, NHL, NTB, ODEL, ONAL, OSEA, PABC, PALM, PAP, PARQ, PDL, PEG, PHAR, PINS, PLC, RAL, RCL, REEF, REG, RENU, REXP, RFL, RGEM, RHL, RHTL, RICH, RIL, RPBH, RWSL, SAMP, SCAP, SDB, SEMB, SERV, SEYB, SFL, SHAW, SHL, SHOT, SIGV, SINH, SINI, SINS, SIRA, SLTL, SPEN, STAF, SUN, TAFL, TAJ, TANG, TAP, TESS, TILE, TJL, TKYO, TPL, TRAN, TSML, TYRE, UBC, UDPL, UML, VFIN, VLL, VPEL, WAPO

---

## Part 5. The traceability chain

This is the table the 11 October gate asked for, and the one slide 7 and slide 10 share.

| Gap | Question | Objective | Requirement group | Evidence |
|---|---|---|---|---|
| Influence is fixed at design time, and in most reviewed systems there is no weight object to vary | MRQ | O2, O3, O4 | FR2, FR4, FR5, MAI1, MAI4 | A2, A4, five-arm table, per-input ablations |
| Liquidity governs both what a trade costs and how far a price-derived signal can be trusted | SQ1 | O3, O4 | FR6, FR9, DR4, MAI6 | A3 sensitivity, the two separating ablations |
| Persistence is measured in the local literature and consumed by nothing | Sub-hypothesis under MRQ | O3 | DR7, MAI5 | The $P_t$ ablation. `[29 NOVEMBER 2026]` The reproduction experiment (PoC-B) is to be run, pre-registered in [[PoC Specification]] Part 3, B.4, with FIGARCH against a GARCH control |
| Confidence is declared in reviewed systems and not computed with, and comparability across unlike architectures is unresolved | SQ2 | O2 | MAI1, MAI2, MAI3 | Per-agent calibration curves, the $C_{i,t}$ ablation |
| Backtests on this market have run without point-in-time control | MRQ | O1 | FR1, DR6, NFR1 | Cursor violation raises, documented in the run log |
| No CSE baseline set exists under a defensible protocol | MRQ | O6 | DR1 to DR5, NFR3, NFR5 | The baseline set itself, with the screen reported as a statistic |

---

## Part 6. Settled and open

### Settled 24 October

| Item | Decision |
|---|---|
| Question structure | **One main question plus two supporting questions.** No question answerable yes or no |
| The main question | Reframed as open-ended. The previous binary form is recorded in Part 2 |
| SQ2, confidence comparability | **Added 24 October.** Contribution C2 and open question K2 previously had no question attached to them, so an examiner reading slide 6 would have seen a contribution with nothing behind it |
| RQ3, persistence | **Withdrawn as a question.** Retained as a sub-hypothesis under the main question and as a pre-registered experiment |
| Aim sentence | Approved, with *whether* replaced by *under what conditions* |
| Primary metric | Cost-adjusted return over the full window, abstained days held flat. Per traded day reported alongside |
| Minimum margin | Exceeds the interquartile range of $B_1$ across repeated windows. `[AMENDED 29 NOVEMBER 2026]` v1 only; replaced for the confirmatory decision by A3 in Part 4A |

### Settled 29 November

| Item | Decision |
|---|---|
| Pilot and confirmatory split | The 15 dev counters are the pilot; the 218 remaining candidates are the confirmatory set; v1 and v2 are reported side by side. Part 4A |
| Decision rule for the confirmatory run | A3: annualised excess net return on an equal-capital book of at least 1.12% a year, and HAC and stationary-bootstrap tests at $p < 0.05$. Part 4A |
| Cost | A4: 112 bps per side, the statutory CSE fee, is primary; a sweep from 0 to 212 bps is reported; trade-count-equalised comparisons are reported. Part 4A |
| Liquidity state | A6: within-counter $L_t$ plus an as-of cross-sectional level $\Lambda_t$; the coupling on $A_T$ stays on $L_t$. SQ1's wording is unchanged. Part 4A |
| Abstention | A5: every agent abstains when no better than its own naive benchmark over a trailing window; $A_T$'s $U2 \ge 1$ is unchanged. $\phi = 0.05$ and hold confirmed as the v1 values. Part 4A |
| $L_t$ recipe and spread series | A2 ratified: equal-weight $L_t$, `L_pca` as robustness; EDGE and CHL descriptive only, and from A11 (12 December 2026) not computed, moved to future work. Part 4A |
| Orchestrator objective and inputs | A7: state inputs standardised on the training window; fitted on the squared error of the combined view. Part 4A |
| Execution | A8: a shared fee-aware no-trade band widened by $\Lambda_t$, fitted per fold on $B_1$'s training positions at 112 bps, applied identically to all arms. The full C4 form moves to future work. Part 4A |

### Still open

**No amendment is pending.** Part 4A is ready to freeze: add the date to its header once the PoC implements A1 to A8, and before any confirmatory run. `[UPDATED 11 DECEMBER 2026]` A10, which extends A8's $h_0$ grid, was added and decided on 11 December; the PoC implements it before the freeze, as it does A1 to A9. One consistency item is carried forward, in Part 7. All must be resolved and the block frozen before the confirmatory run. One consistency item is carried forward, in Part 7. `[UPDATED 12 DECEMBER 2026]` A11, which withdraws EDGE and CHL from what is computed and reported, was added and decided on 12 December. It removes work rather than adding it, so nothing in the PoC changes for it. `[UPDATED 12 DECEMBER 2026]` Each register row now records the fyp-poc fix, commit and first archived run that implement it. The commits are on branch `v2-build`, not yet merged, except A1's and A2's on `main`; a fast-forward merge keeps every hash, and `runs/` records them. `[UPDATED 12 DECEMBER 2026]` A12, the data masks, was added and decided on 12 December. Unlike A11 it needs code: the PoC implements it before the freeze, as it did A1 to A10. `[UPDATED 13 DECEMBER 2026]` A12 is built (fyp-poc fixes 33 to 36; see its register row), so every amendment, A1 to A12, is in the code or needs none. `main` was fast-forwarded on 13 December and carries the build's and A12's commits with their hashes. Before the freeze, A3's power projection is re-estimated (handoff note). `[UPDATED 13 DECEMBER 2026, RE-ESTIMATED]` Done in fyp-poc fix 37 (run `s11-power-projection`), reported only: projected standard error of $\bar d$ 0.614% a year, a minimum detectable effect at 80% power of 1.722%, and $\delta$ still not binding; $\delta$ and the rule are unchanged. Whether the re-estimated figures enter A3's power paragraph is the project owner's call. `[UPDATED 13 DECEMBER 2026, A13]` They do: A13 puts them in A3's power paragraph, with the inconclusive band at zero to about 1.7% a year. It needs no code. Every amendment, A1 to A13, is in the code or needs none, and Part 4A is ready for its freeze date. `[FROZEN 13 DECEMBER 2026]` Part 4A is frozen as of 13 December 2026 (its header), at fyp-poc `ad405e2`. Nothing is open for the confirmatory run. `[RUN 13 DECEMBER 2026]` The confirmatory run has been made, from `ad405e2` with no code change (fyp-poc fix 38, run `c1-confirmatory`); its result is in the status row of "Pilot and confirmatory runs". Nothing in this block changed for it.

---

## Part 7. Propagation from the restructure

The question labels changed, so these had to change with them. `[COMPLETE 1 NOVEMBER 2026]` ~~Each is handled when that note is addressed.~~ **All five are done**, confirmed by a sweep of every note on 1 November. The table is kept as the record of what the restructure touched rather than deleted.

| Note | What needed changing | Status |
|---|---|---|
| [[10 Requirements]] | Part 6 traceability table, three rows relabelled to MRQ, SQ1, SQ2 | **Done** |
| [[14 Evaluation and Experimental Design]] | Part 1 success criteria row, Part 7 claim limits | **Done 29 Oct** |
| [[15 Testing, QA and Traceability]] | Part 6 traceability table, three rows | **Done 30 Oct.** SQ2 had no row at all and now has one |
| [[22 Backup and Q&A Preparation]] | The requirements traceability backup slide | **Done 1 Nov** |
| [[_Proposal Notes Index]] | Open decisions 4 to 7 now settled | **Done 30 Oct**, in the index rebuild |

### One consistency item carried forward

The phrase *"attributable evidence on whether it earns its place"* also appears in [[06 Gap, Novelty and Contribution]] Part 6 and [[20 Scope, Limitations and Closing Defence]] Part 5. In note 06 it sits inside a verbatim quotation of [[Contribution to Knowledge]] Part 3, so changing it there would break the quotation. In note 20 it is my own wording in the closing defence and can be changed freely. ~~**Decide at note 20 rather than sweeping every instance now**~~, since describing a knowledge contribution as evidence either way is defensible in a sentence that is not a research question.

`[DECIDED 1 NOVEMBER 2026]` **Left as it stands in both notes.** Note 20 was worked through on 30 October without changing it, and the reasoning above holds: in a closing-defence sentence rather than in a research question, either wording is defensible, and leaving note 06 alone keeps its quotation of [[Contribution to Knowledge]] intact.

---

**Related notes.** [[Research Gap (Final Statement)]] for what the literature lacks. [[Contribution to Knowledge]] for what this produces. [[PoC Specification]] Part 0 and Part 10 for the acceptance criteria and the pre-registration block this note fills. [[10 Requirements]] for the requirement groups referenced in Part 5.

**Language discipline applies here too.** No "first", "nobody", "never". The permitted form is *"I have not found that evaluation in the literature I have covered."* The agent set and the conditioning set remain provisional.
