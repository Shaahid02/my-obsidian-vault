**FINAL-YEAR RESEARCH PROJECT – CRITICAL CORE IMPLEMENTATION EVALUATION**

**1. Role and evaluation objective**

Act as a highly experienced university research supervisor, Computer Science examiner, software architect, technical specialist and critical research evaluator.

Conduct an extremely thorough, technically rigorous, evidence-based and independent evaluation of the student's final-year research project implementation.

The primary objective is to determine:

- What the student should have implemented to solve the research problem comprehensively.
- What the student has actually implemented.
- How much of the expected core implementation has been completed.
- How much work remains outstanding.
- How well each implemented component has been developed.
- Whether the implementation addresses the identified research gaps.
- Whether the claimed research novelty and technological contributions have actually been implemented and validated.
- What the student must do to achieve a minimum standard of 95/100 in every applicable aspect of the core implementation.

Do not merely evaluate what the student has submitted. Evaluate what the student has submitted **against what the research project fundamentally requires.**

**2. Detailed examination of submitted materials**

Examine all available materials thoroughly, including, where applicable:

- Research proposal and dissertation.
- Research problem, questions, aims and objectives.
- Research gaps and claimed contributions.
- Literature review and proposed methodology.
- System architecture and design diagrams.
- Complete source code, including every relevant file and function.
- Jupyter notebooks and experimental implementations.
- Datasets and data preprocessing pipelines.
- Algorithms, models and configurations.
- Training, testing and evaluation scripts.
- Experimental results and benchmarking.
- Software prototype, APIs and integration components.
- Dependencies and reproducibility documentation.

Perform a file-by-file, function-by-function and component-by-component examination.

Where execution is feasible, inspect runtime behaviour, reproduce experiments and verify outputs. Clearly distinguish between code that exists, code that executes successfully, code that has been experimentally validated and code that cannot be independently verified.

Do not assume that a component works merely because it is described in the dissertation or exists in the source code.

**3. Establish the expected core research implementation**

Before evaluating the student's implementation, independently establish what a technically excellent implementation of this particular research project should contain.

Derive the expected implementation from:

- The fundamental research problem.
- Research aims, objectives and questions.
- Identified research gaps.
- Domain-specific challenges.
- Proposed technological contributions.
- Claimed research novelty.
- Relevant state-of-the-art research.
- Appropriate technical and experimental standards.

Identify the complete end-to-end research implementation pipeline.

For each expected component, explain:

1. What must be implemented.
2. Why it is necessary.
3. Which research objective or research gap it addresses.
4. Its technical complexity and importance.
5. Its expected inputs, processing and outputs.
6. Appropriate algorithms, techniques and methodologies.
7. How its correctness and effectiveness should be evaluated.
8. What constitutes a technically excellent implementation.

Classify components as:

- **Critical Core:** Essential to solving the research problem or demonstrating the primary research contribution.
- **Supporting Core:** Necessary to ensure correctness, reliability, validity or integration of the research solution.
- **Supporting Functionality:** Useful functionality that supports the prototype but does not directly establish the research contribution.
- **Optional Enhancement:** Additional functionality that is not essential to addressing the research problem.

Do not redefine the project into an unnecessarily complex or unrelated research project. Maintain alignment with its legitimate scope and undergraduate research expectations.

**4. Expected core implementation matrix**

Construct a comprehensive matrix using the following columns:

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|**Component**|**Expected implementation**|**Research gap/objective addressed**|**Technical importance**|**Weight (%)**|**Acceptance criteria**|

Assign weights based on the research significance of each component rather than the number of files, functions, lines of code or development effort.

The total weighting of the core components must equal 100%.

Critical research contributions must receive substantially greater weighting than routine supporting functionality.

Establish and justify the weights before scoring the student's implementation.

**5. Evaluate actual implementation against expected implementation**

For every identified core component, determine:

- What has been implemented.
- What has not been implemented.
- Whether the implementation is technically correct.
- Whether the implementation is sufficiently sophisticated.
- Whether the selected methodology is appropriate.
- Whether the component is integrated into the overall research solution.
- Whether it has been adequately tested and validated.
- Whether it genuinely addresses the corresponding research gap.

Classify the implementation status as:

- Fully implemented.
- Substantially implemented.
- Partially implemented.
- Minimally implemented.
- Not implemented.
- Present but technically incorrect.
- Unable to verify.

Provide precise evidence through source-code filenames, classes, functions, notebook cells, configurations, experimental results or other relevant artefacts.

Distinguish confirmed findings from assumptions and unverified claims.

**6. Core implementation completion and quality matrix**

Produce the following detailed assessment matrix:

|   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
|**Core component**|**Weight (%)**|**Expected implementation**|**Actual implementation**|**Completion (%)**|**Pending (%)**|**Implementation quality (/100)**|**Achieved score (/100)**|**Evidence**|

