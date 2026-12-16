---
date: 2026-12-13
type: assessment-feedback
project: FYP, Adaptive Multi-Agent Orchestration for the Colombo Stock Exchange
module: 6SENG010C Software Engineering Final Project
assessment: Project Proposal
submitted: 2026-11-05
final_mark: 83
module_contribution: 12/15
tags: [fyp, project-proposal, evaluation, feedback, rubric]
---

# Project Proposal, Examiner Evaluation

**Submitted:** 5 November 2026 · **Evaluation recorded:** 13 December 2026

*Related: [[02-11-2026]] pre-submission review · [[Viva Question Bank]]*

---

## Result

| | |
|---|--:|
| **Final mark awarded** | **83/100** |
| **Contribution to module** | **12/15** |
| Band | Outstanding |
| Evaluation sheet total | 82.40/100 |

The evaluation sheet computes a weighted total of 82.40. The mark awarded was **83**. The two differ slightly, so where this note reports 82.40 it is reproducing the evaluation's own arithmetic, not the final result.

### How it moved

| Review | Mark | Band |
|---|--:|---|
| [[24-10-2026]] formative | 60.95 | Good |
| [[02-11-2026]] formative | 74.35 | Excellent |
| **Submitted, examined** | **83** | **Outstanding** |

A rise of 22 marks from the first formative assessment to the examined result, and 8.65 from the final pre-submission review.

### Where the marks came from

Eight of nine criteria scored 81 or above and were classified Outstanding. **Academic Practice and Referencing at 68 was the single outlier**, and the only criterion classified below Outstanding. It was flagged as the weakest area in both formative reviews and fell from 50 to 48 between them, so it is the one criterion that never recovered before submission.

> Had Academic Practice reached the level of the other eight, roughly 83, the weighted total would have risen by about 0.75. The 5% weighting limited the damage.

### What the examiner said holds it below 90

Six technical concerns, set out in section 4, none of which are about the quality of the Software Engineering work:

1. Whether the four proposed agents are genuinely comparable heterogeneous predictors
2. Weighted individual-agent loss is not equivalent to combined forecast loss
3. Liquidity is not established as a proxy for agent reliability
4. Whether the financial evaluation is executable at the assumed timing
5. Moving weights does not by itself establish useful orchestration
6. The fundamental agent may undermine point-in-time correctness through LLM knowledge contamination

### Note on the implementation findings

Section 3 assesses [[fyp_code.zip]], whose records are dated 22 to 24 November 2026, after the 5 November submission. The examiner states these findings are provided **for subsequent supervision rather than retrospective adjustment of the PP mark**. The headline there is that the primary research success criterion was **not met**: the observed median improvement of 0.06313 falls well short of the pre-registered margin of 0.48599, with p-values around 0.85 across three tests.

> The examiner treats this as an acceptable research outcome, not a failure, and commends the explicit separation of successful mechanism implementation from unsuccessful research hypotheses.

---

## 1. Criterion-by-criterion marking

|**Assessment criterion**|**Weight**|**Mark /100**|**Weighted mark**|
|---|---|---|---|
|1. Problem or Opportunity and Project Goal|10%|85|8.50|
|2. Background and Evidence|10%|85|8.50|
|3. Initial Requirements and Indicative Solution|20%|83|16.60|
|4. Methodology and Development Approach|15%|84|12.60|
|5. Project Plan Feasibility and Risk|10%|81|8.10|
|6. Responsible Project Considerations|10%|81|8.10|
|7. Appropriateness of Scope|10%|85|8.50|
|8. Academic Practice and Referencing|5%|68|3.40|
|9. Communication of the Proposal|10%|81*|8.10|
|**Total**|**100%**||**82.40**|

*Communication is provisionally assessed from the submitted written and visual materials. Oral delivery, time management, responses to questions and demonstrated ownership remain unassessed.

The marks have been awarded using the descriptors and weightings of the [[6SENG010C_PP_Marking_Rubrics_2026-2027_V3.xlsx|Software Engineering PP rubric]]. The rubric assesses the quality of the proposed work rather than awarding marks merely for including particular diagrams, models or technologies.
## 2. Detailed evaluation against each assessment criterion

### Criterion 1: Problem or Opportunity and Project Goal

| Mark | Classification |
|--:|---|
| **85/100** | Outstanding |

**Working well**
The student identifies a technically meaningful problem concerning the combination of methodologically heterogeneous financial agents when the reliability of their evidence varies under different market conditions.

Rather than simply developing a stock-price prediction model or an automated trading application, the student proposes investigating how the influence of individual agents should change according to measurable market conditions.

Four distinct agents are proposed.

|**Agent**|**Intended contribution**|
|---|---|
|Technical agent|Price-derived directional information|
|Fundamental agent|Information retrieved from company filings|
|Volatility agent|Volatility and risk-related information|
|Liquidity agent|Trading conditions and liquidity-related information|

The central research problem is particularly relevant in a market characterised by thin trading, intermittent information availability and changing volatility conditions.

The proposal also establishes an important distinction between investigating the effectiveness of the orchestration mechanism and demonstrating that the resulting system is profitable.

The main research question and supporting questions investigate market-state conditioning, liquidity-sensitive execution and confidence comparability.

The six objectives are appropriately mapped to these questions.

[[W1986734_20223216.pdf]]

**Needs improvement**
The principal conceptual issue is the distinction between **agent reliability, predictive accuracy, financial usefulness and decision influence**.

These are not interchangeable.

