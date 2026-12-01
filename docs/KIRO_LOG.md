# Kiro log

A running record of how Kiro was used to build Stock & Foil. Each phase adds a dated entry: what was built, the Kiro features used, the bugs the property tests caught, and screenshots.

## Specs

12 specs in `.kiro/specs/`: foundation, card-core, printable-card, photo-simulator, vision-scanner, pair-and-pay, payday-scan, ledger-and-money, story-demo-lab, languages-and-voice, optional-ai, phone-polish-and-deploy (Phases 1 to 12). Each has requirements.md (EARS criteria), design.md (data shapes, algorithms, numbered correctness properties tied to test files) and tasks.md.

## Steering

- Always: `product.md` (product, users, story, hard rules 5 to 8, and `#[[file:docs/BUILD_BRIEF.md]]` so the full brief is in every context), `tech.md`, `structure.md`.
- fileMatch: `testing.md` (src/core, src/vision, tests), `i18n.md` (src/ui, src/i18n), `design.md` (src/ui).
- Manual: `kiroween.md` (submission checklist).

## Hooks

- **Property tests on save** (src/core, src/vision): runs the related tests with SF_RUNS=10.
- **i18n sync** (src/ui): runs extract-ui-strings and check-ui-pack, and lists new or missing strings.
- **Guard .kiro** (.gitignore): makes sure .kiro is never ignored.
- **Kiro log** (after a spec task): appends an entry here when a spec's tasks are all done.
- **Pre-submit audit** (manual): checks every item of the submission requirements.

## MCP

Intended: Playwright (screenshots and click-through at 1280px and 375px), GitHub (read-only, Actions and Pages status), fetch (library docs). The agent could not write `.kiro/settings/mcp.json` (blocked by a workspace permission rule), so the config is in `docs/mcp.proposed.json` for the user to copy. Until then screenshots come from `scripts/shots.sh` (headless Chrome, all 15 pages at 1280px and 375px, saved in `docs/screenshots/`).

## Property-based tests

65 tests in 14 files, fast-check, `SF_RUNS` (default 15). The photo simulator is the oracle for the scanner. Full run: about 106 s.

## Custom agents

- `scanner-reviewer` (.kiro/agents/scanner-reviewer.json): reviews src/vision against rule 5 and the property tests.
- `translator` (.kiro/agents/translator.json): fills src/i18n/ui/<lang>.json chunk by chunk, keeping {0}, names and numbers. Its instructions were run as six parallel sub-agents: hi, bn, ta, es and sw UI packs (482 strings each) plus the Story in 11 languages.

## Powers

None installed. Kiro Powers availability was not confirmed in this session; nothing was installed without approval.

## Spec vs vibe

Phase 0 was vibe mode (steering, hooks, agents, scaffold). Phases 1 to 12 are spec-driven. The user asked for the whole build in one pass after Phase 0, so the specs for Phases 2 to 12 were written to match the implemented code and its tests, and every task is ticked against a test file.

---

## 2026-11-18 · Phase 0 · Kiro setup and scaffold (Vibe mode)

- Saved: docs/BUILD_BRIEF.md (the brief, drafted outside Kiro). Built: 7 steering files, 5 hooks, 2 custom agents, scaffold (Vite, React, strict TypeScript, Vitest, fast-check), LICENSE, README stub, icon.svg.
- Kiro features: steering (always, fileMatch, manual), agent hooks, custom agents, vibe mode.
- Note: TypeScript 7 ships without the compiler API that the string extractor needs, so typescript is pinned to 5.9.

## 2026-11-18 · Phases 1 to 12 · The whole app

