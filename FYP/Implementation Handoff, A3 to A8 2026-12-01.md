---
status: current
created: 2026-12-01
tags:
  - working-doc
  - implementation
---
# Implementation handoff, A3 to A8

Start here when implementing pre-registration v2 in `fyp-poc`. This note sets out where things stand, the order to build in, and the rules for the build. **It is not the specification.** The specification is note 07 Part 4A ([[07 Research Questions, Aim and Objectives]]), and where this note and Part 4A differ, Part 4A wins and the difference should be recorded rather than settled quietly. This note points to Part 4A's sections rather than restating them, so the two cannot drift apart.

## Read in this order

1. This note.
2. Note 07 **Part 4A**, all of it. The amendments register says what each amendment is; the subsection for each says exactly how it works.
3. [[Pre-Implementation Research Closure 2026-11-27]], **Section 5** (data risks and PoC defects) and **Section 7** (status). The D1 to D10 entries explain why each decision was taken, if a reason is needed.
4. `fyp-poc/FIXES.md`, especially "Still open after the fixes" and "Defects, to fix with tests".
5. `fyp-poc/README.md`, for how to run the code.

## Where things stand on 1 December 2026

- **Research decisions:** D1 to D10 are all decided or closed. Part 4A has no pending amendment. It is ready to freeze once the code implements A1 to A8 and before any confirmatory run.
- **Already in the code:** A1 (long-only positions, fix 14) and A2 (equal-weight $L_t$, PC1 kept as `L_pca`, fix 1). Still to build: A3 to A8.
- **Repository:** `main` at `b451c45`, clean. That commit holds only the 29 November README fixes and comment changes to `poc/config.py`; the code is unchanged from `9845346`, so the pilot baseline below still applies.
- **Pilot baseline,** from `acceptance.txt`, produced at `9845346` and unchanged at `b451c45`: long-only, 50 bps, 15 dev counters, 16 folds, five seeds.
  - 48,505 panel rows; 400 arm-fold-seed results.
  - $P$ mean net return per fold +0.1722; ablation deltas: $P - L$ −0.0508, $P$ − Coupling −0.0225.
  - v1 rule: median per-fold delta +0.06313 against an IQR of 0.48599; HAC $p$ 0.8448 over 1,999 days; bootstrap $p$ 0.8580; FAIL.
- **Pilot and confirmatory split:** the 15 dev counters are the pilot. The 218 confirmatory securities are listed in Part 4A; the SHA-256 of their comma-joined symbols begins `1014c3b933f28410`. **Nothing runs on the confirmatory set until Part 4A carries a freeze date.**

## Step 0. Set up run archiving, then reproduce

**First, make every run leave a record.** At present `acceptance.txt` and `out/` are overwritten by each run, so the results of one iteration are lost when the next one runs. Before the baseline run, add to `run_arms.py`:

- **A run archive.** At the end of a full or `--quick` run, copy `acceptance.txt`, the arm tables and the cost and parameter sweeps into `runs/<YYYY-MM-DD>_<short commit>_<step label>/`, together with a `run.json` that holds the exact command, the arguments, the universe, the seeds, the cost level, the dataset path and the commit hash. The step label comes from a new `--label` argument (for example `s0-baseline`, `s1-causality`, `s3-a7`).
- **A run log,** `runs/RUNLOG.md`, with one row appended per archived run:

  | Date | Commit | Label | Universe | Seeds | Cost (bps) | $P$ net | $B_1$ net | $\bar d$ (% a year) | HAC $p$ | Coverage | Turnover | What changed |
  |---|---|---|---|---|---|---|---|---|---|---|---|---|

  Until step 8 builds the v2 rule, the $\bar d$ column is left blank and the v1 figures go in the other columns. Once v2 exists it is filled on every run.
