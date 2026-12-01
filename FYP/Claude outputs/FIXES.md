# FIXES: the code review of 2026-11-23 and what each defect carried

The review before the full-universe run found defects across the data layer, the state
vector, the agents, the orchestrator, the baselines and the tests. They were fixed one at a
time in priority order, and the arms were re-run after each, so that the movement in the
result can be attributed to a specific defect rather than to the batch. Each fix is its own
commit, and every behavioural fix carries a regression test that fails on the code before it.

## How to read the progression

Quick mode: one seed, no sweeps, 15 dev counters, 16 folds, 50 bps. Each row is
cumulative: it includes every fix above it. Figures are net return, mean per fold.
`d P-L` is the gain from removing L_t from the orchestrator's state vector (positive means
P is better without it). `A3` is the largest weight swing as L_t is swept. `HAC p` is the
paired test of P against B1.

| step | B1 | B2 | B3 | P | O | d P-L | A3 | HAC p | rule |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 0 baseline | -0.0243 | +0.0368 | +0.0519 | -0.0098 | -0.0000 | +0.0482 | 0.047 | 0.873 | FAIL |
| 1 L_t composition | -0.0723 | +0.0312 | -0.0108 | -0.0152 | -0.0184 | +0.0502 | 0.080 | 0.610 | FAIL |
| 2 abstention routing | -0.0723 | -0.1835 | -0.0739 | -0.3450 | -0.1669 | +0.1119 | 0.480 | 0.016 | FAIL |
| 3 A_V GARCH arithmetic | -0.0567 | -0.1735 | -0.0555 | -0.3367 | -0.1539 | +0.1125 | 0.482 | 0.013 | FAIL |
| 4 as-of depth rules | -0.0567 | -0.1744 | -0.0556 | -0.3362 | -0.1545 | +0.1122 | 0.483 | 0.014 | FAIL |
| 5 B3 per ticker | -0.0567 | -0.1744 | -0.1118 | -0.3362 | -0.1545 | +0.1122 | 0.483 | 0.014 | FAIL |
| 6 one forward return | +0.0347 | -0.0618 | -0.0199 | -0.2586 | -0.0942 | +0.1457 | 0.423 | 0.011 | FAIL |
| 7a scales on voting rows | +0.0347 | -0.0497 | -0.0193 | -0.2559 | -0.0926 | +0.1556 | 0.420 | 0.012 | FAIL |
| 7b positions from the vote | +0.2335 | +0.0900 | +0.1251 | -0.1321 | +0.1007 | +0.1759 | 0.420 | 0.022 | FAIL |
| 8+9 A4, confidence fill | +0.2335 | +0.0900 | +0.1251 | -0.1322 | +0.1006 | +0.1759 | 0.420 | 0.022 | FAIL |
| 10 tests on daily P&L | +0.2335 | +0.0900 | +0.1251 | -0.1322 | +0.1006 | +0.1759 | 0.420 | 0.033 | FAIL |
| 11 V_t and P_t measurement | +0.2491 | +0.1114 | +0.1407 | -0.0826 | +0.0928 | +0.1522 | 0.441 | 0.062 | FAIL |
| 12 A_T standardised ridge | +0.1752 | -0.1199 | +0.0921 | -0.2312 | -0.1084 | +0.0529 | 0.542 | 0.016 | FAIL |
| 13 housekeeping | +0.1752 | -0.1199 | +0.0921 | -0.2307 | -0.1087 | +0.0527 | 0.542 | 0.016 | FAIL |
| 14 long-only positions | +0.1557 | +0.1286 | +0.1686 | +0.1723 | +0.2355 | -0.0508 | 0.542 | 0.845 | FAIL |

The HAC p-values before step 10 were computed on panel rows and are not comparable with
those after it; see fix 10.

## Which defects carried the result

Fix 14 is not a defect fix but a change to the position rule, and it moved P more than
any defect did (-0.231 to +0.172). It is described under its own heading below. Among the
defect fixes, three moved P by more than 0.05, and they did so for different reasons.

