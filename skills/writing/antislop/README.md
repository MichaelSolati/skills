# antislop

`antislop` strips generic AI writing patterns from prose: banned vocabulary,
throat-clearing openers, binary contrasts, false agency, and passive voice.

## Install

```bash
npx skills add MichaelSolati/skills --skill antislop
```

## How it works

The skill flags patterns that make writing sound like generic AI output. It has no
opinion about your voice. It edits wherever it finds a tell and picks the change each
one needs: remove the tell, rewrite the sentence, replace a vague claim with a fact
you gave it, cut a sentence with nothing left in it, or flag a gap it can't fill. It
never swaps synonyms or invents details.
Patterns are grouped into always-banned, strong, and weak tiers.

You can use it in two ways:

- **Standalone.** The skill applies the full baseline as-is.
- **With a personal voice on top.** A calling skill can whitelist specific patterns, for
  example to allow em dashes if you write with them. The always-banned vocabulary and
  phrases in `SKILL.md` stay banned, even with a voice layered on top.

## Customize

Don't edit the files in this skill to fit your voice. Add the exception to the skill
that calls antislop instead. Edit antislop only when the baseline needs to change for
everyone.