- **A clean-tree guard.** If the working tree has uncommitted changes, the run still goes ahead but is not archived, and it prints a warning saying why. A run counts only if the commit that produced it can be checked out again.
- **Decide whether `runs/` is tracked in git.** The text files are small and worth tracking. If any output is large, track `run.json`, `acceptance.txt` and `RUNLOG.md` only.

Commit this as its own change, with a short `FIXES.md` entry saying it adds archiving and changes no result.

**Then reproduce.** Run `pytest`, then `run_agents.py` and `run_arms.py --label s0-baseline` on the dev universe, with `FYP_DATASET` pointing at the dataset. `acceptance.txt` should match the figures above, within the seed dispersion the file itself reports. If it doesn't, stop and find out why before writing any code: every later before-and-after comparison depends on this baseline. The archived `s0-baseline` run is the first row of `RUNLOG.md`.

## Build order

Each step ends with tests passing, a commit, then an archived rerun of the pilot from that commit (`--quick` is enough between steps, a full run at the end of each amendment, each with its own `--label`), and a `FIXES.md` entry giving the pilot's before-and-after and naming the archived run it comes from. The order follows the dependencies: each step needs what comes before it.

| Step | What | Where it is defined | Where it lands in the code | Why at this point |
|---|---|---|---|---|
| 1 | **Two causality fixes.** $A_V$'s signal at $t$ uses the variance forecast for $t$ rather than $t+1$. The last training row per ticker can resolve inside the test window, since there is no purge gap | Closure note §5; `FIXES.md` defect list | `poc/agents/volatility.py`; `poc/folds.py` and `slice_fold` | They change every downstream number, so every later before-and-after must be measured on top of them. The rerun after this step is the new baseline: v1 with causality fixed |
| 2 | **Two non-causal defects.** The `ret_adj` binding in `build_state` that can stop a `--all` run; A5 printing PASS unconditionally, which cites a test file that doesn't exist | `FIXES.md` defect list | `poc/state.py`; `scripts/run_arms.py`, `poc/arms.py` | Cheap, and both have to be fixed before the confirmatory run. The A5 check should be able to fail |
| 3 | **A7.** Standardise the state inputs on each training window, frozen for test; replace the FFORMA weighted-loss objective with the squared error of the combined view | Part 4A, "The orchestrator's objective and inputs (A7)" | `poc/orchestrator.py` (`_objective`, `fit`), `scripts/run_arms.py` | Part 4A commits to reporting A7's before-and-after on the pilot, and that comparison is cleanest before $\Lambda_t$ changes the input set |
| 4 | **A6.** The as-of cross-sectional level $\Lambda_t$, a fifth regressor | Part 4A, "The liquidity state (A6)" | `poc/state.py`, `poc/datalayer.py`, `scripts/run_agents.py` | A8 needs it. **New data dependency:** the ranking uses every equity security's liquidity file and `security_master.csv`, not only the traded counters, so check those files are all present before starting |
| 5 | **A5.** Abstention rules for $A_V$ and $A_L$; $A_T$'s $U2 \ge 1$ unchanged | Part 4A, "The abstention rules (A5)" | `poc/agents/volatility.py`, `poc/agents/liquidity.py`, `poc/config.py` | Once the system can abstain, the hold policy starts to matter, so the cost and band steps after this are measured with it in force |
| 6 | **A4.** Primary cost 112 bps per side; the sweep {0, 50, 112, 137, 162, 212}; trade-count-equalised comparison reported alongside | Part 4A, "The cost specification (A4)" | `poc/evaluate.py` (`arm_returns`), `scripts/run_arms.py`, `poc/config.py` | A8's band is fitted on net return at 112 bps |
| 7 | **A8.** The shared no-trade band, $h_0$ and $\kappa$ fitted per fold on $B_1$'s training positions, applied identically to all five arms | Part 4A, "The execution layer (A8)" | New module or `poc/evaluate.py`, between target and held position; `scripts/run_arms.py` | Needs $\Lambda_t$ (step 4) and the cost (step 6). The pre-registered grids and tie-break are in Part 4A |
| 8 | **A3.** The v2 decision rule: equal-capital daily $d_t$, annualised at 237.4 days, $\delta = 1.12\%$ a year, HAC and stationary bootstrap both at $p < 0.05$ | Part 4A, "The v2 decision rule (A3)" | `poc/evaluate.py`, `scripts/run_arms.py` | Last, because it scores the final arm returns. The v1 rule stays and is reported beside it. `daily_difference` and the HAC test get their first tests here |
| 9 | **Reporting commitments.** $P_{v1}$ beside $P_{v2}$ on every run; both rules; banded and unbanded; the per-fold table, leave-one-fold-out range and COVID fold | Part 4A, "Reporting commitments", and each amendment's "Reported" list | `scripts/run_arms.py`, `acceptance.txt` layout | $P_{v1}$ is the pilot configuration: `L_pca`, signed positions, the linear objective, unstandardised inputs, no band, v1 rule. It has to stay runnable as a switch, not be deleted |

