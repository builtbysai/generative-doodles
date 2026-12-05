# No.944 - Do Not Adjust Your Set

Prompt HG2 / PP1328, study #271 harry-gruyaert (M2, the TV-Shots engine).
Gallery date 2004 · 08 · 12. Gallery note: "Tap once to grab the frame,
caught or missed; the broadcast never waits."

## Driver

A live phosphor broadcast that can never be paused or rewound, and one
tap that shouts "stop, stop, that's it" at a signal nobody can freeze:
the tap either catches the frame or misses it, and there is no undo
because undo would be a recording.

## Brief

Subject: a television left on, broadcasting abstract moving forms,
divers, runners, swimmers, through antenna noise, ghosting, horizontal
tear and a rounded CRT vignette; the signal is always slightly unstable.
Visual principle: TV blue phosphor with white hot spots and scanline
black, one red test-card accent figure, figures crossing in two depths
against drifting phosphor wash and broadcast bands; interference arrives
on a seeded antenna schedule as gusts of noise, rolling bars, ghost
doubles and a slipped band of picture. Computational mechanism: a
continuous deterministic broadcast, a function of piece time only, with
a seeded gust envelope; signal clarity wanders around the catch
threshold in calm air and collapses in a gust, and one tap timestamps a
grab that is caught when clarity is at or above threshold and missed
when it is not. Artistic opportunity: the grab is the whole piece, the
miracle stays unrehearsed because there is no preview, no tally and no
undo, and the last three grabs sit in a thin strip at the edge as the
only record that anything was ever caught.

## Mechanism

Eleven figures (7 near, 4 distant) cross the screen on looping paths,
each a phosphor silhouette, swimmer, diver or runner, drawn from a
shuffled type deck so every kind is always present, with x positions
spread evenly with jitter so no half of the screen is ever empty. Each
figure carries a ghost double trailing behind it, offset growing with
the interference envelope. Nine seeded gust events over 300 seconds of
piece time drive the envelope: noise density, rolling-bar brightness,
ghost offset and the horizontal tear (a band of picture slipped
sideways, its edges lit) all follow it. Noise specks are seeded by the
frame number, so a grabbed instant re-renders exactly as it was
broadcast: each still in the strip is the frame itself, never edited.
Clarity is 0.66 plus a slow 0.12 sine wander, minus 0.62 times the
envelope. A tap pushes {t, caught} onto the strip, keeps the last three,
and holds the still in a white-bordered frame over the live broadcast
for 4.5 seconds while the broadcast continues behind it, then the flow
reclaims the screen. Caught stills get a white border in the strip,
missed ones a red border. The message reads "Caught. That is the
frame." or "Missed. The signal tore." for 2.5 seconds. First frame is
t = 0, clarity 0.769, no grabs, nothing held. The poster is the
broadcast at t = 11.7, caption and strip suppressed.

The composition is full-bleed on every device: the broadcast fills the
set, and the grab strip is a thin band along the bottom edge. The
caption plate sits at the top left, and the hint wraps to fit the
screen, two lines at phone width. No audio: sound is not this piece's
core mechanic.

## Interaction

Tap anywhere to grab the frame. No preview, no tally, no undo, no
recording or rewind UI, no pause button, never click-to-reload. The
hint line follows the state: the full cue while waiting, "Caught. That
is the frame." or "Missed. The signal tore." for 2.5 seconds after a
tap.

## Variant comparison

Three variants rendered at 720x720 and measured with /tmp/qa944.js
(caught rate sampled over 120 s at 0.25 s steps, 481 samples; gust rate
over 300 s at 0.25 s steps, 1201 samples).

- V1 (shipped): 7 near figures, 9 gusts, catch threshold 0.62, noise
  base 0.30. Caught rate 49.27% (237 of 481). Clean spread, every
  figure type readable, the red swimmer a single strong accent.
- V2: 9 near figures, 9 gusts, threshold 0.62, noise base 0.45. Caught
  rate 49.27% (same clarity schedule). Denser and livelier, but the top
  half crowds and the heavier noise muddies the small distant figures.
  Rejected.
