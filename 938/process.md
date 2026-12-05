# No.938 - The Painted Bunting

Prompt RN4 / PP1322, study #270 rebecca-norris-webb (M5, the
not-finding photograph). Gallery date 2004 · 08 · 06. Gallery note:
"Watch only: a sepia pond, reflected bare branches, one drifting
leaf; the bird never comes, and in the final tenth of the loop the
line arrives."

## Brief

Subject: a sepia pond reflecting bare branches, one leaf drifting
its slow orbit across still water, while weeks pass in the loop and
the bird never appears; at the end a single line of text names the
not-finding.

Visual principle: the emptiness is the subject (M5). Still water
fills the frame with nothing at the edges to resolve to; the
reflected branches hang from the top of the frame as a soft,
wavering second world, never sharp enough to be a tree; the leaf
is the only solid thing, small and alone; sepia, grey-brown, and
pale sky only.

Computational mechanism: a 120-second loop in which every period
divides 120, so the loop is seamless: the leaf completes one
elliptical orbit per loop (120 s), ripple rings expand on a 24 s
cycle, the day light swings on the 120 s cycle, and the text fades
in during the final tenth (108-114 s), holds, and fades out before
the restart (118-120 s).

Artistic opportunity: the study's one reversal is a picture of a
failure, and the piece gets to be exactly that: a finished picture
of an empty theater, where the poem line arriving at the end is
the only event, and the loop beginning again is the point.

Driver: a sepia pond holds its reflected branches and one drifting
leaf for a seamless 120-second loop, and only in the final tenth
does the line about not finding arrive, so the non-arrival is the
whole picture.

## Acceptance criteria

- Loop length is 120 s; every motion period divides 120
  (leaf orbit 120 s, ripple rings 24 s, light 120 s), so the
  loop restarts seamlessly. Verified by construction and by the
  t=0 / t=60 / t=114 renders: the leaf is at orbit angle 0.9 rad
  at t=0 (stage fraction about 0.75, 0.69) and at angle 4.04 rad
  at t=60 (about 0.37, 0.44), matching the renders.
- Text appears only in the final tenth: textAlpha is 0 for
  t < 108, (t-108)/6 for 108-114, 1 for 114-118, and back to 0
  at 120. Verified visually: t=109 shows the line faint
  (alpha 0.17), t=114 shows it at full strength, t=0 and t=60
  show no text at all.
- The bird never appears: no bird, figure, or animal is drawn
  anywhere in the code; the only moving solids are the leaf
  and the ripple rings.
- Determinism: two 720x720 renders of the default seed produce
  identical files, md5 160af4255571aa17e0a1d49e7d87fc0a.
- First frame is synchronous and fixed: draw(T0) runs at boot
  with T0 = 0; no Date.now is used for drawn state.
- Poster: thumb.png is 720x720 PNG, 128,178 bytes, under the
  150 KB target; it shows the pond with the leaf before the
  text appears, with no caption plate and no UI chrome.
- Caption legible at all sizes: rendered and inspected at
  1280x900, 390x844, and 720x720; the plate reads
  "No.938 · The Painted Bunting" / "2004 · 08 · 06 · Watch only"
  at every size, adjacent to the artwork.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the
only listeners are resize on visualViewport and window. No audio,
no microphone APIs, no reseed, no reload. The hint line reads
"Watch only". Default seed is 938 (?seed=N selects a variation;
?poster=1 suppresses the caption plate for the poster;
?t=S sets the starting phase for QA and deep links only).

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): 5 branch trees, 6 ripple centres, leaf orbit
  0.30 x 0.16, light swing +-0.06, leaf 0.038 of stage. The
  quiet middle: branches spread across the top, the leaf reads,
  the lower water stays empty without going dead.
- V2: 8 trees, 10 ripples, leaf orbit 0.36 x 0.20, light swing
  +-0.12, leaf 0.040. The right-hand tree tangles into a knot
  of overlapping branches that reads as scribble, and the
  stronger light swing makes the loop feel like weather
  arriving. Rejected.
- V3: 3 trees, 3 ripples, leaf orbit 0.24 x 0.12, light swing
  +-0.04, leaf 0.030. Sparest and closest to the subject, but
  the frame goes slack: one thin tree at the right, a large
  empty middle, and a leaf too small to carry the picture.
  Rejected.

Refine rounds after the variant pick: (1) the first V1 render
clustered two trees at the edges with a bare middle, so roots
are now spread evenly across the top with jitter, trunks are
shorter with wider first splits, and the reflection is softer
(core alpha 0.45/0.34, distortion amplitude raised); (2) the
phone render first showed a small centered square floating in
dark bars, so the field-like rule was applied properly: on
phones the stage is the full viewport, water full-bleed, and
the caption sits over the art; (3) the poster first came out
at 201-212 KB, and the size was traced to the mottling blobs
(+71 KB) rather than the grain, so the mottling was removed
and the grain cut from 420 to 180 dots, landing the poster at
128,178 bytes with no visible loss.

## Warts

- The five branch trees are evenly spaced by construction, so
  the row of reflections has a faint regularity, like hooks on
  a rail; the jitter and the wider split angles only partly
  break it. It reads as a pond edge, which is acceptable, but
  a wilder root placement would be truer to the photograph.
- The ripple rings are visible as clean ellipses when they
  cross the pale upper water; in the lower water they nearly
  vanish, so the ripple field is uneven across the frame.
- The text fades out in the last two seconds of the loop, which
  is a slightly apologetic exit; the prompt only asks for the
  fade in, and the fade out is there to make the restart clean.
- On desktop the square stage leaves wide sepia ground bars on
  either side at 1280x900; the ground is the piece's own deep
  sepia, so it reads as a mat, not a mistake.

## Caption text

Title: "No.938 · The Painted Bunting"
Sub: "2004 · 08 · 06 · Watch only"
Poem line (final tenth only): "acclimatizing to not finding what I am looking for."
