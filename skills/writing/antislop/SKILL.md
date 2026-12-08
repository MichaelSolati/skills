---
name: antislop
description: Strip generic AI writing patterns from prose, such as banned vocabulary, throat-clearing openers, binary-contrast structures, false agency, passive voice, and other AI-isms. Use when de-slopping a draft, removing AI-isms, or checking writing for genericness, with or without a personal voice profile layered on top. Agents should also load it unprompted, before drafting prose a person will read as the agent's own work, such as commit messages, PR descriptions, READMEs and docs, release notes, emails, issue comments, and long written summaries, even if nobody says "AI-sounding" or "slop".
---

# antislop: Universal AI-Writing Baseline

A standalone baseline for stripping generic AI writing patterns out of prose. This
skill has no opinion about *your* voice. It only flags patterns that make writing
sound like generic AI output. A caller with a personal voice can layer its own
overrides on top of this baseline. Without a caller, apply the baseline as-is.

## Scope

Use this skill on text you're writing or editing for someone. Don't use it to decide whether another person's text came from an AI. People spot AI text at close to chance, and any one tell shows up in plenty of human writing. A tell is a reason to edit a sentence, not evidence about who wrote it.

## When to load this without being asked

Load this skill before you write, not after the user complains. Slop is cheapest to avoid at drafting time, and nobody reviews a commit message or PR description closely enough to catch it later. Load it when you're about to produce prose that a person will read as your work:

- Commit messages, PR descriptions, and issue or review comments.
- READMEs, docs, release notes, and changelogs.
- Emails, messages, and posts you draft for the user.
- A final summary longer than a few sentences.

Skip it for code, command output, and one-line answers. Load it once per session. After that, keep applying the banned lists to everything you write without reloading.

For short output, the banned lists in this file are enough. Load the references below when you review an existing draft or write more than a few paragraphs.

## Loading references

**Before scanning a draft, load these files:**

1. `references/phrases.md`: Banned phrases and AI-isms (throat-clearing
   openers, emphasis crutches, business jargon, AI vocabulary, empty intensifiers,
   meta-commentary, vague declaratives, source-availability hedges, chatbot residue).
2. `references/structures.md`: Structural anti-patterns (binary
   contrasts, negative listing, dramatic fragmentation, rhetorical setups, false agency,
   significance inflation, trailing analysis clauses, copula avoidance, vague
   attribution, outline-style conclusions, passive voice, sentence-starter and rhythm
   patterns).
3. `references/examples.md`: Before/after rewrite examples. Use these
   as models when suggesting fixes.
4. `references/editing-method.md`: How to choose the right edit for a flagged
   sentence. Load it before you rewrite anything.

Load `references/formatting-tells.md` as well when the output is a document or Markdown:
heading case, bold, list style, emoji, and quote characters.

## Always-Banned AI Vocabulary

These words are banned outright. No override, no exceptions, not even for a caller with
a personal voice profile:

- delve
- leverage
- utilize
- foster
- landscape
- tapestry
- nuanced
- crucial
- multifaceted
- moreover
- furthermore
- it's worth noting
- in conclusion
- in today's fast-paced world
- in today's rapidly evolving
- game-changer
- paradigm shift
- synergy
- holistic
- robust (unless describing an actual system property)
- seamless (unless quoting a product claim)
- cutting-edge
- best-in-class

Other AI favorites (pivotal, vibrant, showcase, testament, and similar) are ordinary
words. They're listed as a family in `references/phrases.md` and count only when
several turn up together. Don't swap a banned word for its closest synonym: the synonym
carries the same empty claim and becomes the next tell.

### Always-Banned Phrases

- "I hope this email finds you well."
- "I just wanted to reach out to..."
- "Per my last email..."
- "Please do not hesitate to..."
- "Great question!"
- "Excellent point!"
- "That's a really interesting thought."
- Any sentence starting with "It's important to understand that..."
- Any sentence starting with "As we all know..."

## Strength tiers

Not every pattern deserves an edit. One adverb or one list of three is ordinary
writing. A paragraph that stacks five tells is slop. Edit by tier:

- **Always banned.** The vocabulary and phrases above. Fix every occurrence. No
  override applies.
- **Strong.** Fix every occurrence unless a caller's override whitelists it. This
  covers throat-clearing openers, binary contrasts, negative listing, significance
  inflation, outline-style conclusions, source-availability hedges, chatbot residue,
  false agency, empty intensifiers, and em dashes.
- **Weak.** Edit only when the sentence also carries a strong tell, or when three or
  more weak tells cluster in one paragraph. This covers other adverbs, three-item
  lists, passive voice, Wh- sentence openers, a single transition word, copula
  avoidance, trailing analysis clauses, vague attribution, other AI vocabulary, title
  case, and bold in prose.

Em dashes sit in the strong tier. Replace them with commas, colons, or periods.

## Choosing the edit

Edit where you find a tell. What varies is the kind of change, so decide what each
sentence needs and make that change completely. Deleting a word and leaving a flat or
broken sentence behind doesn't count. Slop is a generic claim: it sounds important and
says nothing specific. The right change depends on what the sentence actually says, if
anything. Load `references/editing-method.md` before you rewrite.

- **Remove** the tell when the sentence still makes its point without it: an opener, a
  banned word, a chatbot closer. Keep the rest of the sentence.
- **Rewrite** when the sentence is built around the tell: a binary contrast, false
  agency, a passive that hides who acted, "serves as" where "is" would do. State the
  point directly and keep the meaning.
- **Specify** a vague claim when the user gave you the specific fact it refers to, in
  the request or the surrounding context. Write the fact in. If the text already states it
  elsewhere, the vague sentence is redundant, so cut it.
- **Cut** the sentence when nothing is left once the generic claim goes: no fact, no
  opinion, no thanks or apology.
- **Flag** a gap when the sentence implies a fact you don't have. Say what's missing
  ("who said this?"). Don't write one in.

Two rules hold for every kind of change. Never swap a word for a synonym: "pivotal" to
"key" fixes nothing. Never add a name, number, quote, or source the original lacked.

## What isn't slop

Formal tone, correct grammar, long sentences, plain prose, and a lone "however" or
"additionally" are not signs of slop. Leave formatting the target's own convention uses,
such as labeled bullets in docs and tickets or emoji in chat. If a draft has no strong
tells, say so and change nothing.

## How to apply

1. **Scan.** Read the prose against the always-banned list above, then against
   `references/phrases.md` and `references/structures.md`.
2. **Check for an override.** If the caller supplies its own override list (for
   example, a personal voice profile), skip any pattern it explicitly whitelists,
   *except* the always-banned vocabulary and phrases above, which no override touches.
3. **Tier each hit.** Drop weak-tier hits that stand alone.
4. **Choose the edit.** For each remaining violation, cite the offending line and make
   the kind of change it needs (see Choosing the edit). Model the fix on
   `references/examples.md`.
5. **Don't invent new rules.** This skill enforces the baseline it ships with. If a
   caller wants a pattern banned that isn't here, that's an edit to this skill's
   references, not an ad hoc rule applied only once.

## Standalone use

When no personal voice is layered on top, apply every tier as written. Only the
always-banned lists are immune to overrides.
