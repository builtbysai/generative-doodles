# No.930 - Shadow Is the Figure

AW4, PP1314, study #269 alex-webb, mechanism M4 (shadow and mirror as
subjects: the dark is the figure). Date: 2004 · 07 · 29.

## Brief

Subject: a street cut by hard shadow. The lit half is ordinary; the shadow
half holds the picture. Two walkers cross the frame, a cyclist and a figure
with an umbrella live in an inset mirror at the edge, and a puddle carries a
reflection of a walker who is not in the frame.

Visual principle: one harsh midday key against shadow-zone ultramarine.
The shadow bisects the frame diagonally. The subject in shadow is more
prominent than the lit one, because the question lives in the dark. Mirrors
and puddles double the space and run their own weather.

Computational mechanism: a sun-angle control (s, 0 to 1) drives the shadow
geometry. The shadow edge is one straight diagonal, x = edge + (y - 0.5) *
tan(slope), and the edge sweeps with the sun: u = distance from noon,
edge = lerp(1.02, 0.45, u^0.35). Morning the shadow lies right of the edge,
evening left of it, noon it shrinks to nothing, so the shadow side flips at
noon and the subject changes from the right figure to the left figure. Each
figure is drawn flat first, then redrawn vivid and clipped to the shadow
polygon, so only the part of a body standing in the dark steps forward.
The mirror inset runs its own event on its own phase m, independent of s.

Artistic opportunity: Webb's M4 as a playable inversion rule. The viewer
moves the light and watches the figure-ground flip, instead of being told
about it. The mirror is a second camera inside the frame, with figures that
need not exist on the street.

Driver in one sentence: a drag-driven sun angle sweeps one hard diagonal
shadow across a street, and each figure's prominence is a function of how
much of its body stands in the shadow, while an inset mirror at the edge
runs its own independent reflection event.

## Acceptance criteria, measured

Measured with a node harness driving the piece's __qa hook (pixel sampling
on the rendered canvas, 720x720, seed 930, variant 1):

1. Shadow coverage of the stage: s=0 gives 0.524, s=0.22 gives 0.420,
   s=0.5 (noon) gives 0.060, s=0.78 gives 0.583, s=1 gives 0.481.
   The shadow bisects the frame diagonally at both flip states and nearly
   vanishes at noon, as the model intends.
2. Prominence flip, skin luminance delta and shirt chroma delta (R minus B)
   against background sampled on the same side of the shadow edge:
   at s=0.22 figure B is vivid (skin 120, chroma 177, coverage 1.00) and
   figure A is flat (skin 36, chroma 11, coverage 0.00); at s=0.78 the
   relation reverses (A skin 135, chroma 176, coverage 1.00; B skin 37,
   chroma 11, coverage 0.00). Criterion was vivid chroma at least 100 with
   skin at least 50, flat chroma at most 40 with skin at most 60: passed
   with margin at both states.
3. Mirror independence: the mirror holds 2 figures (cyclist at mirror
   x 0.2925, umbrella figure at mirror x 0.6247), positions identical at
   s=0.22 and s=0.78; in stage coordinates they sit at x 0.865 and 0.921,
   at least 0.15 stage width from either street figure (0.28 and 0.70),
   and neither exists on the street.
4. Hold on release: after a simulated drag and pointerup, s settles on
   sTarget within 0.001 and does not move across 60 stepped frames.
   Verified true at s=0, 0.22, 0.5, 0.78, 1.
5. Determinism: two 720x720 renders with seed 930 are byte-identical
   (md5 d1b5d740810bd999bb478f8539779deb, both).
6. Caption legible at 1280x900, 390x844, and 720x720, inspected visually.
   Caption ink flips with the shadow at the caption point.
7. Poster 720x720, 92,364 bytes, under the 150 KB target; caption
   suppressed in poster mode (?poster=1); poster read back and decodes.
8. Zero em dashes in index.html and process.md (grep checked).

## Variants tried

V1 (chosen): slope 20 deg, shadow alpha 0.80, mirror width 0.17,
shirt #c33b21. Full flip at both states, chroma 177, diagonal reads.
V2: slope 28 deg, shadow alpha 0.86, mirror width 0.20, shirt #b32e18.
Figure B straddled the shadow edge at the default state (chroma 119),
a nice half-lit moment but a weaker flip; rejected.
V3: slope 14 deg, shadow alpha 0.72, mirror width 0.15, shirt #d04a28.
Full flip (chroma 203) but the edge read too vertical, less diagonal
drama; rejected.

Refine round on V1: figures rebuilt from rectangles to real silhouettes
(shoulder flare, waist pinch, striding legs with feet, arm outside the
coat, distinct hair); puddle outline fixed from a circle to a true
ellipse and the reflection broken into ripple strips; sun disc pinned
to the top edge half-clipped so it never sits on the caption; wall
dressed with a drainpipe and a torn poster; distant walker given a
mid-tone coat; manhole moved clear of the distant walker; phone bands
dressed (brick courses up the tall wall, cracks and a drain grate down
the street below the stage).

## Warts

- At noon (s=0.5) the shadow nearly vanishes and the frame goes flat for
  a moment mid-drag. Intended (the sun crosses overhead) but the flat
  instant is real; the default state s=0.22 keeps the bisect.
- The manhole ring still sits near figure B's feet; it reads as a ring on
  the asphalt, acceptable as street furniture.
- Figures are flat vector walkers; the arm reads as a thin diagonal with
  a dot hand at small sizes.
- The mirror cyclist's wheels slightly overlap the umbrella figure at the
  default mirror phase.
- On phones the shadow edge terminates at the stage top (the wall band
  above stays lit); accepted so the caption stays legible.
- The caption ink flips with the shadow at the caption point; on phones
  the caption sits on the lit wall band above the stage, so it is always
  dark ink there.

## Interaction

Drag horizontally to move the sun; the shadow sweeps the frame and the
figure in the dark steps forward. Release to hold the reading. No tap,
no reseed, no reload, no audio. ?s=0..1 sets the starting sun angle,
?variant=1..3 selects a build variant, ?seed=N selects a variation,
?poster=1 renders without the caption plate.

## Gallery note (draft)

Drag to move the sun; the shadow sweeps the frame and the figure in the
dark steps forward. Release to hold the reading.
