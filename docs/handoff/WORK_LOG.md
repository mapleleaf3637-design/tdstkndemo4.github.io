# Work log

Newest at the bottom. Each entry: who, date, request, what changed, files,
how it was tested, status. **Append a new entry for every step you do.**

---

## Steps 1–7 — earlier commits (before 2026-11-24, mostly ChatGPT)

Built from the commit history (`git log`):

1. `ab8b7e3` Initial commit.
2. `9d18643` Mobile SPARK Prologue with corrected researcher artwork.
3. `799fc74` Fixed detached Vietnamese tone marks in the Prologue
   (text is `normalize("NFC")`-ed and typed by grapheme).
4. `dd22945` Prologue connected to three playable Tây Nguyên chapters.
5. `9806ff6` Short Vietnamese captions for documentary photos.
6. `dfac00f` Festival dialogue navigation fix; rank milestones and photos.
7. `e8a6d91` Each dialogue line shown immediately (no interstitial prompt).

## Step 8 — ChatGPT, 2026-11-24 — commit `541da34`

Request: restore the typewriter effect; add photos of Asian elephants in
Tây Nguyên for Chapter 1; make the rank panel (Băk sai / Gru / Gru toih /
Vua Voi) compact while keeping its new text; build the full Epilogue
(E0–E7) from the "THE LAST MESSAGE" brief and the asset ZIP.

Changed:
- Typewriter restored in `js/main.js` (`text()` / `finishTyping()`).
- Chapter 1 photos `assets/field/vn_04–vn_07.webp` (Bản Đôn, Đắk Lắk,
  Yok Đôn, Hồ Lắk; CC licences) mapped in `js/field/media.js`,
  credits in `assets/field/CREDITS.txt`.
- Rank panel `.rank-sheet` in `css/field.css`, images `assets/field/rank-*.webp`.
- Epilogue: `js/epilogue/{story,player,view,assets}.js`, `css/epilogue.css`,
  assets in `assets/epilogue/…` (WebP), `assets/epilogue/CREDITS.md`.

Status: deployed and live.

## Step 9 — Claude, 2026-11-24 — commit `038aad0`

Request: continue where ChatGPT left off and finish the tasks above.

Checked on the live site at 844×390, 740×360, 1366×768 and portrait: typing,
left/right taps, Skip checkpoints, both comparisons with retry, three equal
choices, Back from E4 restores the choice, reflection line, transmission
0→100 %, ending buttons, rotate screen, no console errors. Rank panel and
Chapter 1 photos were already done.

Fixed:
- Tapping a Then & Now / final-message card replayed the panel fade, so the
  panel flashed blank. `js/epilogue/player.js` adds class `ep-steady` when the
  same interactive sheet re-renders; `css/epilogue.css` disables the
  animation for it.
- Final-message choice: selected card gets a gold/sage glow; the other two
  dim to 72 % opacity (not marked wrong). `css/epilogue.css`.
- `index.html`: `epilogue.css?v=spark2`.

Status: committed; pushed together with step 10 by the user via GitHub Desktop.

## Step 10 — Claude, 2026-11-24 — (commit after `038aad0`)

Request (user, from a phone screenshot): (a) phone full-screen option that
hides the browser bar; (b) the Chapter 2 storehouse search could not be
replayed once finished, and the Chapter 3 booths remembered past plays —
after leaving the browser and starting again, no history should remain;
(c) leave handoff instructions for ChatGPT.

Changed:
- **New `js/fullscreen.js`**: toolbar button `#fullscreen` (⛶ icon) and a
  button on the rotate screen `#rotate-fullscreen`. Uses
  `requestFullscreen({navigationUI:"hide"})`, then
  `screen.orientation.lock("landscape")` when allowed. If fullscreen is
  refused, unsupported (iPhone Safari) or never resolves within 1.5 s
  (some in-app browsers), it opens a help dialog explaining "Thêm vào MH
  chính" (Add to Home Screen). Hidden when already running as a home-screen app.
- **New `manifest.webmanifest`** + icons `assets/shared/icon-192.png`,
  `icon-512.png` (from `ui_02.png`), and apple/mobile meta tags in
  `index.html`, so the home-screen shortcut opens full screen, landscape.
- **New `js/storage.js`**: progress uses `sessionStorage` instead of
  `localStorage`; `resetProgress()` clears it; on load it deletes any old
  `localStorage` progress (`tdstkndemo4:field:*`, `tdstkndemo4:epilogue:*`).
  The sound preference stays in `localStorage`.
