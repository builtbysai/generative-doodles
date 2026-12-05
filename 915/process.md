# No.915 – 30 Days of Seeing

Study #267 nazir-wayman, prompt NW5 / PP1299 (M5, "Teaching as the second
product"). Date 2004 · 07 · 14. Gallery note: "Thirty days of
ordinary-corner assignments; the same corner, re-photographed with new
attention. Tap for the day's assignment."

## Driver

A 30-assignment sequence generator over one fixed corner geometry; each tap
advances one day, reseeding only the details (light, figures, weather) while
the geometry stays fixed, with a day counter as the only UI.

## Concept

One corner, Broad and Walnut, drawn as a darkroom print on a near-black
ground: two building faces of different heights under a strip of sky, a
storefront with an awning, a doorway, a sidewalk, a crosswalk, one
streetlight, one hydrant. The print is centered and plain; beside it (right
on desktop, below on phone) sits a small paper assignment card with the day
counter and that day's one-line assignment. The image is never the star; the
seeing is. Tap advances one day: the same corner re-photographed with new
attention, light, figures, and weather. After 30 taps the loop rests.

Relevance (reset rule): Wayman's guide sells the assignment, not the image,
and his practice is custodial, the same ordinary corner kept on record at
walking speed. The piece makes the assignment the product and the corner the
only subject.

## Construction

Single self-contained `index.html`, canvas 2D, no external assets, no audio.
Photo-local coordinates are 130 x 100 units (frame aspect 1.30). The corner
geometry is fixed constants: faces, two rooflines (left 12, right 6),
3 x 3 + 2 x 3 window grid, storefront, awning, doorway, sidewalk plane,
curb, 7 crosswalk stripes, streetlight pole, hydrant. The detail model for
day d is seeded by `mulberry32(BASE_SEED ^ d * 0x9E3779B9)` and controls
only: sky tone, clouds, haze, lit windows, figure count (0-4) and placement,
vehicle presence and position, pigeons, rain/snow, sun lean and shadow
length, film grain (900 speckles). Geometry is never read from the day RNG.

Layout: Visual Viewport sizing with resize on visualViewport and window;
canvas pinned in draw() via canvas.style.width/height in px; phone
detection via window.screen (min dimension < 700px) with aspect
h > w*1.15 fallback. Side card only when a >=200px card fits beside the
frame; otherwise the frame-plus-card stack is centered vertically. Page
ground is the piece's own background (#141414). Caption plate drawn
in-canvas, screen space, bottom-left, in the 901 convention: title, date,
and the hint "Tap for the day's assignment."

Interaction: pointerdown anywhere on the canvas advances one day (tap 1
goes to day 2, ...). `taps` counts taps; at 30 taps the day is 30 and the
card gains the italic line "The loop rests." Further taps do nothing.
No click-to-reload, no drag, no reseed button.

First frame: day 1, drawn synchronously at boot from the fixed phase (no
wall clock anywhere; no animation loop, the piece redraws only on tap or
resize). Deterministic: two renders of day 1 at 1280x900 differ in 0 pixels.

`?seed=` selects the archive: the base seed all 30 days' detail seeds derive
from (default 915). Same seed, same 30 days, on every load. QA hooks, not
part of the visible piece: `?day=1..30` opens on that day,
`?geo=1` draws geometry only (no details), `?v=1..3` selects a build variant
(default 1, the shipped one). `window.__nw915` exposes day/taps/rested/
assignments for the tap harness.

## Acceptance criteria (measured)

All measurements at 1280x900, seed 915, photo region x 48..984, y 82..802
(673,920 px), with `/tmp/qa915/render.js` (query + tap harness) and
`/tmp/qa915/compare.js` (pixel diff + channel spread).

(a) Corner geometry pixel-identical across all 30 days. Geometry-only
renders (`?geo=1`) of day 1 vs day 30 differ in 0 pixels. Full renders of
day 1 vs day 30 differ in 168,589 px (25.02% of the frame); 168,589 of
those are explained by the detail layers (day render vs its own geometry
render), 0 are unexplained geometry drift.