For example, a volatility agent may provide an accurate estimate of future market risk while offering very little information about the direction of the next price movement.

Similarly, a liquidity agent may correctly identify a security as difficult to trade without being able to predict whether its price will increase or decrease.

The proposal should establish precisely what the shared decision represents:

- Directional price forecasting.
- Position sizing.
- Expected return estimation.
- Risk-adjusted allocation.
- Execution suitability.

Combining agents that answer fundamentally different questions into one shared directional decision requires stronger conceptual justification.

Furthermore, the reported evidence concerning volatility persistence and relationships between trading volume and market returns does not directly demonstrate that the relative predictive reliability of the four proposed agents changes with market state.

That is the central research premise and requires stronger evidence.

**Why 85 rather than 90 or above:** The problem is exceptionally well focused, but the relationship between heterogeneous evidence, agent reliability and the shared financial decision requires greater precision.

### Criterion 2: Background and Evidence

| Mark | Classification |
|--:|---|
| **85/100** | Outstanding |

**Working well**
The student reports reviewing 59 research papers and critically investigating existing approaches across financial multi-agent systems, forecast combination, market-state conditioning and financial evaluation.

The proposal is particularly strong in recognising that the individual ingredients of the intended solution are not independently novel.

|**Existing approach**|**Relevant capability**|**Limitation identified by the student**|
|---|---|---|
|Prompt-combined financial agents|Heterogeneous analytical roles|No explicit agent-weight vector|
|HedgeAgents|Explicit weight optimisation|Weights concern assets rather than analytical agents|
|MacroHFT|Market-state-conditioned behaviour|Homogeneous model architecture|
|Feature-conditioned forecast combination|Learned weights across heterogeneous forecasts|Different conditioning formulation|
|Pavithya et al. (2021)|Combining different predictive methods on CSE data|Fixed weighting derived from another performance measure|

The comparison is used to inform actual architectural decisions rather than simply presenting a literature summary.

For example, the absence of an explicit weighting object in prompt-based systems motivates the common structured agent-output contract.

The student also explicitly positions the proposed approach as a generalisation of feature-conditioned forecast combination, rather than claiming that adaptive weighting is an entirely new concept.

[[W1986734_20223216.pdf]]

Another significant strength is the original investigation of CSE data, including corporate actions, trading inactivity, volatility persistence and dataset coverage.

**Needs improvement**
The proposed novelty requires stronger investigation against established research involving:

- Dynamic forecast combination.
- Mixture-of-experts architectures.
- Context-dependent expert weighting.
- Online ensemble weighting.
- Dynamic model averaging.
- Regime-switching predictive models.
- Conditional forecast aggregation.
- State-dependent model selection.

In particular, the claim that feature-conditioned combination uses features calculated once from historical information needs more careful qualification.

A feature-conditioned combination mechanism could potentially be extended using rolling or time-varying features. Therefore, calculating conditioning features at every time step does not automatically establish substantial algorithmic novelty.

The student should explain whether the proposed contribution is a new mathematical operator, a new financial application, an extension of existing forecast-combination methods or a controlled empirical investigation.

All four could constitute legitimate undergraduate contributions, but they require different forms of justification.

Furthermore, the complete 59-paper literature matrix, individual paper notes and clause-by-clause competitor analysis were not supplied as separate documents. Their existence is reported in the proposal, but their complete quality cannot be independently verified.

**Why 85 rather than 90:** The literature investigation demonstrates substantial critical synthesis, but the closest methodological overlap with established dynamic forecast-combination techniques remains insufficiently resolved.

### Criterion 3: Initial Requirements and Indicative Solution

| Mark | Classification |
|--:|---|
| **83/100** | Outstanding |

**Working well**
The student reports 43 requirements and constraints.

| Measure | Value |
|---|--:|
| Functional requirements | **11** |
| Non-functional requirements | **7** |
| Data requirements | **10** |
| Model and AI requirements | **7** |
| Boundary constraints | **8** |

**Total**

**43**

Reported requirements distribution on backup slide B3. The complete individual requirements specification was not supplied separately.

The proposal demonstrates strong requirements traceability through its intended chain connecting evidence, requirements, acceptance criteria, tests and research questions.

Particularly commendable requirements include FR1, which requires rejection of data beyond the simulation clock; FR2, which defines a common agent-output contract; NFR7, which requires reconstruction of decisions from logs; and DR10, which records uncertainty concerning corporate-action dates.

The proposed architecture is logically structured.

Simplified representation of the indicative architecture on slide 13.

The separation of data access, agent logic, market-state calculation and orchestration is particularly appropriate.

The proposed use of a low-capacity weighting mechanism rather than an unnecessarily complex neural network demonstrates good engineering judgement.

**Needs improvement**
**A. The central orchestration mechanism is insufficiently formalised**

The proposal defines the weighting function as:

\[ w_{i,t}=f(L_t,V_t,P_t,C_{i,t}) \]

Where:

|**Variable**|**Meaning**|
|---|---|
|\(L_t\)|Liquidity|
|\(V_t\)|Volatility|
|\(P_t\)|Volatility persistence|
|\(C_{i,t}\)|Agent confidence|
|\(w_{i,t}\)|Agent influence|

This establishes the intended inputs and output but does not fully specify the mechanism.

The proposal should more precisely define the gating function, normalisation procedure, optimisation objective, parameter constraints, regularisation and treatment of unavailable inputs.

For example, a possible formulation would be:

\[ s_{i,t}=\beta_i^\top z_t+\gamma_i C_{i,t} \]