- `js/field/state.js`, `js/epilogue/player.js`: read/write via `storage.js`.
- `js/main.js`: opening the Prologue calls `resetProgress()` and
  `field.s = freshState()` — a new playthrough starts with no history.
  Wires `setupFullscreen()`.
- `js/field/game.js` `act("open-store")`: always `found = 0; mode = "find"`,
  so the storehouse search replays even if it was finished before.
- `css/game.css`: fullscreen button styles. `index.html`:
  `game.css?v=spark3`, `main.js?v=spark3`.
- `README.md`: progress/fullscreen notes and link to this folder.

Tested locally at 844×390 and 375×812:
- Fullscreen button visible; in the test browser fullscreen is blocked, so
  the help dialog appears (correct fallback). Real-phone fullscreen still
  needs a check on Android Chrome (see NEXT_STEPS).
- Old `localStorage` save removed on load; opening the Prologue clears
  session progress; direct `#/chapter-3` with no progress goes to Chapter 1 (0/6).
- Reloading inside Chapter 2 keeps the session progress (3/6).
- Storehouse with both objects already found reopens the search with all
  six objects.
- No console errors.

Status: pushed by the user (commit `f616db3`).

## Step 11 — Claude, 2026-11-24 — (commit after `f616db3`)

Request (user, phone screenshots + a visual-novel reference image):
(a) no fullscreen button visible on the phone; (b) the speech-box texture
overlaps the speaker name/text on phones — remove it; (c) characters hang
off the side of the screen (phone and PC). Put every character in the middle,
big, with part of the body under the text box; when another visual or
character appears, slide them left/right smoothly while staying big.

Findings: (a) GitHub Pages had not yet published `f616db3` when the user
looked (the live page still served `main.js?v=spark`); nothing wrong in code.

Changed:
- `css/game.css`: `.dialogue-surface` is now a plain paper gradient (no
  `ui_08.webp`).
