# Output format

The document has one job: let a busy person copy each prompt and paste it in the right place without reading anything twice or changing a word.

## Layout

1. **Title:** "Proactive Dash Agents: Copy and Paste", the company name and the date.
2. **How to use (three lines):** copy everything between the two lines and send it where the heading says. Each block is the complete message. Nothing to change or add. Dash replies with its plan, then starts.
3. **Start with these 5:** one line each, with why.
4. **The blocks, numbered, in this order:** Block 0 (the shared principles skill every agent loads), tune-ups for live agents, new agents, email agents, the personal desk.
5. **Coverage:** every surface you found and its outcome (own agent, tune-up, read by which agent, focused agent, left out and why). Group the long tail (for example "about 40 bot-only feeds") instead of listing each.
6. **How we built this:** the date, the systems read by principle, the systems you could not read and who can grant access, the counts (channels found, active, with a person posting), and what to do after pasting.

## Copy-paste block format

Every block looks exactly like this:

```
7. #customer-success

New. Weekdays at 9:30 AM.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

@Dash Set up a proactive agent for this channel. ...

...the rest of the prompt...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Rules:

- The destination is a plain heading above the block. Any note (tune-up, where to reply, who pastes it) goes on one line under the heading, outside the separators.
- A full separator line, a blank line, the exact text, a blank line, a closing separator line.
- Everything the paste needs is inside the block, including the mention. Nothing outside the block is meant to be pasted.
- No placeholders, brackets, "fill in", or instructions like "paste this with @Dash" anywhere inside a block.
- No formatting marks the destination will show literally. Use plain paragraphs and simple bullets that chat tools render.
- Leave generous space between blocks.

## Per tool

- **A document suite (online documents):** real headings for each destination, the separator as its own paragraph, and the prompt in a normal paragraph style, not a code block, so it pastes as clean text.
- **An artifact or canvas in the chat:** one Markdown document in that surface, same layout.
- **Plain chat:** print the full document in Markdown. If the chat splits long messages, keep every block whole within one message and number the messages.

## Tone

Plain words, short sentences, active voice. One fact per sentence. Name who does what. Keep contractions. Never pad.