\[ w_{i,t}= \frac{\exp(s_{i,t})} {\sum_j\exp(s_{j,t})} \]

This is illustrative rather than the fully specified PP formulation. The student should establish why the selected mathematical form is suitable and how its parameters will be learned.

**B. Confidence from different agents may not be directly comparable**

The proposal intends to map structural confidence measures from different agent architectures onto a common accuracy-based scale.

However, this is only valid if the agents predict an appropriately defined common outcome.

A probability that a directional forecast is correct is not equivalent to a probability that a volatility interval contains the observed return.

Similarly, document-retrieval relevance is not equivalent to confidence that a company's share price will increase.

The requirements must specify the common prediction target, forecast horizon and semantics of confidence.

**C. Abstention and unavailable evidence are insufficiently distinguished**

The proposal introduces a minimum influence floor so that an agent can recover when its evidence becomes available again.

However, if an agent explicitly abstains because its evidence is unreliable, retaining a non-zero influence requires careful justification.

The solution should distinguish:

|**Agent state**|**Required behaviour**|
|---|---|
|Valid evidence and confident signal|Normal weighting|
|Valid evidence but uncertain signal|Reduced or calibrated influence|
|Explicit abstention|Defined neutral contribution or exclusion|
|Unavailable evidence|No evidential contribution|
|Processing failure|Explicit error handling and audit entry|

The fact that an agent may recover later does not necessarily justify retaining its influence over the current decision.

**D. Agent interaction and use are not sufficiently detailed**

The proposal provides a five-layer architecture but does not fully establish the end-to-end researcher's interaction with the system.

Even without a graphical interface, the project requires clear input contracts, experiment configuration, failure handling, output schemas and reproducibility procedures.

**E. Technology choices require stronger justification**

Slide 14 identifies Weaviate, LangChain and OpenRouter, but several selection rationales are relatively superficial.

Open-source availability alone does not establish the suitability of a vector database. Similarly, access to multiple free LLMs does not establish historical reproducibility, stable model availability or reliable financial-document analysis.

**Why 83 rather than 90:** The architecture and traceability are strong, but the central orchestration mechanism and common agent semantics require substantially more technical justification.

### Criterion 4: Methodology and Development Approach

| Mark | Classification |
|--:|---|
| **84/100** | Outstanding |

**Working well**
The student proposes Design Science Research supported by evolutionary prototyping and stage-gated development.

The experimental methodology is particularly strong in attempting to isolate the contribution of the weighting function.

|**Experimental arm**|**Intended purpose**|
|---|---|
|B1, Equal weighting|Establish whether adaptive weighting is needed at all|
|B2, Static learned weighting|Determine whether differentiation alone adds value|
|B3, Performance-reactive weighting|Determine whether recent agent performance is sufficient|
|P, Proposed mechanism|Evaluate market-state-conditioned weighting|
|O, Oracle|Provide a hindsight diagnostic|

The student intends to run all arms over identical cached agent outputs, preventing differences in underlying agent predictions from contaminating the comparison.

The proposed evaluation includes rolling walk-forward partitions, 16 folds, five seeds, cost sensitivity, individual state-input ablations and regime-decomposed results.

The student explicitly accepts a null result.

**Proposed walk-forward evaluation**

Illustrative first eight of the proposed sixteen folds.

The student also presents an unusually detailed AI-verification strategy.

Slide 20 reports that AI-assisted transcription of 1,621 literature spans was subjected to source-level auditing. The proposal distinguishes student interpretations from published evidence and acknowledges that the orchestration code had not yet been implemented.

This is a meaningful application of the rubric's AI-verification requirement.

[[W1986734_20223216.pdf]]

**Needs improvement**
**A. Point-in-time correctness requires more than filtering by date**

The proposed as-of cursor is an excellent architectural safeguard.

However, the existence of a date restriction does not establish that every value was actually available in its recorded form at the historical decision time.

Potential concerns include corporate-action adjustments applied retrospectively, revised company filings, historical float values, retrospective universe construction and delayed outcome availability.

The student must distinguish the date to which information relates from the date on which it became available to the system.

For example, the final adjusted historical price series may incorporate corporate actions announced years after a simulated decision date.

This requires an explicit point-in-time validation methodology.

**B. The proposed LLM fundamental agent introduces a significant lookahead risk**

The student intends to use contemporary pretrained models accessed through OpenRouter to analyse historical company filings.

Restricting retrieved documents to a historical date does not necessarily restrict the information encoded in the pretrained model.

An LLM evaluated on a simulated 2018 decision may contain knowledge of events occurring after 2018.

The student should establish how retrospective knowledge contamination, model-version changes and unsupported model-generated financial claims will be controlled.

A point-in-time retrieval layer alone cannot guarantee historically valid LLM predictions.

**C. The success criterion is not sufficiently justified**

The student proposes:

\[ \operatorname{median}(\Delta_k)> \operatorname{IQR}(R_{B1,k}) \]

where the median improvement over equal weighting must exceed the interquartile range of equal-weight returns across the 16 folds.

The student also requires HAC-corrected and bootstrap significance tests at the 0.05 level.

This demonstrates academic discipline because the criterion is defined before the intended final evaluation.

However, the variability of baseline returns is not necessarily an appropriate minimum meaningful improvement threshold.

Consider two hypothetical experiments.

|**Measurement**|**Experiment A**|**Experiment B**|
|---|---|---|
|Median improvement|2%|2%|
|Baseline IQR|1%|15%|
|Proposed margin satisfied|Yes|No|

