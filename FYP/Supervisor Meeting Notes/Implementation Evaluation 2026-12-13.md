---
date: 2026-12-13
type: implementation-evaluation
project: FYP, Adaptive Multi-Agent Orchestration for the Colombo Stock Exchange
module: 6SENG010C Software Engineering Final Project
stage: Implementation, pre-confirmatory
tags: [fyp, implementation, components, roadmap, novelty, evaluation]
---

# Implementation Evaluation, 13 December 2026

**Critical core research implementation evaluation:** component-by-component assessment C01 to C14, novelty verification, interpretation of the actual results, a weakness register, and a staged roadmap.

*Companion: [[13-12-2026]] for the supervisory audit and final judgement.*

> ⚠️ **Carried out before the confirmatory run.** The component ratings, the roadmap and the six-stage sequence all describe the position on the pilot. Stage 6 and the C13 confirmatory item were written as future work.

> **Working document.** The agent set and the conditioning set are provisional. Where this evaluation and Part 4A of `07 Research Questions, Aim and Objectives.md` disagree, Part 4A governs.

---

**Student:** Mohammed Shaahid Fathul **IIT ID:** 20223216 **UoW ID:** W1986734 **Programme:** Software Engineering **Module:** 6SENG010C, Software Engineering Final Project **Evaluation date:** 13 December 2026 **Project:** Market-State-Conditioned Orchestration of Heterogeneous Agents for Financial Decision Support: A Study in the Colombo Stock Exchange

## 1. Evaluation objective and overall findings

This evaluation follows your supplied **Final-Year Research Project, Critical Core Implementation Evaluation** framework. It assesses what the research project fundamentally requires, rather than simply awarding credit for the software the student has developed.

The following materials form the evidence base:

| Material                      | Purpose of examination                                                         |
| ----------------------------- | ------------------------------------------------------------------------------ |
| [[W1986734_20223216.pdf]]     | Final submitted 30-page Project Proposal                                       |
| `fyp-prototype(1).zip`        | Actual implementation, architecture, algorithms and tests                      |
| `FIXES.md`                    | Documented technical corrections and methodological amendments                 |
| `README.md`                   | Architecture, implementation decisions, limitations and execution instructions |
| Embedded Git repository       | Development history and archived experimental evidence                         |
| Archived experimental results | Baselines, ablations, statistical tests and sensitivity analysis               |
| Student's progress email      | Verification of the reported December developments                             |
| Previous research matrices    | Original research gaps, methodological lineage and dataset strategy            |

I have retained the evidence from the preceding technical audit, reopened the implementation files and established a new research-significance-based scoring framework. The earlier Project Proposal marks are not used in calculating the implementation score.

**These are diagnostic research implementation scores, not official IPD or final-project marks.**

### Overall implementation assessment

Core implementation completion

**55.4%**
Outstanding or unverified work

**44.6%**
Quality of evidenced completed work

**74.18/100**
Overall weighted achievement

**41.10/100**
**Completion**

55.4%

Completed 55.4%

Outstanding 40.0%

Unverified 4.6%

Completion is calculated from research-significance-weighted acceptance checkpoints. It is not the percentage of source code written, time spent or official assessment marks obtained.

The apparent difference between the relatively strong quality score and the lower overall achievement score is intentional.

The student has developed a substantial and generally well-engineered three-agent prototype. However, important components of the research remain missing, partially implemented or insufficiently validated. Under your prescribed scoring formula, strong supporting infrastructure cannot compensate for an absent Fundamental Agent, unresolved execution methodology or incomplete confirmatory evaluation.

**The current project is a credible research prototype, but it is not yet a complete research solution.**

## 2. What research problem must the implementation actually solve?

The fundamental research problem is:

> How should the influence of methodologically heterogeneous agents be adapted to measurable market conditions and agent reliability when those agents contribute to a shared financial decision?

The submitted proposal defines one main research question and two supporting questions. It proposes a common agent contract, a low-capacity orchestration operator, confidence alignment, liquidity-aware decision-making and controlled comparative evaluation.

[[W1986734_20223216.pdf]]

The primary technological contribution is **not** any of the following in isolation:

- Building a stock-market prediction application.
    
- Using three or four agents.
    
- Applying GARCH or ridge regression.
    
- Developing a financial RAG system.
    
- Using LangChain or a vector database.
    
- Producing profitable simulated trading results.
    

The intended contribution is the **mechanism through which heterogeneous information-producing components are coordinated, weighted, constrained and evaluated under changing external conditions**.

The project must therefore establish three levels of evidence.

|Level|Required evidence|Current position|
|---|---|---|
|Technical feasibility|The proposed mechanism operates correctly|Substantially demonstrated|
|Scientific validity|The mechanism is evaluated using a credible, controlled experimental protocol|Partially demonstrated|
|Contribution to knowledge|Evidence establishes when the mechanism adds value, when it does not and why|Not yet established conclusively|

A scientifically rigorous finding that equal weighting is preferable under particular conditions can still answer the research question. Positive financial results are not mandatory for research excellence.

## 3. Independently established expected implementation pipeline

The following pipeline represents what the project requires to address its stated research problem comprehensively.

Conceptual research pipeline. Agent branches can operate in parallel; the market-state estimation is an independent input to the orchestration mechanism rather than a sequential transformation of agent outputs.

The expected implementation is deliberately limited to the agreed research scope. Sentiment analysis, a fifth agent, production trading, a graphical interface, reinforcement learning and full order-book simulation are not required.

## 4. Expected core implementation matrix

### 4.1 Weighting methodology

I have allocated weights according to research significance rather than development effort or code volume.

The primary orchestration mechanism receives the largest individual weight. Confidence comparability, temporal correctness and the missing Fundamental Agent also receive substantial weight because they are essential to testing the stated research contribution.

Routine infrastructure receives less weight because it supports, but does not independently establish, the contribution.

|Classification|Meaning|
|---|---|
|**Critical core (CC)**|Essential to answering the research questions or demonstrating the contribution|
|**Supporting core (SC)**|Necessary for valid, reliable and reproducible research|
|**Supporting functionality (SF)**|Useful prototype functionality, not independently central to the contribution|
|**Optional enhancement (OE)**|Non-essential extension, excluded from the weighted assessment|

### 4.2 Required components and measurable acceptance criteria

Each component below has five acceptance checkpoints. These are defined before applying the diagnostic scores.

|ID|Core component|Expected implementation|Gap/objective|Importance|Weight|Acceptance checkpoints|
|---|---|---|---|---|---|---|
|C01|Data acquisition, preparation and quality|Auditable, legally usable, point-in-time research data|O1, O3, O6|SC|7%|Provenance; schema/access; masking; historical eligibility; independent reconciliation|
|C02|Temporal correctness and execution ledger|Causally valid training and realistic, continuous valuation|O1, O5, O6|CC|11%|Split/purge; executable timestamps; calendar accounting; turnover/cost ledger; missing-data continuity|
|C03|Technical Agent|Historical-price-derived forecasting expert|O2, MRQ|SC|5%|Feature/model implementation; rolling estimation; common contract; baseline competence; robustness|
|C04|Volatility Agent|Risk estimation with a defensible decision representation|O2, O3|SC|5%|Risk estimator/fallback; GARCH runtime verification; temporal alignment; decision semantics; calibration validation|
|C05|Liquidity Agent|Liquidity-derived decision or constraint component|O2, SQ1|SC|5%|Liquidity features; signal generation; pipeline integration; competence validation; distinct incremental value|
|C06|Fundamental Agent|Point-in-time financial-document reasoning expert|O2, SQ2|CC|10%|Retrieval; financial reasoning; common target; structural confidence; integration/ablation|
|C07|Market-state representation|Independently measured, decision-time market conditions|O3, MRQ|CC|6%|Relative liquidity; cross-sectional liquidity; volatility; persistence; causal fitting and diagnostics|
|C08|Confidence and abstention|Comparable reliability and principled availability handling|O2, O4, SQ2|CC|10%|Contract; calibration; masks/floors; unavailable-state behaviour; common reliability validation|
|C09|Adaptive orchestration operator|Interpretable, low-capacity state-aware weighting|O4, MRQ|CC|14%|Mathematical operator; optimisation; constrained routing; behavioural sensitivity; differentiated method validation|
|C10|Liquidity-sensitive cost mechanism|Cost-aware decisions rather than only retrospective deductions|SQ1, O4, O6|CC|7%|Defensible fees; execution control; liquidity-cost proxies; cost inside objective; controlled isolation|
|C11|Persistence-aware exposure control|Risk restoration informed by expected volatility duration|O3, supporting gap|SC|3%|Persistence estimator; restoration policy; matched baseline; shock evaluation; stability/fallback|
|C12|Comparative evaluation and ablations|Fair testing against strong competing methods|O5, MRQ|CC|7%|Shared inputs; matched baseline semantics; closest methodological comparator; four-agent ablations; robustness|
|C13|Statistical and confirmatory evaluation|Valid inference under financial dependence and frozen research protocol|O5, O6|CC|6%|Coherent estimand; transparent reporting; power analysis; independent protocol; confirmatory execution|
|C14|Software Engineering and reproducibility|Modular, testable, traceable research artefact|All objectives|SC|4%|Pinned environment; versioned evidence; test verification; clean reproduction; traceability|
||**Total**||||**100%**||

