# No.901 - Pan Cel

Study #265 calvin-leon, prompt CL7 / PP1285. Staged for fly to gate and publish.
Gallery date 2004-06-30 (formula date, display "2004 · 06 · 30"). Document title "Pan Cel".

## Driver

A stitched wide panorama of a riverside amphitheater is generated once as a tonal
field wider than the viewport, and the visitor looks across it by a slow automatic
drift or by dragging; the drift resumes from wherever the hand leaves.

## Brief

- Subject: a riverside amphitheater held in one wide frame, the festival-ground
  equivalent of the film strip. Wooden stage structure, circular bench ring,
  string lights on a brick wall, overcast sky, one small yellow sculpture.
- Visual principle: the panorama is a named format, not a camera setting. The
  whole field is present at once and the viewport is a window that moves across
  it; the bench ring sits at the center like a target and the yellow sculpture
  is the locator. Desaturation everywhere except the warm lights and the one
  yellow accent. Stitch seams stay visible so the wide frame reads as assembled.
- Computational mechanism: a fixed 2400 x 900 world field of seeded tonal
  geometry (sky bands, cloud ellipses, brick courses, catenary light strings,
  plank stage, segmented bench rings, grass tufts, grain) drawn each frame
  through a scaled viewport window; the window offset follows a sine-eased
  ping-pong phase, and pointer drag writes the offset 1:1 and re-phases the
  drift from the release point.
- Artistic opportunity: the wide format turns looking into the work. The
  visitor does not get the venue in one glance; the slow drift and the scrub
  are the viewing, and the ring holds the center while the stage and the
  sculpture wait at the edges of the field.

Acceptance criteria (checkable):

1. The field is wider than the viewport and the viewport shows a window of it.
2. The bench ring reads centered like a target at the drift's home position.
3. The one yellow accent is findable as a locator.
4. Drift is slow and bounded: a full traverse takes tens of seconds, never a spin.
5. Drag scrubs 1:1 and the drift resumes from the release point.
6. No fisheye, no close-up cuts.
7. Desaturated field with warm string lights.

## Variants compared

- V1 (baseline): 10 sky bands, ring segments 16/14/12, sculpture as a leaning
  slab crossed by a near-horizontal bar, worn-path halo alpha 0.55, diagonal
  stage-to-ring path. Visual read found four misses: sky banding stripes,
  the sculpture read as a plus/cross, the path halo was too strong, and the
  diagonal path showed as a stray pale bar at the frame edge.
- V2: 30 sky bands, treeline amplitude softened (297 + rng*13), sculpture
  rebuilt as a leaning slab cut by one steep diagonal plus a small block,
  path halo alpha 0.32 and rx 480, diagonal path removed. Sky smooth,
  sculpture abstract, halo faint.
- V2b: same as V2 with ring segments 20/18/16 and longer spans
  (0.68 + rng*0.24). The ring reads more continuous and the target is
  stronger. Winner: V2b density adopted into the final build.
- Final polish: after rendering the field ends, the stage front face blended
  into the ground, so it was darkened to #4A3E2F with #6E5C46 boards and a
  lit deck edge.

## Acceptance measurements

Desktop 1280x900 (scale 1.0, visible window 1280 world units):

- Field width 2400 world units = 1.875 viewport widths. At 720x720 it is
  2.67 viewport widths; at 390x844 it is 5.77.
- Home offset 560; ring center (world x 1200) lands at screen x 640, the
  viewport center. Verified visually in desktop, mobile, and thumb renders.
- Yellow sculpture at world x 1560, 65.0% of field width, just right of the
  ring. At home on desktop it sits at screen x 1000 (78% of viewport width).
- Drift: offset follows (range/2)(1 - cos phi) with a 120 s out-and-back
  period. Peak speed 29.3 px/s at desktop (range 1120 x pi / 120 s),
  average about 18.7 px/s, one-way traverse 60 s, easing to zero at both
  ends. No spin, no wrap cut.
- Drag: headless harness test, 100 px drag right moved the sculpture
  centroid exactly +100.0 px (1:1). After release and 10 s of simulated
  drift, the offset matched the phase model within 2.5 px (fixed-timestep
  quantization). A large drag clamps at the field end (offset 1120,
  sculpture at screen x 438).
- No fisheye: flat orthographic window, no lens transform. No close-up
  cuts: one continuous window across the whole field.
- Palette audit: sky greys #8B959A to #A9AFB0, brick rgb(122,102,88) with
  plus/minus 11 jitter, wood browns, sage ground #7A7D6B. Only saturated
  elements are the sculpture #E2B200 and the warm bulbs #E9B45C.
- Determinism: thumb rendered twice with render-piece.js, cmp byte-identical.
  Seed 7 render differs, confirming ?seed= changes the field.