- V3: 5 near figures, 6 gusts, threshold 0.55, noise base 0.20. Caught
  rate 75.47% (363 of 481). Too sparse: the bottom half of the frame is
  empty, and catches come too easily for a gamble. Rejected.

Refine rounds after the variant pick: (1) the first desktop render was
a near-empty field with a red bar dominating frame one, so figures went
from 5 random placements to 7 evenly spread plus 4 distant figures, a
shuffled type deck, horizontal broadcast bands and a stronger phosphor
wash; the red bar was thinned, dimmed and phased so it never fires at
frame one; (2) the mobile hint overflowed the right edge, so the hint
now wraps to fit the screen; (3) the first catch rate measured 86.28%
(the miracle was nearly certain), so the clarity base dropped from
0.85 to 0.66 with a wider wander, landing the catch rate at 49.27%,
a genuine coin toss.

## Acceptance criteria - measured (node harness /tmp/qa944.js, via window.__qa; renders via render-piece.js)

1. **The tap is a real gamble, caught or missed.** V1 caught rate
   49.27% over 120 s at 0.25 s steps (237 of 481 samples at or above
   threshold 0.62). Tap in calm air at t = 0 (clarity 0.769): caught.
   Tap in a gust at t = 20 (clarity 0.143): missed. PASS.
2. **The broadcast never stops.** 78.0% of pixels change from t = 0 to
   t = 5, 92.0% from t = 0 to t = 30 (/tmp/qa944-motion.js, 720x720).
   Gusting (envelope above 0.45) covers 12.41% of 300 s (149 of 1201
   samples). PASS.
3. **A grabbed still holds, then the flow reclaims the screen.** Tap at
   t = 0: held still present at T = 1.5, gone at T = 5 (4.5 s hold).
   The held render shows the t = 0 frame in a white-bordered still over
   the live t = 1.5 broadcast behind it. PASS.
4. **The strip keeps the last 3 grabs, no more, no fewer.** Four taps
   at t = 0, 20, 10, 20, 30 leave grabs at t = 10, 20, 30 (caught,
   missed, caught); the t = 0 grab is pushed out. Caught stills carry
   a white border, the missed one a red border. PASS.
5. **Frame one is deterministic and candid.** Two renders at 1280x900
   are byte-identical, md5 61e610135e07d8be1ca271eb8344eb80. A different
   seed changes the frame: seed 945 gives md5
   bac3baa72f780d8a2bf669ea9016c86e. First-frame state: t 0, clarity
   0.769, grabs 0, held null. PASS.
6. **Caption legible at desktop and phone widths.** "No.944 - Do Not
   Adjust Your Set", "2004 · 08 · 12", and the hint, at 18 px on
   1280x900 and 11 px on 390x844, clear of the figures in renders at
   1280x900, 720x720, and 390x844; the hint wraps to two lines at 390
   wide. PASS.
7. **Phone layout holds the composition.** At 390x844, isPhone true,
   full-bleed screen, no figure cut, the three strip slots fit, caption
   at the viewport top. PASS.
8. **Poster is the actual piece, under target, with no text.** Poster
   is the broadcast at t = 11.7 rendered with the stock render-piece.js
   (?poster=1), 129,626 bytes, under the 150 KB target, decodes cleanly
   (PIL: 720x720 RGB), pixels identical to the direct render (lossless
   recompression only). Caption and strip suppressed in poster mode.
   PASS.

## Warts

- The held still is a re-render of the grabbed instant, not a bitmap
  copy of the canvas: the two are identical because every layer is a
  deterministic function of piece time, but a purist would call the
  re-render a reconstruction rather than a capture.
- At 390 wide the strip slots are narrow portrait thumbnails, about 34
  px wide: the grabs read as slivers of broadcast, and the red border
  on a miss is the clearest thing in them.
- The bottom half of the poster frame is emptier than the top: the
  figures happen to ride high at t = 11.7, and the poster's lower third
  is mostly phosphor wash and scanlines.
- The red accent figure is always a swimmer at deck position 2: with
  only one red figure per seed, some seeds may place it near an edge
  for long stretches of the loop.
- A gust can tear the picture across the caption plate, briefly making
  the hint hard to read. That is the antenna misbehaving, and it passes
  in under a second.