The smaller weighting for persistence-aware exposure control reflects its supporting status and the explicit allowance for reducing that experiment if project time becomes constrained. The proposal itself identifies persistence as the first candidate for scope reduction while protecting the orchestration mechanism.

[[W1986734_20223216.pdf]]

## 5. Core implementation completion and quality matrix

### 5.1 Scoring rules

Each of the five acceptance checkpoints receives one of the following classifications:

|Code|Status|Completion credit|
|---|---|---|
|F|Satisfactorily implemented for the current prototype|100%|
|P|Partially implemented or insufficiently validated|50%|
|M|Missing or technically unsatisfactory|0%|
|U|Unable to verify from available evidence|Unverified; excluded from confirmed completion|

Each checkpoint represents 20% of its component's completion. Implementation quality is assessed separately, considering the correctness, design, integration and validation of the completed work.

The prescribed formula is:

\[ \text{Achieved score}_i= \frac{\text{Completion}_i\times\text{Quality}_i}{100} \]

The overall score is obtained by applying the component weightings.

### 5.2 Detailed assessment

|Core component|Weight|Checkpoints|Completed|Pending*|Quality /100|Achieved /100|Weighted achievement|
|---|---|---|---|---|---|---|---|
|C01. Data preparation|7%|U, F, F, P, U|50%|50%|75|37.5|2.625|
|C02. Temporal correctness and ledger|11%|P, M, M, P, P|30%|70%|50|15.0|1.650|
|C03. Technical Agent|5%|F, F, F, P, P|80%|20%|77|61.6|3.080|
|C04. Volatility Agent|5%|F, U, F, P, P|60%|40%|72|43.2|2.160|
|C05. Liquidity Agent|5%|F, F, F, P, P|80%|20%|70|56.0|2.800|
|C06. Fundamental Agent|10%|M, M, M, M, M|0%|100%|N/A|0.0|0.000|
|C07. Market-state representation|6%|F, F, F, F, P|90%|10%|84|75.6|4.536|
|C08. Confidence and abstention|10%|F, P, F, P, P|70%|30%|68|47.6|4.760|
|C09. Adaptive orchestration|14%|F, F, F, P, P|80%|20%|80|64.0|8.960|
|C10. Liquidity-sensitive cost mechanism|7%|P, F, M, M, P|40%|60%|65|26.0|1.820|
|C11. Persistence-aware exposure control|3%|F, M, M, M, P|30%|70%|68|20.4|0.612|
|C12. Comparisons and ablations|7%|F, P, P, P, F|70%|30%|78|54.6|3.822|
|C13. Statistical and confirmatory evaluation|6%|P, F, P, P, M|50%|50%|72|36.0|2.160|
|C14. Software Engineering and reproducibility|4%|F, F, P, U, P|60%|40%|88|52.8|2.112|
|**Overall**|**100%**||**55.4%**|**44.6%**|**74.18**||**41.097**|

*Pending includes both outstanding and explicitly unverified checkpoints.

### Completion versus implementation quality

Completion measures how much of the expected work exists. Quality measures the standard of the completed work.

C01 · Data preparation

50%

75%

C02 · Temporal correctness

30%

50%

C03 · Technical Agent

80%

77%

C04 · Volatility Agent

60%

72%

C05 · Liquidity Agent

80%

70%

C06 · Fundamental Agent

0%

N/A

C07 · Market state

90%

84%

C08 · Confidence and abstention

70%

68%

C09 · Adaptive orchestration

80%

80%

C10 · Cost mechanism

40%

65%

C11 · Persistence control

30%

68%

C12 · Comparative evaluation

70%

78%

C13 · Confirmatory evaluation

50%

72%

C14 · Software Engineering

60%

88%

Completion

Implementation quality

### 5.3 Unverified weighting

The following checkpoints have not been assigned arbitrary implementation credit.

|Component|Unverified evidence|Overall weight affected|
|---|---|---|
|Data preparation|Licensed source-data provenance and independent reconciliation|2.8%|
|Volatility Agent|Independent execution and verification of the GJR-GARCH branch|1.0%|
|Reproducibility|Complete end-to-end execution in the pinned environment using the original datasets|0.8%|
|**Total unverified**||**4.6%**|

The confirmed diagnostic completion is therefore **55.4%**. If all explicitly unverified checkpoints were subsequently demonstrated satisfactorily, completion could reach 60% without additional implementation.

However, that would still leave **40% of the weighted core work outstanding** under this assessment framework.

## 6. Component-by-component critical implementation evaluation

### C01: Data acquisition, preprocessing and quality assurance

Completion: 50% | Quality: 75/100 | Achieved: 37.5/100

**Expected implementation**

The research requires an integrated, legally obtained dataset containing historically available price, volume, turnover, corporate-action, security-listing, liquidity and financial-document information.

Inputs should be transformed into a validated ticker-date panel with explicit provenance, availability timestamps and data-quality flags.

**What has been implemented well**

The student has implemented a modular data-access layer, explicit input masks, corporate-action outcome masks, stale-price detection and dataset fingerprinting.

Relevant evidence includes:

- `poc/datalayer.py`: `DataLayer`, `AsOfView`, `Rows` and `CrossSection`.
    
- `poc/masks.py`: corporate-action and block-transfer masking.
    
- `poc/universe.py`: development and confirmatory population construction.
    
- `poc/runlog.py`: input fingerprints and cache provenance.
    

The data-access abstraction is particularly appropriate for research requiring historical information availability.

**What remains weak or incomplete**

The actual licensed source dataset and its complete construction repository are not included. Consequently, the reported 355 securities, corporate-action corrections, historical listing information and dataset reconciliation cannot be fully verified.

Furthermore, `dev_universe()` in `poc/universe.py:41` selects securities using whole-period liquidity strata. This introduces retrospective population selection, even though those strata are not directly used as predictive features.

The complete research dataset is described on page 15 of the proposal, including the absence of bid, ask and depth data.

[[W1986734_20223216.pdf]]

**Requirements to achieve 95/100**

- Provide authorised access to the raw and derived data used by the experiments.
    
- Supply field-level provenance, licences, schemas and historical availability rules.
    
- Independently reproduce the security-count and record-count reconciliation.
    
- Verify historical listing, delisting and suspension periods.
    
- Construct fold-specific eligibility using only information available at that time.
    
- Validate corporate-action adjustments against the official registers.
    
- Test approximate and disputed event dates using controlled synthetic examples.
    
- Quantify exclusions by security, year, liquidity tier and reason.
    
- Document revised versus originally published financial information.
    
- Produce a versioned dataset manifest and independently reproducible quality report.
    

### C02: Temporal correctness and financial execution ledger

Completion: 30% | Quality: 50/100 | Achieved: 15.0/100

**This is the most important existing technical weakness.**

The project requires a distinction between information availability, prediction, decision, execution and financial outcome.

The current source code provides useful temporal protection but does not yet establish that the entire economic simulation is correct.

### What has been implemented well

`poc/folds.py:69`, through `slice_fold()`, removes unsuitable fitting rows and restricts training outcomes using their resolution dates.

The Volatility Agent distinguishes current-period forecasts from subsequent holding-period forecasts.

The execution simulator also implements long-only positions, turnover, a no-trade band, costs, stale-close handling and end-of-window liquidation.

### Critical technical problems

|Problem|Source evidence|Impact|
|---|---|---|
|Same-close execution|`agents/volatility.py`, `panel.py`, `evaluate.py:28`|A decision using completed close information may be executed at a price that was no longer obtainable|
|Multi-day return attribution|`calibration.py:134`, `panel.py:105`|Trade-to-trade outcomes are treated as date-level returns|
|Missing-data selection|`panel.py:89`, `folds.py:69`|Unavailable rows can disappear before holding-period accounting|
|Dynamic capital denominator|`evaluate.py:479`|Changing securities availability may change the economic interpretation of the daily return|
|Simplified fractional-exposure calculation|`evaluate.py:28`|Multiplying exposure by a log return and subtracting costs is not generally exact self-financing wealth accounting|
|End-of-window liquidation|`evaluate.py:28`|Exit costs are charged on the last available row, potentially without establishing a tradable exit|

For example, `arm_returns()` computes:

```
gross = pos * np.nan_to_num(fwd, nan=0.0)
cost = turnover * (cost_bps / 10_000.0)
```

This is a useful simplified evaluation calculation. It is not, by itself, a complete portfolio accounting implementation.

### Recommended correction

Maintain a separate chronological execution and valuation ledger.

Required separation of forecasting, execution and valuation. This is a recommended architecture, not functionality currently present.

A calendar-based wealth representation could use:

\[ W_t=B_t+\sum_i q_{i,t}P_{i,t} \]

\[ R_t=\frac{W_t}{W_{t-1}}-1 \]

where $B_t$ is cash, $q_{i,t}$ is the number of units held, and $P_{i,t}$ is the valuation price.

A research-level implementation does not need a production exchange simulator. It does need coherent timing and internally consistent accounting.

**Requirements to achieve 95/100**

- Define explicit information, model-fit, decision, execution and outcome timestamps.
    
- Implement execution at a subsequent historically obtainable price, with a documented fallback for non-trading days.
    