(b) All 30 days are distinct assignments with distinct detail seeds. The
assignment list holds 30 strings, 30 unique (checked by set). Day 1 vs
day 30 detail delta is 168,589 px (25.02% of the frame): different sky
tone, lit windows, figure count and placement, weather, grain.

(c) After 30 taps the loop rests (no day 31). Tap simulation: 29 taps
gives day 30, rested false; 30 taps gives day 30, rested true, card shows
"The loop rests."; a 31st tap leaves day 30, rested true, no change.

(d) One stock throughout (single grade). Max channel spread |R-G|, |G-B|
is 0 across the whole frame on day 1 and day 30 renders: every tone in
the piece is an exact neutral grey (r = g = b), one film stock, no second
grade anywhere. (The first build used warm-tinted greys, spread 23; the
palette was neutralised so the claim is measurable.)

Frame one is fully composed at a fixed phase and deterministic across
loads with the same seed: two day-1 renders differ in 0 pixels.

## Variants compared (build as experiment)

V1 (shipped): near-black ground #141414, full-contrast grade, figures at
1.0x, frame height 0.80H. V2: softer grade, lighter ground #252525,
compressed tones. V3: figures 1.4x, frame height 0.72H. Rendered all three
at 1280x900 and inspected. V2 is nearly indistinguishable from V1 at full
size and washes the face/sky separation; V3's figures collide with the
awning and read as giants over the storefront, and the smaller frame leaves
dead ground. V1 kept. During the V1 refine round, before the variant
comparison: the first draft had no visible sky (faces ran to the top of the
photo), pawn-like figures with detached heads, tent-like perspective
joints, and a slab awning; all four were fixed (sky band with two
rooflines, smaller heads tucked under the coats, faint single joint,
thinner lighter awning) and the piece re-rendered before comparison.

## Deviations from the prompt

None material. The assignment card sits below the frame on phone and
square viewports (beside it only when a >=200px card fits), which the
prompt's "small beside the frame" allows in spirit; the card is small in
both layouts. `?day=` / `?geo=` / `?v=` query hooks exist only for QA and
are not visible in the piece.

## Warts

- Figures are flat silhouettes; at desktop they read as pedestrians, at
 phone width they shrink to small dark marks. The most illustrated
 element in an otherwise geometric piece.
- The pole and figure shadows are translucent grey bands; the pole shadow
 crosses the crosswalk at an angle and can read as a smudge on the street.
- The doorway is a flat dark slab; the frame and step lines only just save
 it.
- node-canvas renders Georgia / Courier New as fallback fonts, so the card
 text will set slightly differently (narrower) in a real browser; wrapping
 was measured against the fallback, so a real browser may wrap an
 assignment a line earlier or later. All assignments are short (max two
 lines at 280px card width), so the risk is one extra line break, not
 overflow.
- Day 1 is a rain day; the rain streaks cross the building faces uniformly
 rather than falling in front of the whole scene. Acceptable at this
 scale, slightly illustrative.

## QA inspection

- Desktop 1280x900 (qa-desktop.png): PASS. Corner reads: two rooflines
 with sky above, lit windows, awning, storefront, two pedestrians,
 hydrant, pigeons, rain, crosswalk, streetlight; caption plate and card
 legible.
- Mobile 390x844 (qa-mobile.png): PASS. Stack centered, frame legible,
 card below with the assignment on one line, caption legible at bottom.
- Thumb 720x720 (qa-thumb.png = thumb.png): PASS. Stacked layout, frame
 large and legible, card centered below, caption legible.
- Poster thumb.png: 720x720, 56,919 bytes (under the 150 KB target),
 rendered from the actual piece at day 1, decodes cleanly. It carries the
 caption plate, as the piece itself does.
- Rest state inspected after 30 simulated taps: DAY 30 / 30, assignment
 30, "The loop rests." in the card.
