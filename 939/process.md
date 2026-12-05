# No.939 - Aftershock

Prompt RN5 / PP1323, study #270 rebecca-norris-webb (M6, birds as grief
instruments: the flock is the elegy, never decoration; grief goes in,
birds come out; the work ends with the flock rising). Gallery date
2004 · 08 · 07. Gallery note: "Watch only: a murmuration bursts over
black trees, gathers, scatters, and rises until the screen goes dark."

## Brief

Subject: dusk over silhouetted trees, one amber streetlamp lit, a flock
of hundreds as scattered punctuation marks in a deep blue sky. The
flock is the only thing allowed to move.

Visual principle: a low horizon and a dominant sky, so the flock is the
composition's only mass; dusk-blue, black, and one amber point, nothing
else. The trees and the lamp are fixed silhouettes; all the life is in
the birds.

Computational mechanism: boids (separation, weak alignment, neighbor
cohesion) pulled toward a moving attractor on a slow Lissajous drift,
with burst-scatter events on a seeded Poisson clock and a scripted
finale: a slow rising spiral that dissolves while the screen darkens
to black over the last 20 seconds of a 120 second loop.

Artistic opportunity: the study's own photograph is a murmuration over
bare branches in Oaxaca, and its last word is the flock rising
skyward as grief lets go. The piece gets to stage that transfer
function directly: the birds do the feeling, and the ending is a
letting go rather than a loop point.

Driver: a flock of 260 boids bursts, gathers, and scatters on a
Poisson clock over black trees and one amber lamp, then rises in a
slow spiral while the screen goes dark, so grief goes in and birds
come out.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the only
listeners are resize on visualViewport and window. No audio, no
microphone APIs, no reseed, no reload. The hint line reads "Watch
only". Default seed 939 (?seed=N selects a variation).

## Variant comparison

Three variants rendered at 720x720 at t=0 and t=14 and compared
visually, plus flock statistics from the QA harness (/tmp/qa939.js).

- V1 (shipped): 260 birds, burst mean 16 s, finale 100-120 s, gather
  radius 0.13. Balanced: the cloud reads as hundreds of punctuation
  marks with a dense core and wispy edges, the bursts visibly scatter
  it (spread 0.091 gathered to 0.272 mid-burst), and it re-gathers
  (0.152 by t=30). PNG 95,684 bytes with caption at t=0.
- V2: 170 birds, burst mean 10 s, finale 90-120 s. Too sparse: the
  cloud reads thin and loses the "hundreds" mass, and the 10 s burst
  mean makes the scatter feel metronomic rather than startling.
  PNG 100,125 bytes at t=14. Rejected.
- V3: 340 birds, burst mean 22 s, tighter cohesion. Too dense: the
  core reads as a solid black mass, and the cloud crowds the top edge
  (topY 0.03 at t=14). PNG 121,842 bytes at t=14. Rejected.

Refine rounds after the variant pick: (1) the flock boiled off the
top of the sky (topY -0.14 at t=14), so velocity drag was added and
the centroid pull strengthened, plus a hard top clamp; (2) the flock
marched like a school of fish, so alignment was cut from 0.9 to 0.45
and per-bird churn steering was added; (3) the birds read as closed
triangles, so the mark was redrawn as an open gull chevron (nose
forward, two strokes swept back), smaller, with depth alpha by size;
(4) the phone render showed bare page-ground bands above and below
the square stage, so the sky and ground (plus stars and treeline)
now run full-bleed across the canvas; (5) the finale darkening was
stage-only and left lit margins, so the darkness now covers the
whole canvas.

## Acceptance criteria - measured (node harness /tmp/qa939.js, via window.__piece)

1. **Frame one is a finished composition.** At t=0, 260 birds gathered
   (spread 0.091, centroid 0.50, 0.34), five bare trees, one amber
   lamp with halo and light pool, dusk sky with 46 faint stars.
   Inspected at 1280x900, 720x720, and 390x844. PASS.
2. **Flock size and burst behavior.** 260 birds; burst schedule
   [16.64, 45.73, 53.12, 62.33] s, four bursts per 120 s loop, first
   at 16.64 s, minimum gap 7 s (Poisson intervals resampled until
   they clear the floor). Spread 0.091 at t=0, 0.272 mid-burst at
   t=17.5, 0.152 re-gathered at t=30. PASS.
3. **Loop length and finale.** Loop 120 s; finale 100-120 s. Darkness
   0.2134 at t=105, 0.9097 at t=115, 0.9900 at t=119.5. Flock
   centroid y +0.34 at t=0, -0.075 at t=115, -0.225 at t=119.5: the
   flock rises skyward while the screen goes dark, and birds dissolve
   (alpha fades as they rise past y 0.14). PASS.
4. **Palette as specced.** Dusk-blue sky gradient (#0d182e to #2e4a6e),
   black trees (#030408), one amber lamp (#f5b942) with halo and pool.
   No other hue in the scene. PASS.
5. **Frame one is deterministic.** Two renders of the default frame at
   720x720 are byte-identical, md5 3fe99f29dec3838e4b14c644f279f2ce.
   A different seed changes the frame: seed 940 gives md5
   fbdc789e626d2339cf0fcbf7c205fe10 (and its own burst schedule).
   PASS.
6. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. No
   audio. PASS.
7. **Caption legible at desktop and phone widths.** "No.939 ·
   Aftershock", "2004 · 08 · 07", and "Watch only", at 14 px on
   720x720 and 11 px on 390x844, in renders at 1280x900, 720x720,
   and 390x844. The plate is drawn last, after the darkness overlay,
   so it stays legible through the finale (verified at t=115,
   darkness 0.91). No em dashes anywhere in the files (grep 0).
   PASS.
8. **Phone layout holds the composition.** At 390x844, isPhone true,
   the stage is a 390x390 square at y 227, the sky fills above it
   and the ground below it, no figure is cut except the outer
   branches of the leftmost tree (see warts). The flock, trees, and
   lamp all stay inside the frame. PASS.
9. **Poster is the actual piece, under target, with no text.** Poster
   is the frame-one render at t=0 with ?poster=1 (caption
   suppressed), 720x720, 89,965 bytes, under the 150 KB target,
   decodes cleanly as PNG RGBA. The caption is suppressed in poster
   mode because the poster is the gathered-flock frame and the plate
   would sit over the flock; the piece page itself carries the
   caption. PASS.

## Warts

- A few birds pin at the top clamp (y=0.03) when the cloud rides
  high; t=30 shows one or two marks at the top edge. They read as
  birds at the frame edge, but the clamp is visible in the stats
  (topY 0.03 at t=30 and t=60).
- During bursts a few birds are clipped at the stage's left and
  right edges while the sky continues full-bleed; only at the
  extremes, only mid-burst.
- On phones the leftmost tree's outer branches are cut by the left
  edge of the frame.
- The loop wraps from near-black (t=119.5, darkness 0.99) to full
  dusk at t=0: a hard cut, not a fade. It reads as a new aftershock
  beginning, but it is a visible restart.
- Individual bird marks are abstract chevrons; at full size a few
  read as "<" brackets rather than birds. At thumbnail size they
  read as punctuation, which is the intent.
- The flock's equilibrium spread (~0.15) makes the cloud large; at
  some phases it fills most of the upper sky and birds pass behind
  the opaque caption plate.

## Caption

Title: "No.939 · Aftershock". Date: "2004 · 08 · 07". Hint: "Watch
only".
