# No.923 – Remove From the Frame

Prompt DS5 / PP1307, study #268 dante-sisofo (M5, edit by removing until only
the essence reads at thumbnail scale; he edits on an iPad Pro in a 3x3 grid
and pins small prints to the wall; if it does not read at thumbnail scale, it
is not the image). Gallery date 2004 · 07 · 22. Gallery note: "The street
simplifies itself until only the essence remains. Watch only."

## Driver

A layered street-scene compositor runs a simplification pass that deletes
elements least-essential-first until the survivors read at thumbnail scale,
then the next full scene begins.

## Mechanism

Three seeded street scenes cycle on a 12.3 s clock. Each scene is a full
high-contrast B&W street: three background buildings with window grids, a
wall with one soft blur, a tower, a snake, two hands, a black face, plus
street furniture (trees, lamppost, bus stop, car, hydrant, pedestrians,
crosswalk, birds). Every deletable element carries a legibility score; the
pass removes them in ascending score order, one every 0.7 s, each dissolving
over 0.5 s into white space (deletion is white, never black). The five
survivors, tower, snake, hands, face, wall with one blur, hold the frame for
3.0 s; the scene then fades to white over 0.8 s and the next scene begins
full. Layout is in stage fractions, so the composition is field-like and
full-bleed on phones and a centered square on paper ground on desktop.
Caption plate inside the frame: title, date, "Watch it simplify".

## Interaction

Watch only. No tap, no drag, no reseed, no audio.

## Acceptance criteria - measured (node harness /tmp/qa923.js, via window.__qa)

1. **Removal order follows legibility scores ascending.** 11 deletables in
   the shipped variant, scores 0.05 to 0.85, starts 1.0 s to 8.0 s:
   windows 0.05/1.0, birds 0.10/1.7, crosswalk 0.18/2.4, pedestrians
   0.32/3.1, hydrant 0.38/3.8, trees 0.42/4.5, lamppost 0.46/5.2, car
   0.52/5.9, busstop 0.58/6.6, buildings 0.72/7.3, street 0.85/8.0.
   Scores and starts both strictly ascending. PASS.
2. **End-state thumbnail legibility: exactly the five survivors read at
   80x80.** End state at t=10.0 s, all 11 deletable alphas 0. Downscaled to
   80x80 with the caption cropped, threshold 140: 5 dark components
   [683, 155, 99, 50, 46] px (tower, snake, hand, hand, face), ink fraction
   0.184. At threshold 230 the wall reads as one pale block merged with the
   snake (849 px) beside the separate tower (711 px). The same 5-component
   count holds at desktop 1280x900 [424, 110, 70, 36, 34] and phone 390x844
   [699, 96, 51, 25, 24], and in scenes 1 and 2 ([677, 159, 97, 50, 48] and
   [621, 157, 99, 51, 50]). A visual check of the 80x80 downscale confirms
   tower, face, snake, two hands, wall with blur all legible. PASS.
3. **Cycle restarts with a full scene.** Cycle length 12.3 s
   (1.0 full hold + 10 x 0.7 gap + 0.5 dissolve + 3.0 essence hold + 0.8
   dip). At t=12.3 (scene 1, phase 0) all 11 deletable alphas are 1 and the
   rendered frame is a full scene (ink200 0.358, vs 0.362 at frame one).
   The dip works: at t=12.0 mean luminance 228.0 (paper 243), ink140
   0.0125, the frame nearly white before the cut. PASS.
4. **Frame one is deterministic and ?seed= changes the variation.** Two
   independent 720x720 renders of frame one: md5
   49b238eee2d569b822b3d91becf1ddb9 both times; ?seed=42 gives
   f63ebf40fcd5bd5884c97e4b745193fd. The house renderer agrees byte for
   byte at 1280x900 (md5 165253547174216b15eb6554bf1fae52, harness and
   render-piece.js identical). PASS.
5. **Poster is the end-state frame, reproducible, under target.** Poster is
   the t=10.0 s end-state render at 720x720, 37,905 bytes (under the
   150 KB target), md5 13db23e5c403bb156a6547e9022973da, identical across
   three independent renders. No text, badges, or UI chrome in the poster
   beyond the in-piece caption, which is part of the artwork. PASS.
6. **Caption legible at desktop and phone widths.** Caption fs 18 px at
   1280x900, 14 px at 720x720, 11 px at 390x844. Tower cap clears the third
   caption line by 10 px at desktop, 11 px at 720, 37 px on phones.
   PASS.

## Variants compared (720x720 renders, inspected)

- **V1** (15 deletables, gap 0.9, dissolve 0.7, essence 1.00x, hold 2.5,
  cycle 17.8 s): densest full scene. End-state ink200 0.1603, components
  [608, 152, 80, 39, 39]. Rejected: the banner reads as an odd swoosh/dart
  in the full scene, the fence adds a second black band at the tower base,
  and the 17.8 s cycle drags.
- **V2** (11 deletables, gap 0.7, dissolve 0.5, essence 1.12x, hold 3.0,
  cycle 12.3 s): leanest full scene, boldest survivors. End-state ink200
  0.1736, components [683, 155, 99, 50, 46]. Cleanest frame one, tightest
  cycle, longest essence hold. KEPT.
- **V3** (15 deletables, gap 1.1, dissolve 1.0, essence 0.90x, hold 2.0,
  cycle 20.7 s): smallest, loosest essence. End-state ink200 0.1440,
  components [557, 135, 64, 33, 32]. Rejected: the survivors read smallest
  at thumbnail and the 20.7 s cycle feels like waiting.

## Fixes during the build (refine rounds, all re-measured)

- Trees were black and sat on the snake path, merging into one black mass
  in frame one. Trees are now mid grey and shorter (0.15h); the snake
  reads through them.
- The car was black and merged with the tower base. Now mid grey, moved
  right to x 0.26-0.46, reads as its own object.
- The hydrant was black and read as a stray mark beside the hands. Now mid
  grey, moved to the right edge (x 0.95).
- The wall blur was invisible: the radial gradient was created in absolute
  coordinates and then drawn inside a translate/scale transform, so its
  centre landed off-canvas; it also sat under the snake head. Fixed by
  creating the gradient inside the ellipse transform in local coordinates,
  moving the blur centre to (0.84, 0.40), and strengthening the stops
  (centre 0.72, mid 0.38). Measured: blur centre RGB 151, edge 181, wall
  226.
- The caption collided with the tower cap at desktop (third line struck
  through by the cap). Tower top moved 0.16 to 0.20; cap now clears the
  caption by 10 px at desktop.
- In scene 1 the snake tail touched the tower, merging them into one
  component at thumbnail (4 components, not 5). Snake start moved 0.28 to
  0.32; all three scenes now measure 5 components at end state.

## Warts

- The hands are stylized (chunky tapered fingers, angled thumbs): clearly
  hands at thumbnail, slightly mitten-like at full size.
- The car right wheel touches hand 1's thumb; reads as the hand in front
  of the car, which is the intended layering, but the contact is tight.
- On tall phones the tower goes spindly (about 9:1) and the hands read
  small, with empty paper in the lower third of the end state; the full
  scene fills the phone better than the end state does.
- V2 drops banner, fence, awning, and seams, so the full scene is leaner
  than the prompt's densest reading; the trade is a cleaner frame one.
- The three pedestrians are identical lollipop figures.
- The dip fades to white and then cuts hard to the next full scene; there
  is no fade-in, by design.
- The face is a graphic black circle with two white eyes and a short
  mouth; it verges on a smiley at thumbnail size, saved by the flat mouth
  and the black-on-white severity of the frame.
