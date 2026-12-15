# Changelog

## 1.1.0

### The page is now described in words, not shipped as code
- The skill no longer includes a page template. `SKILL.md` describes the whole page in words (its layout, every tab's behaviour, what each request to Claude must contain, the saving, the language and font rules, the mascot and the accessibility rules), and Claude writes a fresh page from that description for each learner. Small differences between builds are expected; the rules the skill marks as fixed are the same every time, and the checks before publishing confirm them.
- The Night arcade design is now written as a nine-part design brief (purpose, hard rules, what stays, scene, colours by role, type and shape, decoration, references, priorities), the same format a learner's own look uses.

### New: a look of your own
- When asking for a page, a learner can describe the look they want (a mood, a place, a palette, a show they love) or share pictures. Claude writes the look as a brief in words and builds it on top of Night arcade, under hard rules that never vary: the target language always stays in its plain, regular-weight textbook font; no decoration on or behind text; visible focus and control edges; WCAG AA contrast.
- A footer button switches between the learner's look and the classic Night arcade design at any time, and the page remembers the choice, so a look the learner doesn't like is never a dead end. They can also ask Claude in plain words to change any part of it.
- For a learner who already has a page, a new look is built as a preview first and replaces their page only after they approve it.

### Fixes now written into the rules
- Right-to-left languages (Arabic, Hebrew, Persian, Urdu and others) get automatic text direction on every target-language element, so sentences, punctuation and typing run right to left.
- Chat feedback matching ignores the punctuation of any script, not only Japanese marks.
- Story words are spaced in every language written with spaces, and only there.
- The edges of text boxes, pickers and outline buttons, and keyboard focus, must reach 3:1 contrast.
- Accents that change the meaning are never optional in drill answers.

### Documentation
- README and privacy policy explain what a look of your own stores: a short description of the look in the page, and the classic-or-own choice kept only in the learner's browser.
