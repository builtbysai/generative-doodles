# No.912 – Farewell to the Kickout

Study #267 nazir-wayman, prompt NW2 / PP1296. Date 2004 · 07 · 11.
Gallery note: "The same plaza across four years, 2022 to 2026, as security
hardens and the cop arrives. Drag to scrub the years."

## Driver

One locked plaza model with a time parameter: dragging scrubs 2022 to 2026
and the grade, light, figures, and security presence all follow the
parameter, with the cop gated to the final year only.

## Concept

The MUNI plaza at 1401 JFK Blvd, same camera, same ledge, four years. 2022:
phone-night orange, a skater airborne over a trash can, towers glowing.
2023: dusk amber, a grind on the ledge, the first NO SKATING sign. 2025:
B&W film, heavy grain, a skater mid-trick with the face cropped above the
frame, skate-stoppers on the ledge, barrier cones on the ground. 2026: the
elegy in soft color film, two skaters sitting on the curb while a cop
stands across the street under the 10'-0" clearance sign. The ledge never
moves; only the light, the figures, and the security change. The cop is
security in-frame, the story, never an interruption.

## Construction

- One self-contained `index.html`, canvas 2D only, no external assets, no
 audio at all.
- The plaza is one model: seeded tower row (fixed x/width/height per
 tower), a ground plane with perspective joints converging on a vanishing
 point, and one ledge bar at fixed virtual coordinates (x 0.06 to 0.94 vw,
 y 0.58 to 0.70 vh). Every year draws the same model through a different
 grade.
- Grades are four keyframes (2022 phone-night orange, 2023 dusk amber,
 2025 B&W film with every channel equal, 2026 elegy color film) and the
 continuous year interpolates between adjacent keyframes: sky, ground,
 ledge, tower, window, figure, grain density, vignette, and glow all
 follow. Figures crossfade between adjacent year sets while scrubbing.
- Hardening is a ladder on the same parameter: trash can present 2022,
 faded out by 2025; NO SKATING sign from 2023; barrier cones from 2025;
 skate-stoppers on the ledge, 6 in 2025, 12 in 2026; clearance sign and
 cop hard-gated to year 2026 exactly (cop alpha 0 below 2026, 1 at 2026).
- Interaction: pointer drag maps x across the frame linearly to year 2022
 to 2026; while dragging the year eases toward the pointer (tau 0.06 s);
 on release the target snaps to the nearest of 2022, 2023, 2025, 2026
 (tau 0.14 s) and holds. No click-to-reload, no tap-to-reseed. A timeline
 with four year ticks and a position dot sits above the caption plate, and
 the nearest year is shown large at top left with "MUNI PLAZA, 1401 JFK
 BLVD" beneath it.
- Caption plate, in-canvas, bottom 58 units: "Farewell to the Kickout",
 "2004 · 07 · 11", "Drag to scrub the years". No em dashes anywhere in
 visible copy.
- Sizing: Visual Viewport with resize listeners on visualViewport and
 window; `draw()` pins `canvas.style.width/height` in px every frame;
 phone detection via `window.screen` min dimension under 700 px with the
 aspect fallback. Landscape desktop draws a centered square scene with
 the page ground in the piece's own sky tone; phones go full-bleed with
 the virtual height following the frame aspect.
- Grain is 2,600 seeded dots drawn as 2x2 rects; vignette is a radial
 gradient; window glow is a translucent rect behind each lit window.
 Fading alphas are rounded to 4 decimals before stringifying; dots use
 `moveTo` before every batched arc.

### Determinism

Frame one is the synchronous draw at load with year exactly 2022, fixed
phase, from the seeded state (mulberry32, seed from `?seed=`). No drawn
state derives from a wall clock; the live loop only eases the year toward
its target on rAF timestamps. Verified: two separate node renders of the
default frame are byte-identical, and a 2022 re-render inside one process
is byte-identical.

### ?seed= meaning

`?seed=N` re-seeds the tower row (positions, heights, lit-window pattern),
the grain dots, the skate-stopper positions, and the ground joints. Default
seed is 912. The year keyframes, ledge geometry, figure poses, and caption
are identical for every seed. Verified: seed 912 vs seed 42 renders differ.

## Acceptance criteria, measured

Measured with `/tmp/912-test-years.js` (node-canvas, 720x720, actual piece
script, `window.__piece.setYear`) and `/tmp/912-test-drag.js` (pointer
events through the registered listeners). All numbers below are from the
final file.

- (a) Ledge geometry pixel-identical across all four years: sharpest
 vertical luminance step in column x=100, band y 380..460, lands at
 y=417 in 2022, 2023, 2025, and 2026 (step magnitudes 48, 57, 65, 54).
 The ledge is drawn by one code path at fixed virtual coordinates; only
 its grade colors change.