Use the following definitions:

**Completion percentage:** The proportion of the expected component's acceptance criteria that has been satisfactorily implemented.

**Pending percentage:** 100 minus the completion percentage.

**Implementation quality:** The technical quality of the work that has actually been completed.

**Achieved score:** The combined measure of completeness and implementation quality.

Calculate each component's achieved score as:

Achieved score = (Completion percentage × Implementation quality) / 100

Calculate the overall weighted scores as:

- Overall completion = Sum of (Component weight × Component completion) / 100
- Overall pending work = 100 − Overall completion
- Overall achieved score = Sum of (Component weight × Component achieved score) / 100

Where a component is entirely missing, award zero for completion and achieved score, and indicate that implementation quality is not applicable.

Do not arbitrarily assign scores to components that cannot be verified. Identify the unverified weighting separately and explain how it affects the reliability of the overall assessment.

Do not confuse completing a component with implementing it to an excellent technical standard.

**7. Critical evaluation of technical quality**

Evaluate every applicable aspect independently. Adapt the assessment dimensions to the nature of the research project rather than mechanically applying irrelevant criteria.

Consider:

1. Research problem and implementation alignment.
2. Research gap coverage.
3. Implementation of research novelty.
4. Technological contribution to the Body of Knowledge.
5. Algorithmic design and selection.
6. Methodological correctness.
7. Technical complexity and sophistication.
8. Dataset suitability and quality.
9. Data preprocessing and feature engineering.
10. Model or algorithm implementation.
11. Optimisation and hyperparameter selection.
12. System architecture and design.
13. Software engineering principles.
14. Code quality and maintainability.
15. Component integration.
16. Functional correctness.
17. Performance and computational efficiency.
18. Scalability.
19. Robustness and reliability.
20. Generalisability.
21. Security and privacy.
22. Error handling and failure recovery.
23. Explainability and interpretability.
24. Testing and validation.
25. Experimental design.
26. Baseline comparisons and benchmarking.
27. Ablation studies and sensitivity analysis.
28. Statistical significance and reliability of results.
29. Reproducibility.
30. Practical applicability of the research solution.

For each applicable aspect, provide:

- Current score out of 100.
- Justification for the score.
- What has been done well.
- Technical weaknesses and limitations.
- Missing implementation or experimental evidence.
- Specific improvements required.
- Requirements to achieve at least 95/100.

Exclude non-applicable dimensions and justify their exclusion. Do not penalise the student for irrelevant technical requirements.

**8. Research novelty and contribution verification**

This is one of the most important sections of the evaluation.

Determine whether the implementation represents:

- A routine application of existing technologies.
- A reproduction of an existing research approach.
- A conventional integration of existing techniques.
- An improvement to an existing methodology.
- A technically meaningful extension of existing research.
- A genuinely novel and experimentally validated research contribution.

Construct the following matrix:

|   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|
|**Research gap**|**Claimed contribution**|**Expected technical implementation**|**Actual implementation**|**Completion (%)**|**Validation evidence**|**Novelty strength (/100)**|

Distinguish genuine technological contributions from claims made in the dissertation.

Critically evaluate whether the student has demonstrated that the proposed contribution provides measurable benefits over relevant existing approaches.

Do not treat the combination of several existing algorithms, models, libraries or technologies as sufficient evidence of research novelty.

Identify any claims of novelty that are unsupported, overstated or not implemented.

**9. What has been done well?**

Provide a detailed, evidence-based analysis of the strongest aspects of the student's implementation.

For each strength, explain:

- What has been implemented successfully.
- Why the implementation is technically strong.
- How it contributes to addressing the research problem.
- Whether it meets undergraduate distinction-level or exceptional research standards.
- Whether it should be retained, extended or further validated.

Avoid generic praise.

**10. What has to be improved?**

Identify every significant technical weakness, incomplete component, methodological flaw and outstanding research requirement.

Classify findings according to severity:

- **Critical:** The fundamental research problem or contribution remains unresolved.
- **High:** A major weakness affecting correctness, reliability or research validity.
- **Medium:** A weakness affecting technical quality, performance or completeness.
- **Low:** A relatively minor technical improvement.

For each identified issue, explain:

- The precise technical problem.
- Evidence supporting the finding.
- Why it is a problem.
- Its impact on the research contribution.
- The underlying cause, where identifiable.
- How the student should correct it.
- How the correction should be validated.

Do not provide vague recommendations such as "improve accuracy", "add more testing", "optimise the model" or "improve the algorithm". Explain exactly what must be done and how the improvement should be measured.

**11. Roadmap to achieving 95/100 in every aspect**

Develop a comprehensive technical improvement roadmap specifically designed to help the student achieve at least 95/100 in every applicable core implementation component and evaluation dimension.

Produce the following matrix:

