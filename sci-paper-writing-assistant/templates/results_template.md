# Results Template

Use this template to draft a Results section from confirmed findings. Do not invent numbers. Use placeholders where values are missing.

## Opening Sentence

`This section presents [analysis sequence], including [descriptive results/baseline comparison/main analysis/robustness checks/ablation analysis].`

## Descriptive Results

`Table [X] summarizes the characteristics of [sample/dataset/materials]. The dataset included [需要补充：sample size] observations from [context/period]. [Variable/outcome] ranged from [value] to [value], with a mean of [value].`

If values are unavailable:

`[需要补充：descriptive statistics needed for Table X]`

## Main Finding Paragraph

`[Analysis/model/experiment] was used to evaluate [research question]. As shown in [Figure/Table X], [group/method/condition] showed [direction of change/difference/association] in [outcome/metric]. Specifically, [result with value, CI, p-value, or metric if available]. This result indicates that [minimal interpretation directly tied to the finding].`

## Comparative Result Paragraph

`Compared with [baseline/control/prior method], [proposed method/group/intervention] achieved [higher/lower/improved/reduced] [metric/outcome]. The difference was [value] [unit/percentage] under [condition].`

## Robustness, Sensitivity, Or Ablation

`To assess the stability of the findings, we conducted [robustness/sensitivity/ablation analysis]. The results remained [consistent/changed] when [condition changed]. [需要补充：details and values].`

## Figure-Guided Result

`Figure [X] illustrates [what is plotted]. The pattern suggests [observed pattern only], with [specific trend/group difference].`

## Table-Guided Result

`Table [X] reports [model estimates/performance metrics/descriptive statistics]. The coefficient/metric for [variable/model] was [value], indicating [direction/magnitude].`

## Results Style Rules

- Report before interpreting.
- Use exact values when available.
- Keep causal language only for causal designs.
- Define all abbreviations used in figures and tables.
- Ensure results match captions, tables, and Abstract.

## Missing Information Markers

Use:

- `[需要补充：具体数值]`
- `[需要补充：统计检验方法]`
- `[需要补充：样本量或重复次数]`
- `[需要补充：Figure/Table 编号和标题]`
