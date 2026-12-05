# No.942 - Time, the Silent Collaborator

Prompt RN8 / PP1326, study #270 rebecca-norris-webb (M8, time as the
silent collaborator: small prints taped to the studio wall for weeks or
months; time is the best editor; pairs rhyme at a slant by maximal
difference, "the more distance between the two things being compared,
the greater the leap of imagination needed to bridge the gap").
Gallery date 2004 · 08 · 10. Gallery note: "Watch only: a wall of
small prints, taped up in sequence. Time is the only editor, and every
few minutes two prints quietly swap places."

## Brief

Subject: a studio wall of twenty small color prints, taped up in a
considered sequence, left alone so long that time becomes the editor.

Visual principle: full-color prints against a warm grey wall, read left
to right, top to bottom, but loosely; tape at the corners and a few
curling prints keep the wall a working surface, not a display. The
sequence is the picture; the edit is the event.

Computational mechanism: twenty procedurally generated thumbnail
scenes (ten motifs, each appearing exactly twice) in a loose 5x4 grid;
an editor agent re-sequences two adjacent prints on a slow Poisson
clock (mean gap 150 s), preferring maximal-difference neighbors by a
palette-distance plus motif-difference metric, with a 10 s eased swap
in which the two prints arc past each other. The camera breathes at
0.4% on a 90 s clock.

Artistic opportunity: the M8 mechanism is duration as an editing
instrument, so the piece has to be worth watching when nothing is
happening. The wall must read as a finished, considered sequence at
frame one, and the swap, when it finally comes, must read as an edit,
not an animation.

Driver: a finished wall of twenty small prints sits still for minutes,
and then time, the only editor, slowly swaps two maximally different
neighbors, so the sequence is never finished.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the only
listeners are resize on visualViewport and window. No audio, no
microphone APIs, no reseed, no reload. The hint line reads "Watch
only". Default seed is 942 (?seed=N selects a variation).

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): 5x4 wall of 20 prints, mean gap 150 s, swap 10 s,
  3 curls, jitter 0.05, rotation up to 1.5 degrees. The densest wall;
  the grid fills the stage, the sequence reads left to right, and the
  ten motifs each appear twice so no motif dominates. PNG 106,317
  bytes with caption.
- V2: 6x3 wall of 18 prints, mean gap 120 s, swap 14 s, 5 curls,
  looser grid (jitter 0.09, rotation up to 2.5 degrees). The smaller
  prints lose presence, the looser rotations read as careless rather
  than considered, and the 3-row grid leaves a wide empty band at the
  bottom of the stage. PNG 94,904 bytes. Rejected.
- V3: 4x4 wall of 16 larger prints, mean gap 180 s, swap 8 s,
  2 curls, tight grid. The larger prints are handsome, but sixteen
  prints make a sparse wall for a piece about a sequence, and the
  8 s swap feels hurried against the 180 s wait. PNG 93,425 bytes.
  Rejected.

Refine rounds after the variant pick: (1) the caption plate covered
the top-left print, so the grid now sizes against the vertical budget
below the plate instead of the whole stage; (2) the first schedule
swapped the same two slots back and forth forever, because the pair
distance is symmetric, and events could overlap, so the editor now
excludes the last two swapped slot-pairs and starts each event only
after the previous swap finishes; (3) the night-road scene read as
two glowing eyes, so the headlights shrank to small dots on a
near-black car silhouette with a dashed road below; (4) the pond
branch crossed the whole print like a scratch, so it now reaches in
from the edge; (5) night-road prints clustered three together in the
lower rows, so each motif now appears exactly twice per wall via a
shuffled deck; (6) the wall stains were blotchy at phone width, so
they shrank and faded to alpha 0.035.

## Acceptance criteria - measured (node harness /tmp/qa942.js, via window.__piece)