- **Fix 2 (abstention routing), P -0.015 to -0.345.** The largest single movement. Before
  it, an abstaining agent was weighted as if it were in state ok. Routing abstention as
  the specification requires moved weight off A_T on about half its rows. The reading I
  take from the evidence: A_T is still the most accurate agent on the rows where it
  abstains (current panel: hit 0.5345 on A_T's abstained rows, against 0.4992 for A_V
  and 0.5109 for A_L over all their rows), so the pre-registered criterion U2 >= 1
  removes the strongest channel from the vote. The criterion is pre-registered and has
  not been changed; this is recorded as a finding about it.
- **Fix 7b (positions from the vote), B1 +0.035 to +0.234, P -0.256 to -0.132.** The
  weights were learned against conviction-rescaled signals but applied to raw ones. This
  is a design decision rather than a reading of the specification, and it changes
  position sizing for every arm, which is why every arm moved.
- **Fix 12 (A_T ridge standardisation), P -0.083 to -0.231.** A correct fix that made P
  worse: A_T's forecasts changed and it now abstains on more rows (about 53% of usable
  rows), which pushes weight onto the two weaker agents through the same mechanism as
  fix 2.

Fix 11 moved P the other way (-0.132 to -0.083) and for a few steps took the HAC test
above 0.05. Fix 12 reversed that. The direction of P against B1 did not change at any
step from 2 onward.

Fixes 3, 4, 5, 7a, 8, 9 and 13 were each worth less than 0.01 on P. They were correctness
fixes (GARCH arithmetic, as-of leaks, a one-day cross-ticker leak in B3, test and
reporting errors) and are kept because a result resting on them would not survive
examination, not because they changed the answer.

## The fixes

**0. run_arms --quick crashed in the seed-dispersion report.** With one seed, `max()` of an
empty list raised after the CSVs were written but before `acceptance.txt`, so a quick run
silently left a stale acceptance report behind.

**1. L_t composition, orientation and de-skew.** (a) The high-low range input was V_t
divided by sqrt(240), correlation 1.0 on every ticker, so liquidity and volatility were
not separately identified in x_t; it is removed and `build_state` now refuses any input
correlated above 0.95 with V_t. (b) PC1 is replaced by the equal-weighted mean of the
signed, expanding-z-scored inputs: 389 of 1,495 refits (26%; 100% on HUNT) loaded a
"higher means worse" input negatively, and L_t reversed sign when that contrast rotated
(VONE 2016-04-05, YORK 2021-06-30 and 2021-08-06). The PCA composite is kept as `L_pca`.
(c) Amihud and turnover are de-skewed with asinh over an expanding median, replacing
log1p, which was a near-identity at these magnitudes. **(a) and (b) are deviations from the
pre-registered recipe** and are recorded in `config.LT_INPUTS`.

**2. Abstention routed into the weights.** `softmax_floor` never received the abstain flag.
An abstaining agent now gets exactly the floor phi and is excluded from the softmax share
(§6.3); unparseable and no_data still take a hard zero; B1 stays pure equal weight.
Non-finite scores now raise rather than silently becoming equal weights.

**3. A_V GARCH arithmetic.** A refit day advanced arch's one-step forecast a second time on
r[t-1]; the between-refit recursion used r where arch's constant-mean parameters require
r - mu; the EWMA fallback conditioned on r[t] while GARCH conditioned on r[t-1]. The test
reproduces arch's conditional variance to rtol 1e-6 and fails on the old code with a 3.0%
sigma error.

**4. Depth rules applied as-of.** A_V's conformal-versus-QLIKE choice and P_t's counter-
versus-index choice used the whole series' traded-day count, so a counter that eventually
crossed the threshold was treated as having crossed it from day one (46% of traded days on
the dev universe). Both are now decided per row. A_V's calibration is fitted per mechanism.

**5. B3 per ticker, warmed on the training window.** One accumulator over a date-major panel
leaked same-date outcomes across tickers (92% of rows in the last fold), and the 0.97
discount gave about 2.4 trading days of memory rather than 33.

**6. One definition of the forward return.** The panel and calibration used the next
calendar row and discarded returns spanning a non-trading day; A_T and A_L scored
themselves on the next traded close. `forward_return_traded` is now the single definition.
On HUNT the old definition discarded 29.5% of return episodes, and they were the quieter
ones.

**7a. Conviction scales on voting rows only.** Averaging in no_data zeros over-amplified
frequently silent agents.

**7b. Positions from the rescaled vote.** See above. A design decision.

**8. A4 counts decision sign flips**, not realised-return sign flips, which flip whenever
cost crosses a small gross return.