- Require training outcomes to resolve before the actual model-fitting cutoff.
    
- Propagate `fwd_date` or equivalent outcome-availability timestamps to performance-reactive baselines.
    
- Prevent future data modifications from changing earlier decisions.
    
- Separate prediction labels from financial return calculation.
    
- Retain every calendar valuation date, including no-data and abstention periods.
    
- Preserve holdings across masked, inactive and stale observations.
    
- Implement explicit cash, position, turnover and fee accounting.
    
- Define dividend and corporate-action treatment, including whether the study is price-only or total-return based.
    
- Compare the corrected ledger with manually calculated synthetic scenarios.
    
- Test a security that trades on Monday and next trades on Thursday.
    
- Test full-system abstention while positions remain open.
    
- Test simultaneous security entry, exit and suspension.
    
- Independently reconcile every arm's gross return, fees, cash and final wealth.
    

**Required acceptance evidence:** All deterministic ledger examples must match their manually calculated outcomes to numerical tolerance, and no experimental arm may obtain access to unavailable prices or unresolved outcomes.

### C03: Technical Agent

Completion: 80% | Quality: 77/100 | Achieved: 61.6/100

**Expected implementation:** A price-derived expert producing a reproducible forecast or decision signal with a meaningful reliability measure.

**Actual implementation:** `poc/agents/technical.py:46`, `_series()`, implements ridge regression, technical feature generation, historical estimation, standardisation and Theil's U2-based competence assessment.

This is a defensible low-capacity modelling choice. A more complex model is not inherently required because the research investigates orchestration rather than developing a new technical-analysis algorithm.

**Weaknesses**

The current predictive signal provides limited evidence of strong competence. The earlier audit also identified observations where abstention did not reliably correspond to poor directional performance.

A weak expert can still be useful for testing orchestration, but the student must show that the pool contains genuinely complementary information.

**Requirements to achieve 95/100**

- Verify every technical feature's definition and temporal alignment.
    
- Compare ridge regression against historical mean, persistence and no-skill benchmarks.
    
- Perform chronological regularisation-parameter selection.
    
- Report MAE, RMSE, directional accuracy and MCC where applicable.
    
- Evaluate competence by liquidity tier and market regime.
    
- Compare errors during abstaining and non-abstaining periods.
    
- Validate Theil's U2 as a useful predictor of subsequent decision reliability.
    
- Test feature stability and model sensitivity.
    
- Demonstrate that technical predictions provide incremental information relative to the other agents.
    

### C04: Volatility Agent

Completion: 60% | Quality: 72/100 | Achieved: 43.2/100

**Expected implementation:** A risk-estimation component that provides a meaningful contribution to the shared decision and exposes a defensible uncertainty measure.

**Actual implementation:** `poc/agents/volatility.py` implements GJR-GARCH, EWMA fallback, historical-variance benchmarking, QLIKE-based competence and conformal-style interval-width calculations.

The earlier corrections to volatility alignment are meaningful and should be retained.

**Fundamental conceptual weakness**

The component converts elevated predicted volatility into a defensive directional vote:

```
sig = -np.clip(z / self.signal_z, -1.0, 1.0)
```

This is a risk-management heuristic. Accurate volatility prediction does not establish accurate directional return prediction.

The student has two valid architectural alternatives.

|Alternative|Advantages|Disadvantages|
|---|---|---|
|Retain Volatility as a decision-producing agent|Preserves the original four-agent structure|Requires empirical justification of its decision signal|
|Represent Volatility as a risk estimator or exposure constraint|Better alignment with the statistical meaning of volatility|Requires an explicit revision to the proposed coordination architecture|

I recommend retaining the estimator, but allowing its **role in the final decision to be determined by theoretical and experimental justification**, not by the requirement to have exactly four voting agents.

**Requirements to achieve 95/100**

- Independently execute the actual GJR-GARCH implementation.
    
- Verify conditional-variance calculations against the selected reference library.
    
- Test convergence, parameter validity and EWMA fallback.
    
- Validate volatility forecasts using QLIKE and appropriate variance benchmarks.
    
- Distinguish forecast uncertainty from financial risk.
    
- Establish whether conformal intervals are appropriately calibrated under the temporal dependence present.
    
- Compare directional interpretation against an exposure-constraint implementation.
    
- Evaluate volatility prediction and decision contribution separately.
    
- Report the frequency, cause and impact of GARCH failures and fallbacks.
    

### C05: Liquidity Agent

Completion: 80% | Quality: 70/100 | Achieved: 56.0/100

**Expected implementation:** A liquidity-aware component that contributes to forecasting, signal reliability or feasible execution.

**Actual implementation:** `poc/agents/liquidity.py:47` generates signals from liquidity-related conditions and includes historical competence-based abstention.

The implementation is functional, but its research role remains insufficiently differentiated.

The same liquidity information influences the Liquidity Agent, the market-state vector, the Technical Agent confidence coupling and the execution band.

The student must establish that these uses represent distinct mechanisms rather than duplicate the same information.

**Requirements to achieve 95/100**

- Formally distinguish liquidity forecasting, liquidity-conditioned trust and liquidity-conditioned execution.
    
- Validate the construction and orientation of every liquidity feature.
    
- Distinguish turnover, activity, illiquidity and executable market depth.
    
- Test proxy sensitivity to stale and zero-return observations.
    
- Compare the Liquidity Agent with a simple liquidity-only decision rule.
    
- Measure dependence between its output and the orchestration state.
    
- Perform a Liquidity Agent on/off experiment with otherwise identical settings.
    
- Compare liquidity as a voting signal against liquidity as a constraint.
    
- Demonstrate the conditions under which its inclusion is justified.
    
- Withdraw unsupported claims about actual execution quality where depth data are unavailable.
    

### C06: Fundamental/RAG Agent

Completion: 0% | Quality: Not applicable | Achieved: 0/100

This is the largest missing individual component.

The absence of this agent is explicitly acknowledged in `README.md`, under **Not built here**. It is also confirmed in `poc/panel.py`, where the experimental agent order is:

```
AGENT_ORDER = ("A_T", "A_V", "A_L")
```

No implementation credit can be awarded for the reported availability of the 22,893-document corpus alone.

### Why this component matters

The Fundamental Agent provides a substantially different evidence modality from the price-derived components. Its absence limits the project's ability to investigate confidence comparability across genuinely different architectures.

The original proposal specifically requires four heterogeneous agents, each with structural confidence.

[[W1986734_20223216.pdf]]

### Recommended minimum viable Fundamental Agent

A relatively simple evidence-grounded financial retrieval pipeline is sufficient. The student should not turn this component into an independent research project on Graph-RAG, OCR or LLM architecture.

**Requirements to achieve 95/100**

- Implement document-to-security and document-to-publication-date mappings.
    
- Create a validated document-processing pipeline.
    
- Implement retrieval with mandatory point-in-time metadata filters.
    
- Establish relevant financial variables and numerical calculations.
    
- Define a common prediction or decision horizon consistent with the orchestrator.
    
- Compare grounded LLM reasoning with deterministic financial-ratio extraction.
    
- Return structured outputs with source references.
    
- Reject malformed, unsupported or contradictory outputs.
    
- Implement document freshness and availability checks.
    
- Develop structural confidence based on measurable evidence properties.
    
- Calibrate the resulting signal on chronologically resolved outcomes.
    
- Evaluate retrieval using suitable measures such as Recall@k and answerability.
    
- Evaluate numerical extraction and calculation accuracy separately.
    
- Measure financial signal competence against a simple baseline.
    
- Integrate the agent into the common contract, cache and evaluation pipeline.
    
- Execute a controlled Fundamental Agent on/off experiment.
    
- Verify that no future filings enter historical decisions.
    

**Required acceptance evidence:** An operational fourth component, a validated point-in-time retrieval mechanism, structured agent outputs, source-grounded decisions, calibrated confidence, abstention behaviour and a reproducible integration experiment.

### C07: Market-state representation

Completion: 90% | Quality: 84/100 | Achieved: 75.6/100

This is the most complete major technical component.

`poc/state.py` implements the state vector, alternative liquidity constructions, cross-sectional liquidity and market-index persistence calculations.

The addition of cross-sectional liquidity, $\Lambda_t$, addresses an important limitation of the original relative-liquidity measurement.

The implemented conditioning structure is:

\[ x_t=[1,L_t,\Lambda_t,V_t,P_t] \]

**Remaining weaknesses**

The use of whole-period information for particular diagnostic or eligibility decisions must be controlled. State estimation also needs stronger construct validation: a correctly calculated feature is not necessarily a valid measurement of the market property it claims to represent.

**Requirements to achieve 95/100**

- Validate liquidity measures against available independent market statistics.
    
- Verify the causal availability of every cross-sectional observation.
    
- Restrict feature fitting and model-selection decisions to the relevant training period.
    
- Define the handling of temporarily unavailable securities in cross-sectional rankings.
    
- Test estimator stability under market shocks and missingness.
    
- Evaluate collinearity using training-window information.
    
- Demonstrate that state variables carry incremental information about conditional agent error.
    
- Report state distributions and drift by fold and regime.
    
- Verify deterministic reconstruction of the state vector from the original data.
    

### C08: Confidence calibration and abstention

Completion: 70% | Quality: 68/100 | Achieved: 47.6/100