- Built: app shell, header with sliding pill and keyboard menus, phone tab bar and More sheet, splash that flies onto the header brand, ambient effects (lite on phones, off with reduced motion), settings store, PWA with a hand-written service worker; card core, wave, layout, pairing (synchronous SHA-256), homography; A4 SVG sheet, PDF writer, New card, Members with bulk cards; photo simulator and SVG rasteriser; scanner in a Web Worker; pair verification and pay; Payday scan with camera overlay, result, slip; ledger, history, crew, income certificate; Home, Story, Demo, Test lab, Calibrate, Punch guide, About; 6 UI languages with a runtime DOM translator and string tooling; speech; optional AI; deploy workflow, README, DEPLOY.md, FIELD_TEST.md.
- Kiro features: specs, steering, sub-agents (translator in parallel, spec writers in parallel), property-based tests.
- Bugs the property tests caught:
  1. **Separately punched hole missed.** `pair.test.ts` ("a separately punched hole is flagged for review") failed after 14 runs. Counterexample: `{"id":"00000000","month":1,"seed":999747,"stack":{"dx":0,"dy":0.2227,"rotDeg":0}}`, expected `[]` to include `d19`. A hole made 2.2 mm off its circle was clipped by the fixed 4.6 mm centre window or read at a ratio of 0.48 (unsure), so it was left out of the alignment check and never flagged. Fix: a mean-shift centroid in a 3.7 mm window that follows the hole, and a punched-but-unsure cell is confirmed when a whole unclipped 3 mm hole is found.
  2. **Non-deterministic photo tests.** The same counterexample did not reproduce, because every test card got a random pairing secret, so the QR and a borderline reading changed between runs. Fix: fixed pairing secrets in the photo tests. Shrinking slow photo cases took 13 minutes, so photo properties now use `endOnFailure`.
  3. **Test generator bug.** `punchArb` asked for more days than February has (`fc.subarray` maxLength error). Fixed in tests/helpers.ts.
- Found during the build (not by a property): jsQR did not read the QR at the combined worst case of the envelope (−25°, tilt 12°/8°, blur 1.3, noise 0.03). Each condition alone reads exactly; the envelope property uses mild tilt (≤ 6°) as in the brief. Outside it the scanner finds no QR or warns.
- Splash fix: in background or headless tabs requestAnimationFrame never fires, so the splash stayed up; a timer fallback now finishes it.
- Screenshots: `docs/screenshots/<page>-1280.png` and `<page>-375.png` for all 15 pages (`sh scripts/shots.sh`).
## 2026-11-18 · Fix round · Payday scan from a webcam recording
- Input: a screen recording of #/scan with a laptop webcam and a worker half printed by this app (days 4, 5, 6 and advances 1, 2). Nothing was captured; the top-left corner square was never found; cells flickered and sometimes all turned amber; the status was not visible on the video.
- Reproduced in tests (tests/cameraPhotos.ts, tests/cameraScan.test.ts): the real sheet SVG with its text lines, photographed at 3–3.6 px/mm, ±6° tilt plus skew, 1.5 px blur, uneven light, card filling the frame, fingers on the margins, white and dark backgrounds, and a sheet bent up to 7 mm.
- Causes measured with the previous scanner on the same photos:
  1. **Capture never fired**: filling the frame gave 'partial', and the camera blocked on it.
  2. **Every cell amber**: on a white background, and whenever the background sample points fell outside the photo (bg NaN) even on a dark one, the allUnsure rule marked 40/40 cells unsure.
  3. **QR not read**: at 3 px/mm one QR module is 2.8 px; the camera loop stopped the QR ladder before the upscale, so above ~0.8 px blur nothing decoded. With the full ladder it decodes up to 1.5 px at 3 px/mm.
  4. **Top-left square**: not reproduced in the simulator (old and new both found 4/4). Checked: QR margin (printer and scanner used the same geometry, so no offset), search window (QR-only prediction extrapolated ~170 mm), joint 1.2 mm residual limit, title merging (4.0 mm clear paper, asserted in a test). The new pose fits the four squares on their own and the debug line names any missed corner, so the next recording will show it.