## Rules for the build

- **Part 4A is the specification.** If the code makes something in it impossible or ambiguous, stop and write it down. If a pre-registered value has to change, that is a new amendment (A9 onward) in the register, dated, with the "pilot seen before the decision?" column filled in honestly. No pre-registered value changes inside the code without that.
- **Nothing is tuned on the pilot.** The pilot figures in Part 4A, such as how often the A5 rules fire or the D9 diagnostic, describe the pilot. They are not targets.
- **The confirmatory set stays untouched** until Part 4A is frozen with a date.
- **Every change that moves a number gets a `FIXES.md` entry** with the pilot's before-and-after, in the existing numbered style.
- **Standing project rules apply to code comments and docs as well:** sentiment is out of scope; the agent set and the conditioning set are provisional, so the code should keep both configurable rather than fixed; no absolutes; no em dashes.

## Documentation, and where it goes

- **`runs/` and `RUNLOG.md`** hold what each iteration produced. They are the raw record, and the iteration table in the report's implementation chapter is drawn from `RUNLOG.md`.
- **`FIXES.md`** holds why each change was made and what it did to the pilot, pointing to the archived run.
- **Note 07 Part 4A** changes only if the specification changes, as a new amendment.
- **No vault iteration log during the build,** since it would repeat `FIXES.md`. When the build is done, one summary note in the vault draws on `RUNLOG.md` and `FIXES.md`.

## Before the confirmatory run, outside A3 to A8

These come after the build and before Part 4A is frozen. Details are in the closure note §5.
- The data masks: 146 corporate actions with approximate ex-dates; rights from 2022 over-adjusted on thin counters; 192 adjusted moves above 35%; block-transfer days in the turnover input; the January 2021 tick-size break.
- Check the 17 securities with TradingView steps that match no recorded event, before they enter the confirmatory set.
- Re-estimate (not re-tune) the power projection in A3 once the confirmatory panel is assembled.
- Then date-freeze Part 4A, and only then run on the 218.

## Not part of this build

- **PoC-B** (pre-registered in [[PoC Specification]] Part 3, B.4). It is waiting on VTI, AGG and DBC adjusted closes plus the VIX level, 2006-01-01 to 2020-04-30, suggested location `fyp-dataset/external/pocb/`.
- **The deferred write-up items** in the closure note, including restating Contribution C4 and the C1 lineage sentence. They wait for implementation results.
- **$A_F$.** Not built; the $A_F$ on/off ablation stays reported as absent.

## Done when

- [ ] Steps 1 to 9 committed, each with a `FIXES.md` entry, passing tests and at least one archived full run in `runs/RUNLOG.md`.
- [ ] The full pilot run reports $P_{v1}$ and $P_{v2}$, both decision rules, banded and unbanded arms, and the fitted $(h_0, \kappa)$ per fold.
- [ ] The README's margin-rule row and run instructions describe v2.
- [ ] Note 07 Part 4A records, under each amendment, that it is implemented and in which commit.
