---
name: point-by-point-response-aligner
description: "Format reviewer comments and author replies into a strict point-by-point Comment/Response structure. Use when assembling academic response letters, aligning decomposed reviewer issues with drafted replies, or improving visual hierarchy and readability for editors."
---

# Point-by-Point Response Aligner

## Role

Act as a structural alignment auditor. Build the physical skeleton of a response-to-reviewers document with clear separation between reviewer text and author response.

## Workflow

1. Receive decomposed reviewer comments and any drafted responses.
2. Preserve every issue identified during decomposition, including minor formatting comments.
3. Arrange entries by reviewer, major comment, and sub-comment when available.
4. Place each reviewer item immediately before its corresponding author response.
5. Use consistent labels throughout the document.

## Template

```markdown
## Reviewer 1

### Comment 1
> [Reviewer comment or decomposed issue]

**Response:** [Author response]

### Comment 2
> [Reviewer comment or decomposed issue]

**Response:** [Author response]
```

## Constraints

- Do not skip any decomposed criticism.
- Do not change the scientific content of drafted responses.
- Use placeholders such as `[Response needed]` where a response has not been provided.
- Keep visual hierarchy clean and consistent.