- Bugs the property tests caught in this round:
  1. **Forged hole passed** (`pair.test.ts` property 3): with 4 holes, removing the largest leave-one-out residual removed an honest far hole (d1) and passed the separately made one (d4, 1.6 mm off). Fix: the worst outlier is the hole whose removal leaves the others fitting best.
  2. **Far corner squares crowded out** (`scanner.test.ts` property 4, 15° tilt): punched holes and the QR's inner squares outranked the two far squares in the 14-blob pool. Fix: leave out QR blobs and add the 2 blobs nearest each predicted corner.
  3. **Pale table now ambiguous** (property 3): with the real disc grey (#9d9d9d) a 0.78 surface is within 0.26 of the grey; the test now uses 0.9.
- Kiro features: specs updated first (payday-scan R6, vision-scanner and pair-and-pay fix rounds), property tests, parallel translator sub-agents (31 strings × 5 languages).
## 2026-11-18 · Printed card in the retro time-card style
- Built from the user's reference picture: halfSvg/sheetSvg redrawn (monospace, red month stamp, weekend tint, ticket-stub advances, right-panel boxes, dotted perforation). Positions the scanner reads are unchanged; the hole-centre mask moved to the new top-left date number. The recording tests and the 4 mm clearance test pass on the new layout.
## 2026-11-18 · Payday scan comes alive (second webcam recording)
- Input: a second recording. Capture and the reading worked (₹1,900, days 4–6, advances 1–2), but the verdict was "Cut not clear" so nothing celebrated, the count-up showed paise, the overlay lagged a hand-held card, stale rings stayed ~2 s, the box was letterboxed, and "fewer than 4 shared holes" appeared with 5 shared.
- Causes: celebration keyed only on genuine-consistent; CountUp animated minor units; the overlay held a pose 2.2 s + 0.8 s; `.cam-wrap` fixed at 4:3; the align check counted only holes whose centres were measurable (a light wall gives no dark hole to measure).
- Built: celebration levels (presentation only), whole-unit odometer, 600 ms pose limit with smoothing, video-shaped box, HUD (brackets, ping, perspective laser, popping rings, tally chips, lock ring, retro skin), capture flash/shake/sound/snapshot flight, tally join on the card's own wave, stamp slam reveal with confetti on one canvas, sepia paper tally, check timeline, slip printing out of a slot, one warning banner, join-mode scan for the cut.
- Verified with Chrome's fake camera (simulated photos): capture → pill → join → result in about 1.4 s.
- Kiro features: spec R7 written with the work, parallel translator sub-agents (35 strings × 5 languages), property and unit tests (90 passing).
## 2026-11-19 · Wage history, a live pay calculation and the wage packet slip
- Input: a recording of the deployed scan. Pay was always the card's printed wage; a raise on the Members page changed nothing; the slip was a plain duplicated form; names did not say who pays whom.
- Built: member wage history (append-only, migrated), schedule-aware pay with any number of changes per month, a Card / Current / Custom switch with an amber banner, tap-to-edit formula numbers, one view model for amount, formula, notes, slip, Listen/Explain, receipt and crew; stylised banknote stacks dealt from a cash box; a wage-packet slip with perforations, dotted leaders, amount in words, stamps and signatures, printable on A5; worker badge / employer seal avatars on every screen; retro tokens; polish (button press, focus rings, toasts, shimmer, readable hints).
- Kiro features: a new spec (wage-history-and-pay-slip) written with the work, parallel translator sub-agents (57 strings × 5 languages), property tests (payFor over random schedules, cash over every currency and note subset).
- Tests: 108 passing (18 new).
## 2026-11-20 · Combined list: phone accuracy, check the cut, menus, new look, received thumb mark
- Input: one combined task list (parts 1–9). Parts 1–3 were done in the previous round and kept.
- Phone nav: the red raised scan tab, no header scan button, Settings "Scan another", one Popover (desktop glass menu,
  phone bottom sheet with drag) and one Select replacing every native select.
- Phone accuracy: blur/motion gates, 3-in-a-row streak keyed on every punch, 4-of-5 vote, glare → unsure.
  200 simulated phone frames: before 15 frames with a wrong-but-sure spot (all glare), after 0.
- Check the cut: the old "edges touching" instruction made the edge trace impossible (no table beyond the edge).
  New instruction (dark table, 1–3 cm gap), edge gates, live overlay, 1 mm sub-pixel edge, two-QR reading in one picture,
  designed-wave check per half, a darker-quarter table reference, and no edge traced from a finger. 200 join scenes:
  200 matched (198 allowed to capture), 0 of 62 forged foils matched (npm run test:accuracy).
- New look: hover tilt rebuilt on CSS variables over a still wrapper, flip tiles hover by class, token sheet extended,
  78 colours moved to tokens, dead rules removed, page/panel motion on transform/opacity only, empty states, toasts swipe.
- Received thumb mark: RECEIVED box on new cards, detector, payday step sheet, receipt camera, ledger fields, records, privacy.
  200 simulated box photos: thumbs 81/82 thumb, 0 false "present" on empty boxes, glare and fingers unclear.
- Kiro features: three specs updated/added, property tests sharded across files so they run in parallel, five parallel
  translator sub-agents (98 strings × 5 languages). Heavy accuracy tests: 50 runs by default, 200 with ACCURACY=1.
## 2026-11-21 · scanner-speed · Task 1: baseline
- New spec `.kiro/specs/scanner-speed/` (R1–R12). Task 1 only measures; nothing that reads a card changed.
- Built: `ScanResult.timing` (gray, qr, squares, pose, cells, edge, receipt, total), the camera's main-thread stages
  (grab, blur check, transfer) and `timingLine()` on the scanner debug line; `BENCH=1 npx vitest run tests/scanSpeed.test.ts`.
- Benchmark frames: a half of the real printed sheet at 4.6–5.4 px/mm inside a 1600×900 frame (today's 1920×1080
  camera frame downscaled to 1600), ±12° rotation, small tilt, 1.2–1.5 px blur, uneven light, fingers on the margins.
- Baseline on this Mac (Node; a mid-range phone is several times slower), today's live call `scanImage(img, { calibration })`:

  | stage (ms) | card in view p50 | p95 | no card p50 | p95 |
  |---|---|---|---|---|
  | blur check (main thread) | 4.4 | 7.6 | 4.3 | 8.3 |
  | gray | 3.6 | 3.9 | 3.6 | 3.8 |
  | QR | **151.6** | 173.6 | **975.9** | 1151.7 |
  | squares | 0 | 0 | 10.5 | 10.7 |
  | pose | 16.5 | 17.6 | – | – |
  | cells | 1.0 | 1.1 | – | – |
  | edge | 3.0 | 3.9 | – | – |
  | received mark | 8.5 | 11.3 | – | – |
  | **total** | **185.1** | 210.3 | **989.7** | 1165.9 |

- Findings:
  1. QR decoding is 82% of a card frame (152 of 185 ms). Every card frame was read at ladder step 0 (raw), so the
     cost is jsQR itself at 1600 px with `attemptBoth` (it tries the inverted image too).
  2. With no card in view the whole 7-step ladder runs: 67 ms (step 0) → 290 ms (steps 0–3) → 957 ms (all 7, with two
     3200 px upscales). On a phone that is several seconds per empty frame, and the next scan cannot start until it
     ends: when the card enters the picture, the first read waits for an empty-frame scan to finish. This is the
     likeliest cause of "several seconds before it locks".
  3. Estimated time to auto-capture with today's phone loop (300 ms tick, 3 reads) on this Mac: 900 ms, all 8 cards.
## 2026-11-21 · scanner-speed · Tasks 2–15: the live path
- Built: `scanLive` (src/vision/detect.ts) with a tracker (src/vision/track.ts), BarcodeDetector as a locator
  (src/vision/qr.ts), an 800 px find with exact corners from a full-resolution window, a short live ladder (dontInvert),
  ImageBitmap → worker → OffscreenCanvas with the blur check in the worker, next-video-frame scheduling, the adaptive
  2-or-3 streak, 720p first, pooled buffers. Check the cut, Capture now and photo import keep the full search.
- Two plan changes made to protect accuracy (approved): the QR is decoded on every live frame (in a small window when
  tracked) instead of being skipped; the small copy only finds the QR, its exact corners come from full resolution.
- Benchmark (BENCH=1, this Mac, 1600×900 frames), total p50 / p95 ms:

  | | before (every live frame) | after: first find | after: tracked |
  |---|---|---|---|
  | card in view | 179.9 / 188.4 | 82.4 / 87.5 | **47.2 / 49.3** |
  | no card | 998.0 / 1015.1 | **49.3 / 51.0** | – |
  | QR stage, card in view | 149.9 | 49.7 | 13.8 |
  | estimated time to auto-capture | 900 | 167 (2 clear reads) | |

- Real Chrome, fake camera (2 fps video), phone size: frames go to the worker as ImageBitmaps (createImageBitmap ~1 ms
  on the main thread, the worker draws in 6–8 ms), about 88 ms per frame steady; no main-thread long task while
  scanning (the two left are when the camera opens and when the result appears). Without OffscreenCanvas,
  BarcodeDetector and requestVideoFrameCallback it falls back to the pixel path and still captures, no errors.
- Main-thread fixes found by profiling: creating the AudioContext on the first capture sound cost ~100 ms (now created
  when the camera opens); the capture snapshot now uses a 640 px frame in its own task.
- Accuracy (npm run test:accuracy, 200 runs each): cut check 200/200 real pairs, 0/62 forged foils; phone frames 0/200
  wrong on the full path and 0/200 wrong on the live path (199 read); received mark identical on both paths (thumbs
  81/82, empty 44/44, glare 18/18, fingers 8/8, smudges 22/22, signatures 26/26, 0 false "present").
- Found on the way: after the card layout change (ad7424c) one cut-check scene (3.1 px/mm, 1.8 px blur) no longer read
  the foil QR (199/200, the same on the old commit). The partner half is now searched where its QR must be, beyond the
  cut. Back to 200/200.
- Tests: 177 passing (14 new in tests/scanLive.test.ts and tests/scanTiming.test.ts, plus the benchmark, skipped unless BENCH=1), npm test 110 s.
## 2026-11-22 · demo-cards · ready-made cards and a judge's test guide
- Built: `demo-cards/` with four photo sets (genuine, extra hole, wrong half, two shifts), `print/` (blank-card.pdf,
  blank-card.png, punched-genuine.pdf), `expected.json`, a judge's guide (`demo-cards/README.md`) and result
  screenshots of sets 1 and 2 taken from the real app with the browser.
- Generated by `npm run demo:cards` (scripts/make-demo-cards.mjs): the app's card generator, A4 sheet renderer, PDF
  writer and photo simulator, loaded through Vite; the sheet is rendered in headless Chrome. Fixed ids and secrets
  plus seeded photos: two runs gave byte-identical files.
- No new dependency: a small baseline JPEG encoder/decoder in src/render/jpeg.ts (quality 88, photos ~1600 px,
  ~300 KB each). The generator is .mjs, not .ts, because running .ts directly would need tsx or vite-node.
- punched-genuine.pdf has one half per page, cut on its wave over a dark background: on a single sheet the paper
  beyond the cut makes the scanner warn "place on a dark plain surface".
- Verified: tests/demoCards.test.ts decodes every committed JPEG and runs the real scanner and pay code: set 1
  Genuine pair ₹15,200 (22 × ₹700 − 2 × ₹100); set 2 Genuine pair, holes differ, day 11 worker-only, ₹700 disputed;
  set 3 Halves do not match; set 4 Genuine pair ₹14,250 (20½ × ₹700 − ₹100). The punched pages read as set 1 both as
  pixels and photographed by the simulator. Expected numbers come from plain arithmetic, not the pay code. The scanner
  was not changed. Real upload in Chrome gave the same four results.
- Checks: 188 tests passing (11 new), npm test 101 s; accuracy unchanged (phone 0/200 wrong, live 0 wrong of 199 read;
  cut check 200/200, 0/62 forged; thumbs 81/82, empty 44/44, glare 18/18, fingers 8/8, smudges 22/22, signatures 26/26);
  build green.
## 2026-12-01 · live-mcp-check · Playwright MCP live end-to-end check
- Built: `.kiro/settings/mcp.json` with one server, Playwright MCP (`npx -y @playwright/mcp@latest --headless`,
  0.0.86, no tokens); spec `.kiro/specs/live-mcp-check/`; manual hook "Live check (MCP)"; item (10) added to the
  Pre-submit audit hook; report `docs/MCP_LIVE_CHECK.md`; screenshots in `docs/screenshots/mcp/`. No app code changed.
- This time writing `.kiro/settings/mcp.json` was not blocked, and the server connected. Kiro used the MCP tools from
  chat (resize, navigate, click, file upload, wait, evaluate, screenshot, console messages) on the live site.
- Result: the four demo card sets at 390 px and 1280 px, 8 of 8 PASS against `demo-cards/expected.json`
  (₹15,200 genuine; ₹15,200 with day 11 worker-only and ₹700 disputed; halves do not match, nothing paid; ₹14,250 for
  20½ days). 0 console errors or warnings; no sideways scroll at 390 px. Set 1 also read correctly in Hindi.
- Kiro Powers: available in this IDE; none of the documented ones fits this app, none installed.
