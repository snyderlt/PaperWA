# PaperWA | SCI Paper Writing Assistant

**中文** | [English](#english)

PaperWA 是一个面向 Codex 的学术论文写作 Skill，用于辅助撰写、修改和润色 SCI/SSCI/EI 英文论文。它不会替代作者做研究，也不会编造数据或文献；它的目标是帮助作者把已有研究内容、实验结果、数据分析、图表说明、创新点和结论整理成更清晰、更严谨、更符合国际期刊风格的论文表达。

## 功能亮点

- 根据研究主题生成 SCI/SSCI/EI 论文大纲。
- 将中文材料扩展为英文论文初稿。
- 修改和润色 Abstract、Introduction、Methods、Results、Discussion、Conclusion。
- 提炼 novelty、contribution、research gap 和 take-home message。
- 检查论文逻辑是否符合国际期刊常见写法。
- 优化图表标题、图表说明、结果描述和 Discussion 解释。
- 根据审稿意见撰写 point-by-point response。
- 撰写 cover letter。
- 根据目标期刊风格调整语气、结构和长度。
- 检查并减少空泛、重复、机械、生硬或模板化表达。

## 学术诚信原则

PaperWA 明确遵守以下边界：

- 不伪造实验数据、样本量、统计结果或图表信息。
- 不编造参考文献、DOI、作者、期刊名或年份。
- 不夸大实验结果、创新点、适用范围或因果关系。
- 不承诺录用、影响因子结果或审稿人反应。
- 不帮助规避查重、AI 检测或期刊披露要求。
- 可以帮助提升自然度、逻辑性、学术表达和可读性。

如果材料不足，PaperWA 会使用 `[需要补充：...]` 标记缺失信息，并把不确定内容写成“待确认假设”或“可选表达”。

## 文件结构

```text
sci-paper-writing-assistant/
  SKILL.md
  references/
    sci_paper_structure.md
    academic_style_guide.md
    section_writing_guide.md
    revision_and_response_guide.md
    citation_and_ethics_guide.md
  templates/
    title_abstract_keywords_template.md
    introduction_template.md
    methods_template.md
    results_template.md
    discussion_template.md
    conclusion_template.md
    cover_letter_template.md
    response_to_reviewers_template.md
  checklists/
    pre_submission_checklist.md
    language_polishing_checklist.md
    figure_table_checklist.md
    reviewer_response_checklist.md
```

## 如何使用

在 Codex 中可以这样调用：

```text
使用 PaperWA。请根据下面中文材料写一个 SCI 风格英文 Introduction，并标出需要补充的文献和数据。
```

也可以直接指定任务：

```text
用 paperwa 帮我润色 Abstract，要求保留原意，提升学术表达，避免夸大结果。
```

如果你希望 Codex 自动发现该 Skill，可以把 `sci-paper-writing-assistant/` 安装到你的 Codex skills 目录。推荐安装目录名使用 Skill 的内部名称 `paperwa`：

```bash
mkdir -p ~/.codex/skills
cp -R sci-paper-writing-assistant ~/.codex/skills/paperwa
```

## 建议提供的信息

为了得到更可靠的输出，建议提供：

- 论文题目或研究方向。
- 目标期刊或学科领域。
- 研究问题、方法和数据来源。
- 实验结果、统计指标、图表和主要发现。
- 创新点、贡献和研究 gap。
- 参考文献列表。
- 字数要求和是否需要 IMRaD 结构。

---

## English

PaperWA is a Codex Skill for academic manuscript writing, revision, and polishing, especially for SCI/SSCI/EI English papers. It does not replace the author's research and does not fabricate data or citations. Its purpose is to help authors organize existing research materials, experimental results, data analysis, figure/table narratives, novelty statements, and conclusions into clear, rigorous, journal-appropriate academic writing.

## Key Features

- Generate SCI/SSCI/EI paper outlines from research topics.
- Expand Chinese research materials into English manuscript drafts.
- Revise and polish Abstract, Introduction, Methods, Results, Discussion, and Conclusion.
- Extract novelty, contribution, research gap, and take-home message.
- Check whether the manuscript logic follows common international journal conventions.
- Improve figure titles, table captions, legends, result descriptions, and discussion narratives.
- Draft point-by-point responses to reviewers.
- Write journal cover letters.
- Adapt tone, structure, and length to a target journal.
- Reduce vague, repetitive, mechanical, or template-like wording without adding unsupported content.

## Academic Integrity

PaperWA follows strict academic integrity boundaries:

- It does not fabricate experimental data, sample sizes, statistical results, or figure/table content.
- It does not invent references, DOI values, authors, journal names, or publication years.
- It does not exaggerate results, novelty, scope, or causal claims.
- It does not promise acceptance, impact factor outcomes, or reviewer reactions.
- It does not help evade plagiarism checks, AI detectors, or journal disclosure policies.
- It can improve naturalness, logic, academic expression, and readability.

When information is missing, PaperWA marks it with `[需要补充：...]` and frames uncertain content as a “tentative assumption” or “optional expression.”

## Repository Structure

```text
sci-paper-writing-assistant/
  SKILL.md
  references/
    sci_paper_structure.md
    academic_style_guide.md
    section_writing_guide.md
    revision_and_response_guide.md
    citation_and_ethics_guide.md
  templates/
    title_abstract_keywords_template.md
    introduction_template.md
    methods_template.md
    results_template.md
    discussion_template.md
    conclusion_template.md
    cover_letter_template.md
    response_to_reviewers_template.md
  checklists/
    pre_submission_checklist.md
    language_polishing_checklist.md
    figure_table_checklist.md
    reviewer_response_checklist.md
```

## How To Use

Example prompt:

```text
Use PaperWA. Based on the Chinese materials below, draft an SCI-style English Introduction and mark missing references or data.
```

Another example:

```text
Use paperwa to polish my Abstract. Preserve the original meaning, improve academic expression, and avoid overstating the findings.
```

To make Codex discover the Skill automatically, install `sci-paper-writing-assistant/` into your Codex skills directory. The recommended installed folder name is the internal Skill name, `paperwa`:

```bash
mkdir -p ~/.codex/skills
cp -R sci-paper-writing-assistant ~/.codex/skills/paperwa
```

## Recommended Inputs

For best results, provide:

- Paper title or research direction.
- Target journal or academic field.
- Research question, method, and data source.
- Experimental results, metrics, figures, tables, and key findings.
- Novelty, contribution, and research gap.
- Reference list.
- Word limit and whether IMRaD structure is required.