The same improvement is judged differently because the baseline varies differently across market regimes.

That may be a deliberate conservative decision, but it does not independently establish the economic or scientific significance of the improvement.

The student should justify the decision margin separately from sampling uncertainty and economic usefulness.

**D. Financial execution assumptions need greater precision**

The student acknowledges the absence of bid, ask and order-book depth information.

This is a significant limitation in a research project where liquidity-sensitive execution is central.

Historical closing prices do not necessarily represent prices at which the system could have executed an order.

The proposal needs to define decision time, earliest permissible execution time, available capital, transaction-cost assumptions, position limits, treatment of non-trading days and portfolio aggregation.

An illustrative cost-adjusted return should not automatically be interpreted as an executable investment return.

**E. Optimising individual agent performance is not equivalent to optimising the combined decision**

For two forecasts \(f_1\) and \(f_2\), a weighted combination may be expressed as:

\[ \hat y=w_1f_1+w_2f_2 \]

The loss of the combined forecast is:

\[ (y-\hat y)^2 \]

However, the weighted sum of the individual losses is:

\[ w_1(y-f_1)^2+w_2(y-f_2)^2 \]

These are not generally equivalent.

An objective that rewards the strongest individual agent may fail to recognise that combining several imperfect agents can reduce forecast error through complementary behaviour.

The proposal should establish why the selected optimisation objective supports the shared decision.

**F. The oracle is not necessarily a true performance ceiling**

The oracle is fitted retrospectively to test-window information.

It can provide a useful diagnostic, but its interpretation depends on the optimisation objective, model capacity and constraints.

If the oracle is optimised for individual forecast loss while the primary outcome is cost-adjusted financial return, it is not necessarily an upper bound on the primary outcome.

Furthermore, failure of the oracle to improve does not prove that the overall conditioning hypothesis is false. It may indicate that the selected conditioning variables, objective or operator are unsuitable.

**G. Statistical dependence needs greater attention**

Although the student proposes HAC-corrected tests and block bootstrapping, financial observations are dependent across securities and time.

The methodology should specify:

- The statistical unit of analysis.
- Cross-security dependence.
- Overlapping outcome horizons.
- Purging unresolved training outcomes.
- Bootstrap block length.
- The effect of repeated model and parameter comparisons.

**Why 84 rather than 90:** The experimental organisation and AI-verification practices are outstanding. However, several unresolved methodological assumptions directly affect the validity of the financial evaluation and interpretation of the proposed contribution.

### Criterion 5: Project Plan Feasibility and Risk

| Mark | Classification |
|--:|---|
| **81/100** | Outstanding |

**Working well**
The student provides five development stages with clear dependencies, milestones, deliverables and contingency arrangements.

The proposal establishes the point-in-time access layer as an essential dependency that must be completed before the agents.

This demonstrates particularly good architectural and project-management judgement.

**Proposed remaining work allocation**

**PP to IPD**

**288 hours**

245 allocated hours

43 contingency hours

**After IPD**

**216 hours**

184 allocated hours

32 contingency hours

**Total planned time**

**504 hours**

Protected contingency

**75 hours**

The project plan also identifies several significant research risks, including equal weighting outperforming the proposed approach, market-state conditioning providing no additional information, missing microstructure data and uncertain corporate-action dates.

The contingency plan appropriately recognises that negative research results remain reportable.

[[W1986734_20223216.pdf]]

**Needs improvement**
The computational and integration feasibility of the fundamental agent is not convincingly established.

The proposal identifies a corpus of 22,893 company filings but explicitly states that its suitability for answering the intended financial questions has not yet been validated.

The student should estimate document-processing requirements, OCR requirements where applicable, retrieval-index construction, LLM inference costs, API rate limits, model-version stability and verification time.

The plan also needs stronger contingencies for:

- Unreliable company-filing extraction.
- Failure to produce comparable agent outputs.
- Insufficient historical information for particular securities.
- Lookahead contamination from pretrained models.
- Failure to obtain defensible execution-cost estimates.

The proposal also classifies equal weighting outperforming the proposed mechanism as a high-impact risk. Since a valid null result is explicitly accepted, the more important project risks are those preventing a scientifically valid comparison from being completed at all.

**Why 81 rather than 90:** The plan is thoughtful, adaptable and resource-aware, but the fundamental-agent feasibility and several experimental dependencies need greater assurance.

### Criterion 6: Responsible Project Considerations

| Mark | Classification |
|--:|---|
| **81/100** | Outstanding |

**Working well**
The student demonstrates appropriate awareness of the ethical, legal, financial and professional risks of the proposed research.

Responsible considerations have influenced actual design decisions.

|**Consideration**|**Engineering or research response**|
|---|---|
|Financial misinformation|Research prototype rather than investment advice|
|False confidence|Confidence assessment and abstention|
|Dataset licensing|Purchase official CSE data and restrict redistribution|
|Reproducibility|Release code rather than restricted datasets|
|Representational fairness|Stratify securities rather than selecting only highly liquid companies|
|Sustainability|Use a low-capacity operator and cached agent outputs|
|Academic integrity|Report negative findings and document withdrawn claims|
|Participant-related risks|Exclude sentiment-related activities and participant recruitment|

The ethics declaration identifies historical-data analysis, third-party pretrained model use and offline retrospective simulation.

It explicitly excludes live trading, human participants and operational deployment.

[[CSE_UG_Ethics_Declaration_W1986734_20223216.pdf]]

The form is signed on **5 November 2026** and records Class 1 sign-off.