1. **Frame one is a finished wall.** Arrangement at t=0 is the
   identity, no swap is in progress, and all 20 print centers differ
   from the wall color (20/20 sampled). PASS.
2. **Swap clock is slow and non-overlapping.** First event at
   353.36 s (45 s floor plus an exponential draw, mean gap 150 s);
   17 events in the first hour; mean gap 176.8 s over the first nine
   gaps, minimum gap 7.5 s; no two events overlap; no event
   immediately re-swaps the same slot pair. PASS.
3. **Maximal-difference preference is real.** The chosen pair's
   distance percentile among all adjacent pairs at its event time,
   over the first ten events: 1.00, 1.00, 0.97, 1.00, 0.94, 1.00,
   0.97, 0.81, 1.00, 0.94; mean 0.961. The editor picks the most
   different adjacent pair, or near it, every time. PASS.
4. **The swap reads as an edit.** Mid-swap frame at t=358.36 s
   (first event plus 5 s) shows the two prints arced apart on the
   perpendicular, riding above the grid, halfway exchanged; after
   the swap ends, slots 0 and 1 hold each other's prints. PASS.
5. **Grid layout holds at all sizes.** At 720x720 the grid is
   5x4, prints 112.1 x 140.2 px, all inside the canvas and clear of
   the caption plate (measured rects, no overlap). At 1280x900 the
   stage is a centered square and the grid fills it below the
   plate; at 390x844 the phone layout is full-bleed, the grid is
   centered below the plate, and no print is cut. PASS.
6. **Motif balance and procedural detail.** Ten motifs, each
   exactly twice (counts 2,2,2,2,2,2,2,2,2,2); 3 curls; tape on
   every print's top corners. PASS.
7. **Frame one is deterministic.** Two renders of the default frame
   at 720x720 are byte-identical, md5 27d7d97bfa545f4ab5c0ea287b702483.
   A different seed changes the frame: seed 943 gives md5
   c49105d77b425a4b54785f8f4b0e8628. PASS.
8. **Camera breath is slight and neutral at t=0.** The 0.4% scale
   oscillation on a 90 s clock is 1.0 at t=0; a render at t=22.5 s
   (maximum breathe) differs from t=0, confirming the breathe is
   live but invisible at frame one. PASS.
9. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. PASS.
10. **Caption legible at desktop and phone widths.** "No.942 ·
    Time, the Silent Collaborator", "2004 · 08 · 10", and "Watch
    only", at 15 px on 720x720 and 13 px on 390x844, clear of every
    print in renders at 1280x900, 720x720, and 390x844. The caption
    uses middle dots, per the no-em-dash rule. PASS.
11. **Poster is the actual piece, under target, with no text.**
    Poster is the settled wall at t=0, rendered with ?poster=1
    (caption suppressed), 720x720, 99,632 bytes, under the 150 KB
    target, decodes cleanly as RGBA. PASS.

## Warts

- The pond motif's branch still reads as a diagonal line at
  thumbnail size; in context it is a branch over water, but at 67 px
  wide on a phone it can look like a scratch on the print.
- The window motif's figure is a small disc on a pillar; it reads as
  a person standing in a lit window at full size and as a candle at
  thumbnail size.
- The tree motif's canopy is three flat discs, a deliberate lollipop
  tree, but the darkest canopy on the palest sky can look pasted on.
- The first swap comes at 353 s, nearly six minutes in; that is the
  honest tail of the Poisson clock and it suits "nothing happens for
  a long time", but a visitor watching for two minutes sees no edit.
- One gap in the first hour is only 7.5 s between two swaps; the
  clock is exponential, so short gaps happen, and two edits close
  together read as one longer restless moment rather than two
  separate days.
- On a tall phone the grid sits in the middle of the wall with bare
  wall above and below; it reads as a small cluster on a big wall,
  which is true to the subject but less dense than the desktop.

## Caption

No.942 · Time, the Silent Collaborator
2004 · 08 · 10 · Watch only
