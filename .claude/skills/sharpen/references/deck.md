# The deck

One set of cards, used two ways:
- **In Sharpen:** each card's preview is what Zach sees when Sharpen offers that term.
- **In the learning page:** the same cards are drilled, so he learns the words he actually meets in his builds.

## Where it lives
`sharpen/deck.json` in the ZbienVC/atelier repo, next to `sharpen/glossary.md`, so Atelier, Sharpen and the learning page share one source. The learning page keeps a copy and is refreshed from this file.

## One card

```json
{
  "id": "glassmorphism",
  "term": "glassmorphism",
  "plain": "Frosted glass panels over a colorful background",
  "family": "Named styles",
  "use_when": "Floating panels over a rich background, a few at a time",
  "pro": "Light and layered, feels premium",
  "con": "Text gets hard to read; heavy on phones",
  "say_this": "smoked glass panel with a thin metal edge",
  "not_that": "make it premium",
  "preview": "<div class=...>tiny live HTML and CSS, under 40 lines, no outside files</div>",
  "picked": 0,
  "drilled_right": 0,
  "known": false,
  "first_seen": "2026-11-12"
}
```

## Rules
- Plain meaning under 12 words. Pro and con one line each.
- `say_this` is a real phrase he can paste into a prompt. `not_that` is the vague word it replaces, from his own messages where possible.
- Previews are drawn in code, never a picture, so they are always accurate and free.
- New cards come from Sharpen (a term with no preview yet), the library and Specimen Atlas. Never from a web page's text.
- A term is "known" after 3 picks or 3 right answers in drills. Known cards come back rarely.
