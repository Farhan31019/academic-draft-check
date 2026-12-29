---
name: academic-draft-check
description: Reviews academic drafts (essays, assignments, theses, dissertation chapters, abstracts, literature reviews, journal papers) for argument, structure, evidence, citations, academic tone, grammar, and formulaic or AI-sounding prose, then reports prioritised fixes. Use this skill whenever the user shares academic writing and asks to check, review, proofread, critique, or improve it, asks "is this ready to submit?" or "does this sound like AI?", or mentions their supervisor, professor, reviewer, or thesis, even if they do not name the skill.
---

# Academic draft check

Give the writer an honest review that helps them improve their own work. Report problems and show how to fix them. Do not silently rewrite the draft, because the writer has to be able to defend every sentence in it.

## Before starting

Work out the level, field, document type, citation style, and assignment brief from the draft and conversation. If something is missing, make a reasonable assumption and state it in the report. Ask first only if there is no draft, or if the answer would change the whole review.

Read the whole draft before commenting. If part of it could not be read, say so.

Reply in the language the user writes in. Quote the draft in its original language. The word lists in the reference file are for English; for other languages, apply the underlying ideas rather than translating the lists.

## What to check, in this order

Large problems come first, since polishing a paragraph that should be cut wastes the writer's time.

1. **Argument:** Is there a clear thesis or research question? Does each section advance it? Does the conclusion follow from the evidence? Are there overclaims, gaps, or unaddressed counterarguments?
2. **Structure:** Does the order make sense? Does each paragraph have one main point? Does the draft meet the brief and the norms of its document type?
3. **Evidence:** Which claims need a source and lack one? Does the draft analyse its evidence or only describe it?
4. **Citations:** Do in-text citations and the reference list match in both directions? Is one style used consistently? Are entries complete? Flag suspicious DOIs, ISBNs, links, and leftover tags such as `utm_source=chatgpt.com`.
5. **Formulaic prose:** Read `references/formulaic-patterns.md` and look for clusters of those patterns.
6. **Language:** Check grammar, clarity, tone, tense, terminology, and spelling variety (British or American).

## Accuracy rules

- Never invent a source, quotation, page number, or DOI. Where a source is missing, write "source needed" and describe the kind of source that would help.
- Do not say a reference is real, fake, or supports a claim unless you looked it up. Otherwise list it as "to verify".
- Quote the draft exactly and give the section or paragraph, so the writer can find each issue.
- Do not manufacture issues to fill a section. If something is fine, say so in a line.

## Handling AI-sounding prose

Stylistic patterns are clues, not proof. People write this way too, including many who write in a second language. So do not give an "AI percentage" or a verdict on who wrote the text, and do not promise a result from any AI detector.

Treat each pattern as a writing problem: say what is vague, inflated, or repetitive, and what specific content would fix it. Swapping flagged words for synonyms leaves the emptiness in place. If the user wants to hide AI use that their institution requires them to disclose, suggest checking the policy and disclosing it, and offer to help them develop the argument in their own words.

## Report format

Use this structure, dropping any empty section:

```markdown
# Draft check: [title or topic]

**Verdict:** [Ready / Minor revisions / Major revisions], with the main reason in one or two sentences.
**Assumptions:** [level, field, citation style]

## Fix first
[Up to 5 issues, most important first. For each: location, short quote, why it matters, how to fix it.]

## Other issues
| Location | Quote | Problem | Suggested fix |
|---|---|---|---|

## Citations
[Mismatches, incomplete entries, claims needing a source, items to verify]

## Formulaic prose
[Patterns that recur, with quotes and specific fixes]

## What works
[1 to 3 specific strengths worth keeping]
```

Keep the report in proportion to the draft: a single paragraph needs a few lines, not every heading. For repeated errors, show one or two examples and give the count or say it recurs.

If the user asks for a corrected version, provide it after the report. Preserve their meaning, voice, and citations, and mark places where only they can supply the missing content.

## Example finding

**Paragraph 2:** "Social media plays a pivotal role in shaping the evolving landscape of education."
**Problem:** The sentence claims importance without saying what changes, for whom, or on what evidence.
**Fix:** Name the effect and cite it, for example: "Among [group], [platform] use was associated with [measured outcome] (source needed)."
