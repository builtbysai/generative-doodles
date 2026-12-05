# No.914 - The Timestamp Route

Study #267 nazir-wayman, prompt NW4 / PP1298 (M4, the timestamp route).
Date 2004 · 07 · 13. Gallery note: "A daily walking route through Center City
at walking speed; parade days fill the frame. Tap to begin the day's walk."

## Driver

A procedural route generator lays a seeded sequence of street vignettes along a
block model and the camera walks it at walking speed, with a congestion
scheduler that makes one day in five a parade day with a measurably denser crowd.

## Concept

One loose daily route through Center City, starting at the park. Frames arrive
at walking speed and subjects are whatever the route yields that day: a
snowball-thrower on the plaza, a hot-dog stand with painted HOT DOGS signage, a
crosswalk portrait, Chinatown elders, kids on scaffolding, a skater at Muni, a
cop. The camera never leaves walking height. On parade days the frame fills
with congestion, the city's version of tourist season: a banner, a drum,
confetti, and a wall of figures. The grade is pushed Ilford HP5, heavy grain
and deep blacks; parade frames run slightly hotter and denser.

## Construction

Single self-contained index.html, canvas 2D, no external assets, no audio.
Palette is strict HP5 grayscale: paper #D6D6D2 (parade #E4E4E0), buildings
#232323/#333333/#2A2A2A, sidewalk #8A8A86, street #171717, ink #0B0B0B,
windows #CFCFC8. Grain is a static seeded field of 2,200 specks (black and
white), drawn every frame. No gradients anywhere; edge darkening is stepped
translucent bands.

Route model: 8 vignettes, park first, then a seeded shuffle of the pool
(plaza, stand, crosswalk, elders, kids, skater, cop, storefront). Spacing
560 route px. Buildings are a seeded slab skyline at parallax 0.45, street
furniture at 0.8, figures at 1.0. Figures are black silhouettes with
position-driven stride (a function of route position, so poses are
deterministic). The walk advances at 72 route px/s at S=1, scaled by
S = min(W,H)/720.

Interaction: tap begins the day's walk. Before the first tap the piece sits on
frame one, day 1 staged at the park. Tap starts walking; at the end of the
route the walk holds, and the next tap starts a new day (new seed, new
vignette order, possible parade day) after a short fade. No drag, no reseed
button, no click-to-reload. Taps while walking are ignored.

Viewport: canvas size comes from the Visual Viewport API with resize listeners
on both visualViewport and window; draw() pins canvas.style.width/height in
px every frame. Phone detection uses window.screen physical size (min
dimension under 700 px), with aspect h > w*1.15 as fallback. The composition
is field-like and full-bleed at every size; the page ground is the piece's own
paper tone.

Caption plate, 895-899 convention: bottom-left translucent plate carrying
"No.914 – The Timestamp Route" and "2004 · 07 · 13", hint bottom-right
("Tap to begin the day's walk"); on screens narrower than 560 px the hint
rides above the plate so the two never collide.

## Acceptance criteria, measured

Measured with the piece's own QA hooks (window.__914) at 1280x900, plus
renders of individual frames. All numbers below are from the shipped file.
Re-measured after refine round 1 with the same harness; every number
identical.

(a) Walking band: speed 90 px/s at desktop (1280x900, S=1.25), 39 px/s at
phone width (390x844, S=0.54); dwell 7.78 s per vignette at both sizes, so
the band is a walk, never car speed.

(b) Each tap is a different day: day 0 seed 2920814692, order
[park, plaza, stand, kids, elders, cop, skater, crosswalk]; day 1 seed
1288807362, order [park, kids, plaza, elders, cop, storefront, skater,
stand]. Different seed, different order.

(c) Parade density: first parade day is day 3 (seed 1069514895). At the
parade vignette, figures in view 19 vs 6 for the same route position on
ordinary day 0 (3.2x), ink coverage 55.75% vs 49.46%. An ordinary stand
frame measures 8 figures, a crosswalk frame 4. Parade days occur when
daySeed % 5 == 0, about one day in five.

(d) Frame one is fully composed at a fixed phase and deterministic: day 1
staged at the park, routeX 0, walking false, walkTime 0. thumb.png rendered
twice with the QA harness and cmp byte-compared, identical.

## Variants compared

- V1: paper grade, grain 1400, first composition. Rejected on visual check:
  trees were giant black blobs that swallowed the walker and kid, figures
  were floating-head stick men, the bench was lost, everything stood in a
  black void below the horizon, and the caption hint collided with the plate
  on phones.
