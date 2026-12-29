# Learning Lab

Daily practice lessons (math, reading, writing, Cantonese, and spelling). Each file is self-contained HTML with no external dependencies.

## Adding a new day
1. Create `lessons/YYYY-MM-DD/` containing `math.html`, `reading.html`, `writing.html` (and `cantonese.html` when included).
   Back links inside each lesson point to `../../index.html`.
2. In `index.html`, remove the `latest` class and the `NEWEST` badge from the previous top `<section>`,
   then insert a new `<section class="day latest" id="dYYYY-MM-DD">` block directly below the
   `<!-- LESSONS-START -->` comment (newest first).
3. In that same day's `<div class="links">`, right after the Cantonese card, add a **Spelling** card linking to
   https://cyberbeast23.github.io/ace-spelling/ and listing that day's 5 spelling words (see below).
4. Commit and push to `main`; GitHub Pages redeploys automatically.

## Spelling card (required for every day)
Each day's entry on `index.html` must include a **Spelling** card right alongside Math, Reading, Writing, and Cantonese,
linking to https://cyberbeast23.github.io/ace-spelling/ and listing that day's 5 spelling words.
Use the same teal card as the 2026-12-28 entry:

```html
<a class="spell" href="https://cyberbeast23.github.io/ace-spelling/" style="border-color:#0f766e;background:#f0fdfa"><strong>📝 Spelling</strong><span>Practise with Look, Say, Cover, Write, Check! Today's words: word1, word2, word3, word4, word5</span></a>
```

Daily spelling is now **5 new Grade 5 words a day** (updated 2026-12-28 from 10).
Use Canadian spelling and check previous words so none repeat. The 2026-12-28 card lists the 10 words already assigned that day.

## Math solutions after 2 wrong attempts (required for every math page)
If Ace gets a math question wrong 2 times, that question's step-by-step solution must appear automatically
(requested by Kevin, 2026-12-18). On the 1st wrong attempt, keep the solution hidden and show the normal
encouragement feedback. On the 2nd wrong attempt (`st.tries >= 2` in `checkOne(i)`), set
`document.getElementById("sol"+i).style.display = "block"` and hide the redundant "Show solution" button.
Keep autosave and all questions/answers intact.

## Math hint counter (required for every math page)
Show the total number of hints used across all questions in **both** the score bar and the final summary
(requested by Kevin, 2026-12-18), e.g. "Score: 0 / 15 · Hints used: 0" in the score bar, and "Hints used: X" in the final summary.
Each newly revealed hint counts once; clicking Hint again after all hints for a question are already shown must not increase the count.

## No solution on a correct math answer (required for every math page)
When Ace gets a math question right, do not show the solution (requested by Kevin, 2026-12-18).
A correct answer on try 1, or on try 2 after 1 miss, must keep the solution box (the "#sol" + i element) hidden and keep the "Show solution" button hidden.
The solution still appears automatically after 2 wrong attempts.

## Autosave (required for every lesson page)
`assets/autosave.js` saves every text/number/textarea input, select, radio and checkbox to `localStorage`
(keyed by page path + field id/name/DOM index), restores answers on load, and shows a small "✓ Saved" badge.
Reset/"Start over" buttons must confirm before wiping; confirmed resets also clear the saved answers.
**Every new lesson page must include, as the last line before `</body>` (after the page's own scripts):**
```html
<script src="../../assets/autosave.js"></script>
```
Add `data-no-autosave` to any field that should not be saved.

## Cantonese pronunciation audio
Shared clips live in `audio/cantonese/` (Hong Kong TTS: `zh-HK-HiuMaanNeural`).

### Adding audio for a new day
1. Drop each new word’s mp3 into `audio/cantonese/` using a stable name, e.g. `17-ngo5-I.mp3`.
   Reuse the same filename forever so old lesson pages keep working.
2. Optionally rebuild `ALL-words.mp3` (English then Cantonese for every clip) and replace the file in that folder.
3. In that day’s `cantonese.html`:
   - Add `audio:"17-ngo5-I.mp3"` on each `WORDS` entry.
   - Keep the shared script tag: `<script src="../../audio/cantonese/player.js"></script>`
   - After `buildCards()`, call `AceCantoneseAudio.wireLesson({playAllBtn:"#playAll",stopBtn:"#stopAudio"});`
   - Give each vocab card `data-audio` + a `.practice` div (see existing Sept 29 / Sept 30 pages).
4. Each word gets **Hear model**, **Record** (~3s, mic stays on-device), then **Play my try** / **Play model** to compare.
   Recordings are in-memory only for that page visit — nothing is uploaded.
5. Kid-friendly tap targets are already in `player.js` + the page CSS. On phones, Ace (or Dad) must allow the microphone when the browser asks.

### Example live URLs
- Lesson: https://cyberbeast23.github.io/ace-lessons/lessons/2026-09-29/cantonese.html
- Clip: https://cyberbeast23.github.io/ace-lessons/audio/cantonese/01-nei5-hou2-hello.mp3
