## Markdown line-break rule

Do not hard-wrap Markdown or plain-text prose at a fixed line width.

Within a paragraph, list item, blockquote paragraph, or similar prose block, keep the text on a single source line regardless of its visual length. Let the Markdown renderer handle visual wrapping automatically.

Only insert a newline when it has semantic or structural meaning, such as:
- separating paragraphs with an empty line;
- starting a new list item;
- separating headings, code blocks, tables, or other Markdown block elements;
- preserving an explicitly requested line break;
- preserving line-sensitive content such as poetry, lyrics, addresses, or intentionally formatted text.

Do not insert line breaks merely because a sentence or line is long. In particular, never split a sentence across source lines for readability or to stay under an arbitrary character limit.

For example, prefer:

`- **Shared canvas:** everyone sees and plays on the same workspace. Elements, drags and combinations show up for all players, and you can see everyone's cursor.`

instead of:

`- **Shared canvas:** everyone sees and plays on the same workspace. Elements,`
`  drags and combinations show up for all players, and you can see everyone's`
`  cursor.`

Preserve intentional blank lines between paragraphs and Markdown blocks, but remove unnecessary single newlines inside continuous prose.
