# No.937 - Wade, Do Not Dive

Study #270 rebecca-norris-webb, PP1321, RN3. Reference: study M4
(confusion as method). Date 2004-08-05 by the gallery formula
(2002-01-10 + 938 days).

## Brief

Subject: a prairie farmhouse ruin behind a hanging gauze curtain, the
same scene at two hours of the day, foreground and background refusing
to separate.

Visual principle: confusion as method. The veil doubles the scene so
inside and outside are undecidable; the picture is the confusion, not
the reveal. M4's rule from My Dakota: an image where it is difficult
to distinguish the foreground from the background.

Computational mechanism: two time-shifted states of one seeded scene
(morning, and the same farmhouse six hours later in late afternoon)
under a curtain mesh of vertical gauze strips; drag warps the mesh away
from a gap that follows the pointer, the gap showing the twin state;
on release the part decays exponentially and the curtain re-veils over
about 10 seconds.

Artistic opportunity: the drag is wading, not diving. The visitor
parts the veil slowly and the picture re-confuses itself, so the work
is about the act of looking through, not about a reveal.

Driver, in one sentence: the curtain is the picture, a veil that
refuses to separate foreground from background, parted by drag and
always re-veiling, so the two hours of the same farmhouse never
resolve into a before and after.

## Acceptance criteria (measured)

1. Max reveal fraction 0.3960 at full drag, cap 0.55. Measured by
   harness: hole width = 2 x 0.72 x part x gapW at part = maxPart 0.55,
   gapW 0.50.
2. Re-veil time 9.95 s from max part to part < 0.02 (target about
   10 s). Measured by stepping the live loop at 1/60 s after release;
   final part 0.01995. Decay is exponential with tau 3.0 s.
3. Twin time-shift is real and readable. Sun moves from (0.78, 0.16,
   r 0.032, pale) to (0.30, 0.38, r 0.048, warm); house shadow length
   0.05 to 0.24 (4.8x); right window dark in the morning, lit warm
   (238, 186, 104) in the twin; birds drift across the sky; field
   warms from (207, 166, 83) to (201, 143, 58). Gap pixels at full
   drag measure RGB (200.4, 175.2, 134.7) against (212.4, 195.5,
   156.2) outside the gap: the twin is warmer and darker.
4. Never a clean reveal. The gap always carries a residual gauze wash
   (alpha 0.16 minimum, breathing) plus three threads crossing it, and
   the bunched fold edges frame it. Measured: the veiled parted frame
   against a curtain-free render of the same part differs by mean abs
   38.86 in the gap, with 99.3% of gap pixels differing by more than 6.
5. Determinism. Two frame-one renders are md5-identical
   (6fc7d750e5a03566c3d4c9f883dc6220). Seed 938 renders differently
   (md5 07f99bef8888f5009370086f260f211f), so ?seed= works. No wall
   clock anywhere in the drawn state; frame one is a fixed phase.
6. Drag changes the picture. A full drag changes 34.48% of pixels by
   more than 10 (mean abs 11.53). After a full drag part reads 0.5477
   of max 0.55 and the gap center follows the pointer to 0.747.
7. Caption legible at 1280x900, 390x844, and 720x720. Inspected in
   all three renders.
8. Poster 720x720, 181,888 B, decodes as PNG, no UI chrome, caption
   suppressed in poster mode. Over the 150 KB target, under the 300 KB
   warn level; see poster note below.

## Variants tried

V1 (veil 0.30, max part 0.55, gap 0.50, twin shift 1.0): shipped.
The veil is legible but the scene reads through it; the twin shift is
full strength.

V2 (veil 0.38, max part 0.45, gap 0.45, twin shift 0.8): rejected.
The heavier veil milked frame one out and the weaker twin shift made
the lit window lose its punch.

V3 (veil 0.24, max part 0.65, gap 0.55, twin shift 1.0): rejected.
The lighter veil let the scene resolve too cleanly at frame one, which
weakens the confusion; max reveal 0.515 sat too close to the cap.

Refinements during the build, all on V1: the gable triangle is now
filled with wood (the first build left sky showing through the roof);
curtain strips went from 56 to 160 with a narrower fold range (the
first build read as vertical blinds); clouds changed from flat rects
to soft overlapping ellipses (they read as pale bars); wheat tufts
went from 110 to 150 with more mid-field density; the twin sun moved
from (0.15, 0.40) to (0.30, 0.38) so it appears when the gap is
dragged left.

## Warts (honest)

- The twin sun sits outside a centered gap, so the poster shows the
  time shift through the lit window, the deeper sky, and the warmer
  field only; the low sun itself is an interaction reward for dragging
  the gap left.
- The dirt path reads as a pale straight stripe down the field center,
  slightly scratch-like where it crosses the mow bands.
- The fence break steps vertically between the two rail runs; it reads
  as broken, but the step is a little mechanical.
- Wheat tufts lean uniformly and read as combed marks in the lower
  field at phone width.
- The top-right cloud cluster reads as overlapping pale discs at
  desktop size.
- The poster is 181,888 B, over the 150 KB target (under the 300 KB
  warn level). A 128-color quantize fits at 148,920 B but bands the
  dark door into horizontal stripes, so the 256-color version ships.
  A lossless WebP would be 161,096 B, an 11.4% saving and 20.8 KB,
  below the 25% / 50 KB WebP rule, so no WebP.
- The door's ajar wedge is subtle and can read as a plain dark slit
  at phone width.
- The curtain rod rings read as dots on a line at small sizes.

## Interaction

Drag only, horizontal. Dragging pulls the curtain aside: part grows
with drag distance (0.45 stage widths of drag is the full part) and
the gap follows the pointer (clamped to 0.25-0.75 of the stage).
Release lets the curtain drift back over about 10 seconds and the gap
center eases back to the middle. No tap, no reseed, no reload. The
twin sun breathes slowly and the wheat sways almost imperceptibly on
the live loop; frame one is fixed phase.

?seed=N selects a variation; default seed is 937. ?variant=1..3
selects a build variant (1 ships). ?part=0..1 sets the starting part
amount (QA / deep link only). ?poster=1 renders without the caption
plate, for the poster. ?noveil=1 renders the parted twin with no
curtain (QA only).

## Dedupe

No.896 "Second Exposure" (#265) drags to re-register a 4-layer
negative stack. This piece differs: a curtain mesh displaced by drag
over a time-shifted twin scene, never a clean reveal, re-veiling in
10 s on release. Different mechanism and visual.

## Gallery note

A prairie farmhouse behind a hanging curtain, the same scene at a
different hour on the other side. Drag to part the veil.

## Caption

No.937 · Wade, Do Not Dive
2004 · 08 · 05
Drag to part the veil

## Files

- index.html: self-contained, no external deps, no build step.
  Visual Viewport sizing with resize listeners on visualViewport and
  window; canvas CSS size pinned in draw() every frame; phone
  detection via window.screen (min physical dimension < 700px) with
  aspect fallback; field-like composition, full-bleed on phones,
  centered square on desktop; one synchronous deterministic first
  frame at a fixed phase; no audio; no em dashes in visible copy.
- thumb.png: 720x720, 181,888 B. Mid-part frame (part 0.9 of max,
  seed 937, poster mode, caption suppressed), 256-color median-cut
  quantize of the raw 260,679 B render; mean max-channel diff 1.61,
  max 46, 0.53% of pixels differ by more than 10. Verified to decode.
