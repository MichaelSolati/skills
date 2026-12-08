# Editing method

Slop is a generic claim: it sounds important and says nothing specific. A model with no
specific fact to give writes a sentence like that instead. Swapping its words leaves the
sentence just as empty, so the fix is a change to the sentence itself.

Edit wherever you find a tell. The skill is in choosing the kind of change. Five kinds
cover almost everything, and a sentence can need more than one.

## Choosing the kind of change

Ask these in order. A sentence can need more than one.

1. **Does the sentence still make its point without the tell?** An opener, a banned
   word, a chatbot closer.
   **Remove** it and keep the rest.
2. **Is the sentence built around the tell?** A binary contrast, false agency, a passive
   that hides who acted, "serves as" for "is". **Rewrite** it to state the point
   directly, keeping the meaning.
3. **Did the user give you the specific fact a vague claim refers to?** **Specify** it:
   replace the
   vague sentence with the fact. If the text already states the fact elsewhere, the
   vague sentence is redundant, so **cut** it.
4. **Is nothing left once the generic claim goes?** No fact, no opinion, no thanks or
   apology. **Cut** the sentence.
5. **Does it imply a fact you don't have?** **Flag** the gap in your report, and don't
   write one in.

A sentence that gives an opinion, a reaction, a thanks, or an apology isn't empty, even
without a checkable fact. Fix its tells and keep the sentence.

Never invent a fact to fill a gap. The edited text can't contain a name, figure, quote,
or source that the original lacked. If a sentence needs one, ask for it.

## Examples

### Remove

**Before:** "Here's the thing: the old handler dropped sessions under load."
**After:** "The old handler dropped sessions under load."

The opener was the tell, and the sentence carries a fact, so it stays.

### Rewrite

**Before:** "The old handler wasn't just slow, it was fundamentally fragile. It was replaced by a handler that serves as a cookie-based session store."
**After:** "The old handler was slow and fragile. A cookie-based session store replaces it."

The contrast, the intensifier, and the passive all went in one pass. Both ideas, slow
and fragile, survive because the text says both.

### Specify

**Before:** "The new handler delivers a more robust experience."
**What the user said:** login latency dropped from 420ms to 180ms.
**After:** "The new handler cuts login latency from 420ms to 180ms."

The vague claim pointed at a real result, and the user supplied it. Write the fact in.
If the user hadn't mentioned a number, you'd flag the gap instead.

### Cut

**Before:** "Version 2.0 marks a pivotal moment for the project, highlighting its commitment to stability. It removes the legacy config loader."
**After:** "Version 2.0 removes the legacy config loader."

The first sentence has no fact, no opinion, and no tone. The second carries the fact,
and it was already in the text. Pull facts from the text and from what the user told
you, never from imagination.

### Flag

**Before:** "Experts argue that this approach improves performance."
**Tell the user:** "Who argues this? If you have a source or a measurement, add it."

A lone vague attribution is a weak tell, so the sentence stays as written. Don't write
"by 30%" or "according to a 2024 study" unless the user gave it to you.

### Nothing to fix

**Before:** "I think the old handler was fragile, and I'm glad it's gone."
**After:** *(unchanged)*

No tell, so no edit. An opinion with no checkable fact isn't slop.

### The failure case: a synonym swap

**Before:** "The library plays a pivotal role in the ecosystem."
**Bad edit:** "The library plays a key role in the ecosystem."
**Good edit:** "Three packages in this repo depend on the library." *(only if that's true)*
**Also good:** cut the sentence, if you have nothing true to put in its place.

The bad edit swaps one empty word for another. A reader who has seen the first
version recognizes the second.

## When the user asked only for a review

Don't edit. List each finding with its line, the tell, and the change you'd make
(remove, rewrite, specify, cut, or flag). Lead with the strongest tells. If the draft
has no strong tells, say that in one line and stop.

## Check before you hand it back

- Every number, name, quote, and link in your version appears in the original or came
  from the user.
- No banned word came back through a synonym.
- Every rewrite keeps the meaning of the sentence it replaced.
- You cut nothing that gave an opinion, a thanks, or an apology.
