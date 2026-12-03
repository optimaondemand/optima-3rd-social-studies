# G3 Social Studies VR kit (`tools/vr/`): one weekly VR page, with Lesson B of the week

Theme: Build the Diorama (VR, curator's ribbon) / Collections Day (no headset, Museum stamp). Skill: g3-ss-vr-activity.
Pattern A = build with 4-6 model kinds, ONE photo. Pattern B = scout a place map, ONE video (30 s or less, 2 spoken sentences).
The VR path always turns in ONE thing.

```
python3 check_vr.py weeks/WW/week.json                        # rules (0 FAIL)
python3 build_vr.py weeks/WW/week.json out/G3-SS-Week-WW-VR-mockup.html
python3 check_vr.py weeks/WW/week.json out/G3-SS-Week-WW-VR-mockup.html   # + reading load per path
node playtest_vr.js out/G3-SS-Week-WW-VR-mockup.html 1150 out/pt
node playtest_vr.js out/G3-SS-Week-WW-VR-mockup.html 420 out/pt
python3 build_vr.py weeks/WW/week.json ../../vr-WW.html --repo   # live page (assets referenced)
```
- `engine/` (museum-base.css, vr.css, vr.js, optima-logo.png): no week words. Repo copies go to `assets/sparkle/vr/`.
- `weeks/WW/`: week.json, credits.json, img/<key>.jpg (<=1280 px, q~62), audio/opti-<clip>.mp3 (brief, step1-5, extra, collections; no done/badge clip). Repo copies go to `assets/sparkle/vr-WW/`.
- Opti = `images/opti-owl.png` (repo root). Help drawer images: `images/vr-canvas-help-*.jpg` (copy once from optima-4th-science/images).
- `vr-assets.csv` + `vr-context.md`: copied 9 Nov 2026 from optima-3rd-ela/Planning docs. Map and model names are checked against the CSV.
- Collections Day games (engine/vr.js `GAMES`, all DATA in `studio.game`; check_vr validates each type):
  timeline (17), match (18), sort (19), order (20), odd (21), clue (22), regionmap (23), trade (24), checks (25), route (26),
  dilemma (27), fill (28), memory (29), calendar (30), reveal (31), panel (32), wheel (33). Each game gives rows() for the PDF and auto() for playtest.
  Cards and models can use `icon` (emoji) instead of `img`. credits.json entries can be `{"line": "..."}` (credit text copied from the lesson).
- Weekly loop: write weeks/WW/week.json (+ img, credits) → check_vr → `python3 tools/vr/file_week.py WW` (copies new one-take clips from
  Downloads as g3ss-vrWW-opti-<clip>.mp3, reuses any clip whose words match an earlier week, rebuilds every vr-W.html, copies assets,
  appends clip-log rows). Q4: `file_week.py WW --q4` (reuse only; brief/step3/extra stay pending, the page shows text).
- Shared Opti lines (recorded once, reused word for word): step1 A/B, step2, step4 A/B, step5 A/B, collections. Each week records only brief, step3, extra (~300 credits of 650).
- Playtest a repo build over http: serve the repo root, then `node playtest_vr.js http://localhost:PORT/vr-WW.html 420 out/pt`.
- Commit with explicit paths (`git commit -- <paths>`): another session may have files staged in this repo.
- Pilot: week 17 (3.06.06, Scout the Longhouse). Weeks 18-33 built in the 24 Nov 2026 sweep (see the project doc claude/g3-ss-vr-sweep.md). Science kit untouched.

## v2 (weeks 18 to 33) · built 3 Dec 2026 · "Builds are models" + real no-headset work
Week 17 (the pilot) stays on v1 (above). Weeks 18 to 33 have `"kit": 2` in week.json and use their own engine files, so `vr-17.html` keeps working.

```
python3 build_vr2.py weeks/WW/week.json out/G3-SS-Week-WW-VR.html        # preview, everything inline
python3 check_vr2.py weeks/WW/week.json out/G3-SS-Week-WW-VR.html        # must print 0 FAIL
python3 build_vr2.py weeks/WW/week.json ../../vr-WW.html --repo            # live page
python3 -m http.server 8765 --bind 127.0.0.1                               # from the repo root; the playtest needs http (clipboard)
node playtest_vr2.js http://127.0.0.1:8765/vr-WW.html 1150 out/pt          # also 420 and 375 (needs playwright)
```
- `engine/vr2.js`, `engine/vr2.css` → repo copies `assets/sparkle/vr/vr2.js`, `assets/sparkle/vr/vr2.css` (load after museum-base.css and vr.css).
  `file_week.py` builds v2 weeks with build_vr2.py and copies both engines.
- **Builds are models, not labels** (Porter, 3 Dec 2026). Every VR path is a build that shows the lesson's idea: 3 to 8 kinds of models,
  24 pieces at most (warn above 20), and text pieces (letters, numerals, signs, whiteboards, the virtue books used for their word) 3 at most.
  Maps, globes, monuments, newspapers and other real objects with text on them do not count as text. Every model has a `why`
  (what it stands for in the model). Pattern A = build, ONE photo. Pattern B = build in a place map, ONE video (30 s or less) explaining it
  with 2 sentences. The "Done when" line names the model count.
- **Collections Day v2** (no headset, about 15 minutes): the week's game, then the **Museum Check** (3 questions, 4 choices each, wrong
  choices are real Grade 3 mistakes, a miss comes back in one Recheck round, choices reshuffle), then notes (6 words), 2 sentences
  (6 words each, capital + end mark), evidence (8 words), reflection (12 words). **Copy my page** stays locked until all 6 parts are done;
  students paste it into the Canvas assignment (Start Assignment → Text Entry → Submit Assignment). If the clipboard is blocked, the page
  selects the text and says "Press Ctrl+C (Cmd+C on a Mac)". No PDF in v2.
- Every Museum Check question has `src`: a line copied from the Lesson A or B page. The checker fails if that line is not on the page.
- check_vr2.py also fails: a game or check string that reuses a unit quiz (`assessments/g3-uUU-quiz.json`) or lesson Self-Check question;
  a match/memory/sort/route/clue/timeline/calendar card that gives its answer away with the same word, date or month; fewer than 4 choices
  in single-answer games; the same game type or build as last week; reading load over 600 words per path; an average sentence over 12 words,
  any sentence over 18, or a paragraph over 3 sentences; British spelling; common idioms.
- Week 29 moved from the Supreme Court map to Deserted Isles (Florida symbols garden by a palm tree), canvasName "3.10.04 VR · Florida Symbols Diorama".
- Audio: lines whose words changed lost their old clip (it would have played the old words). They show as text until recorded.