- (b) Drag maps monotonically to year; cop absent before 2026, present at
 2026: pointer x 0..720 maps to year 2022.000..2026.000, strictly
 increasing. Navy-uniform pixels in the cop torso box: 0 at years 2022,
 2023, 2025 and at scrub positions 2022.5, 2023.5, 2024, 2025.5, 2025.9,
 2025.99; 413 px at 2026. Release snaps: x=360 (year 2024) snaps to
 2023, x=719 snaps to 2026, x=0 snaps to 2022.
- (c) Each year's grade measurably distinct (mean RGB over the full
 720x720 frame): 2022 (40,30,31), 2023 (62,44,45), 2025 (58,58,58),
 2026 (105,105,107). 2023 reads warm amber (R well above B); 2025 is
 neutral gray (R=G=B within rounding); 2026 is the brightest and coolest.
- (d) On release the frame settles to the nearest year and holds: the
 rAF loop eases `yr` to `yrTarget` and snaps exactly when within 0.002;
 with no pointer input nothing changes the year after the first frame.
 Frame one is fully composed at the fixed phase (2022) and deterministic
 across loads with the same seed (see Determinism).

## Variants compared

Rendered at 720x720, 2022 frame, same seed:

- V1 (flat, no grain, no vignette, no window glow, no stoppers, no rim
 light): clean but dead; windows are flat orange squares, towers are
 flat slabs, the trash can nearly disappears into the dark ground.
 41,957 bytes.
- V2 (V1 plus grain, vignette, window glow): the night reads as a
 photograph; glowing windows, speckle texture, deepened edges. Clearly
 stronger than V1. 71,683 bytes.
- V3 (V2 plus motion streaks behind the airborne skater, rim light on
 figures, skate-stoppers, barrier cones): strongest; the hardening
 details are what carry the 2025 and 2026 frames, and the streaks give
 the 2022 skater its motion. Shipped. 72,137 bytes at the 2022 frame.

## Tuning rounds

- Round 1: towers lit 42% of windows, read as a glowing quilt; cut to
 30%. The dusk sky band started at 0.55 of the horizon and read as solid
 orange pillars between towers; narrowed to start at 0.68.
- Round 2: the cop first stood at 0.66 vh with feet inside the ledge
 band, reading as standing on the ledge. Moved across the street to
 0.57 vh at 0.85 scale, feet just above the ledge line, in front of a
 tower under the clearance sign.
- Round 3: the 2025 skater first had its head at mid-frame height with a
 diagonal board, reading as falling limbs. Rebuilt as a big close figure
 with shoulders at the top edge, a long torso, a flat board under the
 feet, and arms out, so the crop is explained by the frame edge.
- Round 4: on the 390x844 phone render the trash can stretched to a tall
 dark monolith because its height was in vh units. Re-sized in vw units
 so its proportions hold on tall frames; re-rendered mobile and confirmed
 it reads as a can with a lid.

## QA log

- Rendered with `node ~/workspace/tools/render-piece.js`: `qa-desktop.png`
 1280x900, `qa-mobile.png` 390x844, `qa-thumb.png` 720x720 (poster frame
 is the 2026 elegy).
- Desktop verdict: square scene centered, side bars in the piece's own
 dark sky tone, year and caption legible, airborne skater and trash can
 read clearly. Pass.
- Mobile verdict: full-bleed tall frame, nothing clipped, caption plate
 legible (title 27 px virtual, date and hint readable), timeline ticks
 legible, trash can reads as a can after round 4. The tall frame has
 generous empty ground, which suits a phone-night plaza. Pass.
- Thumb verdict: 720x720, 2026 frame, cop, clearance sign, sitters, cones,
 and stoppers all legible at poster size. Pass.
- Poster `thumb.png`: 720x720, 82,090 bytes, under the 150 KB target,
 decodes cleanly (verified with node-canvas loadImage).

## Deviations

- The prompt lists the four years as 2022, 2023, 2025, 2026, unevenly
 spaced. The scrub maps pointer x linearly to continuous year 2022 to
 2026, so the 2023 to 2025 gap takes half the drag range; the timeline
 ticks are placed by year value, matching. No renumbering, no invented
 2024 frame.
- The trash can is drawn in vw-sized units (not vh) so it keeps its
 proportions on tall phone frames; identical at square.
- The caption plate is in-canvas per the build brief; the 895-899 pieces
 carry their caption in the gallery, so this plate is new to the lane and
 is recorded here as a deliberate addition, not a drift.

## Warts

- Figures are stick silhouettes by design; at poster size the 2022 pusher
 is small and reads as a dark mark at the curb. He is a secondary figure
 and the composition does not depend on him.
- The 2025 cropped skater's arms are long and straight; acceptable as a
 film-still silhouette, but a second pass could bend the elbows.
- The window glow halos read slightly as picture frames around each lit
 window at desktop size; at phone size they read as glow. Kept, since
 the night needs the glow.
- On release from a mid-scrub position the figure crossfade passes through
 a brief double-figure ghost while the grade settles; this is the honest
 cost of a continuous scrub and reads as a dissolve, not a bug.