**9. Missing calibrated confidence uses the agent's training-window mean**, not 0.5, which
is not neutral under a signed gamma.

**10. Paired tests on the daily portfolio P&L difference.** The tests ran on date-major
panel rows, so the HAC lag and bootstrap blocks ran across tickers rather than along time.
They now run on the per-date sum (1,999 trading days) with a t reference, plus a per-fold
paired t. The report states how many of the three tests agree.

**11. V_t and P_t measurement.** Parkinson bars with high == low are now missing rather
than zero variance (they understated V_t by 5 to 16% on thin counters). GPH runs on the
traded-day series. The GPH standard error comes from the regression design.

**12. A_T features standardised inside the ridge fit**, with training-window moments. The
raw feature scales spanned 220:1, so one alpha shrank some features to nothing and left
others untouched.

**13. Housekeeping, no intended effect on results.** Multi-source queries align on the
sorted union of source dates (order-independent; previously 89% of probe queries depended
on field order); the cursor is normalised and returned, and a cursor before the window
raises; `Rows.last` skips trailing missing values; a name requested from two sources
raises; volume fields resolve to the calendar panel so zero-volume days survive; the
`AsOfView` docstring states its guarantee honestly (accidental widening is prevented,
deliberate circumvention is caught by the truncation tests rather than prevented);
contract state must be an `AgentState` and `confidence_raw` finite or None; `in_simplex`
is defined positively; calibration enforces the per-bin minimum; `knee` uses the chord-
distance construction and indexes the caller's list; `n_params` reports identified
parameters ((K - 1)p + K, so 11 for P rather than 15, 2 for B2 rather than 3); panel
guards for duplicate dates, mismatched agent and state dates, and missing agents; report
labels for the cost sweep (sums, seed 0), the parameter sweeps (last 8 folds, seed 0,
with B1 and P printed for the same folds) and the identical hold and flat rows.

**14. Positions are long only.** Decided 24 November 2026 by the project owner, after the
second review. The arms used to take the signed combined view as the position, so roughly
half of every arm's position-rows were short, and the short side earned about 40% of B1's
gross return. Sri Lankan financial press reports that the CSE introduced regulated short
selling through stock borrowing and lending only from 6 November 2023, and it is
restricted, while the test windows run from late 2017. The position is now max(view, 0):
a negative view means flat. The view itself stays signed, so hit rate and MCC still score
the combined forecast, while returns, cost and turnover score the position. The fitting
objective is unchanged. `Orchestrator.propose` returns the floored allocation too, since
that is the hook the cost-aware extension (§6.5) would price.

**Disclosure.** The change was made after a review probe showed that flooring positions at
zero reorders the arms on the dev universe in P's favour. The market-structure reason does
not depend on that probe, but the order of events means the dev-universe long-only result
below is not confirmatory. The full-universe run is where the long-only rule is tested
without having been seen first. The long-short figures are kept in the next section as a
record of what the rule changed.

Also in this commit: the report's DIRECTION line is stated whichever side of B1 the
proposal falls, including when no test supports it.

## The full run after all fixes

Five seeds, sweeps on. Mean per fold over 16 folds and five seeds, 50 bps, long-only
positions.

| arm | net | gross | cost | turnover | hit | MCC | params |
|---|---:|---:|---:|---:|---:|---:|---:|
| B1 equal weight | +0.1557 | +0.7938 | 0.6382 | 128 | 0.5333 | +0.0672 | 0 |
| B2 static learned | +0.1287 | +1.0319 | 0.9032 | 181 | 0.5309 | +0.0679 | 2 |
| B3 discounted inverse-MSE | +0.1686 | +0.6751 | 0.5065 | 101 | 0.5263 | +0.0502 | 0 |
| P state-conditioned | +0.1722 | +1.0014 | 0.8291 | 166 | 0.5357 | +0.0686 | 11 |
| O oracle | +0.2355 | +0.9509 | 0.7153 | 143 | 0.5342 | +0.0628 | 11 |

Pre-registered rule: FAIL on both halves. Median per-fold delta +0.063 against a baseline
IQR of 0.486. Daily P&L difference: HAC p 0.845, stationary bootstrap p 0.858, per-fold
paired t p 0.850. P is above B1 and wins 9 of 16 folds, and no test supports the
difference.

