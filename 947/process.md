# No.947 - The Blinds

HG5, PP1331, study #271 harry-gruyaert, mechanism M5 (glass as the
optical layer: the glass crops, it does not double the world). Date:
2004 · 08 · 15.

## Brief

Subject: a neon-pink dusk street interior seen through a full frame of
venetian blinds. The blinds are the composition's geometry; the street
behind is secondary, blurred life drifting past in strips.

Visual principle: the optical layer carries the rhythm. Horizontal
slats cut the neon-pink dusk into strips; three light-leak bands and
two cords run vertically through the layer, so the frame is a grid the
eye cannot leave. The scene behind is low frequency on purpose: a
pink sky, dark building masses with lit windows, sodium streetlight
pools, traffic smears, pedestrian blurs. Nothing behind the glass has
a hard edge, because the glass, not the street, is in focus.

Computational mechanism: two render passes. The scene pass draws the
dusk street as soft gradients and smears, pre-desaturated toward dusk
blue with a cool wash, so it reads as out-of-focus life. The optical
pass draws the blinds over it: 16 slats, each a lit pink face over a
blind-shadow black face, drawn in segments interrupted by the
light-leak bands, so at a leak the scene shows through unobstructed.
Drag maps only to the optical layer: horizontal drag slides it up to
120 px, and the leak bands, cords, and horizontal tint travel with it
while the scene never moves, so the street re-crops itself. Slat tilt
follows drag velocity (up to 0.45 rad): tilt shortens the slats'
projected height, so the gaps widen from 0.36 to 0.42 of the pitch and
the lit face grows from 0.45 to 0.93 of each slat. On release a damped
spring (k 90, c 16) locks the layer to the nearest 40 px detent and
the tilt eases back to level.

Artistic opportunity: Gruyaert's Las Vegas ice cream parlor 1982 is
the extreme of M5: the entire frame is seen through venetian blinds
at neon-pink dusk, and the blinds are not in front of the picture,
they ARE the picture's rhythm. This piece turns that into a render
pass with a handle: slide the layer and the whole image re-crops
itself, without ever resolving into a window you look through cleanly.

Driver in one sentence: a neon-pink dusk only exists because the
blinds are cutting it into strips, and dragging the optical layer
slides the light leaks across the street so the whole image re-crops
itself while the scene behind never moves.

## Acceptance criteria, measured

Measured with a node harness driving the piece's __qa hook (720x720,
seed 947, variant 1), plus pixel diffs on the rendered canvas:

1. Slat geometry: 16 slats, pitch 42.31 px, gap fraction 0.36 at
   rest, 0.424 at tilt 0.45 rad; lit face fraction 0.45 at rest,
   0.928 at max tilt. The blinds carry the rhythm at every state.
2. Drag response: slow drag +100 px moves the layer +90 px (0.9
   factor, as specced); fast drag +200 px in 60 ms gives velocity
   2,271 px/s and tilt target 0.45 rad, tilt 0.09 rad after one
   60 fps step; offset clamps at +-120 px on a +400 px drag.
3. Spring settle: release from ox 120 settles on detent 120 in
   0.75 s, tilt to 0.0001, and holds with 0.0000 drift over 60
   stepped frames. A small drag of +15 px returns to detent 0.
4. Scene independence: 10 s of phase moves the headlight streaks
   +0.30 of stage width (one wraps), ox and tilt unchanged; dragging
   ox from 0 to 80 leaves the traffic positions bit-identical; the
   leak bands travel exactly with the layer (delta 80.0 px for
   ox +80). The drag touches only the optical layer, never the scene.
5. Visible effect: dragging ox 0 to 80 changes 14.26% of pixels;
   tilting 0 to 0.45 changes 48.08%; 20 s of scene phase changes
   1.15% (slow drift behind the slats, as specced).
6. Determinism: two 720x720 renders with seed 947 are byte-identical
   (md5 3459322f9dfcab461b79f6060e0c5980, both).
7. Caption legible at 1280x900, 390x844, and 720x720, inspected
   visually. Caption wraps to four lines so the hint fits at 390
   wide. Phones are full-bleed; desktop is a centered square on a
   dusk ground.
8. Poster 720x720, 147,682 bytes, under the 150 KB target; caption
   suppressed in poster mode (?poster=1); poster read back and
   decodes. Rendered with seed 1 per the poster instruction, so its
   window dressing differs slightly from the default seed 947 view;
   the composition is the same.
9. Zero em dashes in index.html and process.md (grep checked); no
   Date.now in the piece (frame one is a fixed phase, never a wall
   clock).

## Variants tried

V1 (chosen): 16 slats, slat 0.64 of pitch, neon pink #ff2e7e, 3 light
leaks. The rhythm is the picture and the pink dusk still reads through
the gaps.
V2: 20 slats, slat 0.70 of pitch, deeper pink #e91e63, 2 light leaks.
Finer and more elegant, but the gaps narrow to 0.30 of the pitch and
the scene nearly vanishes behind the blinds; rejected.
V3: 13 slats, slat 0.58 of pitch, brighter pink #ff3c8c, 4 light leaks.
Shows the most street, but the slats get chunky and 4 leaks plus 2
cords make 6 verticals, busy; the lit windows read as big poster
blocks; rejected.

Refine round on V1: the sun moved from x 0.30, where the left
building hid it, to x 0.50 in the center gap; the sky pink was carried
higher so it reads through the gaps; lit-window probability raised;
streetlight pools, traffic streaks, and shop glass brightened; the
phone stage made full-bleed instead of a centered square with empty
bands above and below; the caption wrapped to four lines after the
hint overflowed the 390 px frame; a faint neon rim added to the
pedestrian blurs so they read as backlit bodies.

## Warts

- Scene motion is subtle: 20 s of phase changes 1.15% of pixels.
  The traffic smears move slowly behind the slats, as specced, but a
  visitor watching for ten seconds may not notice the street moving.
- The sun reads as glow rather than a disc: the slats chop it into
  strips, so the pink sky block in the center gap is rectangular and
  the disc itself never resolves.
- Pedestrians are faint smudges even with the neon rim; they read at
  desktop, barely at phone width.
- The last caption line crosses the 0.52 leak band; the halo under the
  text keeps it legible, but the band passes behind the words.
- At max tilt the lit face reaches 0.93 of the slat, so the slat
  nearly flattens visually; the tilt read is strong, the slat read
  thins for a beat.
- The poster is seed 1, not the default seed 947 view, so its window
  dressing differs slightly from the gallery piece.

## Interaction

Drag horizontally to slide the blinds layer; the street behind
re-crops itself as the light leaks travel across it. Slats tilt with
drag velocity. Release to spring to the nearest detent. The drag
touches only the optical layer, never the scene. No tap, no reseed,
no reload, no audio. ?seed=N selects a variation, ?variant=1..3
selects a build variant, ?poster=1 renders without the caption.

## Gallery note (draft)

Drag to slide the blinds; the street behind re-crops itself.