|   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
|**Component/aspect**|**Current score**|**Target score**|**Score gap**|**Specific technical improvements**|**Implementation approach**|**Required validation**|**Priority**|**Estimated effort**|

For each improvement, specify:

1. What the student must implement.
2. Why the improvement is necessary.
3. How it should be implemented.
4. Recommended algorithms, architectures or design approaches.
5. Relevant files, classes, functions or pipeline stages requiring modification.
6. Required experiments, comparisons and tests.
7. Measurable acceptance criteria.
8. Evidence required to demonstrate successful completion.
9. Dependencies on other implementation tasks.

Where alternative approaches exist, compare them and recommend the most suitable approach for this specific research problem.

Prioritise improvements that address the core research contribution before cosmetic improvements, GUI enhancements or routine supporting functionality.

Ensure that every recommendation is technically justified, realistic and aligned with the research scope.

A target score of 95/100 refers to the quality of the implementation and supporting evidence. It does not automatically mean that every machine learning metric must reach 95%.

**12. Recommended implementation sequence**

Provide a dependency-aware implementation plan organised into the following stages:

**Stage 1 – Critical corrections**

Address fundamental technical and methodological errors.

**Stage 2 – Completion of missing core components**

Implement all outstanding components essential to solving the research problem.

**Stage 3 – Research novelty and contribution enhancement**

Strengthen the originality, technical sophistication and measurable contribution of the research.

**Stage 4 – Experimental evaluation and benchmarking**

Conduct rigorous experiments, baseline comparisons, ablation studies, robustness testing and appropriate statistical analysis.

**Stage 5 – Technical refinement**

Improve performance, reliability, maintainability, reproducibility and other applicable quality attributes.

**Stage 6 – Final validation**

Verify that every core component satisfies its measurable acceptance criteria and achieves the targeted quality standard.

For each stage, specify tasks, dependencies, deliverables and completion criteria.

**13. Scoring standards**

Apply the following standards consistently:

|   |   |
|---|---|
|**Score**|**Interpretation**|
|95–100|Exceptional, comprehensive, technically rigorous and convincingly validated|
|90–94|Outstanding implementation with minor remaining limitations|
|80–89|Excellent implementation with identifiable improvement opportunities|
|70–79|Very good implementation with some significant limitations|
|60–69|Good implementation but lacking substantial technical depth or validation|
|50–59|Moderate implementation with considerable weaknesses|
|40–49|Basic implementation meeting only limited expectations|
|30–39|Inadequate implementation with major deficiencies|
|20–29|Substantially incomplete implementation|
|1–19|Minimal implementation|
|0|No relevant implementation|

Award scores based strictly on demonstrable evidence.

Do not award high scores merely because the student has used advanced technologies, sophisticated terminology, numerous models or extensive source code.

A score of 95 or above must require convincing evidence of exceptional technical quality, completeness and validation.

**14. Final consolidated assessment**

Conclude the evaluation with a concise but comprehensive assessment containing:

- Overall core implementation completion percentage.
- Overall outstanding work percentage.
- Quality score of the completed and verified implementation.
- Overall weighted implementation achievement score.
- Research gap coverage percentage.
- Research novelty implementation score.
- Technological contribution score.
- Experimental validation score.
- Research prototype readiness.
- Assessment confidence and unverified components.
- The most significant technical strengths.
- The most significant technical weaknesses.
- The most critical outstanding implementation tasks.
- The five highest-priority improvements.
- Whether the project currently solves its stated research problem.
- Whether the claimed research contribution has been demonstrated.
- Whether the implementation is ready for final submission and viva.
- Whether achieving 95/100 is realistically possible within the existing research scope.

End with a clear examiner's verdict explaining the current standard of the project, the extent of the outstanding core implementation and the exact conditions under which the student could achieve an exceptional standard of 95/100 or above.

**15. Mandatory evaluation principles**

- Be extremely thorough, critical, objective and technically precise.
- Conduct a fresh evaluation without influence from previous student assessments.
- Do not invent implementation details, experimental results or research findings.
- Do not give credit for planned, proposed or merely described functionality.
- Do not confuse software functionality with research contribution.
- Do not confuse code availability with successful implementation.
- Do not confuse high experimental accuracy with research excellence.
- Do not confuse the existence of a working prototype with completion of the core research implementation.
- Do not allow excellent supporting functionality to conceal missing critical research components.
- Verify literature-based technical expectations using credible research sources where necessary, providing direct DOI or publisher links.
- Explicitly identify any limitations in the available evidence.
- Provide constructive, actionable and technically specific recommendations.
- Maintain rigorous but fair undergraduate research standards.
- Treat the scores as diagnostic implementation assessments, not official academic marks unless the prescribed institutional marking criteria have also been supplied.

The central question throughout the evaluation must remain:

**Has the student implemented, integrated and scientifically validated the technical solution fundamentally required to address the research problem and demonstrate the claimed research contribution?**