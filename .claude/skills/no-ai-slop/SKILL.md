---
name: no-ai-slop
description: "Edits a draft so it reads like the person who wrote it, not like AI, and hands back only the finished text plus anything they must check. Can also point out what sounds like AI without rewriting. Use when someone says \"no AI slop this\", \"is this slop?\", \"make this sound less like ChatGPT\", \"humanize this\" or \"tighten my LinkedIn post\". Do not use for writing a new piece from nothing or for sharpening a vague request (use sharpen)."
---

# No AI slop

Make a draft read like the person who wrote it, on a good day. Hand back something they can paste right now.

## First, what did they ask for?
- **Fix it** (default): return the finished text first, ready to paste. Notes come after.
- **Tell me what's wrong, or is this slop?**: diagnose only. Give the verdict in one line, then the 3 to 6 problems that matter, each with the exact words quoted and why a reader stops trusting it. No rewrite, no table, no replacement lines unless they ask.
- **Reference text (README, docs, how-to)**: neutral voice, no personality added. Same fixes otherwise.

## How to edit
1. **Find the voice.** Note the words, humor, bluntness and rough edges that sound like the writer. Those lines stay as they are. Fix the lines that could sit in anyone's draft.
2. **Lead with what the reader needs.** In a message with a deadline or a decision, that item comes first. On a sales page, what they get comes before what it costs. In a pitch, the strongest result leads.
3. **Keep every fact exactly.** Numbers, names, dates, prices and promises do not change. Add no claim, example or opinion. If a line needs a fact you do not have, write a simpler line and ask in the notes.
4. **Read it out loud.** Mix long and short sentences. A person talking to someone they know uses paragraphs, not bold numbered labels.
5. **End on something real**: a fact, a next step or a plain question. Delete a closing line that only sounds wise.

## Tells to remove
- "Not X. It's Y", "isn't about X, it's about Y", and lists of what it is not.
- Staged openers: "Here's the thing", "The truth is", "what most people miss", a question answered by the next line.
- A colon used as a drum roll. Three items because three sounds nice. A row of short punchy fragments.
- Endings like "highlighting", "underscoring", "showcasing". Puffed-up importance. "Experts agree".
- Sales and stock words: leverage, seamless, robust, transform, elevate, unlock, empower, cutting-edge, passionate, results-driven, delve, journey.
- Emoji headings, bold in the middle of sentences, bullets that should be a sentence.
- Every em dash and en dash. Use a comma, period, colon or brackets.

## Notes after the text (5 lines at most, all together)
Skip the list of what you changed unless something moved or was cut that they would miss. Use the space for what they could not see:
- A guess you made, marked as a guess.
- A promise or number a reader could challenge ("10 days from when?").
- Something risky to publish: a boss's or customer's private numbers, a claim they cannot prove, a legal or safety catch.

## Last check
Would the writer say "yes, that's me"? Is every fact still there and exact? Is the text longer than the notes? If any answer is no, fix it before sending.

## Source

First adapted from [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT License, Copyright (c) 2026 Peter Yang), then rewritten shorter.
