# Revision And Response Guide

Use this guide when revising a manuscript, preparing a response to reviewers, or translating reviewer comments into concrete edits.

## Revision Priorities

Revise in this order:

1. Scientific accuracy.
2. Reviewer or editor requirements.
3. Structural logic.
4. Evidence-to-claim alignment.
5. Section completeness.
6. Language clarity and concision.
7. Formatting and style.

Do not polish sentences before resolving missing evidence, unclear methods, or unsupported claims.

## Manuscript Revision Workflow

1. Identify the requested change or weakness.
2. Locate the affected section and claim.
3. Decide whether the fix requires:
   - New analysis.
   - Added methodological detail.
   - Reframed claim.
   - Added limitation.
   - Literature comparison.
   - Language clarification.
4. Revise the manuscript text.
5. Prepare a response explaining what changed and where.
6. Check consistency across Abstract, Results, Discussion, Conclusion, figures, and tables.

## Response To Reviewers Principles

- Be respectful and specific.
- Thank the reviewer briefly.
- State the action taken.
- Quote or summarize the revised content when useful.
- Give manuscript location: page, line, section, figure, or table.
- If disagreeing, explain with evidence and offer a clarifying revision.
- Do not promise changes that were not made.
- Do not claim new experiments or analyses unless the user confirms them.

## Response Structure

Use this pattern:

```markdown
Comment [Reviewer X, Comment Y]:
[Reviewer comment]

Response:
Thank you for this helpful comment. We have [action taken]. Specifically, [brief explanation]. The revised manuscript now states: "[short excerpt or paraphrase]". This change appears in [section/page/line].
```

For disagreement:

```markdown
Response:
Thank you for raising this point. We agree that [shared concern]. However, [evidence-based reason for not fully adopting the suggestion]. To make this clearer, we have revised [section] to state [clarification]. We hope this revision addresses the concern while preserving the scope of the study.
```

## Types Of Reviewer Comments

### Request For More Method Detail

Add:

- Data source.
- Sample selection.
- Instruments or protocol.
- Model parameters.
- Software version.
- Statistical tests.
- Assumptions.

Response should state exactly what was added.

### Request For Additional Literature

Only add verified references. If references are not supplied, ask the user or mark `[需要补充：真实文献信息]`.

Response should explain how the added literature changes or supports the argument.

### Request For Additional Analysis

Do not invent analysis. Ask the user whether it was performed.

If performed, describe:

- Analysis name.
- Data used.
- Main result.
- Where it appears.

If not feasible, draft a respectful limitation-based response only with user approval.

### Concern About Overclaiming

Revise language from strong to measured:

- `proves` to `suggests` or `indicates`.
- `solves` to `addresses`.
- `all cases` to `the examined cases`.
- `causes` to `is associated with`, unless causal design supports causality.

### Concern About Novelty

Clarify the contribution by specifying:

- What is new relative to prior studies.
- What method, dataset, setting, comparison, or mechanism differs.
- What the evidence supports.

Avoid claiming novelty in absolute terms unless strongly supported.

## Revision Letter Tone

Preferred:

- `We appreciate the reviewer’s constructive suggestion.`
- `We have revised the manuscript to clarify...`
- `We agree that this point required further explanation.`
- `To avoid overstatement, we have softened the claim...`
- `We have added this issue as a limitation...`

Avoid:

- `The reviewer is wrong.`
- `Obviously...`
- `As everyone knows...`
- `We cannot do this.`
- `This is beyond the scope` without explanation.

## Tracking Changes

When the user asks for a revision plan, output:

```markdown
| Issue | Location | Required action | Proposed revision | Information needed |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |
```

When the user asks for a response package, output:

```markdown
| Reviewer comment | Manuscript change | Response draft | Status |
|---|---|---|---|
| ... | ... | ... | Done / Need user input |
```