[[CSE_UG_Ethics_Declaration_W1986734_20223216.pdf]]

**Needs improvement**
The responsible-practice analysis should more critically examine the potential consequences of releasing financial prediction outputs.

A disclaimer is useful, but it does not necessarily prevent readers from interpreting simulated financial performance as evidence of an actionable investment strategy.

The student should distinguish research diagnostics, historical simulation and validated operational decision support.

Furthermore, the use of third-party LLM APIs requires clearer governance concerning which data may be transferred externally.

The licence permits the student's stated academic use according to the declaration, but the actual contractual terms were not supplied for independent examination. It should be confirmed whether licensed financial records may be transmitted to external model providers.

Company filings may also contain identifiable directors, employees and shareholders. Their public availability does not automatically mean that they contain no personal data.

The student should review this issue without unnecessarily extending the ethics classification where such information is not collected or processed as personal research data.

The absence of a graphical interface does not entirely remove accessibility considerations. Research outputs, CLI messages, reports and visualisations should remain understandable and accessible.

**Why 81 rather than 90:** Responsible practice meaningfully influences the project design, but third-party processing, financial-output interpretation and data-governance arrangements require greater precision.

The mandatory ethics-submission condition remains separate from the academic mark awarded under this criterion.

### Criterion 7: Appropriateness of Scope

| Mark | Classification |
|--:|---|
| **85/100** | Outstanding |

**Working well**
The project provides substantial technical and analytical complexity appropriate for a 40-credit Level 6 Software Engineering project.

Its proposed contribution extends beyond stock-price prediction.

It involves financial-data integration, point-in-time data access, heterogeneous agent interfaces, market-state estimation, confidence calibration, constrained optimisation, reproducible experimental orchestration and statistical evaluation.

The student also identifies meaningful exclusions.

|**Essential scope**|**Excluded or conditional**|
|---|---|
|Four heterogeneous agents|Fifth agent|
|Market-state estimation|Sentiment analysis|
|Point-in-time data layer|Live trading|
|Low-capacity orchestration|Deep reinforcement learning|
|Cost-aware evaluation|Order-book execution modelling|
|Controlled comparisons|Graphical user interface|
|Reproducible research outputs|Profitability as a mandatory acceptance criterion|

The decision not to introduce unnecessary application features demonstrates good scope discipline.

The project remains academically meaningful if the proposed operator fails to outperform simpler weighting methods.

**Needs improvement**
The distinction between a multi-agent system and a heterogeneous forecast ensemble needs stronger justification.

If the four agents are independently executed analytical components whose outputs are combined through a weighting function, the resulting system may be more accurately characterised as a state-conditioned heterogeneous ensemble.

That does not make the project unsuitable for Software Engineering. However, the student should justify the terminology and explain the actual autonomous responsibilities, interactions and decision-making capabilities of the agents.

Furthermore, the four proposed agents do not naturally produce equivalent outputs.

The fundamental agent may also introduce a substantially different implementation and validation workload from the remaining three agents.

The minimum viable research scope should establish what remains of the contribution if the fundamental agent cannot produce sufficiently reliable point-in-time evidence.

**Why 85 rather than 90:** The project has substantial meaningful engineering depth and deliberate boundaries, but the conceptual role and feasibility of the heterogeneous agents require further refinement.

### Criterion 8: Academic Practice and Referencing

| Mark | Classification |
|--:|---|
| **68/100** | Good |

**Working well**
The student demonstrates particularly strong awareness of academic evidence traceability.

The proposal distinguishes:

- Established published methods from the student's proposed contribution.
- Original measurements from literature findings.
- Student interpretations from author-stated claims.
- Planned implementation from completed work.
- Superseded findings from current findings.

Slide 20 describes a detailed verification process for AI-assisted literature transcription.

The presentation also includes a Harvard-style reference list containing 12 sources selected from the 59 reportedly reviewed papers.

[[W1986734_20223216.pdf]]

**Needs improvement**
Despite the strong reported literature-management process, the submitted presentation itself contains significant referencing weaknesses.

Several important claims lack sufficiently precise point-of-use citations.

|**Claim or technique**|**Referencing concern**|
|---|---|
|Fixed-prompt performance reduction of 10.36 points|Exact source and evaluation context not identified clearly alongside the claim|
|Volume Granger-causality result of p = 0.0041|Source should be attached directly to the numerical finding|
|Only four of 59 studies reproducible|Requires traceable assessment criteria and supporting matrix|
|Feature-conditioned forecast combination|Closest methodological source requires explicit attribution|
|Parkinson volatility estimator|Foundational methodological reference not clearly supplied|
|GPH persistence estimator|Original methodological attribution requires strengthening|
|Liquidity composite|Individual measures and their sources require clear identification|
|Institutional ownership of 66.1%|Exact supporting source should be identified|

The complete literature matrix and individual source notes were not included with the supplied submission.

The student therefore reports a stronger academic verification process than can be independently established from the presentation itself.

Under this criterion, the rubric specifically requires citations wherever external evidence or ideas are used, rather than merely providing a bibliography at the end.

**Why 68 rather than 80:** The academic approach is transparent and generally traceable, but recurring point-of-use citation omissions prevent an Excellent or Outstanding judgement under this specific criterion.

This is not an allegation of plagiarism or academic misconduct. It is an assessment of citation completeness and academic traceability.

### Criterion 9: Communication of the Proposal

| Mark | Classification |
|--:|---|
| **81/100** | Outstanding |