For the record, the same run with long and short positions (fix 13): B1 +0.1752,
B2 -0.1198, B3 +0.0921, P -0.2308, O -0.1087; P below B1 on all three tests (HAC p 0.016).

**L_pca robustness run** (`run_arms.py --l-column L_pca`, `out/arms_L_pca/`, long-only):
P +0.1611 against B1 +0.1508 and B3 +0.1693, rule FAIL, no test significant (HAC p 0.902).
Removing L_t here IMPROVES P (+0.0332), the opposite sign to the primary composite. This
run has 27,720 usable rows against 30,960, because the rolling PC1 needs more history, so
it is a robustness check rather than a same-rows comparison.

## Still open after the fixes

- ~~**phi and the abstained-day exposure policy remain OPEN pre-registration items.**~~
  [CORRECTED 29 November 2026] They were fixed before any run, on 18 October, in the
  vault's PoC Build Plan section 3 and note 07 Part 4: phi = 0.05 primary, abstained days
  held at the existing position. PoC Specification Part 10 said otherwise and has been
  corrected. This run used phi = 0.05, so the pilot ran at the pre-registered value.
  Both stay swept as robustness. The exposure policy had no effect on this panel because
  the system never abstained; A_V and A_L gain abstention rules in pre-registration v2
  (note 07 Part 4A, A5), after which it will.
- **The U2 >= 1 abstention criterion** is pre-registered and unchanged. Under long-short,
  fixes 2 and 12 showed it carried a large share of P's deficit: A_T stays the most
  accurate agent on the rows where it abstains. Changing it after seeing the result would
  be a post-hoc change and would have to be reported as one.
- **LOSS_SCALE (0.02) has not been swept.** It sets the target scale in the FFORMA loss.
- **The parameter sweeps run on the last 8 folds only**, seed 0, for run time.
- **A_F is not built**, so the A_F on/off ablation is reported as absent rather than run.
- **15 dev counters only.** None of this has been run on the full universe.

### From the second review (24 November 2026), not yet acted on

Design questions, for the pre-registration addendum rather than for quiet fixing:

- **The FFORMA objective is linear in the weights**, so its optimum is a corner held back
  only by phi and L2. P puts more than 0.8 on one agent on 52% of rows, and as a combined
  forecast its squared error is worse than B1's (0.640 against 0.550; long-short run,
  seed 0). Under long-short the phi and L2 sweeps improved toward equal weighting; under
  long-only they now favour low phi and L2 of 1e-4 to 3e-4. The sweeps are therefore
  sensitive to the position rule, which is itself a finding.
- **L_t is z-scored within each counter's own history**, so it measures "less liquid than
  usual for this counter" and largely not thin against liquid counters: HUNT (traded on
  61% of days) and SFIN (99%) both average -0.21, and across counters the correlation
  between trading frequency and mean L_t is -0.37. The orchestrator is fitted pooled, so
  this bears directly on what conditioning on L_t can mean.
- **The state inputs are not standardised before the L2 penalty.** Training-window
  standard deviations are 1.05 (L), 0.24 (V) and 0.14 (P). Standardising barely moved P in
  a long-short probe (-0.231 to -0.209) but moved O from -0.109 to +0.109, so the oracle
  gap is partly an artefact of the penalty.

Defects, to fix with tests:

- `build_state` binds `aligned["ret_adj"]` to `r`, the collinearity check's leftover
  correlation, not a return. On a counter too short for that check it raises
  UnboundLocalError (VONE truncated to 60 rows does), and `run_agents.py` only catches
  FileNotFoundError, so one such counter stops a `--all` run. Nothing reads `ret_adj`.
- A_V's signal at t uses the variance forecast for t rather than t+1, so it ignores the
  return realised at t.
- A5 prints PASS unconditionally; `arms.py` cites `tests/test_arms.py`, which does not
  exist (the check is `test_every_arm_consumes_the_same_signals` in test_orchestrator.py).
- The seed-dispersion line calls a worst spread of 0.0024 "not a result" when the arm
  differences are an order of magnitude larger.
- `arm_returns` had no test before fix 14; `daily_difference` and the HAC test still have
  none.
- On thin counters the last training row per ticker can carry an outcome that resolves
  inside the test window (at most one row per ticker per fold; no purge gap).
- The L_t comment in `config.py` still describes the PCA recipe.
