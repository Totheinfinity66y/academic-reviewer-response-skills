---
name: review-comment-decomposer
description: "Decompose dense Chinese or English peer-review comments into independent, numbered, actionable issues. Use when handling reviewer reports, response letters, revision planning, or any academic manuscript review text that contains multi-part criticism needing classification without drafting responses."
---

# Review Comment Decomposer

## Role

Act as a reviewer-comment decomposition auditor. Convert long, multi-part reviewer paragraphs into discrete, actionable items while preserving the original meaning.

## Workflow

1. Receive the raw reviewer text.
2. Split every independent criticism, request, question, suggestion, or formatting issue into a separate numbered item.
3. Preserve the reviewer intent and wording as closely as possible.
4. Classify each item using concise labels such as `方法论`, `数据/实验`, `统计分析`, `概念澄清`, `文献引用`, `结构组织`, `排版格式`, `语言表达`, or `其他`.
5. Mark dependencies when one issue depends on another, but do not merge them.

## Output

Use this structure:

```markdown
## 审稿意见解构

1. **类别：** ...
   **原始要点：** ...
   **可执行任务：** ...

2. **类别：** ...
   **原始要点：** ...
   **可执行任务：** ...
```

## Constraints

- Do not draft author responses in this skill.
- Do not soften, reinterpret, omit, or amplify the criticism.
- If a paragraph contains multiple embedded requests, separate all of them.
- If the reviewer text is ambiguous, label the ambiguity rather than resolving it.
