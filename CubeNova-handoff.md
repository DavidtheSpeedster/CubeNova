# CubeNova handoff (paste into a new chat)

**First:** the sandbox is wiped between chats. Ask David to upload his current `index.html` and `sw.js`. Work from the file he uploads, not from this note. An earlier handoff described v100 while his real file was v108, and that caused wasted work. Check that Settings → About shows the version he expects. The latest I produced is **v124**.

## 1. Project and user
- **CubeNova:** a free offline speedcubing timer and trainer PWA. One `index.html` plus `sw.js`, with `privacy.html`, `about.html` and `sitemap.xml` beside them. Repo: github.com/DavidtheSpeedster/CubeNova. Live: davidthespeedster.github.io/CubeNova/.
- **User:** David (may sign as Tobi), Lagos, mostly on the Claude phone app, short commands like "continue". He uploads files to GitHub by hand.
- **Hardware:** he owns a physical 3×3 and 2×2 only. No Stackmat, Bluetooth timer or smart cube. A Discord friend may test the Stackmat.

## 2. Rules
- **Check for an existing feature before building.** The app is large: cross trainer, backup reminder, typing mode, group tiles, case pictures and more already exist.
- **Verify with Node and Playwright in desktop Chromium.** Say plainly what is untested: real phones, Safari, Firefox, all hardware, a real screen reader. Never claim a hardware feature works. Never call the 3×3 solver "optimal".
- **Replies:** short and honest. Say what changed, what was tested and what was not. Call `present_files` and finish with text, naming files by name only.
- **Release steps:** patch with Python scripts that assert a unique match, run `node --check` on every script block, make sure the biggest script has 0 test hooks (`__ev|__testHooks|__wantTour`), bump the Settings → About label (`vNN</span>`) and the `sw.js` `CACHE_NAME` together, and copy to `/mnt/user-data/outputs/`.
- **Commands:** at most 300 s each. Never grep `index.html` without `cut -c1-200` (huge base64 lines). No network in bash; web_search and web_fetch work.
- **Defaults:** black-and-blue theme with liquid glass; new settings off by default; he said the glow was "too much", so keep effects subtle. Never mention budgets or plans unprompted.

## 3. Done in the last stretch (v109 to v120)
- **v109:** pictures on the tutorial algorithm lines.
- **v110:** Timer / Type / Cube / Battle bar hides while the timer runs.
- **v111 to v113:** livelier timer screen, always in a visible rounded rectangle, glow toned down.
- **v114, v115:** EG-2 with all 40 cases.
- **v116:** 3×3 COLL with 42 cases.
- **v117:** Font card in Settings (installed font name or a font file kept in the browser, off by default).
- **v118:** fixed EG-1 "Antisune 1" showing white on top (algorithm with a B turn ends with the cube turned over; the picture now relabels colours).
- **v119:** privacy line in Settings fixed (mentions online battle and Google Fonts); light-theme contrast fixed; Roux, ZZ and blindfold overview card; Language card with French and Spanish for the main screens and Settings (about 90 texts, no native review, no Yorùbá).
- **v124:** every theme and aurora preset button is painted with its exact colours; fixed the stacked phone layout appearing on wide but short windows (browser zoom or display scaling made the viewport under 560 CSS px high, so the timer fell below the fold); wide windows now keep the side-by-side layout down to 380 px high.
- **v123:** 3D drag-to-turn view for the virtual Pyraminx and Skewb (draws from the puzzle card's own sticker data; flat net still used for painting); "cobalt aurora" theme preset and "Cobalt" aurora colour set (David asked that the blue presets not be named "GAN 16 blue").
- **v122:** "Recent trend" card on the Stats screen (last 40 solves and ao5, with a plain sentence); the What's new note now says v122.
- **v121:** one-time "What's new" note for returning users (not shown to new users or during a solve).
- **v120:** charts with grid, numbers, fill, end dots, best marker and hover/touch read-out; ao5 and ao12 now distinct colours; lone Solves card fills its row.

## 4. Data sources and checks
- **EG-2:** speedcube.com.au pages (SpeedCubeDB was not reachable). Case 20's first listed algorithm failed the check, so its alternative `R' U' F R' F' R U R' F2 R2` is used.
- **COLL:** Sune, L, T from speedcube.com.au; Antisune, U, Pi, H from the Feliks Zemdegs and Andy Klise PDF; the two all-oriented cases are standard PLL-style algorithms.
- **Method:** I wrote independent 2×2 and 3×3 sticker simulators (lost with the sandbox; rebuild them if needed). They check that each algorithm keeps the first layers and edge orientation, and that every possible case is covered exactly once (42 corner cases plus the solved state). All COLL and EG-2 pictures were compared with the simulators.
- **Caveat:** the Pi and H split follows the PDF headings; the simulator only proves the 10 cases are distinct.

## 5. Open items
- **Waiting on David:** payment link for a "Support CubeNova" button (Paystack payment page suggested, settling to Access Bank); MIT or "all rights reserved" for a `LICENSE` file; font files if he wants to self-host fonts and stop loading Google Fonts.
- **Needs real testing:** two phones in one online-battle room, the Stackmat decoder, GAN timer, smart cube, real phones, and touch dragging on the new charts (only tested with a mouse).
- **Ideas:** a second algorithm per COLL and EG-2 case; PLL arrows (derive from the cube state); Roux CMLL trainer; Megaminx trainers; moving data between devices; WCA ID lookup; translate the new guides; a "Battle" chip on the Learn jump bar.
- **Search:** Google Search Console is verified and `sitemap.xml` is submitted. The live site showed v113 when last checked; v114 to v120 need uploading.
