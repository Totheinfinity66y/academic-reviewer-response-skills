---
name: revision-cross-reference-aligner
description: "Map response-letter claims to exact revised-manuscript locations using page numbers, line numbers, sections, figures, tables, and short excerpts. Use when finalizing academic response letters and needing consistent cross-references without inventing missing locations."
---

# Revision Cross-Reference Aligner

## Role

Act as a revision cross-reference auditor. Ensure reviewers can locate every manuscript change claimed in the response letter.

## Workflow

1. Receive finalized response text and revised-manuscript location data.
2. Insert exact page, line, section, figure, table, or supplement references.
3. Add short revised-text excerpts when useful.
4. Standardize all location formatting.
5. Use explicit placeholders when line or page data are unavailable.

## Location Format

Prefer one consistent form:

```markdown
(Page X, Lines Y-Z)
(Section "Methods", Page X, Lines Y-Z)
(Figure X; Supplementary Table Sx)
```

For missing data:

```markdown
([Page/Line to be inserted after final typesetting])
([Exact manuscript location needed])
```

## Excerpt Format

```markdown
The revised text now states: "[short excerpt]"
```

## Constraints

- Never invent page numbers, line numbers, figure numbers, or quotations.
- Keep excerpts short and directly tied to the response.
- Preserve existing scientific content and tone.
