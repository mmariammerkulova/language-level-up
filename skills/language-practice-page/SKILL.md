---
name: "language-practice-page"
description: "Build a personal language-practice page (chat buddy, flashcards, verb drills, reading, mistakes by theme) matched to a learner's textbook, level and notes."
---

# Language practice page

Builds one hosted page with five tabs, tuned to where the learner really is:
1. **Chat** – a mascot buddy who asks the learner's name, talks at their level with a small stretch (about 3% above it, mostly new vocabulary made clear by context; an "I'm on Lesson N now" button moves them up a unit in one tap, and the buddy immediately starts practising that unit's new grammar), always ends with a question, shows a translation into their native language, gives per-message feedback in their native language, and writes an end-of-chat recap (mistakes, fixes, patterns, sentences to practise). Recaps are saved and fed into the next chat.
2. **Flashcards** – level vocabulary, words from their notes and words they add ("Add words" makes cards with Claude), shuffled into random order (never grouped by lesson). Spaced repetition (Leitner boxes) decides what is due.
3. **Verb drills** – any verb from their list with any form their book has reached, picked at random (no immediate repeats), with a lesson stepper so new forms unlock as they progress through the book.
4. **Read** – comprehensible input: short stories from the culture of the language's country (history told accurately, true anecdotes, urban legends and folk tales told as legends), written by Claude with the grammar the learner knows and about 3% new vocabulary (roughly one new word in 30, each made clear by the story). Every word is tappable for its meaning (and can be added to flashcards), translations are a toggle, the story can be read aloud, and three easy comprehension questions open on tap. No corrections here: the point is a lot of easy reading.
5. **Mistakes** – counts of their chat mistakes by theme (word choice, particle / preposition, conjugation, negative form, politeness / register, spelling / script, word order / structure, other), with how many came from the last chat; tap a theme to see every example with its fix.