- **New `js/actor.js`** + `setupActors(stage, art)` in `js/main.js`: one
  persistent `#actors` layer (behind scene content and the dialogue box,
  clipped at the box's bottom edge). It mirrors the character `<img>` each
  renderer outputs, hides the original via CSS, and positions a big sprite
  (`height: 118cqh; top: 12cqh`) at centre / 21 % / 79 % with a 0.7 s
  `left` transition; sprite changes cross-fade. Side rules: alone → centre;
  any `COMPANIONS` visual present → left; chapter-title openings
  (`.opening-person`) → right; `data-side` on the img overrides.
  Uses a MutationObserver + microtask (no requestAnimationFrame, so it also
  works in throttled/background tabs).
- `css/field.css`, `css/epilogue.css`: `#stage[data-actor="left"]` rules
  move the photo, rank panel, animals, Epilogue title/map/terminal/saved
  panel to the right half. "Về sân hội" moved to the centre of the top bar.
- `index.html`: all assets `?v=spark4`.

Tested locally (844×390 and 1366×768): Prologue P1 centred, P2/P3 slide
left beside hologram/signal, back-navigation returns to centre; Chapter 1
opening on the right of the title, Đăm Săn big on the left beside the
elephant; Chapter 3 stall owner left of the rank panel; Epilogue E0 and E6
left of their panels; no console errors.

Status: pushed (`fa3b259`) and live.

## Step 12 — Claude + user, 2026-11-24 — deployment fix

Problem: after pushing steps 10–11 the live site still showed the old
version on phone and PC. Cause: GitHub Pages was publishing from the
`gh-pages` branch (stuck at `541da34`, created by ChatGPT), not `main`, so
pushes to `main` never triggered a Pages build.

Fix (user, in GitHub Settings → Pages): Branch `main`, folder `/ (root)`,
Save. Pages then built `fa3b259`; verified live: `main.js?v=spark4`,
⛶ button present, researcher big and centred on Prologue P1, plain box.

Status: done. `gh-pages` branch is stale and can be deleted later.

## Step 13 — Claude, 2026-11-24 — documentary photo viewer on phones

Request (user, phone screenshot, Vietnamese): "phần ảnh tư liệu trên điện
thoại đang bị lỗi" — in Chapter 1 the photo viewer showed the photo pasted
over the notebook-frame drawing (`ui_09.webp`), the title was huge and the
dialog was taller than the screen (page buttons cut off).

Changed `css/field.css` (`#modal[data-kind="field-photo"]` block):
- Removed the `ui_09` frame background; the photo has a simple paper border.
- Landscape layout as a grid: photo on the left, caption / credit / page
  buttons (‹ 1/2 ›) on the right; smaller title. Fits a 780×360 phone screen
  without scrolling. Below 600 px wide it stacks vertically.
- `index.html`: `field.css?v=spark5`.

Tested: 780×360 (single photo and the 2-photo "Nài voi M’nông" gallery,
next button works, no scrolling) and 1366×768.
## Step 14 — Claude, 2026-11-24 — "Chơi lại từ đầu" on the Epilogue ending

Request (user): on the final Epilogue screen, replace "Trở lại trò chơi"
with a button that restarts the whole game from the Prologue.

Changed:
- `js/epilogue/view.js`: ending screen and the "Thông điệp đã được lưu giữ"
  screen now show `button("restart", "Chơi lại từ đầu")` instead of
  "Trở lại trò chơi". (The 0–5/6 gate screen keeps "Tiếp tục trò chơi".)
- `js/epilogue/player.js` `act("restart")`: `location.hash = "#/prologue"`;
  entering the Prologue already wipes all session progress (step 10).
- Cache busting: `main.js` imports `./epilogue/player.js?v=spark6`,
  `player.js` imports `./view.js?v=spark6`, `index.html` `main.js?v=spark6`.

Tested: ending shows "Chơi lại Epilogue | Chơi lại từ đầu | Kết thúc";
the restart button lands on Prologue 01/09 with field and Epilogue session
keys removed.
## Step 15 — Claude, 2026-11-27 — team feedback document (Feedback.docx)

Source: `Game\Feedback.docx` (18 items with screenshots), outside the repo.

Dialogue / content
- Prologue `js/scenes.js`: P0-1 "Tại một vũ trụ song song, có một hành tinh
  mang tên SPARK."; P0-2 "Thời điểm hiện tại là năm 2060. Tại hành tinh
  này, …"; P1-1 "Bạn là một nhà sinh vật học làm việc tại SPARK, …".
- Fact check P4 (sources: nhandan.vn "Trưng bày voi ở Tây Nguyên",
  baoquocte.vn "Nghe con trai vua voi kể chuyện"): "Voi ở Tây Nguyên" is a
  themed exhibition opened in 2017 (not a permanent "khu trưng bày");
  most objects are the tools of Y Prông Êban "Ama Kông" (1910–2012), given
  by his son Khăm Phết Lào from 2014. P4-4 / P4-5 and the photo captions in
  `js/visuals.js` were rewritten accordingly.
- PR-PH01 now uses the team's photo of the exhibition pano
  (`assets/photos/pr_ph01_voi_tay_nguyen_pano.jpg`, `js/assets.js`).
- Chapter 1 herd line: "Thì ra những con voi thường sống và di chuyển theo
  bầy đàn." Photo NOT replaced: no freely licensed photo of a moving wild
  herd in Tây Nguyên was found (Wikimedia Commons, iNaturalist checked; the
  wild-herd records are in Cát Tiên, Đồng Nai, or show dung/tracks). Keep
  `vn_04` until the team supplies its own photo.
- Chapter 2 farewell: new elder line + researcher reply "Dạ vâng ạ, cháu cảm
  ơn ông ạ. Cháu đi ngay đây ạ."
- Rope booth intro: added "Đây là một trò chơi mô phỏng…"; replaced the
  "Ngày trước…" and "Vua voi…" lines; "Bạn có sáu vòng…". The rank table now
  shows on intro indices 2–4 (`js/field/game.js`).
- Quiz booth: new first line "Chào bạn! Bạn có muốn trải nghiệm…".
- Shop customers speak with "Tôi" (requests and thanks).

Gameplay / UI
- Rope game: `ROPE_THROWS = 6` exported from `js/field/games.js` and used
  everywhere (stats, last-throw hint, finish, results); 20-point lane now
  has 2 targets.
- Speaker name colours: `speakerKey()` in `js/main.js` sets
  `#speaker[data-who]`; colours in `css/game.css` (narrator green,
  researcher terracotta, Đăm Săn blue, già làng purple, chủ sạp teal,
  hệ thống gold, sổ tay olive, khách rose). Same colours on the shop and
  storehouse labels (`css/field.css`).
- "BẮT ĐẦU HÀNH TRÌNH": larger pill button (≥52 px), pulsing glow, arrow
  inside and a bouncing ▼ pointer (`js/visuals.js`, `css/game.css`).
- Storehouse objects: larger (22 % × 54 %) on a cream halo, stronger shadow.
- Souvenir designs: full-width row, floating A/B/C badge, pictures ~2× on
  phones.
- `js/actor.js`: fixed a race where fast tapping could leave an old sprite
  on screen (only the newest sprite may appear; `clearExcept`).
- Cache: every versioned import and `index.html` now use `?v=spark7`;
  `scenes.js`, `visuals.js`, `actor.js` and root `assets.js` imports are
  versioned too. Keep all importers of a module on the same query string.

Tested at 780×360 and 1366×768: all Prologue lines and colours, mission
button, Ama Kông lines, storehouse, rope intro (rank table on lines 2–4),
6 throws → "Đã ném 6/6 vòng", 2 × 20-point targets, shop layout, fast
tapping through the Prologue leaves no stray sprite, no console errors.
## Step 16 — Claude, 2026-11-30 — festival-only link

Request: a separate link/page that starts with the three Chapter 3 mini
games (before the Epilogue) only.

Changed:
- `js/config.js`: `FESTIVAL_URL = "#/festival"`.
- `js/field/state.js`: `festivalState()` — fresh state at the first
  Chapter 3 beat, `found: 2`, first three branches unlocked.
- `js/main.js` `route()`: on `#/festival`, `resetProgress()`,
  `field.s = festivalState()`, then the normal Chapter 3 start. The field
  game replaces the hash with `#/chapter-3`, so reloads continue the run.
- New `festival/index.html`: short link that redirects to `../#/festival`.
- All versioned imports and `index.html` bumped to `?v=spark8`.

Links (live after push):
- https://mapleleaf3637-design.github.io/tdstkndemo4.github.io/festival/
- https://mapleleaf3637-design.github.io/tdstkndemo4.github.io/#/festival

Tested at 780×360: with leftover Chapter 2 + Epilogue progress, opening
`festival/` lands on Chương 3 · 3/6, plays "Đông vui thật!…", reaches the
hub with three booths and no ✓, old Epilogue progress removed; reload stays
on the hub; with 6/6 the destination is `#/epilogue`; no console errors.
The Epilogue's "Chơi lại từ đầu" still restarts the full game (Prologue).
## Step 17 — Claude, 2026-11-30 — lock the festival link to the three booths

Request: players who use the festival link must only play the three mini
games, not the Prologue.

Changed:
- `js/storage.js`: `setFestivalOnly()` / `isFestivalOnly()` — sessionStorage
  key `tdstkndemo4:mode = "festival"`, outside the progress prefixes so
  `resetProgress()` keeps it; ends with the tab.
- `js/field/state.js`: exported `FESTIVAL_BEAT` (first Chapter 3 beat).
- `js/field/game.js`: `this.floorBeat` (default 0) — `back()` and the "‹"
  button cannot go below it.
- `js/main.js` `route()`: `#/festival` sets the lock. While locked,
  `field.floorBeat = FESTIVAL_BEAT`; `#/chapter-1/2` open Chapter 3; the
  Prologue/root/any other hash (incl. the Epilogue's "Chơi lại từ đầu",
  which goes to `#/prologue`) start a new festival run; if the state somehow
  lacks the Chapter 1–2 credit, it is re-created. The Epilogue stays
  reachable after the three booths.
- `storage.js` imports are now versioned everywhere; all versions `spark9`.

Tested (local, 780×360 + default): festival link → Chương 3 · 3/6, "‹"
disabled on the first line and stops there; `#/prologue`, `#/chapter-1`,
`#/chapter-2` and the root all stay in Chapter 3; Epilogue ending
"Chơi lại từ đầu" → new festival run with Epilogue progress cleared; a new
tab at the root still opens the full game (Prologue 01/09); no console
errors.
## Step 18 — Claude, 2026-12-04 — festival link also locks out the Epilogue

Request: the festival link must not reach the Epilogue; the root link must
still play the whole game.

Note: step 17 was live from 2026-12-04 06:41 UTC (GitHub Pages deployed it
days after the push); the user's tab was still on the previous version.

Changed:
- `js/main.js` `route()`: lock check moved before the Epilogue branch; while
  locked, `#/epilogue` and `#/epilogue-preview` continue at Chapter 3;
  sets `field.festivalOnly`.
- `js/field/game.js`: `this.festivalOnly`. In that mode the 6/6 screen is
  "Bạn đã hoàn thành ngày hội!" (notebook + "Về sân hội" /
  "Chơi lại ngày hội" → `#/festival`), the hub button reads
  "Xem kết quả ngày hội", and `act("epilogue")` does nothing.
- All versions `spark10`.

Tested locally: festival tab at 6/6 → hub "Xem kết quả ngày hội" → final
screen without any Epilogue button; `#/epilogue` and `#/epilogue-preview`
stay in Chương 3 · 6/6; "Chơi lại ngày hội" → new run 3/6. A fresh tab
(no lock) at 6/6 shows "Tiếp tục đến Epilogue" and enters the Epilogue;
the Prologue opens normally. No console errors.