**Working well**
The presentation is professionally designed, visually consistent and organised around two complementary narratives: the research investigation and the Software Engineering contribution.

Particularly effective sections include:

- Slide 2: Research and Software Engineering storyline.
- Slide 8: Alignment of objectives with research questions.
- Slide 13: Layered architecture.
- Slide 17: Controlled experimental design.
- Slide 18: Walk-forward evaluation.
- Slide 20: AI-assisted development verification.
- Slide 28: Distinction between completed and planned work.

The student communicates scientific uncertainty and the possibility of unsuccessful hypotheses appropriately.

The backup slides provide useful support for technical questioning.

**Needs improvement**
The main presentation contains approximately 24 substantive slides before references and supporting material.

Several tables and the architecture diagram contain small text, which may be difficult to interpret during a live presentation.

The presentation also relies heavily on abstract expressions such as _influence_, _conditioning_, _confidence comparability_ and _earning its place_.

A concrete numerical example showing how market conditions change the weights assigned to individual agents would strengthen communication.

The live assessment should determine whether the student can independently explain:

- The exact orchestration mechanism.
- The difference between agent confidence and predictive reliability.
- The optimisation objective.
- The statistical decision margin.
- Financial lookahead bias.
- The limitations of the hindsight oracle.
- The distinction between forecast accuracy and financial usefulness.

## 3. Technical assessment of the submitted implementation

The submitted fyp_code.zip contains 139 archive entries, including the project source code, Git metadata, automated tests, documentation and saved experimental reports.

The implementation represents substantial subsequent development.

However, the relevant implementation records are dated 22-24 November 2026. The original proposal explicitly states that implementation of the orchestration mechanism was deferred until after submission.

The following findings are therefore provided for **subsequent supervision**, rather than retrospectively adjusting the PP mark.

### 3.1 Implementation coverage

|**Proposed component**|**Status in supplied ZIP**|
|---|---|
|Point-in-time data layer|Implemented|
|Common agent-output contract|Implemented|
|Technical agent|Implemented|
|Volatility agent|Implemented|
|Liquidity agent|Implemented|
|Fundamental retrieval agent|Not implemented|
|Market-state calculation|Implemented|
|Confidence transformation|Implemented|
|State-conditioned orchestration|Implemented|
|Five-arm experimental harness|Implemented|
|Input ablation experiments|Implemented|
|Cost sensitivity analysis|Implemented|
|Walk-forward evaluation|Implemented|
|Automated testing|60 identifiable test functions|
|Full 233-security evaluation|Not completed in supplied evidence|

The implementation demonstrates meaningful Software Engineering progress.

I inspected the source code, test definitions and saved experimental records. I did not independently execute the complete pipeline because the separate licensed FYP Dataset repository is required and was not included.

The existence of 60 test functions should not be interpreted as independent confirmation that all 60 pass.

### 3.2 Strength of the original financial-data investigation

The PP presentation reports substantial data-reconciliation work completed before submission.

| Measure | Value | Note |
|---|--:|---|
| Core securities | **355** | 233 proposed experimental candidates |
| Company filings | **22,893** | Downloaded; answerability not yet validated |
| Close-price agreement | **99.93%** | Reported comparison with independent archive |
| Turnover reconciliation discrepancy | **0.13%** | Reported preliminary reconciliation |
| VWAPs within range | **99.82%** |  |
| Approximate ex-dates | **259** |  |

Source: PP slides 15, 19 and 22. These are reported original data-investigation findings, not independently reproduced measurements.

This is one of the most commendable aspects of the original Project Proposal.

The student has recognised that a financial research system cannot produce credible conclusions from inadequately understood or unreliable historical data.

Nevertheless, numerical agreement with another archive does not establish that every historical observation is point-in-time correct.

### 3.3 Subsequent orchestration evaluation

The latest saved PoC report uses 15 development securities, 16 walk-forward folds, five seeds and three implemented agents.

| Measure | Value | Note |
|---|--:|---|
| Development securities | **15** |  |
| Implemented agents | **3/4** |  |
| Arm-fold-seed results | **400** |  |
| Primary research success criterion | **Not met** | Source: README.md and acceptance.txt, dated 24 November 2026. |

The latest long-only evaluation reports the following results.

  

|**Experimental arm**|**Gross score**|**Cost**|**Net score**|**Directional hit rate**|**MCC**|
|---|---|---|---|---|---|
|Equal weight|0.7938|0.6382|0.1557|53.33%|0.0672|
|Static learned|1.0319|0.9032|0.1287|53.09%|0.0679|
|Inverse-MSE|0.6751|0.5065|0.1686|52.63%|0.0502|
|**Proposed**|**1.0014**|**0.8291**|**0.1722**|**53.57%**|**0.0686**|
|Oracle|0.9509|0.7153|0.2355|53.42%|0.0628|

Reported mean fold-level values over five seeds, using a 50-basis-point cost assumption. These are implementation-defined aggregate scores, not independently established portfolio percentage returns.

The proposed mechanism records a higher net score than equal weighting.

However, the performance improvement is not statistically supported.

|**Statistical measurement**|**Reported result**|
|---|---|
|Median per-fold improvement|0.06313|
|Equal-weight baseline IQR|0.48599|
|HAC p-value|0.8448|
|Stationary-bootstrap p-value|0.8580|
|Paired fold-level t-test p-value|0.8497|
|Folds outperforming equal weighting|9/16|

**Primary decision-margin comparison**
| Measure | Value | Note |
|---|--:|---|
| Required margin | **0.48599** |  |
| Observed median improvement | **0.06313** | The observed improvement does not reach the student's stated minimum decision margin. |

