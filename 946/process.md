# No.946 - One Plane

Prompt HG4 / PP1330, study #271 harry-gruyaert (M4, the same-plane
doctrine: "I put on the same plane human beings, animals, the forces
of nature, the lights... all the power and beauty of our world." And:
"I am not at all in the tradition of humanistic photography... To me,
people are not the most important thing in the frame.")
Gallery date 2004 · 08 · 14. Gallery note: "Watch only: people, dog,
truck, and shadow all stand on one plane."
Caption: "No.946 - One Plane", "2004 · 08 · 14", "Watch only".
Default seed 946. ?seed=N selects a variation; ?t=S sets the starting
phase in seconds (QA / deep link only, default 0); ?variant=1..3
selects a build variant (default 1); ?poster=1 renders the scene
without the caption plate, for the poster.

## Brief

Subject: a street at mid-distance where a person, a dog, a red
truck, a long shadow, a shaft of light, and a teal wall of color all
stand on one plane. Nobody is the protagonist. The frame edge does
the only cropping.

Visual principle: flattening of ontology. Every agent is a flat
silhouette-block or a flat color field with the same edge sharpness,
the same flat fill, and no drop-shadow heroics: black figures, red
truck, teal wall, ochre ground, white sky, one pale shaft of light.
The shadows are cast shapes on the ground, load-bearing material of
the same rank as the figures that throw them, never decoration.

Computational mechanism: a 1200 by 900 logical scene (4:3) drawn from
closed-form functions of t. Three seeded walkers drift at walking
pace in alternating directions and wrap at the frame edges; a dog
crosses on a fixed 48 s period and sits mid-frame at t=0; a shadow
length factor runs a 240 s triangle wave, lengthening from 0.70 to
1.50 over 0 to 120 s, and drives the building shadow, the truck
shadow, and every figure shadow from the same clock; a light shaft
cuts one pale diagonal band across wall and ground. All motion is a
pure function of t, frame one is fixed at t=0.

Artistic opportunity: the piece is Gruyaert's doctrine made
watchable as a system rather than a photograph. The visitor watches
a street where nothing is more important than anything else, and the
only event is a shadow slowly lengthening, which is itself one more
agent on the plane.

Driver: a street where a person, a dog, a truck, and a shadow all
weigh exactly the same.

## Interaction

Watch only. No pointer handlers, no buttons, no reseed, no audio, no
microphone APIs. The hint line reads "Watch only".

## Layout decision

The scene is a composed 4:3 frame, so it keeps its shape on every
screen: centered on desktop, and on phones the full 4:3 stage at full
width, centered vertically, with the page ground in the piece's own
sky color. A cover crop was tried first and cut the truck out of the
phone frame entirely, so full-bleed is wrong here. The caption plate
sits in the sky band above the stage on phones, and inside the sky
area at the stage top-left on desktop.

## Variant comparison

V1 (default): 3 walkers, truck right, light shaft from upper right,
one window. Chosen. The frame balances: doorway left, sign center,
window right, truck parked against the wall, walkers spread, dog
mid-frame, shaft and building shadow crossing the ground in opposite
diagonals.

V2: 4 walkers, truck left, shaft from upper left, two windows.
Rejected. The truck covers the doorway, the frame crowds left, and
the second window adds a note the scene does not need.

V3: 2 walkers, truck center-right, no shaft, dog on a 36 s period.
Rejected. Without the shaft the wall reads flat and the frame feels
empty, and the bag walker lands directly in front of the truck's
front wheel, so the wheel reads as a ring around his body.

## Acceptance criteria (measured)

1. No faces. Figures are built from filled primitives (disc head,
   block torso, quad legs) and the code draws no facial features
   anywhere. Visual check at desktop, mobile, and thumb: no face
   reads. Pass.
2. No front-facing figures. All walkers and the dog are drawn in
   profile by construction (head disc offset forward, one stride
   pair, muzzle block on the dog). Visual check at all three sizes:
   no figure faces the viewer. Pass.
3. No figure larger than its context. Max walker height 108.5 px,
   12.06 percent of the 900 px stage height; the other two are 107.0
   and 107.2 px. Minimum cast shadow length 124.9 px exceeds the
   tallest walker; dog 42 px against a 124.9 px shadow; truck 130 px
   tall against a 205.8 px shadow slab. Pass.
4. Equal visual rank. Flat fills only, no blur, no drop shadows on
   figures; only flat cast shadows at alpha 0.12 to 0.18, and the
   shaft at alpha 0.10. Pass.
5. Walking pace. Walker crossing times 27.0, 31.1, and 31.0 s across
   the 1200 px stage. Pass.
6. Dog crosses. Fixed 48 s period, at x=600 (mid-frame) at t=0, so
   the poster frame always holds the dog. Pass.
7. Shadow lengthens. Shadow factor 0.70 at t=0, 0.90 at 30 s, 1.10 at
   60 s, 1.30 at 90 s, 1.50 at 120 s, monotonic increasing over 0 to
   120 s. Visually confirmed: the building shadow reach grows from
   302 to 510 logical px and the truck shadow visibly extends between
   the t=0 and t=120 renders. Pass.
8. Determinism. Frame one rendered twice, md5-identical
   (91554c51a5916539c4862a98ca37082b). No Date.now anywhere in the
   piece. Pass.
9. Poster. 720 by 720, 22,741 bytes, under the 150 KB target,
   rendered with seed arg 1&poster=1, caption suppressed, no badges
   or UI chrome. Read back and verified decoding. Pass.
10. Caption legible at 390 wide. Mobile plate 140 by 43 px, title
    13 px, sub 10 px, verified in the 390 by 844 render. Pass.
11. No AI-signature copy, no em dashes in visible copy. Grep: 0 em
    dashes in index.html and in this file. Pass.

## Build-time check

The build-time check from the prompt is enforced by construction and
by the measurements above: any rendered face or front-facing figure
fails the build. The figures have no face-drawing code path at all,
and the profile construction is fixed in drawWalker and drawDog, not
a seeded choice, so no seed can produce a facing figure.

## QA

Rendered with node tools/render-piece.js at 1280 by 900, 390 by 844,
and 720 by 720 (poster mode), all inspected. Frame one at t=0,
t=60, and t=120 rendered and compared: walkers drift, the dog
crosses, shadows lengthen, nothing approaches the camera. Seed 1
poster render md5 eb2aa303bd22f1cbb5f573c35fd9db4a. One fix round
during the build: the first walkers read as stick figures (narrow
torso, stroke legs), so they were rebuilt as solid blocks (torso
0.20 heights wide, legs as filled quads) and the building shadow was
narrowed and lightened (reach 120 plus 260 times L, alpha 0.12)
after it read as a second dark field. The bag on the middle walker
was moved to touch the torso after it floated free.

## Warts

- At t=120 the two left walkers coincide near the left edge and read
  briefly as a walking pair, one behind the other. They separate
  within seconds because their speeds differ.
- The dog is half clipped by the frame edge at t=24, 72, and 120 as
  it enters from the left. By design: the frame edge does the only
  cropping.
- On tall phones the 4:3 stage sits mid-screen with wide sky bands
  above and below. The whole scene stays visible, which is the trade
  against full-bleed.
- The middle walker's bag reads as a small square at thumbnail size.
- The truck shadow is a plain trapezoid slab, and the window is a
  flat pale grid. Both are intentional flat color, but they are the
  least finished shapes in the frame.
