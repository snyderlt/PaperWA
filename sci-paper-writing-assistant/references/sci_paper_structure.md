# SCI Paper Structure Reference

Use this reference when organizing a manuscript, checking whether the logic resembles an international journal article, or building an outline from limited materials.

## Core Logic

A strong SCI/SSCI/EI paper usually follows this chain:

1. Field problem: What important problem or uncertainty exists?
2. Specific gap: What has not been resolved in prior work?
3. Research objective: What exactly does this study test, develop, compare, explain, or evaluate?
4. Methodological route: How was the question investigated?
5. Evidence: What data, experiments, models, or analyses support the answer?
6. Interpretation: What do the results mean, and under what conditions?
7. Contribution: What does the study add to knowledge, method, application, or evidence?
8. Boundary: What remains limited or uncertain?

If any link is missing, mark it explicitly instead of smoothing over it.

## Standard IMRaD Structure

### Title

Function: name the research object, method or perspective, and main outcome or context.

Good titles are specific. Avoid empty emphasis such as `A novel study of...` unless novelty is concrete and defensible.

### Abstract

Function: summarize background, objective, method, main results, and conclusion in a compact form. It should be understandable without the full paper.

Common abstract moves:

- Context or problem in one sentence.
- Gap or motivation.
- Objective.
- Method/data.
- Main quantitative or qualitative results.
- Conclusion and implication, limited to what the evidence supports.

### Keywords

Function: improve discoverability. Use specific terms for domain, method, material, dataset, outcome, and application.

### Introduction

Function: move from broad context to specific gap to study objective and contribution.

Typical paragraph sequence:

1. Background and importance of the topic.
2. Current knowledge and limitations in prior studies.
3. Specific research gap or unresolved problem.
4. Study objective, approach, and contribution.
5. Optional paper organization, if journal style allows.

### Related Work or Literature Review

Function: synthesize research streams, not list papers. Use when the field expects a separate review section, especially in engineering, computer science, social science, and interdisciplinary studies.

Organize by themes, methods, debates, variables, or chronological development only when chronology matters.

### Materials and Methods or Methodology

Function: make the study reproducible and credible.

Include:

- Study design.
- Materials, participants, samples, datasets, or case selection.
- Instruments, software, models, algorithms, procedures, and parameters.
- Variables, measures, preprocessing, controls, and statistical analysis.
- Ethics approval, consent, or data access statement where relevant.

### Results

Function: report findings without over-interpreting them.

Use a logical order:

- Descriptive or baseline results.
- Primary analysis.
- Secondary, robustness, ablation, or sensitivity analysis.
- Figure/table-guided reporting.

### Discussion

Function: interpret results, compare with literature, explain mechanisms, describe implications, and acknowledge limitations.

Avoid repeating every result. Focus on what the result means and why it matters.

### Conclusion

Function: provide a compact answer to the research question and state the main contribution, application, limitation, and future direction.

Avoid introducing new evidence.

### Limitations

Function: define boundaries honestly.

Good limitations are specific:

- Data scope or representativeness.
- Measurement constraints.
- Model assumptions.
- Uncontrolled variables.
- Generalizability.
- Time period or geographic context.

### Future Work

Function: identify realistic next steps that follow from limitations or open questions.

Prefer concrete directions over broad promises.

## Article Type Variations

### Empirical Science or Engineering Paper

Use IMRaD strongly. Emphasize reproducibility, metrics, experimental design, statistical validity, and clear figure/table narratives.

### Computational or AI Paper

Add details on datasets, baselines, model architecture, training setup, hyperparameters, evaluation metrics, ablation, robustness, and reproducibility artifacts.

### Social Science or SSCI Paper

Emphasize theory, conceptual framework, hypotheses, sampling, measurement validity, identification strategy, robustness, ethics, and interpretation.

### Review Paper

Use a transparent search and screening method when systematic. Organize by themes and identify trends, contradictions, and gaps. Do not present unsupported consensus.

### Short Communication

Compress background and methods. Focus on one clear finding or technical advance.

## Outline Template

Use this high-level outline before drafting:

```markdown
# Working Title

## Abstract
- Background:
- Objective:
- Methods:
- Results:
- Conclusion:
- Keywords:

## 1. Introduction
- Context:
- Known literature:
- Gap:
- Objective:
- Contributions:

## 2. Materials and Methods
- Design:
- Data/materials:
- Procedure:
- Analysis:

## 3. Results
- Main finding 1:
- Main finding 2:
- Figure/table mapping:

## 4. Discussion
- Interpretation:
- Comparison with prior studies:
- Implications:
- Limitations:

## 5. Conclusion
- Answer to research question:
- Main contribution:
- Future work:
```

## Common Structure Problems

- The Introduction lists background but never defines a specific gap.
- The objective is too broad to be tested by the method.
- Methods omit sample, data source, parameters, or analysis details.
- Results contain interpretation before reporting the finding.
- Discussion repeats results but does not explain meaning.
- Conclusion overclaims beyond the data.
- Limitations are absent or too generic.
