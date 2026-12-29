# academic-draft-check

A Claude skill that reviews academic drafts (essays, theses, abstracts, literature reviews, papers) and reports what to fix first.

## What it checks

1. Argument
2. Structure
3. Evidence
4. Citations
5. Formulaic or AI-sounding prose
6. Grammar, clarity and tone

The report gives a verdict (ready, minor revisions or major revisions), up to five priority fixes, smaller issues, citation problems and strengths.

## What it does not do

- It does not give an "AI percentage" or decide who wrote a text. Style patterns are clues, not proof.
- It does not help hide AI use that must be disclosed.
- It does not invent sources. Gaps are marked "source needed" and unchecked references "to verify".
- It does not rewrite your draft unless you ask.

The word lists are for English, so the prose check is weaker for other languages.

## Install

**Claude Code:** clone this repository and copy the skill folder into your skills folder:

```bash
git clone https://github.com/Farhan31019/academic-draft-check.git
mkdir -p ~/.claude/skills
cp -r academic-draft-check/academic-draft-check ~/.claude/skills/
```

**Claude app:** zip the inner `academic-draft-check` folder (the one that contains `SKILL.md`) and upload it where you manage your skills.

## Use

Paste or attach a draft and ask, for example:

- "Check my essay before I submit it. It's second-year education studies, APA 7."
- "Does this paragraph sound formulaic?"

## Files

- `academic-draft-check/SKILL.md`: the review instructions
- `academic-draft-check/references/formulaic-patterns.md`: the prose patterns to look for

## Credit

The pattern list is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), whose text is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Wikipedia-only signs were removed, and advice for academic work was added.

## License

[MIT](LICENSE), except `academic-draft-check/references/formulaic-patterns.md`, which is adapted from Wikipedia and is under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
