# Formatting tells

Chatbots leave marks in the formatting as well as the wording. Check these when the
output is a document, a README, or any Markdown. Each one is a weak tell on its own. Edit
it when it sits next to other tells, or when it breaks the target's own conventions.

Leave anything the target's own convention uses: labeled bullets in docs and tickets,
emoji and bold in chat, a template's fixed headings. A pattern that is normal where
the text will live is not a tell.

## Headings

| Pattern | Fix |
|---------|-----|
| Title Case On Every Main Word | Sentence case. Defer to `google-docs-style` for the rule. |
| A heading that repeats the document title as the first line | Remove it if the page already shows the title. |
| Skipped levels (a `###` under a `#`) | Use each level in order. |
| Several `#` level-1 headings in one document | Use one `#` for the title and `##` below it. |
| A heading that holds only other headings | Merge the levels or add the missing text. |

## Emphasis and lists

| Pattern | Fix |
|---------|-----|
| Bold sprinkled on phrases for emphasis | Bold only UI labels and terms you define. |
| Inline-header bullets: `- **Term:** description` for every item | Use plain bullets or a table. Keep the form when the terms are real labels, such as flag names. |
| Emoji in front of headings or bullets | Remove. |
| A small table that holds one idea per row | Write it as a sentence or a short list. |

## Characters

| Pattern | Fix |
|---------|-----|
| Curly quotes (“ ” ’) in code, config, commit messages, or plain text | Use straight quotes. |
| Markdown syntax in a plain-text target (`**bold**`, `# heading`, `---`) | Strip it, or write the format the target expects. |
| `[text](url)` in a target that uses another link syntax | Use that target's link syntax. |

Curly quotes alone prove nothing: some models use them and others don't. Fix them
because they break plain-text targets, not because they signal anything.
