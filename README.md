# plain-write

A list of habits that make text sound like AI, plus ready-made prompts that tell an AI agent to avoid them when it writes or edits your documents.

## What is in this repo

- ai-writing-patterns.md: the full list in Markdown
- ai-writing-patterns.txt: the same list as plain text, for tools that don't read Markdown
- README.md: this guide

The list is based on Wikipedia's page "Signs of AI writing" (WikiProject AI Cleanup). It covers content habits, word choice, formatting, leftover chatbot phrases, and citation problems.

## How to use it

You need an AI agent or chat tool that accepts file attachments. If yours doesn't, paste the text version of the list under the prompt.

### Write new text

Attach the list, then paste this prompt:

```
I'm attaching a file called ai-writing-patterns. It lists habits that make text sound like it was written by AI.

Whenever you write or edit text for me, follow these rules:

1. Read the file first and avoid every pattern in it.
2. Write the way a careful person would: plain words, "is" and "has" instead of "serves as" and "boasts", and a mix of short and long sentences.
3. Use specific facts, names and numbers instead of general praise. If you don't have a fact, leave it out. Never invent sources, links or quotes.
4. Don't open with a greeting or close with an offer of more help. Give me only the finished text, with no notes about what you did.
5. Before you send it, check your draft against the list. If you find a pattern, rewrite that sentence.
6. Keep my meaning and my facts exactly as they are. Only change the wording.
7. Use simple formatting: no bold, no emoji, no headings in short texts, and use commas or periods instead of em dashes.

The patterns are habits, not strict rules. If a word fits and sounds natural, you can keep it. If the text still sounds stiff after the check, rewrite it more simply.
```

### Clean an existing document

Attach the list and your document, then paste this prompt:

```
I'm attaching two files: a document and ai-writing-patterns, a list of habits that make text sound like AI.

Rewrite the document so it no longer sounds like AI.

1. Go through the document one section at a time and mark every place that matches a pattern in the list.
2. Rewrite only those places. Leave sentences that already sound natural as they are.
3. Keep the meaning, facts, numbers, names, citations and technical terms exactly the same. Don't add new claims or sources.
4. Swap stiff words for plain ones, cut filler and empty praise, and replace general statements with the specific detail the text already has. If the detail isn't there, shorten the sentence instead of making one up.
5. Vary sentence length. Use "is" and "has" where the text uses "serves as" or "boasts".
6. Remove bold, emoji, em dashes and decorative formatting unless the original document needs them.
7. Return the full cleaned document, then a short list of the changes that could affect meaning, so I can check them. Don't add anything else.

Treat the list as habits, not strict rules. If a word fits and sounds natural, keep it.
```

## Tips for better results

1. Run the agent twice. Give it its own output and ask it to check again against the list.
2. For long documents, work a few pages at a time.
3. Read the result yourself and compare it with the original. Look for changed facts and for sentences that sound grand but say little.
4. Add your own examples, numbers and opinions. Text with real details sounds human far more reliably than text that was only cleaned up.

## Limits

- The agent will remove most patterns, not all of them. Subtle ones, like the rule of three and vague attribution, are the easiest to miss.
- Rewriting can change the meaning of technical text. Check research papers and legal or medical writing line by line.
- Nothing here can prove who wrote a text, and it can't guarantee that a detector will pass it.
- The Wikipedia page itself warns that clean grammar and plain style are not proof of anything, and that non-native English speakers are flagged wrongly more often.
- If a journal, school or employer requires you to disclose AI use, rewriting the text does not remove that duty.

## Credit

The patterns come from Wikipedia's "Signs of AI writing", written by volunteer editors. Wikipedia text is available under the CC BY-SA license, so keep that credit if you share or change the list.

## License

Add the license you want here. MIT is a common choice for the prompts and README. The pattern list should stay under CC BY-SA because of its source.
