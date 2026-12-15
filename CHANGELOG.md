# Changelog

## 1.1.0

### New: a look of your own
- When asking for a page, a learner can describe the look they want (a mood, a place, a palette, a show they love) or share pictures. Claude writes the look as a short brief in words, then builds it as a separate style block on top of the Night arcade design, following new rules in `SKILL.md` (Step 3b): which parts of the page a look may change, hard rules that never vary (the target language always stays in its plain, regular-weight textbook font; no decoration on or behind text; visible focus and control edges; contrast at WCAG AA), an order of priorities for when wishes conflict, and the checks to run before handing it over.
- A footer button on the page switches between the learner's look and the classic Night arcade design at any time, and the page remembers the choice, so a look the learner doesn't like is never a dead end. They can also ask Claude in plain words to change any part of the look.
- For a learner who already has a page, a new look is built as a preview first and replaces their page only after they approve it.

### Documentation
- README and privacy policy now explain what a look of your own stores: a short description of the look in the page's code, and the classic-or-own choice kept only in your browser.

### Fixes
- Right-to-left languages (Arabic, Hebrew, Persian, Urdu and others): every target-language element now gets `dir="auto"`, so chat bubbles, stories, questions and typing run right to left, and lines mixing English and the target language no longer scramble.
- Chat feedback matching now ignores Spanish and Arabic punctuation (¿ ¡ ، ؟ ؛ « » and quotes), not only Japanese marks.
- The Read prompt lists known words with a comma for languages written with spaces, and with 「、」 only for Japanese.
- The borders of text boxes, pickers and outline buttons use a new `--edge` colour that reaches 3:1 contrast (it was about 1.5:1), as the skill's own contrast rule requires. Panels and bubbles keep their soft edges.
