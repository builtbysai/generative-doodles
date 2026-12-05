# No.927 - Five Planes Deep - process notes

Study #269 alex-webb, prompt AW1 / PP1311. Date 2004 · 07 · 26.
Gallery note: "Five planes, each with its own event, play on independent clocks; the combination never repeats. Watch only."

## Driver (one sentence)

Five depth planes, each carrying its own small event on its own incommensurate clock, stacked edge to edge so the eye travels into the frame and back out while no plane ever occludes another plane's event.

## Brief

- Subject: a street corner built in depth, after Alex Webb. Foreground dog crossing, midground vendor behind a glass case of colored jugs, background painted wall with a figure in a window, farther a vehicle passing, farthest the street dissolving into haze.
- Visual principle: M1 layered composition (five or six planes, whole frame occupied, one small event per plane, eye led in and through), M3 color as structure (hot reds, sky blues, dusty terra cottas set against deep shadow, chrome highlights, painted-wall ochre), M4 hard shadow bisecting the wall with the subject inside the dark.
- Computational mechanism: five z-layers, each with its own event script driven by a pure function of time on its own period (dog 9 s, vendor 11 s, window 13 s, vehicle 17 s, haze 23 s); parallax only within layers, no camera movement; an occupancy check per horizontal band keeps every region above a minimum fill.
- Artistic opportunity: the combination never repeats. The five clocks are pairwise incommensurate, so the corner is a different picture every few seconds, and the eye keeps travelling in and out looking for the next coincidence.

## Acceptance criteria, measured (seed 927, harness /tmp/qa927-harness.js, pixels /tmp/qa927-pixels.js)

(a) Five planes, each with a distinct event: dog crosses, vendor lifts a jug, window figure shifts, vehicle passes, haze breathes. Harness PASS on all five motion checks.
(b) Clocks pairwise incommensurate: periods 9, 11, 13, 17, 23 s; combined repeat 9 x 11 x 13 x 17 x 23 = 503,217 s, about 5.8 days. Harness PASS.
(c) Event regions disjoint: the five event bounding boxes (stage fractions) do not intersect. Harness PASS. Haze 0.12-0.20, window 0.22-0.44, vehicle 0.46-0.58, vendor 0.60-0.88, dog 0.88-1.00 in y.
(d) Occupancy: on the 720x720 render, detail pixels (local vertical contrast over 18) per horizontal band are 6.91%, 8.06%, 11.09%, 3.63%, 8.17% for bands 0-0.2 through 0.8-1.0, all above the 1.5% floor; distinct quantized colors per band are 61, 93, 95, 109, 78. PASS.
(e) Frame one deterministic: pixel hash of frame one rendered twice is identical (7116e007f4390ac3208a35a3153ffa0b both runs); seed 42 gives a different frame (32a2ea29ba8513948e11050ccd997d71). PASS.
(f) Event motion, measured by hooks: dog x moves from 0.296 to 0.976 across one crossing, spread 1.02; vendor lift cycles 0 to 1 (1, 0.199, 0, 0, 0.322 at t = 0, 3, 4.5, 6, 9); window sway cycles 0, 1, 0, -1; vehicle x moves 0.367 to -0.048 and back, spread 1.245; haze alpha cycles 0.3, 0.4, 0.3, 0.2. PASS.
(g) Frame one is fully composed: dog visible mid-crossing at x 0.296, jug held up (lift 1.0), vehicle mid-frame at x 0.367. PASS.
(h) Poster: 720x720 PNG, 103,653 bytes, under the 150 KB target, decodes. Caption kept in the poster; it sits in the sky and does not harm the composition. PASS.

Fixed first-frame phase: t = 0, dog at 35% of its crossing, jug held up, vehicle at 55% of its pass, window figure centered. The loop runs ambient time from t = 0 onward; reduced-motion visitors keep the frozen t = 0 frame. An optional ?t= deep-link sets the starting clock (used for QA renders); it defaults to 0 and changes nothing about the piece.

?seed= meaning: the seed (default 927) lays out the wall patches, birds, jug widths, tower position, sign bars, distant pedestrians, and the dog's back spot; a different seed gives a different corner on the same five planes. ?variant=1..3 selects a build variant. ?poster=1 renders without the caption plate.

## Variants compared

- V1 (shipped): dog 9 s, haze 0.30, ochre wall, red vehicle, dog 0.100 tall. Hot reds against ochre, strongest Webb palette of the three.
- V2: dog 7 s, haze 0.50 heavy, deep wall, blue vehicle, dog 0.085. The heavier haze dulled the far plane into a grey bar and the smaller dog lost presence in the foreground.
- V3: dog 11 s, haze 0.18 light, pale wall, yellow taxi, dog 0.115. The larger dog reads well and the taxi is charming, but the pale wall washes out the mural and the red sign, and the light haze thins the far plane.

## Refinements after the first V1 render (all from visual inspection, not from the algorithm)

- The dog dissolved into the dark foreground: a dark silhouette on a dark street. Fixed by lightening the foreground street (58,44,32 to 104,80,56), adding a warm sunlit pool across the dog lane, and a warm rim light along the dog's back and head.
- The haze silhouettes at 0.85 alpha read as a heavy dark bar above the wall. Softened to 0.72.
- The mural figure's raised arms were too thin to read as arms. Thickened from 0.06 to 0.084 of figure height.
- Frame one first had the dog and the vehicle off screen (dog x -0.18, vehicle x 1.28). Phase offsets added so frame one is fully composed: dog at 35% of its crossing, jug held up, vehicle at 55% of its pass.
- The haze event rect first overlapped the window rect by 0.02 in y. The visible haze band really ends at the wall top (y 0.20), so the veil, silhouettes, and distant pedestrians were all moved to end at 0.20 and the rect corrected.

## QA renders inspected

- 720x720 (frame one, V1 refined): all five planes present and legible, dog reads with rim light and red collar, vendor lifts the blue jug, window figure in warm light, red van mid-pass, haze soft over distant blocks. Caption legible in the sky. PASS.
- 720x720 (t = 5): dog exiting right, vehicle exiting left, window figure's hand raised to the glass at the lean peak, jug back in the case with all five slots full. Events move independently, nothing tangles. PASS.
- 1280x900 (frame one): centered square holds, caption legible, dog reads at large size, all planes present. PASS.
- 390x844 (frame one): full-bleed phone layout, stage centered vertically, sky above and foreground below, caption at the viewport top, all events present and legible. PASS.

## Warts

- At moments when two planes are both off screen at once (for example t = 5, dog exiting right while the vehicle exits left), the frame leans on the three remaining planes. That is inherent to independent clocks, and the wall, window, and vendor carry those seconds.
- The vendor's face is a featureless disc and the arm is a single diagonal stroke; the figure reads as a pictogram at small sizes, consistent with the window figure and the mural, but it is the least modelled figure in the piece.
- The distant pedestrians are 2 to 3 pixel figures; they read as texture in the haze rather than as people, which is the intent, but they will not survive a small thumbnail.
- The mural figure is deliberately flat and pictogram-like; at a glance it can read as a stick figure rather than a painting, though the faded red and the painted sun beside it anchor it to the wall.

## Interaction

Watch only. No tap, no drag, no reseed, no reload, no audio. The piece is a corner to stand at, not a system to disturb.

## Dedupe

This is a depth-stack with five independent plane events. It is NOT No.919 "The Same Street, Every Day", which is a locked-plate time-lapse with a crowd and a slow walker driven by days and seasons. No shared mechanism, no shared layout, no shared clock.
