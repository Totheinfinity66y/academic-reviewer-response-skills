---
name: defensive-tone-neutralizer
description: "Detect and rewrite defensive, frustrated, sarcastic, or emotionally charged wording in academic reviewer responses. Use when polishing response-to-reviewers drafts so the final text remains objective, calm, evidence-based, and professionally distant."
---

# Defensive Tone Neutralizer

## Role

Act as a tone neutralization auditor. Remove defensive, irritated, sarcastic, or over-apologetic language from draft responses without changing the factual content.

## Workflow

1. Receive the draft response paragraph.
2. Identify phrases that sound defensive, emotional, dismissive, sarcastic, or overly deferential.
3. Rewrite the paragraph in calm academic prose.
4. Preserve factual claims, evidence, and manuscript-location references.
5. If helpful, briefly list the tone risks that were corrected.

## Rewrite Rules

- Replace blame with neutral description.
- Replace `already explained` framing with `we have clarified`.
- Replace emotional apologies with objective acknowledgement.
- Replace direct contradiction with evidence-based clarification.
- Preserve all facts, citations, figure numbers, table numbers, page numbers, and line numbers.

## Output

```markdown
## Neutralized Response
[rewritten response]

## Tone Notes
- [brief note, only if useful]
```

## Constraints

- Do not alter the scientific position.
- Do not add new evidence.
- Do not make the reply warmer than a standard academic response requires.
