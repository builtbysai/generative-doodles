# No.933, Slant Rhymes (AW7, PP1317, study #269 alex-webb)

Date: 2004 · 08 · 01

## Brief

Subject: the floor-spread edit from Slant Rhymes, two photographers sequencing
small prints side by side in a hotel room in Cadiz until two pictures rhyme.

Visual principle: pairs only, small, side by side. One print in Alex's warm
key, one in the blues key. The two palettes never merge; the rhyme lives in
the relationship, shown in the gap between the prints. A floor of candidate
prints below, the chosen pair above.

Computational mechanism: a procedural image-pair generator with a rhyme
scorer on four axes, shared palette, formal concern, geography, surreal
charge. Tap proposes, the score names the link, good rhymes lift to the pair
row, bad ones sink back to the floor. The row persists across sessions.

Artistic opportunity: the sequence, not the single frame, is the unit. The
row accumulates its own meaning as pairs join, and the floor is the
sketchbook while the row is the book.

Driver, in one sentence: two procedural photographs, one in Alex's warm key
and one in the blues key, are dealt as small prints on a floor; tapping two
candidates scores their slant rhyme on four axes and lifts good pairs to the
row above, naming the rhyme.

## Acceptance criteria, measured

1. Four rhyme axes each score and name correctly: harness enumerated all 28
   floor pairs at seed 933, names distributed geography 2, formal 3,
   surreal 1, shared palette 2. All four axes name at least one pair.
2. Good pairs lift, bad pairs sink: harness proposed a known-good cross-key
   pair, row grew 1 to 2, floor refilled to 8, lifted ids left the floor.
   A known-bad proposal left the row unchanged and recorded a bad verdict.
3. Same-key pairs never rhyme: 0 of 28 floor pairs were same-key and good;
   same-key totals are penalized by 0.45 and cannot reach the 0.50 threshold.
4. Pair row persists: a row of 3 pairs was stored to localStorage and restored
   byte-identical on a fresh eval; the reloaded floor excluded all row ids.
5. Two palettes never merge: Alex and blues palette token sets share 0 hex
   values; the accent set is shared across keys by design, since a shared
   accent is one way two prints rhyme.
6. First frame deterministic: two 1280x900 renders with seed 933 are
   byte-identical (md5 e3d60f0daed5243cc09a61f951d51a7a). Seed 417 also opens
   well-formed with a floor of 8 and a row of 1.
7. Renders inspected at 1280x900, 390x844, and 720x720: caption legible at
   all three sizes, no overlap, no clipping, pair row centered.
8. Poster 720x720, 102,497 bytes, under the 150 KB target; PNG signature
   verified and read back visually. Caption kept in the poster.

Scoring weights, measured and tuned: palette 0.25, formal 0.20, geography
0.20, surreal 0.35, threshold 0.50. The first weighting left the surreal axis
unable to name any pair, so the surreal weight rose and the threshold fell
from 0.55 to 0.50; after the change 8 of 28 floor pairs are good and 20 are
bad, which keeps the game open without making every tap a success.

## Variants tried

V1: dark walnut floor, pair prints 300 wide. Sound but flat, pair row sat
left of center when only one pair was present.
V2: lighter warm floor, pair prints 320 wide. Chosen: warmer presence, the
pair reads as the picture's subject. First render clipped the left pair print
at the viewport edge, fixed with a pair-width cap.
V3: darkest floor. Dropped, the prints sank into the ground and the caption
lost contrast.
Refinement round: the pair height was not recomputed after the width cap, so
pair prints rendered portrait at 720x720 and slightly tall at 1280x900; fixed
by recomputing pairH with the capped width. The mirror panel gained a
reflected figure and railing so it no longer reads as a blank. Spare height
in square viewports is now spread into the section gaps instead of pooling
below the floor.

## Warts

- Figures are minimal silhouettes; at floor-print scale the head reads
  slightly detached from the body in the smallest prints.
- The mirror panel's reflected scene is simple and can read as a pale blank
  at a glance.
- The frame's inner figure reads as a small dark pin rather than a person.
- The opening pair is always the strongest rhyme on the floor, so the first
  frame shows a solved pair rather than an empty row. This is deliberate:
  the book has begun.
- The caption uses an en dash in "No.933 – Slant Rhymes" to match house
  precedent and the no-em-dash rule.

## Interaction

Tap two prints to propose a pair. The machine names the rhyme and lifts good
pairs to the row; bad ones sink back to the floor. Tap a selected print again
to deselect. Never click-to-reload; there is no reload control.

Gallery note: Tap two prints to propose a pair; the machine names the rhyme
and lifts good pairs to the row.