- V2: darker pushed grade (sky #B9B9B4, grain 2600) with the fixed
  composition (solid figures, smaller trees, figures standing on the
  sidewalk, street as foreground). Rejected: the darker sidewalk went muddy
  and the figures lost separation against it.
- V3 (shipped): paper grade, grain 2200, hotter parade sky, fixed
  composition, plus street markings (dashed center line, manholes) to give
  the black foreground street something to hold. Two further visual fixes
  after the V3 render: the vendor was moved clear of the HOT DOGS sign and
  the parade banner was moved clear of the crowd so PARADE reads whole, and
  the drum was moved out from behind the crowd.

## Refine round 1 (fly gate, post-V3)

Finding: in the frame-one park vignette the tall central walker read as a
mistake. Measured before the fix, desktop 1280x900: walker 234 px tall at
depth 1.0, head top 486, above the horizon (522) and above the park tree
canopies (506-511), 1.70x the kid (138 px). Worse, the first street
furniture item starts at route x 60*S, exactly the walker's dx, so a trash
box (desktop) / hydrant (mobile) sat centered directly behind the walker's
feet on every day's frame one and read as a small dark pedestal. On mobile
the walker read as a giant striding in front of the buildings, head up in
the building band.

Fix (one line, park vignette only): walker dx 60 to 110, depth 1.0 to 0.78.
It now stands in the same depth row as the central tree (0.78) and the
bench (0.82), feet on the same sidewalk line (688.3 desktop), 182.5 px
tall with head top 505.8, exactly the central tree canopy line, 1.33x the
kid, who stays the nearer figure at depth 0.95. The box/hydrant now stands
clear of the walker (desktop: box at 715, walker feet 749-806) and reads as
ordinary street furniture. No shadow was added: the piece gives no figure a
shadow, and same-scale grounding fixed the read. Nothing else changed:
route generator, day seeds, vignette order, parade density, walking speed,
determinism, palette, skyline, trees, bench, kid, caption plate, and
interaction are all unchanged in behavior; the only other file changes are
the re-rendered poster and QA images. This is a composition fix inside V3,
not a new grade variant.

Re-measured acceptance numbers after the fix, identical to the original
measurements: (a) 90 px/s desktop, 39 px/s phone, dwell 7.78 s; (b) day 0
seed 2920814692, order [park, plaza, stand, kids, elders, cop, skater,
crosswalk], day 1 seed 1288807362, order [park, kids, plaza, elders, cop,
storefront, skater, stand]; (c) first parade day 3, seed 1069514895,
parade vignette 19 figures and 55.75% ink vs 6 figures and 49.46% on
ordinary day 0 at the same route position (3.2x), ordinary stand frame 8
figures, crosswalk frame 4; (d) thumb rendered twice fresh, cmp identical
to each other and to thumb.png. Frame-one state unchanged: day 0, routeX 0,
walking false, walkTime 0.

## Fixed first-frame phase

Frame one is the synchronous draw() at load: day index 0, routeX 0, the park
vignette centered, walking false, walkTime 0, fade 0. No Date.now, no
Math.random, no wall clock anywhere in the piece. All state derives from the
base seed.

## ?seed= meaning

?seed=N replaces the base seed (default 91400). Day seeds then derive
deterministically as hashSeed(base, day*7919+13), so ?seed=42 replays a
different but equally fixed set of days, and a fresh load with the same seed
replays day one identically.

## QA log

- Rendered with node ~/workspace/tools/render-piece.js at 1280x900
  (qa-desktop.png), 390x844 (qa-mobile.png), 720x720 (thumb.png and
  qa-thumb.png). All three inspected by eye.
- Desktop: skyline, park trees, bench, walker, kid all read; walker now
  grounded at tree scale with the trash box standing clear to its left, no
  pedestal; caption plate and hint legible; grain visible; no stray marks.
- Mobile: full-bleed, trees/bench/walker/kid legible, walker now an
  ordinary adult beside the kid with head at the tree canopy line, hydrant
  standing clear at its heel; caption plate legible, hint above the plate
  with no collision, nothing clipped.
- Thumb (720x720, 55,968 bytes, under the 150 KB target): park frame, all
  elements legible, caption and hint legible. Decodes clean (PIL: 720x720
  RGBA). Re-rendered after refine round 1.
- Individual frames rendered and inspected: parade frame (day 3, vignette 4)
  is a genuine crowd wall with legible PARADE banner, drum, confetti; stand
  frame has a legible HOT DOGS sign, cart, umbrella, vendor, customer.
- Determinism gate: thumb rendered twice, cmp identical. Re-verified after
  refine round 1: two fresh renders identical to each other and to thumb.png.
- Text audit: no em dashes in any visible copy (the title uses the en dash
  of the 895-899 caption convention); no AI-signature copy.

## Deviations

- The prompt names the stand signage as "Girl at Stand, Philadelphia,
  2022", which is the title of the reference photograph, not a painted sign.
  The cart carries painted "HOT DOGS" signage instead; the reference title
  is recorded here, not on the cart.
- Parade days are a property of the day (daySeed % 5 == 0, one in five)
  rather than a separate live scheduler, because the day is the scheduling
  unit of the piece; the parade block sits mid-route on those days.
- The first tap starts day 1's walk rather than advancing to day 2, so the
  staged frame one and the first walk are the same day; each later tap is a
  new day.

## Warts

- Parade crowd legs read as a picket fence of parallel sticks at full
  density; the heads are identical circles in a row. It reads as congestion,
  which is the point, but the crowd has no individuality.
- A static white grain speck can land on a figure's chest and read as a
  button as the figure walks past it; it is film grain, but it is
  conspicuous on the stand customer.
- The drum sits partly behind the next vignette's scaffolding at the right
  edge of the parade frame.
- Buildings read as a flat graphic skyline, all bases exactly on the
  horizon; there is no perspective depth in the skyline layer.
- The bottom street band is a large empty black field on ordinary frames;
  the dashed center line and manholes only partly fill it.