## Step 1 – Ask (one message, all at once)
1. What language are you learning?
2. What is your native language (the one you want translations and feedback in)? Use only that one unless they ask for a second — a language picker appears only when there are two or more.
3. What textbook are you using, and which chapter/lesson are you on? If no book: what level are you (e.g. CEFR A2, the level of the language's own exam, "two years of evening classes")?
4. Please share your notes (file, doc, photos, or paste) — lesson notes, teacher corrections, homework.
Optional: a buddy animal (tanuki, cat, bear, fox, panda, owl) and a name for the buddy.
Optional: a look of their own. Describe a mood, a place, a palette or a show you love, or share pictures; otherwise the page uses the Night arcade design. They can switch back to Night arcade at any time, and ask for changes in plain words.

If they skip notes, build from the book/level alone and say the feedback will sharpen as they chat.

## Step 2 – Analyse where they are
Read every note file in full. Work out and write down (for the config):
- **book units**: every chapter of their book with a short title and its main grammar (`{n, t, g}`), in order. If no book, make level steps instead (CEFR, or the language's own exam framework) and set `book.name` to the level framework.
- **current unit**: from what they said, cross-checked against the latest material in their notes.
- **extra grammar** their teacher already introduced ahead of the book.
- **profile**: level, how long they've studied, teacher corrections (quote them as wrong → right), recurring slips, what they find hard, and everyday topics they mention. Facts only from what they gave you. Never write "don't use grammar X" into the profile — the page already limits grammar to the units up to the current one, and a hard ban would block that grammar after they move on.
- **vocabulary**: 80–150 core words for their level so far (each tagged with the unit where it appears), plus every word from their notes tagged `"notes"`. All of it goes into one shuffled deck.
- **verbs and forms**: 25–40 common verbs from their level, and every conjugation form the book teaches, each tagged with the unit that introduces it (include 2–4 forms beyond the current unit so the drills show what unlocks next).

**Conjugation answers must be correct.** Generate verb forms with a script (rules + irregulars), not by hand, then spot-check irregulars by printing them. Each `forms[formId]` is an array of every accepted spelling (the form written in characters and in its phonetic script, with and without an optional pronoun, or any other spelling a textbook accepts). Leave out forms that make no sense for a verb. Write each form's `rule` in the learner's native language.

**Stretch rule.** Everything the page generates (chat replies and Read stories) aims about 3% above the learner's current level, and the stretch is mostly vocabulary: about 97 words in 100 are words they know, and about 3 are useful words a step above, made clear by context. Grammar stays within the units up to their current one. The template's prompts already say this; keep it if you edit them.

## Step 3 – Fill the config
```json
{
 "id": "short-unique-id",
 "appTitle": "<Buddy>'s Dojo / Café / Studio…",
 "tagline": "one line",
 "target": {"name":"<target language>","code":"<BCP-47 code, e.g. pt-PT>","furigana":false,"rules":"register and variety rules, e.g. which form of 'you' to use","inputHint":"placeholder in target language","drillHint":"what to type","readingHint":"what the reading field holds","kick":"a word or two for 'practice room' in the target language, shown in the pill above the title","font":"optional — only to override the automatic textbook font"},
 "native": {"name":"English","options":["English"]},
 "buddy": {"name":"…","species":"tanuki|cat|bear|fox|panda|owl","persona":"curious, warm, … (one sentence: a friend who wants to get to know them, not a comedian)","hello":"greeting in the target language at their level","thinking":"'…is thinking' in the target language"},
 "book": {"name":"…","unit":"Lesson|Chapter|Unit","current":8,"total":15,"units":[{"n":1,"t":"title","g":"grammar"}]},
 "extraGrammar": "…",
 "profile": "multi-line learner profile from Step 2",
 "vocab": [{"id":"v0","w":"word","r":"reading/pronunciation","m":"meaning in native language","lesson":3,"tag":"notes (optional)"}],
 "verbs": [{"word":"dictionary form","reading":"reading if the script needs one, else empty","meaning":"meaning in native language","group":"conjugation class","lesson":5,"forms":{"past_1sg":["every accepted spelling"]}}],
 "forms": [{"id":"past_1sg","label":"Past · I","lesson":8,"rule":"short rule in native language"}],
 "culture": {"country":"<main country of the language>","topics":"optional — only to override the default History / Anecdotes / Urban legends list: [{\"id\",\"label\",\"ask\"}]"},
 "themes": ["optional — only to override the default mistake themes"]
}
```
The stock palette is fixed (there is no accent setting); a learner who wants their own look gets it through Step 3b, never by editing the stock colours. **Fonts:** for languages written in characters or another non-Latin script, the page must always default to the plain, standard font that the most common study books for that language use: regular weight, even strokes, no stylized, rounded, handwritten, bold or high-contrast (brush or serif) fonts. The template does this by itself from `target.code`, choosing the matching plain Noto Sans family (for example Noto Sans JP, KR, SC/TC, Thai, Arabic or Devanagari); set `target.font` only if the code is unusual and the automatic choice is wrong. Set `furigana` true only when the page should show readings above characters (words in characters written with `{reading}` braces, shown as ruby; the template supports this for Japanese). For non-Latin scripts without it, put romanisation in `r`. Meanings and rules go in the learner's native language. Set `culture.country` to the main country of the target language (ask if it's ambiguous, e.g. Spanish: Spain or Mexico?). Leave out `themes` to use the default list; set it only when the language needs other categories (e.g. noun gender, cases, tones).

## Step 3b – Their own look (only when the learner asks for one)
The stock look is Night arcade (see Template). If the learner described a look in Step 1, or asks for one later ("make it feel like an evening garden", "Sailor Moon colours", pictures they like), write that look in words first, then translate the words into one extra style block. Words are read a little differently each time; that is accepted, as long as the variation stays where this step allows it. Night arcade itself is never edited: it stays underneath, so the learner can switch back to it at any time.

**1. Write the brief.** Nine short parts, each one to three full sentences, in this order. Put the finished brief as a comment at the top of the look block, so anyone changing the page later reads the intent before the code.
1. *Purpose and feeling*: what the page is, who uses it and when, and the feeling in at most three words.
2. *Hard rules*: the list in point 3 below, plus anything the learner has said must always hold (a font they need, no bold, a colour they cannot read).
3. *What stays*: what they want to keep from Night arcade or from their current page.
4. *The scene*: the world the page lives in (time of day, where the light comes from, materials, textures, weather), not the buttons.
5. *Colours by role*: page, panels, ink, muted text, the main button, the second button, success, the learner's own bubble. Shades may drift between builds; roles may not.
6. *Type and shape*: the character of English titles (one display face, for Latin text only), corner softness, edge style and depth.
7. *Decoration and motion*: how much ornament, where it may appear and where it is forbidden; motion stays slow and small.
8. *References with a reason*: for each reference, what to take from it and what to leave behind.
9. *Priorities and tolerance*: as in point 4, plus any learner-specific ones.

**2. Translate it, only through these knobs.** Replace `</style></head><body>` with `</style><style id="look" data-name="<two or three words naming the look>">` + the brief comment + the rules + `</style></head><body>`, and touch nothing else in the template, its markup or its script. Inside the look block you may set:
- any custom property from the template's `:root` blocks (colours, gradients, shadows and glows, `--focus`, `--edge`, `--display`, `--latin`, the sticker images `--stk1` / `--stk2`, decoration colours `--d1`–`--d5`, ribbon colours `--r1`–`--r3`, grain `--grain-o` / `--gt-o`), and `color-scheme` (a light look sets `color-scheme:light` and every colour token, because the stock ones are dark). Never set `--body`: the page chooses the target language's plain font from `target.code`;
- the orb colours `.sky .o1`–`.o4`, and the surfaces `.panel`, `nav`, `.tab`, `.btn` (with `.btn.acc` and `.btn.ghost`), `.bub`, `.cardbox`, `.form`, `h1`, `h2`, `select`, `textarea`, `input`;
- `display:none` on stock decoration it does not want (`.sky`, `.deco`, `.hd`, `.grain-top`, the panel stickers), which comes back when the learner switches to the classic look;
- small edge ornaments on `.panel::before` / `.panel::after`, sitting on the panel's outer edge, outside its text;
- new decoration as elements right after `<body>` that carry `aria-hidden="true"` and a `data-look` attribute (the page hides every `[data-look]` element in the classic look): a ground layer (`position:fixed; inset:0; z-index:0; pointer-events:none`) holding only the page's ground and decoration inside the side gutters, and/or a top ornament (`position:absolute; top:0; left:0; right:0; z-index:0; pointer-events:none`) that scrolls away with the header, with enough top padding on `.wrap` that the title starts below its lowest point at every width;
- one extra Google Fonts `<link>` for the display face.

The page shows a "Switch to the classic look" text button in the footer whenever `#look` exists. It turns the look block and every `[data-look]` element off and on, and remembers the choice in the learner's browser, so they can undo a look they don't like without asking anyone.

**3. Hard rules (the same in every build).**
- Every design rule listed under Step 4 still holds.
- The target language stays in its plain, regular-weight, even-stroke Noto Sans family: never bold, never the display face, never stroked, never given a glow, shadow or gradient.
- Pictures and decoration never sit on top of or directly behind any text, English included, at any width and any scroll position. Only the even ground colour or gradient may be behind text, and the only texture allowed above text is a film grain no stronger than the stock one (`--gt-o` at most .16).
- Keyboard focus (`--focus`) reaches 3:1 against everything it sits on; a pale accent is never the focus colour.
- Controls keep a visible edge whatever the brief says about outlines: `--edge` (the border of text boxes, pickers and outline buttons) and the edge of an unselected tab reach 3:1 against what surrounds them. "Hairlines" or "no outlines" in a brief apply to panels and bubbles only.
- Text direction is never styled: the page already gives right-to-left languages `dir="auto"`; do not mirror the layout.
- Contrast passes WCAG 2.1 AA in the look's theme: 4.5:1 for body text and small labels, 3:1 for large text and control edges.
- Layout, tab order, the mascot, every control, label and behaviour stay exactly as the template builds them.

**4. Priorities and tolerance.** When two instructions pull against each other, the earlier one wins: readability of the target language, then function, then contrast, then the feeling, then decoration. Allowed to vary between builds of the same brief: exact shades, the amount and placement of decoration, corner radii, shadow softness, the display face within the described character. Not allowed to vary: the hard rules, the colour roles and this order.

**5. Check, then hand it over.**
- Run the Step 4 alignment check with the look on, then press the footer button and check that the classic look comes back whole, with no leftover decoration.
- Recompute contrast with a script for every new colour pair, naming the easy-to-miss ones: `--focus` against the page and the panels, `--edge` against the field fill and the panel, the unselected tab against the nav bar.
- At 390px wide, scroll by about one screen and take a viewport (not full-page) screenshot: no decoration behind the title, the tabs or any panel text.
- Confirm which font actually drew the target-language text and the title (in Chrome, the DevTools protocol's `CSS.getPlatformFontsForNode`). If the check browser cannot reach Google Fonts, say so and confirm that the fallback that drew the text is a plain, regular-weight face.
- If the learner already has a page, build the look as a separate preview page first and change their real page only after they approve it; keep the version id of their page before any change, so a rollback is one step.
- If a hard rule fails and cannot be fixed inside the knobs above, ship Night arcade and say which part of the brief caused the trouble, rather than a half-made look.

## Step 4 – Build and publish
Read `references/template.md` from this skill's folder with a script and take the HTML between its opening ````html fence and its closing ```` fence (never retype it, and never copy it out of text shown to you), replace the text `/*CONFIG*/{}/*END*/` with the JSON (escape `</` as `<\/`), and write it to a file with a script so nothing is retyped by hand. Before publishing, check that the page's script has no syntax errors.

**Alignment check (required before publishing).** Render the page in a headless browser (whatever browser automation you already have) at 1280px and 390px wide, click each of the five tabs and take a full-page screenshot of each (10 screenshots); for the Read tab, mock `claude.use('sample')` to return a two-sentence story so the story, the word gloss and the questions are on screen. Look at every screenshot and fix anything that fails this list, then re-shoot until all pass:
- Buttons and inputs that sit in one row have the same height and share a centre line (Send next to the text box; − / + next to "Finished this one"; Check next to the drill input).
- Nothing is squished: there is clear space between every button and the field or button beside it (about 16px; never touching shadows), and between a text box and the button below it.
- Only primary actions are full buttons (Start chatting, Send, End & get recap, Again, Got it, Check, Finished this one, Make cards, the − / + stepper). Secondary actions (Translations, Voice, Translate, Listen, New chat, Remove, Why?) render as plain underlined text buttons. To check the chat's row of text buttons, inject one sample buddy message and one learner message into the log before screenshotting, since the real chat needs Claude.
- Labels line up with their controls ("Deck" with its picker, "Feedback in" with its picker).
- Nothing hidden is showing: the language picker appears only with 2+ native languages; Voice, New chat, Listen and Speak appear only when available. A CSS `display` rule must never override the `hidden` attribute.
- No empty strips or holes: no padded bar with only hidden buttons, no empty result box or empty note leaving a gap, no unexplained gap between sections in a panel.
- Spacing is even: one gap between controls in a row (about 10px), headings sit the same distance above their content in every panel, lists are not indented with stray bullets.
- At 390px: the five tabs sit in the fixed bottom tab bar (short labels "Cards" and "Drills" there) and it never covers the last controls of a panel, the mascot portal sits beside the title, placeholders are not cut off (keep `drillHint` and `inputHint` short), nothing scrolls sideways. The floating stickers stay behind the panels and never sit on top of text or controls.
- Colour contrast (WCAG 2.1 AA) on the dark page (the page is always dark, so the light and dark screenshots should look the same; if they don't, something overrides `color-scheme`): body text and small labels at least 4.5:1 against what is behind them, large text (the title, 24px+) and control outlines at least 3:1. Text on the gradient fills is dark ink (`--acc-ink` on pink/peach, `--acc2-ink` on cyan/lilac), never white; the learner's own chat bubble is white on blue/violet. If you change any colour, compute the ratios with a script before publishing; the stock palette measures ink 15:1 and muted 8.6:1 on the panel, ink on pink 8.1:1, on peach 9.1:1, on cyan 12.5:1, on lilac 8.4:1, white on the learner bubble 4.8:1 at its lightest, the title 17.7:1. The edges of text boxes, pickers and outline buttons (`--edge`) measure 3.7:1 against the field and 4.0:1 against the panel.
Also click through a few flashcards and drills to confirm the order is random.

Publish it as a hosted artifact (page) and give it these capabilities: `sample` (the chat, recaps, Read stories, "add words", "why?" and sorting older mistakes into themes use Claude), `db` with owner-only rules (`{"rules":[{"path":"","read":"admin","write":"admin"}]}`) for saved name, lesson, card boxes, drill stats and recaps, `tts` (listen buttons), `dictation` (speak button). If capabilities aren't available where you are, still publish: flashcards and drills keep working and save progress in the browser; tell the learner the chat needs the page opened in Claude.

Design rules baked into the template — keep them if you edit: controls in a row share one height and centre line with generous space between them, secondary actions are underlined text rather than full buttons, the `hidden` attribute always wins over CSS display rules, empty bars and notes collapse instead of leaving gaps; the target language always renders in a plain, standard, regular-weight, even-stroke font — the font the most common study books for that language use, as the matching plain Noto Sans family (never rounded or stylized fonts, never bold, never high-contrast brush or serif fonts) — and every element holding it carries the target `lang` attribute, including ones drawn later by script, so the browser never swaps in a font for another language (e.g. Chinese glyph shapes for characters in a Japanese text); the verb drill never gives the answer away: no list of forms on the tab, the form is named without its ending ("Past · I", not "Past · I (-ed)"), the ending and rule sit behind a Tip button, and the accuracy list and next-form note drop the endings too; per-message chat feedback comments only on the learner's newest message and never repeats a fix already given in that chat (the prompt says so and the page filters it); the back of a flashcard shows only the word, reading, meaning and example — no source or lesson label; text on the gradient fills is always dark ink (`--acc-ink`, `--acc2-ink`), never white, so it passes WCAG AA contrast; the decorative layers (sky, stickers, grain) are `aria-hidden`, ignore the pointer and stop moving under `prefers-reduced-motion`; on phones the tab bar is fixed to the bottom and the page keeps enough bottom padding that it never covers content; the word meaning in Read has a close button and Escape closes it; the buddy is curious rather than jokey: every reply reacts to one detail of the learner's newest message, may share one small thing about itself on that detail, and asks one follow-up question about the same detail (the friend-making playbook in the chat prompt), which keeps it from jumping between unrelated topics; it greets the learner only when a chat opens, never again mid-chat; in languages written with spaces, story words are joined with spaces by the page (segments never carry their own spaces); right-to-left languages (Arabic, Hebrew, Persian, Urdu and others) get `dir="auto"` on every target-language element, so their sentences, punctuation and typing run right to left while the layout stays as it is; text boxes, pickers and outline buttons use `--edge`, which reaches 3:1 against the field and the panel; the chat never auto-sends while the learner is dictating or pausing; feedback stays out of the buddy's lines; flashcards and drills are always random, never in lesson order.

## Step 5 – Hand over
One short message: where to open the page, where you placed them (book + unit), the 3–5 weak spots you found in their notes, that the Read tab makes stories from the country's history, anecdotes and urban legends at their level, that the Mistakes tab tallies their chat mistakes by theme, and that "Finished this one" moves them to the next unit and unlocks new drill forms. If they asked for their own look, also say that the footer button switches between their look and the classic Night arcade design, and that they can ask you in plain words to change any part of the look (for example "calmer buttons" or "less decoration"): you change the brief and rebuild, following Step 3b. Each page stores one learner's progress, so to share, people run this skill to build their own.

## Template
The page template is the HTML inside the ````html fence of `references/template.md` in this skill's folder (it is kept in a Markdown file so the plugin directory accepts it). It is the "night arcade" design: a dark room of glowing, floating stickers (hanging stars, sparkles, orbs, light ribbons, film grain), a mascot in a rainbow portal ring beside a large Fredoka title, a pill-shaped tab bar that becomes a fixed bottom tab bar on phones, frosted glass panels with sticker accents, pink-to-peach and cyan-to-lilac gradient buttons, and a quiet footer naming the book and unit. It is always dark: it sets `color-scheme: dark` and ignores the viewer's light or dark setting. A learner's own look (Step 3b) is a separate `<style id="look">` block on top of it, and the footer button switches between the two.