The correct interpretation is that **the current development evaluation has not demonstrated that market-state-conditioned weighting provides a meaningful advantage over equal weighting**.

That does not mean the Software Engineering artefact has failed.

Indeed, the student's explicit distinction between successful mechanism implementation and unsuccessful research hypotheses is academically commendable.

### 3.4 Significant sensitivity to the financial execution rule

The implementation documentation records a change from long-short positions to long-only positions on 24 November 2026.

**Reported results before and after the execution-rule change**
■ Long-short

■ Long-only

Source: FIXES.md. The figures are reported aggregate fold-level net scores, not normalised investor returns.

The proposed approach performs substantially worse than equal weighting under the original long-short rule but slightly better under the revised long-only rule.

The student explicitly discloses that the long-only change was made after a review experiment showed that it reordered the experimental arms in the proposed system's favour.

The student also documents a market-structure rationale for that change.

This is good research transparency. Nevertheless, the current development result must remain exploratory because the decision was made after examining the results.

A subsequently untouched evaluation set and frozen execution protocol are necessary before making confirmatory claims.

### 3.5 The proposed liquidity contribution is sensitive to its mathematical representation

The later implementation evaluates two versions of the liquidity state.

|**Measurement**|**Primary liquidity composite**|**PCA-based composite**|
|---|---|---|
|Proposed net score|0.1722|0.1611|
|Equal-weight net score|0.1557|0.1508|
|Inverse-MSE net score|0.1686|0.1693|
|HAC p-value|0.8448|0.9020|
|Effect of removing liquidity input|−0.0508|+0.0332|

With the primary liquidity composite, removing the liquidity input reduces performance.

With the PCA-based composite, removing liquidity improves performance.

The samples also differ because the PCA formulation requires more historical observations, so this is not a strictly matched comparison.

Nevertheless, the result illustrates an important research concern: the contribution attributed to liquidity is sensitive to how liquidity is mathematically represented.

This requires further investigation before conclusions can be drawn about liquidity-conditioned orchestration.

### 3.6 Specific technical weaknesses identified in the implementation

The later source code and the student's own correction records reveal several important issues.

|**Issue**|**Technical implication**|
|---|---|
|Fundamental agent absent|Full four-agent contribution remains unevaluated|
|Training outcomes may resolve inside the test window|Potential boundary leakage|
|Return calculation assumes exposure at a traded closing price|Requires stronger decision-time and execution justification|
|Returns aggregated through summation across ticker rows|Not automatically a normalised portfolio return|
|Weighted individual-agent loss used for fitting|May not optimise the combined forecast or net financial return|
|State inputs have different numerical scales|Regularisation may affect variables unevenly|
|No system-level abstention observed in the reported evaluation|Abstention behaviour remains unevaluated under realistic conditions|
|A5 acceptance report prints PASS unconditionally|Report alone does not independently verify arm isolation|
|Certain short-history inputs can trigger an exception|Full-universe execution may fail|
|No complete licensed dataset supplied|End-to-end reproduction cannot be independently completed|

The fold-boundary leakage issue is particularly significant.

The slice_fold() implementation selects observations based on their decision dates, while forward returns may be realised at a later traded date.

Consequently, a training observation immediately before the test window could have an outcome that is only realised inside that test window.

This demonstrates that **restricting input features to historical dates is insufficient if future outcome availability is not also controlled**.

The student identifies several of these issues in FIXES.md, which is positive evidence of subsequent methodological review and academic transparency.

These later implementation defects have not been retrospectively treated as failures to complete the final project at PP.

## 4. Fundamental technical concerns preventing a mark of 90

### Concern 1: Are these genuinely comparable heterogeneous agents?

The four proposed components do not necessarily solve the same predictive problem.

|Agent|Natural output|
|---|---|
|Technical|Price direction or expected return|
|Fundamental|Company valuation or business outlook|
|Volatility|Expected variability or financial risk|
|Liquidity|Trading feasibility or execution cost|

Forcing every component to produce a common directional signal may discard useful information or introduce artificial semantics.

An accurate volatility prediction does not necessarily imply a negative expected return.

The later PoC explicitly converts elevated volatility into a defensive directional vote. This is a legitimate experimental design choice, but it is not equivalent to directly forecasting direction.

A stronger proposal would distinguish agents predicting expected return from agents influencing risk constraints and execution.

### Concern 2: Weighted individual loss is not equivalent to combined forecast loss

Consider two hypothetical agents predicting a target whose actual value is zero.

**Illustrative forecast-combination experiment**
Actual target = 0; Agent A predicts −1 and Agent B predicts +1.

Weight assigned to Agent A

**50%**

Agent B

Equal

Agent A

| Measure | Value | Note |
|---|--:|---|
| Weighted individual loss | **1.00** |  |
| Combined forecast loss | **0.00** |  |
| Combined prediction | **0.00** | Hypothetical example, not the student's experimental data. |

Both individual agents have a squared error of one.

However, combining them using equal weights produces a completely correct prediction.

An optimisation procedure that minimises only the weighted individual losses cannot distinguish these outcomes.

This is a fundamental concern for an orchestration mechanism whose intended contribution depends on combining heterogeneous agents.

### Concern 3: Liquidity is not necessarily agent reliability

The proposal assumes that changes in liquidity should change the influence assigned to particular agents.

That is plausible, but the student must demonstrate that liquidity predicts changes in the relative reliability of those agents.