This is one of the project's principal research contributions and needs substantially stronger validation.

The implementation includes:

- `poc/contract.py:40`: `AgentOutput`.
    
- `poc/calibration.py:29`: `accuracy_at_threshold()`.
    
- `poc/calibration.py:98`: common directional-correctness definition.
    
- `poc/orchestrator.py:66`: `softmax_floor()`.
    
- `poc/orchestrator.py:233`: confidence transformation and liquidity coupling.
    

The student has correctly recognised that confidence from different architectures should not be combined merely because all scores lie between zero and one.

However, the implemented empirical calibration mapping does not yet demonstrate that those probabilities are comparable, sufficiently calibrated or appropriate for the final decision.

### Current confidence problem

The agents' internal competence measures refer to different prediction tasks:

|Agent|Current reliability basis|Concern|
|---|---|---|
|Technical|Historical return forecasting competence|Does not necessarily predict competence under current market conditions|
|Volatility|QLIKE or interval-width-related measures|Volatility competence differs from directional competence|
|Liquidity|Directional historical loss|May duplicate market-state information|
|Fundamental|Not implemented|No cross-modality confidence evidence|

A common calibration target is necessary. The code already maps raw measures to historical directional correctness, but this target must be justified given the different meanings of the underlying agent outputs.

The student's bin-based implementation also estimates conditional accuracy rather than necessarily enforcing monotonic calibration. It should be described precisely.

**Requirements to achieve 95/100**

- Define a defensible common target event or decision-loss measure.
    
- Establish the prediction horizon for every agent.
    
- Fit calibration using chronologically resolved labels.
    
- Compare the current empirical binning with a suitable simple alternative, such as isotonic regression or logistic calibration, when statistically justified.
    
- Evaluate Brier score and calibration error for probability-valued confidence.
    
- Produce reliability diagrams and coverage-risk curves.
    
- Evaluate calibration separately across market regimes.
    
- Quantify the competence of each agent when it abstains.
    
- Distinguish low confidence from unavailable or invalid evidence.
    
- Verify hard exclusion for genuinely unavailable evidence.
    
- Verify that an all-unavailable state preserves the intended financial accounting policy.
    
- Compare confidence-aware weighting against an otherwise identical confidence-free model.
    
- Add an abstention-aware equal-weight baseline.
    
- Complete the four-agent confidence-comparability experiment.
    

Risk-coverage evaluation is an established way of assessing whether selective prediction improves reliability as coverage is reduced; it is more informative than merely reporting abstention frequency.

papers.neurips.cc

### C09: Adaptive orchestration operator

Completion: 80% | Quality: 80/100 | Achieved: 64.0/100

This is the highest-weighted component because it represents the central proposed technological contribution.

### Actual implementation

The student has implemented a low-capacity state-conditioned weighting mechanism in `poc/orchestrator.py`.

The relevant functions include `_scores()`, `_objective()`, `fit()`, `weights()`, `propose()` and `decide()`.

Its general score formulation is:

\[ z_{i,t}=\beta_i^\top x_t+\gamma_iC'_{i,t} \]

For an eligible set of $K_t$ agents, the ordinary floor-constrained softmax form is:

\[ w_{i,t}= \phi+(1-K_t\phi) \frac{\exp(z_{i,t})} {\sum_{j\in E_t}\exp(z_{j,t})} \]

The implementation additionally handles abstaining and unavailable agents through masks and special routing.

The revised combined-view objective is:

\[ \min_\theta \frac{1}{N}\sum_t \left(\sum_i w_{i,t}s_{i,t}-\tilde y_t\right)^2 +\lambda\|\theta\|_2^2 \]

This is a genuine functioning mathematical mechanism.

### Strengths

The operator supports explicit weights, low-capacity parameterisation, regularisation, train-window standardisation, availability constraints, confidence conditioning and configurable state ablations.

These are valuable design choices.

### Critical weaknesses

First, the confidence coefficients are unconstrained. The implementation uses L-BFGS-B, but does not impose non-negative confidence coefficients through bounds in `fit()`.

Therefore:

\[ \gamma_i<0 \]

would allow lower confidence to increase an agent's score, other inputs being equal.

This is not necessarily a mathematical error if the relationship is intentionally empirical. However, it conflicts with any claim that reduced confidence must reduce influence.

Second, the optimisation is based on combined forecast error, not final execution-adjusted decision quality.

Third, the model remains closely related to established feature-conditioned forecast combination and conditional mixture weighting. The actual novelty needs stronger differentiation.

Fourth, although the optimiser records its convergence status, a robust implementation should also define what happens when optimisation fails or produces unstable parameters.

### Requirements to achieve 95/100

- Formalise the complete weighting algorithm and objective.
    
- Specify exact weight constraints for all availability and abstention configurations.
    
- Verify the weight simplex for arbitrary agent counts.
    
- Integrate the Fundamental Agent without hard-coded three-agent assumptions.
    
- Establish whether confidence monotonicity is required or remains an empirical hypothesis.
    
- If monotonicity is required, constrain the confidence coefficients and test the mathematical property.
    
- Investigate sensitivity to state variables while holding other inputs constant.
    
- Quantify parameter stability across folds and seeds.
    
- Define a safe fallback for failed optimisation.
    
- Compare against a matched conventional dynamic stacking or feature-conditioned gating baseline.
    
- Compare against an abstention-aware equal-weight model.
    
- Separate the contribution of state inputs from confidence, availability and execution controls.
    
- Use controlled synthetic scenarios where the reliable expert is known to change with state.
    
- Demonstrate whether the mechanism recovers those controlled reliability changes.
    
- Evaluate the full mechanism on the frozen empirical protocol.
    

Synthetic experiments would establish whether the operator behaves as theoretically intended. They must supplement, not replace, historical empirical validation.

### C10: Liquidity-sensitive execution-cost mechanism

Completion: 40% | Quality: 65/100 | Achieved: 26.0/100

The original research proposal investigates how both execution and agent influence should change as liquidity deteriorates.

The current implementation applies a fixed transaction charge, cost sweeps and a shared liquidity-dependent no-trade band. These are important developments, but they do not complete the originally proposed cost-aware optimisation mechanism.

`README.md` explicitly acknowledges that incorporating cost inside the decision objective remains outside the current implementation pass.

### What is missing

The distinction is between:

\[ \text{Decision} \rightarrow \text{Deduct execution cost} \]

and:

\[ \text{Expected execution cost} \rightarrow \text{Optimise decision} \]

In the second case, the estimated cost influences the decision before it is committed.

### Recommended implementation approach

A modest extension is sufficient. For example, given an intended exposure $v_t$, previous exposure $p_{t-1}$, liquidity state $L_t$, and candidate position $p_t$, investigate:

\[ \min_{0\leq p_t\leq1} (p_t-v_t)^2+ \lambda_c\widehat C(p_t-p_{t-1},L_t) \]

A simple, explicitly simulated cost model could be:

\[ \widehat C(\Delta p,L) = c_f|\Delta p| + \eta(L)|\Delta p|^2 \]

where $c_f$ represents verified or declared fee assumptions and $\eta(L)$ represents a non-negative liquidity-dependent scenario parameter.

This objective is convex in the candidate position when the parameters are non-negative and treated as fixed at decision time. That does not establish convexity of the entire learned orchestration problem.

Without observed market-impact data, the second term must be described as a **proxy-based scenario model**, not a calibrated model of actual CSE execution costs.

**Requirements to achieve 95/100**

- Verify the basis and historical applicability of the 112-bps transaction charge.
    
- Distinguish transaction fees, spread, slippage and market impact.
    
- Correct turnover and capital accounting before adding more elaborate costs.
    
- Implement a defensible liquidity-dependent cost scenario.
    
- Incorporate estimated cost into the decision objective.
    
- Compare the existing no-trade band with the cost-aware optimiser.
    
- Use a shared realised-cost evaluation environment for every method.
    
- Conduct a controlled 2×2 experiment separating liquidity-conditioned reliability from in-objective cost.
    
- Compare gross return, turnover, net return, exposure and drawdown.
    
- Perform cost-parameter sensitivity analysis.
    
- State explicitly that observed market impact cannot be validated without appropriate execution data.
    

This would provide a substantially more complete response to SQ1.

### C11: Persistence-aware exposure restoration

Completion: 30% | Quality: 68/100 | Achieved: 20.4/100

The student implements volatility-persistence estimation in the state vector, including GPH-related functionality in `poc/features.py` and `poc/state.py`.

However, the presence of a persistence variable is not equivalent to implementing a persistence-aware exposure-restoration policy.

The original supporting research direction concerns the **duration of risk reduction following a volatility shock**, not simply whether persistence can be added to a feature vector.

**Requirements to achieve 95/100**

- Establish a stable, historically estimated persistence measure.
    
- Define the volatility-shock detection rule.
    
- Define a conventional volatility-level-only exposure controller.
    
- Implement a persistence-conditioned exposure-restoration rule.
    
- Compare both methods under identical shocks and risk budgets.
    
- Measure exposure-recovery duration, realised volatility, turnover and drawdown.
    
- Evaluate parameter sensitivity and instability.
    
- Test the fallback when persistence cannot be estimated reliably.
    
- Demonstrate whether persistence adds information beyond volatility level.
    

This should remain a relatively small supporting investigation.

If the project cannot accommodate it, the student should formally withdraw the separate contribution claim while retaining persistence as a tested state input where appropriate. The scope and evaluation weights would then need transparent revision rather than silently awarding completion marks for work not undertaken.

### C12: Baselines, ablation and robustness evaluation

Completion: 70% | Quality: 78/100 | Achieved: 54.6/100

This is one of the stronger aspects of the project.

`poc/arms.py`, `poc/folds.py`, `poc/evaluate.py` and `scripts/run_arms.py` implement a substantial comparative experimental framework.

The student has included equal weighting, static learned weighting, discounted inverse-MSE weighting, the proposed model and a hindsight-fitted oracle.

The recovered run contains 400 arm-fold-seed records and 480 ablation records.

### Remaining limitations

The primary equal-weight model treats abstaining agents differently from several learned arms. Although this is a legitimate pure equal-weight baseline, it does not completely isolate adaptive weighting from abstention-aware routing.

The oracle is fitted to forecast error, so it is not necessarily an economic-performance upper bound.

The Fundamental Agent ablation is absent because the agent is absent.

The closest methodological comparator, conventional feature-conditioned dynamic stacking with matched information and constraints, requires clearer experimental isolation.

**Requirements to achieve 95/100**

- Preserve pure equal weighting as the original primary baseline.
    
- Add equal weighting over eligible agents using matched abstention semantics.
    
- Retain static learned and performance-reactive weighting.
    
- Add a closely matched conventional feature-conditioned combination baseline.
    
- Use identical signal caches, data dates and execution assumptions.
    
- Ensure the performance-reactive comparator updates only when outcomes have resolved.
    
- Define the oracle strictly as a hindsight diagnostic for its actual objective.
    
- Complete all four-agent ablations.
    
- Separate market-state conditioning, confidence, abstention and cost optimisation.
    
- Predefine regularisation and floor-sensitivity experiments.
    
- Report both matched-turnover and unconstrained economic comparisons.
    
- Evaluate regime, liquidity and agent-availability sensitivity.
    
- Quantify uncertainty for important ablation effects.
    
- Retain negative, contradictory and inconclusive results.
    

### C13: Statistical inference and confirmatory validation

Completion: 50% | Quality: 72/100 | Achieved: 36.0/100

The student has implemented substantial statistical infrastructure, including:

- `poc/evaluate.py:401`: HAC paired test.
    
- `poc/evaluate.py:450`: stationary bootstrap.
    
- `poc/evaluate.py:479`: daily equal-capital aggregation.
    
- `poc/evaluate.py:522`: revised decision rule.
    
- `poc/power.py`: statistical power projection.
    

The archived daily return series reproduces the reported statistical conclusion. This is a genuine strength.

However, the validity of the inference depends upon the validity of the underlying economic return series.

### Latest pilot evidence

|Measurement|Result|
|---|---|
|Pilot population|15 securities|
|Reserved population|218 securities|
|Walk-forward folds|16|
|Seeds|5|
|Daily paired observations|1,999|
|Proposed annualised net metric|1.760%|
|Equal-weight annualised net metric|2.085%|
|Annualised difference|−0.325 percentage points|
|HAC p-value|0.7512|
|Bootstrap p-value|0.7835|
|Projected minimum detectable effect|1.722 percentage points|

The proposed mechanism has not established superiority. The observed difference is statistically inconclusive and economically below the student's proposed threshold.

The projected minimum detectable effect also exceeds the proposed 1.12-percentage-point minimum worthwhile annual improvement. Consequently, the student has not demonstrated that the intended confirmatory design will have sufficient power to detect the entire range of effects considered economically meaningful.

**Requirements to achieve 95/100**

- Correct the execution and valuation ledger before generating confirmatory returns.
    
- Define the primary estimand using consistent economic time intervals.
    
- Justify the minimum practically important effect independently of the observed pilot results.
    
- Establish a defensible distinction between development and confirmatory evidence.
    
- Account for common market exposure and security correlation.
    
- Document which information from reserved securities has already been accessed.
    
- Preserve the original pre-registration and the 13 amendments.
    
- Freeze the complete amended methodology before inspecting confirmatory outcomes.
    
- Perform power sensitivity analysis under plausible cross-sectional correlations.
    
- Specify the primary statistical comparison and secondary exploratory comparisons.
    
- Apply appropriate multiple-comparison controls where formal inference is attempted.
    
- Report effect sizes, confidence intervals and sensitivity to bootstrap block length.
    
- Use a predeclared policy for interpreting negative and inconclusive findings.
    
- Execute the complete confirmatory evaluation once the implementation satisfies the required gates.
    
- Archive the frozen configuration, outputs and analysis.
    

Repeatedly selecting configurations after observing backtest results creates a risk of false discovery. The student's transparent amendment history is valuable, but it does not replace genuinely protected evaluation evidence.

escholarship.org+1

### C14: Software Engineering and reproducibility

Completion: 60% | Quality: 88/100 | Achieved: 52.8/100

This is the strongest area in terms of the quality of implemented work.

The student has established modular source files, explicit contracts, configuration management, automated tests, Git history, reproducible manifests and a detailed correction record.

The embedded repository contains 62 commits and 33 archived run manifests.

The preceding independent test execution established:

Passed

**298**
Skipped

**69**
Failed

**0**
This represents a strong result for the tests executed, but not a fully verified production-quality implementation.

### Remaining engineering weaknesses

The complete requirements traceability matrix has not been supplied. The original proposal reports 43 requirements and nine named requirements-based tests.

[[W1986734_20223216.pdf]]

The 69 skipped tests remain outstanding for independent verification.

The reporting script has grown to approximately 2,000 lines and would benefit from separation of experimental execution, result aggregation and report generation.

**Requirements to achieve 95/100**

- Supply the complete 43-requirement specification and traceability matrix.
    
- Map every relevant requirement to code, tests and actual verification results.
    
- Execute the skipped tests in the appropriate pinned environment.
    
- Establish continuous integration for deterministic unit and integration tests.
    
- Separate licensed-data integration tests from synthetic tests.
    
- Test complete four-agent integration.
    
- Add regression tests for every remaining confirmed defect.
    
- Verify configuration and data-fingerprint mismatch handling.
    
- Test failed optimisation, missing files, corrupt records and unavailable APIs.
    
- Refactor experimental execution and reporting into cohesive modules.
    
- Measure runtime, memory usage and scaling to the intended research universe.
    
- Establish secure handling of model-service credentials and licensed data.
    
- Reproduce the project from a clean checkout using the documented environment.
    
- Preserve every final experimental result in an auditable archive.
    

## 7. Independent critical evaluation of technical quality

The following assesses the applicable technical dimensions independently of the completion-weighted matrix.

The marks measure currently evidenced quality within each dimension. They are diagnostic and are not added together to produce another overall mark.

|Technical evaluation dimension|Current /100|Strength and critical limitation|Requirement for 95+|
|---|---|---|---|
|1. Research problem alignment|**86**|Strong central mechanism; incomplete supporting questions|Complete all essential objectives and trace their implementation|
|2. Research-gap coverage|**58**|Several mechanisms implemented; Fundamental Agent and cost objective missing|Implement and validate every retained research-gap mechanism|
|3. Research novelty implementation|**52**|State-conditioned gating exists; full novel configuration incomplete|Implement the complete differentiated mechanism|
|4. Technological contribution|**43**|Promising extension, not yet convincingly validated|Establish attributable scientific findings beyond routine integration|
|5. Algorithm selection and design|**78**|Sensible low-capacity methods; questionable signal semantics|Justify the decision representation and matched alternatives|
|6. Methodological correctness|**55**|Numerous leakage corrections; financial ledger unresolved|Establish end-to-end temporal and economic correctness|
|7. Technical sophistication|**83**|Multiple estimators, gating, calibration and testing|Integrate and validate sophisticated mechanisms rather than merely include them|
|8. Dataset suitability|**72**|Appropriate documented data sources; raw evidence not independently verified|Verify the actual source panel and historical eligibility|
|9. Preprocessing and features|**78**|Strong feature construction and explicit masks|Reconcile corporate actions, non-trading intervals and causal selection|
|10. Model implementation|**74**|Three functional models; differing output semantics|Validate each model and complete the fourth|
|11. Optimisation and hyperparameters|**73**|Regularisation and sensitivity analysis present|Define optimisation failure handling and nested temporal selection|
|12. System architecture|**85**|Modular layers and clear contracts|Complete four-agent integration and separate execution from evaluation|
|13. Software Engineering principles|**88**|Strong version control and structured interfaces|Complete traceability and independent acceptance evidence|
|14. Code quality and maintainability|**84**|Generally cohesive modules; reporting complexity|Refactor large scripts and document public interfaces|
|15. Component integration|**70**|Three-agent integration operational|Complete Fundamental Agent, ledger and cost optimisation|
|16. Functional correctness|**70**|Substantial tests passed; significant evaluation assumptions remain|Correct critical defects and execute complete tests|
|17. Computational efficiency|**72**|Caching and low-capacity model reduce duplication|Supply measured time, memory and profiling results|
|18. Scalability|**60**|Wider-universe design exists; full run not demonstrated|Measure scaling to the intended confirmatory population|
|19. Robustness and reliability|**76**|Masks, fallback and abstention implemented|Validate failure behaviour and stress scenarios|
|20. Generalisability|**45**|CSE-specific evidence dominates|Controlled transfer or synthetic mechanism-level validation|
|21. Security and privacy|**68**|Restricted research scope; controls incompletely evidenced|Demonstrate credential, data-access and model-transfer safeguards|
|22. Error handling and recovery|**78**|Explicit cursor exceptions and fallback paths|Verify model failure, corrupt input and all-unavailable cases|
|23. Explainability and interpretability|**81**|Explicit weights, entropy and sensitivity traces|Demonstrate stable and correctly interpreted weight behaviour|
|24. Testing and validation|**84**|298 independently passed tests; 69 skipped|Execute applicable outstanding tests and link to requirements|
|25. Experimental design|**71**|Controlled comparisons and chronological folds|Resolve temporal accounting, outcome masks and holdout independence|
|26. Baselines and benchmarking|**80**|Strong equal, static and reactive comparisons|Add matched abstention and methodological controls|
|27. Ablations and sensitivity|**86**|Extensive three-agent experiments|Complete four-agent and cost-mechanism factorial evaluation|
|28. Statistical reliability|**72**|HAC, bootstrap and power projection|Validate underlying return series and dependence assumptions|
|29. Reproducibility|**90**|Strong manifests, fingerprints and Git history|Independent clean-environment reproduction|
|30. Practical applicability|**55**|Experimental mechanism works; execution realism unresolved|Establish defensible simulation and clearly bounded applicability|

The data-quality, scalability, security and reproducibility marks remain especially provisional because their full supporting evidence is unavailable.

### Non-applicable evaluation areas

I have not penalised the student for not implementing a graphical interface, production trading service, user-account system, mobile application or enterprise deployment infrastructure.

Those are outside the legitimate scope of this research project.

Similarly, I would not require the student to introduce deep learning, reinforcement learning, a larger language model or distributed computing simply to increase technical complexity.

## 8. Research novelty and technological contribution verification

### 8.1 Critical examination of the proposed novelty

The literature supports investigating explicit, dynamic and feature-conditioned forecast combination. It does not support treating these ideas in themselves as new.

The following established research is particularly relevant:

|Research|Relevance to this project|
|---|---|
|Montero-Manso et al. (2020), _FFORMA: Feature-based forecast model averaging_, [DOI](https://doi.org/10.1016/j.ijforecast.2019.02.011?utm_source=chatgpt.com)|Establishes feature-conditioned weighting over multiple forecasting methods|
|Wang et al. (2023), _Forecast combinations: An over 50-year review_, [DOI](https://doi.org/10.1016/j.ijforecast.2022.11.005?utm_source=chatgpt.com)|Reviews time-varying weights, nonlinear combination, error correlation and the difficulty of outperforming simple combinations|
|_Time-varying forecast combination for high-dimensional data_ (2023), [Publisher](https://www.sciencedirect.com/science/article/pii/S0304407623000556?utm_source=chatgpt.com)|Demonstrates that time-varying combination and regularised weight estimation are established research directions|
|Geifman and El-Yaniv (2017), _Selective Classification for Deep Neural Networks_, [Publisher](https://papers.neurips.cc/paper_files/paper/2017/hash/4a8423d5e91fda00bb7e46540e2b0cf1-Abstract.html?utm_source=chatgpt.com)|Provides methodological grounding for selective prediction and coverage-risk analysis|
|Bailey et al. (2016), _The Probability of Backtest Overfitting_, [DOI](https://doi.org/10.21314/JCF.2016.322?utm_source=chatgpt.com)|Supports strict controls over repeated financial model selection and backtesting|

research.monash.edu+4

These are targeted references to establish technical expectations, not a fresh exhaustive literature survey.

The student's best contribution is therefore a **reliability- and availability-aware extension of feature-conditioned combination for methodologically heterogeneous decision components**, with controlled investigation of market-state dependence.

That is a more defensible claim than proposing adaptive weighting itself as a novel invention.

### 8.2 Novelty implementation and validation matrix

|Research gap|Claimed contribution|Expected implementation|Current implementation|Completion|Validation evidence|Current novelty strength /100|
|---|---|---|---|---|---|---|
|Main gap: fixed or insufficiently state-conditioned influence|Explicit state-conditioned orchestration|Interpretable adaptive operator, heterogeneous outputs, reliable coordination and strong comparisons|Three-agent state-conditioned operator implemented|74.2%*|Controlled pilot; no superiority established|**60**|
|SQ1: liquidity-conditioned influence and execution|Joint consideration of signal reliability and execution friction|Liquidity-dependent trust and cost-aware decision optimisation|Confidence coupling and no-trade band; original cost objective missing|56.7%|Sensitivity and partial ablations; weak evidence of incremental value|**45**|
|SQ2: heterogeneous confidence|Comparable structural confidence and availability handling|Calibrated reliability across unlike architectures|Calibration and abstention for three agents; Fundamental Agent absent|35.0%|Partial diagnostics; comparability not demonstrated|**50**|
|Supporting persistence direction|Persistence-aware exposure restoration|Risk-duration-aware restoration compared with volatility-only control|Persistence feature present; separate restoration policy absent|30.0%|Persistence ablation only|**35**|

*The main-gap percentage covers the market-state, operator, comparison and statistical components. The separate confidence and liquidity rows capture dependent contributions, so 74.2% does not mean the full main research question is nearly resolved.

The novelty-strength marks assess how convincingly the current implementation substantiates each claim. They do not represent a certified percentage of originality.

### Overall research classification

|Classification|My assessment|
|---|---|
|Routine application of existing technology|No, the project goes beyond this|
|Simple reproduction of prior work|No, several meaningful adaptations exist|
|Conventional integration|Partially|
|Improvement to an existing methodology|Plausible|
|Technically meaningful extension of prior research|Promising, but incomplete|
|Genuinely novel and experimentally validated contribution|**Not yet demonstrated**|

The project currently occupies the position between **a sophisticated integration of existing techniques and a potentially meaningful methodological extension**.

The distinction will depend upon the final mechanism, its relationship to existing dynamic combinations and the strength of controlled validation.

## 9. Critical interpretation of the actual research results

### 9.1 Has the proposed orchestration mechanism demonstrated effectiveness?

The latest recovered run, `2026-12-13_b6495fd_s11-power`, provides the following evidence.

![[13-12-2026-confirmatory-power-run.png]]

■ Gross metric

■ Transaction cost

■ Net metric

Independently aggregated from the archived 400 arm-fold-seed records. Values are mean summed return metrics per fold under the current simulator, not independently verified compounded portfolio returns.

The proposed mechanism generates a greater gross-return metric than equal weighting but incurs more than twice the reported transaction-cost metric.

It also performs less favourably on several other measures, including combined-view MSE, Sharpe ratio and maximum drawdown.

Therefore, it would be incorrect to attribute all underperformance exclusively to transaction costs.

### 9.2 Are the proposed conditioning variables contributing meaningfully?

![[13-12-2026-conditioning-variable-contribution.png]]

Positive values indicate better descriptive pilot performance when the component is removed. Negative values indicate worse performance when removed. These differences are not established statistically significant effects.

|Component|Current research evidence|
|---|---|
|Within-security liquidity|No demonstrated incremental benefit|
|Cross-sectional liquidity|No demonstrated incremental benefit|
|Volatility level|Modest descriptive evidence of benefit|
|Persistence|Modest descriptive evidence of benefit|
|Confidence|No demonstrated incremental benefit|
|Liquidity-confidence coupling|No material observed effect|

This is scientifically important.

The student has implemented many of the proposed variables, but implementation alone does not establish their necessity or value.

### 9.3 What should the student investigate?

The student should investigate the following competing explanations without repeatedly tuning against the reserved evaluation population.

|Possible explanation|Required diagnostic experiment|
|---|---|
|Individual agents lack sufficient complementary competence|Measure individual errors, error correlation and conditional competence|
|State variables do not reliably predict relative agent performance|Evaluate the relationship between state and future relative agent error|
|The weighting model overfits|Compare training and held-out losses against simpler gating models|
|The confidence transformation is ineffective|Assess calibration and compare against confidence-free weighting|
|Abstention removes useful information|Evaluate risk-coverage and competence during abstained periods|
|Adaptive weights create excess turnover|Compare matched-turnover and cost-adjusted outcomes|
|The shared no-trade band suppresses differences|Evaluate execution-filter sensitivity and decision coverage|
|The financial evaluation is temporally distorted|Repeat experiments using the corrected execution ledger|
|The incomplete agent pool lacks meaningful heterogeneity|Complete and test the Fundamental Agent|

**Do not respond to negative pilot results by simply replacing ridge regression with deep learning, adding more indicators or introducing further agents.** That would increase complexity without necessarily resolving the research problem.

## 10. What the student has done particularly well

|Strength|Why it is academically or technically significant|Recommendation|
|---|---|---|
|Focused research direction|Investigates a mechanism rather than building a generic trading application|Retain|
|Explicit orchestration operator|Provides inspectable weights and a mathematically defined objective|Extend and validate|
|Point-in-time architecture|Recognises the importance of temporal information availability|Retain and complete|
|Systematic defect correction|`FIXES.md` identifies causes, corrections and experimental consequences|Maintain|
|Transparent negative results|Student reports that equal weighting performs better|Retain without qualification|
|Methodological amendment records|Changes are acknowledged rather than presented as original decisions|Preserve and independently verify|
|Reproducible experimental infrastructure|Configuration, datasets and source commits are fingerprinted|Extend to independent reproduction|
|Controlled common-input comparisons|Reduces the possibility that differing agent inputs explain performance differences|Retain|
|Extensive ablation framework|Supports attribution of the proposed mechanism's behaviour|Extend to full four-agent architecture|
|Automated regression testing|Provides strong engineering evidence of corrected defects|Complete skipped and outstanding tests|
|Cost sensitivity|Demonstrates that economic conclusions depend on transaction assumptions|Extend to coherent execution accounting|
|Low-capacity design|Appropriate for noisy financial data and interpretability|Avoid unnecessary complexity|

Several aspects of the student's version control, defect analysis, research transparency and reproducibility infrastructure already approach outstanding undergraduate research practice.

These strengths should not be lost while addressing the remaining implementation.

## 11. Consolidated technical weaknesses and severity register

|ID|Severity|Technical weakness|Required correction and verification|
|---|---|---|---|
|W01|Critical|Fundamental Agent absent|Implement, independently evaluate and integrate through the common contract|
|W02|Critical|Same-close execution assumption|Introduce executable timestamps and pass temporal regression tests|
|W03|Critical|Multi-day prediction targets treated as daily financial returns|Separate label construction from calendar-date portfolio accounting|
|W04|Critical|Missing and masked observations can disappear from the financial ledger|Preserve holdings, cash and valuation continuity|
|W05|Critical|Main contribution not conclusively validated|Complete frozen, controlled confirmatory investigation|
|W06|High|Common numerical signal range does not establish semantic equivalence|Define comparable forecasts or separate risk constraints from directional votes|
|W07|High|Confidence comparability unproven|Establish common calibration outcomes and validate reliability|
|W08|High|Retrospective security selection|Implement historical eligibility or explicitly restrict generalisation|
|W09|High|Reserved securities share market periods and state information|Document information access and strengthen confirmatory design|
|W10|High|Original cost-aware optimisation absent|Implement bounded liquidity-cost scenarios inside the decision objective|
|W11|High|Fixed statutory fee is not a complete friction model|Separate fees from unvalidated spread and impact proxies|
|W12|High|Persistence-aware restoration absent|Implement the distinct control mechanism or formally withdraw the claim|
|W13|High|Confidence coefficients can be negative|Justify unrestricted learning or enforce monotonic reliability constraints|
|W14|High|Closest methodological baseline insufficiently isolated|Add matched conventional feature-conditioned combination|
|W15|High|Equal-weight comparator has different agent-abstention semantics|Add a matched abstention-aware equal-weight comparator|
|W16|High|Power assumptions may be optimistic|Re-estimate under corrected accounting and realistic dependence|
|W17|High|Post-pilot amendments complicate confirmatory interpretation|Freeze methodology and disclose all prior outcome exposure|
|W18|Medium|Oracle treated as an economic performance ceiling|Restrict interpretation to its optimisation objective|
|W19|Medium|No-trade band suppresses all trades in several folds|Report coverage, exposure and matched execution comparisons|
|W20|Medium|Agent overlap and double counting|Perform controlled signal-dependence and mechanism-isolation studies|
|W21|Medium|Incomplete optimisation failure handling|Add tested fallback and convergence diagnostics|
|W22|Medium|GARCH branch not independently verified|Execute actual model integration tests|
|W23|Medium|69 tests skipped|Resolve required environment and dataset dependencies|
|W24|Medium|Full requirements traceability not supplied|Map all applicable requirements to implementation and evidence|
|W25|Medium|Scalability not demonstrated at full population size|Conduct runtime and resource profiling|
|W26|Medium|Generalisability not established|Separate reusable logic and evaluate controlled transferability|
|W27|Low|Standalone acceptance reports contain older results|Synchronise with archived run identifiers|
|W28|Low|Large reporting script|Refactor into execution, analysis and reporting modules|

W01-W05 are the issues most likely to undermine the final scientific contribution if left unresolved.

## 12. Technical roadmap towards 95/100

The following roadmap targets an **achieved component score of 95/100**, meaning both completion and technical quality must be exceptional.

For example, completing 90% of a component to a quality of 100/100 produces an achieved score of only 90/100 under your prescribed formula.

### 12.1 Component-specific improvement roadmap

|Component|Current achieved|Target|Gap|Specific improvement|Required validation|Priority|Estimated effort|
|---|---|---|---|---|---|---|---|
|C01. Data preparation|37.5|95|57.5|Source-data verification, historical eligibility, provenance and mask validation|Reproduce complete data-quality report|P0|10-16 hrs|
|C02. Temporal correctness|15.0|95|80.0|Separate prediction targets, execution events and calendar valuation|Synthetic ledger tests and full temporal audit|P0|24-36 hrs|
|C03. Technical Agent|61.6|95|33.4|Baseline competence, robustness and calibration tests|Chronological predictive evaluation|P1|8-12 hrs|
|C04. Volatility Agent|43.2|95|51.8|Verify GARCH branch and risk-to-decision semantics|Variance benchmarks and integration tests|P1|8-12 hrs|
|C05. Liquidity Agent|56.0|95|39.0|Separate signal, trust and execution roles|Conditional competence and agent ablation|P1|8-12 hrs|
|C06. Fundamental Agent|0|95|95.0|Point-in-time retrieval, grounded reasoning, common output and abstention|Retrieval, numerical, temporal and integration tests|P0|32-48 hrs|
|C07. Market state|75.6|95|19.4|Validate state measures and causal construction|State stability and feature-dependence tests|P1|6-10 hrs|
|C08. Confidence|47.6|95|47.4|Common target, calibration and availability semantics|Risk-coverage, calibration and four-agent evaluation|P0|16-24 hrs|
|C09. Orchestration|64.0|95|31.0|Formalise behaviour, reliability constraints and comparative mechanism|Synthetic expert-switching and controlled empirical tests|P0|12-18 hrs|
|C10. Cost mechanism|26.0|95|69.0|Cost-aware allocation objective and proxy scenarios|Factorial trust/cost comparisons|P1|16-24 hrs|
|C11. Persistence|20.4|95|74.6|Exposure restoration policy and matched control|Post-shock recovery evaluation|P2|8-12 hrs|
|C12. Comparative evaluation|54.6|95|40.4|Matched baselines, full ablations and robustness|Frozen identical-input experiments|P1|18-26 hrs|
|C13. Confirmatory research|36.0|95|59.0|Final estimand, dependence-aware inference and protocol freeze|Complete confirmatory outputs and statistical analysis|P0|12-20 hrs|
|C14. Engineering|52.8|95|42.2|Traceability, outstanding tests, profiling and clean reproduction|Complete verified acceptance package|P1|10-16 hrs|
|**Total indicative effort**|||||||**188-286 hrs**|

These are planning estimates of student effort, not measured durations. They exclude dissertation writing and unpredictable external API delays, dataset-access problems and lengthy experimental runs. Some tasks overlap, and the estimates should be refined after the critical technical corrections.

Given the student's previously established part-time working arrangements, the entire exceptional-standard roadmap should not be treated as work that must necessarily be completed before the IPD.

### 12.2 Highest-priority files and implementation stages requiring modification

|File or module|Required modification|
|---|---|
|`poc/panel.py`|Generalise agent registration; separate evaluation eligibility from financial accounting|
|`poc/folds.py`|Explicit outcome-resolution and model-fit cutoffs|
|`poc/calibration.py`|Validated common confidence target and calibration diagnostics|
|`poc/arms.py`|Matched abstention-aware baseline and resolved-outcome tracking|
|`poc/evaluate.py`|Execution ledger, calendar valuation, coherent economic statistics|
|`poc/universe.py`|Historically valid population eligibility|
|`poc/orchestrator.py`|Confidence constraints where justified, optimisation fallback and generalised routing|
|`poc/agents/volatility.py`|Validate risk-to-decision relationship|
|`poc/agents/liquidity.py`|Separate liquidity signal and constraint roles|
|New Fundamental Agent module|Financial-document retrieval, reasoning and reliability|
|New execution/valuation module|Separate event and wealth accounting from statistical evaluation|
|New cost-aware allocation module|Include expected execution cost before allocation commitment|
|`scripts/run_arms.py`|New baselines, four-agent experiments and modular reporting|
|`poc/power.py`|Re-estimate power using the corrected evaluation structure|
|`tests/`|Regression, integration, causality, ledger and four-agent acceptance tests|

## 13. Dependency-aware implementation sequence

Do not execute the final confirmatory experiment before the critical corrections, full research configuration and protocol freeze are complete.

### Stage 1: Critical technical corrections

**Objective:** Establish a trustworthy experimental foundation.

Tasks:

- Correct execution timing.
    
- Separate prediction targets from realised financial accounting.
    
- Preserve cash and positions across missing-data intervals.
    
- Review historical security eligibility and outcome availability.
    
- Verify source-data lineage and licensing.
    
- Add targeted regression tests.
    

**Deliverable:** A temporally consistent data and execution pipeline, verified using deterministic test scenarios.

**Completion gate:** No known critical look-ahead or financial-accounting defect remains unresolved.

### Stage 2: Completion of missing core components

**Objective:** Complete the minimum research artefact promised in the proposal.

Tasks:

- Implement the Fundamental Agent.
    
- Validate point-in-time retrieval and financial-document reasoning.
    
- Establish common decision semantics.
    
- Extend confidence calibration and abstention.
    
- Integrate the complete agent pool.
    
- Verify end-to-end execution.
    

**Deliverable:** A functioning integrated four-component research prototype.

**Completion gate:** Every retained agent performs its specified function, satisfies its contract and participates meaningfully in the shared decision.

### Stage 3: Research contribution enhancement

**Objective:** Establish a clearly differentiated and technically justified mechanism.

Tasks:

- Formalise and verify the weighting operator.
    
- Resolve confidence monotonicity and availability semantics.
    
- Implement liquidity-sensitive cost optimisation.
    
- Separate liquidity-conditioned reliability from execution effects.
    
- Complete persistence-aware restoration if retained.
    
- Validate behaviour using controlled synthetic scenarios.
    

**Deliverable:** A complete and inspectable research mechanism with evidence supporting its technical correctness.

**Completion gate:** Every retained research claim corresponds to an implemented mechanism and an identifiable controlled experiment.

### Stage 4: Experimental evaluation and benchmarking

**Objective:** Answer the research questions using credible empirical evidence.

Tasks:

- Complete matched baseline definitions.
    
- Complete the planned ablations.
    
- Validate the primary estimand and power assumptions.
    
- Freeze the experimental protocol.
    
- Execute the confirmatory investigation.
    
- Conduct predeclared regime, liquidity and sensitivity analyses.
    
- Report all relevant results, including negative findings.
    

**Deliverable:** A complete frozen experimental evidence package.

**Completion gate:** All research questions can be answered from the resulting evidence without relying on unsupported claims or outcome-driven methodological changes.

### Stage 5: Technical refinement

**Objective:** Improve the quality of the completed research artefact.

Tasks:

- Refactor overly large modules.
    
- Complete exception handling and recovery.
    
- Execute all applicable outstanding tests.
    
- Establish full requirements traceability.
    
- Measure computational scaling.
    
- Validate model-service and data-security controls.
    
- Complete technical documentation.
    

**Deliverable:** A maintainable, reliable and appropriately scalable research codebase.

**Completion gate:** No essential functional or quality requirement remains unverified without an explicitly justified limitation.

### Stage 6: Final independent validation

**Objective:** Establish that the completed research can be independently examined and defended.

Tasks:

- Reproduce the final environment from a clean checkout.
    
- Verify dataset fingerprints.
    
- Recreate the full experiment using authorised data access.
    
- Compare reproduced results against archived results.
    
- Complete the final requirements acceptance report.
    
- Reconcile the research questions, claims, implementation and findings.
    
- Prepare the supporting evidence for the final dissertation and viva.
    

**Deliverable:** A reproducible, independently defensible final research submission.

**Completion gate:** Every retained contribution is either convincingly supported by evidence or transparently reported as unsupported by the findings.

## 14. Five highest-priority improvements

If I were supervising this student, I would require the following five improvements before allowing the project to progress to unrestricted confirmatory evaluation.

#### 01. Correct the experimental execution and valuation methodology

Resolve same-close execution, multi-day return attribution, missing observations, outcome availability and cash/position accounting.

Protects the scientific validity of all subsequent results.

#### 02. Implement the Fundamental Agent

Complete the distinct information modality required for the proposed heterogeneous-agent research.

Currently accounts for the largest completely missing component.

#### 03. Resolve decision semantics and confidence comparability

Establish whether all components contribute comparable decisions, and whether their confidence scores represent equivalent reliability.

Essential to the validity of the weighted combination.

#### 04. Complete and differentiate the novel mechanism

Add the relevant methodological comparator, separate liquidity-related effects and complete the cost-aware decision objective.

Establishes the technological contribution beyond conventional ensemble learning.

#### 05. Freeze and execute a scientifically defensible confirmatory experiment

Protect held-out evidence, correct statistical assumptions and report the findings independently of whether the proposed method wins.

Converts a functioning prototype into validated research.

## 15. Final consolidated assessment

### 15.1 Quantitative assessment

|Evaluation measure|Current result|
|---|---|
|Overall core implementation completion|**55.40%**|
|Overall pending work, including unverified work|**44.60%**|
|Identified outstanding work|**40.00%**|
|Explicitly unverified weighting|**4.60%**|
|Quality of evidenced completed implementation|**74.18/100**|
|Overall weighted implementation achievement|**41.10/100**|
|Research-gap implementation coverage|**57.65%**|
|Research novelty implementation score|**51.72/100**|
|Technological contribution achievement|**43.34/100**|
|Experimental validation achievement|**46.02/100**|
|Fundamental Agent completion|**0%**|
|Adaptive orchestration completion|**80%**|
|Software Engineering quality|**88/100**|
|Reproducibility quality|**90/100**|
|Confirmatory evaluation readiness|**Not ready**|
|Final submission readiness|**Not ready**|

The additional research-gap, novelty and validation scores are calculated from relevant subsets of the weighted component matrix:

- Research-gap coverage uses C05-C13 completion.
    
- Novelty implementation uses achieved scores for C07-C11.
    
- Technological contribution achievement uses C05-C13 achieved scores.
    
- Experimental validation achievement uses C12 and C13.
    

These subset scores overlap and must not be added to the overall result.

### 15.2 Research maturity

Research problem alignment

86.0

Software Engineering quality

88.0

Reproducibility quality

90.0

Core implementation completion

55.4

Research-gap coverage

57.6

Novelty implementation achievement

51.7

Experimental validation achievement

46.0

Technological contribution achievement

43.3

Overall implementation achievement

41.1

All displayed measures are on a 0-100 scale, but they measure different properties. High engineering quality must not be confused with completed or scientifically validated research.

### 15.3 Does the project currently solve its research problem?

|Question|Verdict|
|---|---|
|Has the student implemented an adaptive orchestration operator?|**Yes**|
|Does the operator respond to market-state variables?|Yes, within the current implemented configuration|
|Are all four originally proposed agents implemented?|**No**|
|Has the student demonstrated confidence comparability across all heterogeneous architectures?|**No**|
|Has the original cost-aware decision mechanism been completed?|Partially|
|Has persistence-aware exposure restoration been demonstrated?|No|
|Has the proposed operator outperformed equal weighting?|Not on the primary reported pilot comparison|
|Has the student established when state-conditioned orchestration is beneficial?|Only preliminary descriptive evidence|
|Has the research novelty been fully implemented?|Partially|
|Has the contribution to the Body of Knowledge been scientifically established?|**Not conclusively**|
|Is the implementation ready for final submission?|**No**|
|Is the project capable of reaching an exceptional standard?|Yes, conditionally|

### 15.4 Assessment confidence and limitations

I have high confidence in the source-code-based findings concerning the missing Fundamental Agent, the implemented orchestration objective, the current evaluation structure, the comparator definitions and the archived pilot results.

The earlier independent testing and recalculation of the statistical results provide additional supporting evidence.

However, the following remain necessary for complete independent validation:

- The original licensed dataset and its construction repository.
    
- The standalone authoritative pre-registration and amendment register.
    
- The complete 43-requirement traceability matrix.
    
- The matching pinned execution environment.
    
- Independent execution of the outstanding skipped tests.
    
- Independent reproduction of all experimental results from the original data.
    

The optional 95/100 target is achievable only if these evidence gaps and the substantive implementation deficiencies are addressed. I cannot guarantee a final academic mark.

## 16. Final examiner's verdict

The student's current implementation demonstrates **substantial research initiative, very good Software Engineering practice and an unusually mature approach to experimental transparency and defect correction**.

Nevertheless, the project is incomplete when evaluated against the technical implementation fundamentally required to address its research questions.

The most significant concern is not that the proposed mechanism currently loses to equal weighting. That is an academically legitimate pilot finding.

The major concern is that the full research contribution has not yet been implemented and tested under a sufficiently valid, complete and independently reproducible experimental framework.

The student must now move from:

**A functioning three-agent financial research prototype**

to:

**A complete, scientifically validated, reliability-aware heterogeneous-agent orchestration mechanism with defensible temporal, economic and statistical evaluation.**

### Final judgement

|Aspect|Judgement|
|---|---|
|Current quality of completed work|Very good|
|Current extent of core completion|Substantially incomplete|
|Research potential|High|
|Need to change research topic|No|
|Need to add unnecessary functionality|No|
|Need to correct methodology|Critical|
|Need to complete missing implementation|Critical|
|Potential for 95/100|Realistic if the scope remains controlled and the required evidence is obtained|

**My principal recommendation is to freeze unnecessary research expansion and concentrate on completing the missing core, correcting the experimental methodology, and validating the actual technological contribution.**

An exceptional Software Engineering research project does not need every hypothesis to succeed. It does need every retained research question to be investigated with a technically correct artefact, a rigorous methodology, controlled experiments and conclusions proportionate to the evidence.

That is the standard this student must now achieve.