- Poster: thumb.png 720x720, 95,975 B after the refine round (was 88,674 B),
  under the 150 KB target. Decodes cleanly; the only text in the frame is
  the piece's own caption, bottom-left.
- Reduced motion honored (drift frozen, drag still works). No audio. Nothing
  blinks, so flicker is 0 Hz by construction.

Field-end renders (modified copies, offset 0 and offset 1120): the stage reads
fully at the left end (posts, roof beam, deck, boarded front), and the right
end shows the sculpture, the ring edge, and the lights rising to the wall end.

## Seed meaning

`?seed=N` re-seeds the mulberry32 stream (default 90107). It places clouds,
brick tone jitter, treeline jaggedness, bulb radii, ground patches, grass
tufts, bench segment gaps and spans, and sculpture tilt. The venue layout
(stage, ring, sculpture positions) is fixed; the texture changes. Same seed
gives the same field.

## Interaction

Drag to scrub the panorama. The field follows the finger 1:1; the automatic
drift pauses while the hand is down and resumes from the release point when
the hand leaves. No tap action, no click-to-reload. Watch-only is also a
complete viewing: the drift crosses the whole field on its own.

## Refine round (fly gate, 2026-12-04)

Gate passed the artwork but found one miss: the piece carried no visible
caption. Every shipped sibling shows number, title, formula date, and
interaction hint visibly, and 901 had only the `<title>`, so the drag
interaction was undiscoverable. Fix, artwork otherwise untouched: a caption
drawn in screen space at the end of `draw()`, after the world transform is
reset to the DPR identity, so it stays fixed to the viewport while the field
drifts and scrubs. Bottom-left over the ground at (14, H-26) and (14, H-10),
12px system sans, title line `#EDEBE3` 600 weight, hint `#CFCDBF`, soft dark
shadow for legibility on the sage ground. Text: "No.901 – Pan Cel
2004 · 06 · 30" / "Drag to look across the field." No em dash. No RNG, seed,
field, drift, or interaction code touched.

Verification: re-rendered 1280x900, 390x844, 720x720. Caption legible in all
three, bottom-left over plain ground, clear of the bench ring, the sculpture,
and the string lights at every size. Pixel diff new vs old thumb frame one:
0.000% outside the caption strip (y < 680); the only change is the caption.
Fixedness check: a render with the field shifted to offset 0 moved 74.05% of
field pixels while the caption's bright-core bounding box stayed identical
(x 15–160, y 686–709). New thumb.png 95,975 B, still under the 150 KB target.

## Gallery note (hint line, for pieces.json)

"A riverside amphitheater stitched into one wide pan cel, the bench ring
holding the center like a target. Drag to look across the field."

The same caption is drawn visibly in the piece itself (see refine note
above): number, title, formula date, and the drag hint, fixed bottom-left.

## Deviations

- The drift is a sine-eased ping-pong (out-and-back, 120 s full cycle) rather
  than a one-way loop, so there is no wrap cut; the head-turning reversal is
  the turnaround.

## Warts

- At the home position the stage is entirely out of frame on desktop (only
  one post peeks at the left edge); it is discovered by drifting or scrubbing
  left. Inherent to a panorama wider than the viewport, and the poster
  likewise shows ring plus sculpture, not the stage.
- On tall phones the field is very zoomed (visible window 416 world units);
  the ring reads as a large target slice and the wall and sky bands are thin.
  Full-bleed per the house rules for field-like pieces.
- The pale worn-path ellipse still reads slightly as a halo under the ring;
  kept faint (alpha 0.32) because it grounds the ring as worn ground.
- The drift starts toward the sculpture (right) from home, not toward the
  stage; the direction is arbitrary in a ping-pong.
- The treeline reads as low hills rather than a tree line; acceptable as a
  riverside horizon.

## QA log

- Rendered with node ~/workspace/tools/render-piece.js: qa-desktop.png
  1280x900, qa-mobile.png 390x844, qa-thumb.png 720x720, thumb.png 720x720.
  All listeners registered (pointerdown/move/up/cancel, visualViewport and
  window resize).
- Read-back, desktop: ring centered as a target, yellow sculpture right of
  it, warm string lights on the brick wall, overcast sky, stitch seams faint
  and vertical, no text.
- Read-back, mobile: ring medallion centered, bench arcs fill the frame as a
  target slice, lights and wall legible, nothing clipped badly.
- Read-back, thumb: ring, sculpture, lights, and wall all legible at 720x720.
- Refine round 2026-12-04: re-rendered all three sizes after the caption fix;
  caption legible bottom-left at 1280x900, 390x844, and 720x720, clear of the
  ring, sculpture, and lights; frame-one pixel diff vs the pre-refine thumb
  is 0.000% outside the caption strip.