Three different effects need to be separated.

|**Effect**|**Research interpretation**|
|---|---|
|Liquidity changes expected returns|Market forecasting effect|
|Liquidity changes transaction costs|Execution effect|
|Liquidity changes agent prediction quality|Agent reliability effect|

The first two do not establish the third.

The core novelty depends principally on establishing the third relationship or demonstrating that integrating these effects produces a more useful shared decision.

### Concern 4: Is the financial evaluation executable?

Illustrative timing distinction for point-in-time financial evaluation.

If an agent calculates a signal using the complete closing price and volume information for day \(t\), the system cannot automatically assume execution at that same closing price.

This requires an explicit execution assumption supported by the available data.

The issue is especially important in a thinly traded market.

### Concern 5: Moving weights does not establish useful orchestration

The later PoC demonstrates that agent weights change in response to liquidity.

However, changing weights establishes only that the mechanism responds to its conditioning inputs.

It does not establish that:

- The weights change in the appropriate direction.
- Their changes reflect agent reliability.
- The resulting combination improves forecasting.
- Increased turnover is economically justified.
- The resulting decision is better than a simpler alternative.

These are distinct properties requiring independent validation.

### Concern 6: The fundamental agent may undermine point-in-time correctness

The company filings can be filtered by publication date.

However, a contemporary pretrained LLM may contain information unavailable at the historical simulation date.

**Historical documents**

| Measure | Value | Note |
|---|--:|---|
| Restricted to the simulated date | **Contemporary LLM** |  |
| Potential knowledge of later events | **Historical financial prediction** | Document-level date filtering does not necessarily eliminate knowledge-based lookahead. |

This is a significant methodological dependency that should have received greater attention in the original proposal.

## 5. Highest-priority improvements

|**Priority**|**Required improvement**|**Academic significance**|
|---|---|---|
|**1, Critical**|Define a precise common prediction target and the roles of the heterogeneous agents.|Establishes conceptual validity.|
|**2, Critical**|Fully specify the orchestration mechanism and optimisation objective.|Establishes the credibility of the central technical contribution.|
|**3, Critical**|Distinguish individual-agent loss from combined forecast and financial decision loss.|Ensures the operator optimises the intended outcome.|
|**4, Critical**|Establish point-in-time validity for features, outcome labels, corporate actions and LLM knowledge.|Protects experimental validity.|
|**5, Critical**|Specify realistic execution timing, capital allocation and return normalisation.|Protects the financial evaluation.|
|**6, High**|Strengthen novelty comparisons with dynamic ensembles and mixture-of-experts methods.|Establishes the precise research contribution.|
|**7, High**|Justify the pre-registered decision margin and statistical procedures.|Strengthens research inference.|
|**8, High**|Validate whether market state predicts relative agent reliability.|Directly investigates the central research premise.|
|**9, High**|Establish feasibility and historical validity of the fundamental agent.|Strengthens project feasibility.|
|**10, High**|Improve point-of-use citations and provide complete supporting literature evidence.|Strengthens academic practice.|
|**11, Moderate**|Strengthen API governance, software verification and reproducibility arrangements.|Improves responsible Software Engineering practice.|

## 6. Overall examiner feedback

**What has been done particularly well**

The student presents an intellectually substantial Software Engineering proposal investigating market-state-conditioned combination of heterogeneous financial agents within the context of the Colombo Stock Exchange.

The most commendable achievements are the extensive financial-data investigation, critical comparison of existing approaches, explicit identification of methodological lineage and recognition that adaptive weighting must be evaluated against strong simpler alternatives.

The point-in-time data architecture, common agent-output contract, cached experimental outputs, rolling walk-forward evaluation and proposed ablation studies demonstrate considerable Software Engineering and research-methodology awareness.

The student also demonstrates particularly strong academic transparency by distinguishing proposed work from demonstrated achievements, recognising uncertainty, documenting corrections and accepting negative research findings.

The project scope is generally disciplined and avoids unnecessary complexity through the proposed use of a low-capacity orchestration mechanism rather than an additional deep neural network.

**Needs improvement**
The principal weakness is the insufficiently precise conceptual and mathematical justification of the central orchestration mechanism.

The student must establish whether the proposed agents genuinely produce comparable information, what their confidence measures represent and whether their weighted combination optimises the intended financial decision.

The financial evaluation requires stronger justification of point-in-time information availability, execution timing, transaction costs, portfolio aggregation and outcome availability.

Furthermore, the proposed novelty requires deeper comparison with established dynamic forecast-combination and context-dependent ensemble-weighting methods.

The fundamental agent introduces substantial unresolved concerns regarding historical knowledge contamination, data-processing requirements and confidence comparability.

The academic referencing also needs improvement because several important numerical and methodological claims are not accompanied by sufficiently precise point-of-use citations.

These are concerns about the **quality and credibility of the Project Proposal**, rather than penalties for failing to complete the final project or for obtaining an unsuccessful research result.

## 7. Final examiner judgement

| Criterion | Mark |
|---|--:|
| Problem and project goal | 85/100 |
| Background and evidence | 85/100 |
| Requirements and solution | 83/100 |
| Methodology | 84/100 |
| Plan and feasibility | 81/100 |
| Responsible considerations | 81/100 |
| Appropriateness of scope | 85/100 |
| **Academic practice** | **68/100** |
| Communication | 81/100 |
| **PP mark (evaluation sheet)** | **82.4/100** |
| **Mark awarded** | **83/100** |
| **Module contribution** | **12/15** |
