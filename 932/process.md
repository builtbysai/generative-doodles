# No.932 - Walk, Smell, Wait, Fail

Prompt AW6 / PP1316, study #269 alex-webb (M6, walk, smell, wait, fail;
the 99.9% doctrine; "the pictures decide" when the set is done). Gallery
date 2004 · 07 · 31. Gallery note: "Tap to commit the frame; most taps
catch nothing, and the failures are tallied honestly beside the kept
frames."

## Driver

A fixed procedural corner runs a rare serendipity engine. Each tap commits
the frame at that instant; the frame is kept in full color only when the
rare alignment of shaft, gathering, and poster is present, otherwise it
fails and the honest failure tally grows, and the pictures decide when the
set of six kept frames is done.

## Brief

Subject: a street corner held by a waiting photographer, in the spirit of
Webb's M6: walk to the corner, smell the possibility, hang out and wait.
Visual principle: the corner is fixed and ordinary; rare events transform
it; kept frames arrive in full saturated color against the grey of all the
failed cycles; failures dissolve as grey contact-sheet ghosts around the
kept frames. Computational mechanism: a serendipity engine, 14 seeded
stochastic event windows in 600 seconds of piece time, each a cos-squared
bump in moment quality q(t); a tap timestamps a capture and keeps the
frame only when q is at or above the 0.75 threshold. Artistic opportunity:
the honesty of the failure tally is the piece's subject, and the strip of
kept frames is the book the pictures decide.

## Mechanism

Moment quality q(t) is ambient wander (0.05 to 0.32, never keepable) plus
the strongest event envelope. The shaft swings from its wandering drift
to alignment, the three figures gather toward the shaft base, and the
poster catches warm light, all driven by the same envelope. Each event
jitters its gathering point and shaft angle, so no two kept frames are
the same corner twice. A tap calls commit(): if the set is done nothing
changes; if the instant is already kept, "Already kept. No reshoot."; if
q is at or above threshold the frame joins the strip in full color; else
failures increments, a grey ghost of the failed instant appears in the
strip band and dissolves over 4 seconds, and the message says so
("Nothing. Failure 27."). At 6 kept frames the set is done and the
message reads "The pictures decide: the set is done." The tally
("kept 3/6 · failures 27") is the only persistent UI and is always
visible in the strip band.

The composition lives in a square stage, centered on desktop, full-bleed
on phones, with the scene on top (0.78 of the stage) and the kept-frame
strip below. The caption plate sits at the stage top on desktop and at
the viewport top on phones. Grain is 1200 static specks per seed in the
main view only. First frame is t = 0, waiting, q 0.219, no keeps, no
failures.

## Interaction

Tap anywhere to commit the frame. No drag, no reseed, never
click-to-reload, no audio. The hint line follows the state: "Tap to
commit the frame" while waiting, "Kept. Frame N of 6." or "Nothing.
Failure N." for 2.5 seconds after a tap, "The pictures decide: the set
is done." once the set completes.

## Variant comparison

Three variants rendered at 720x720 and measured with /tmp/qa932.js
(keep rate sampled over 600 s at 0.25 s steps, 2401 samples).

- V1 (shipped): threshold 0.75, 14 events, width 8 s. Keep rate 6.16%
  (148 of 2401). Rare but reachable: about 1 tap in 16 lands inside an
  event window, and the visitor can watch the shaft align and the
  figures gather, so the wait is legible rather than blind.
- V2: threshold 0.65, 14 events, width 9 s. Keep rate 8.91%. Keeps too
  easy: nearly 1 tap in 11 succeeds, and the failure doctrine goes soft.
  Rejected.
- V3: threshold 0.85, 8 events, width 6 s. Keep rate 1.75%. Keeps too
  rare: a visitor could tap for minutes and keep nothing, and the set
  would never complete in a normal visit. Rejected.

Refine rounds after the variant pick: (1) the ghosts were invisible in
the first poster render, so ghost alpha rose from 0.55 to 0.70 and ghost
width from 0.09 to 0.10 of the strip; (2) the three demo kept frames read
as identical copies, so each event now jitters its gathering point
(plus or minus 0.045) and shaft angle (plus or minus 0.03), and the
gather factor dropped from 0.85 to 0.6 so the figures' walk positions
still show through; the gather points also moved left (0.36 to 0.30
base) so the third figure is not fully hidden behind the photographer;
(3) the strip band was tightened (scene 0.76 to 0.78 of the stage, strip
0.185 to 0.17) to cut the dead black band on frame one.

## Acceptance criteria - measured (node harness /tmp/qa932.js, via window.__qa)

1. **Keep probability per tap is rare but reachable.** V1: 6.16% over
   600 s at 0.25 s steps (148 of 2401 samples at or above threshold
   0.75). V2 measured 8.91%, V3 1.75%. PASS.
2. **Failure tally increments on every failed tap and is always
   visible.** Tap at t = 1 (q 0.222): failure, failures 1. Tap at t = 2
   (q 0.225): failure, failures 2. The tally text sits in the strip
   band in every render inspected. PASS.
3. **Kept frames arrive in full color, failures stay grey.** Mean
   saturation of the kept thumbnail: 0.380; mean saturation of the grey
   main scene: 0.046. The poster shows three color thumbnails against
   the grey corner. PASS.
4. **No reshoot of a kept frame.** Tap at an event center (q 0.996):
   kept, keeps 1. Tap again at the same instant: "already kept", keeps
   still 1, failures unchanged. Taps after the set is done change
   nothing (keeps 6, failures 2 before and after). PASS.
5. **Frame one is deterministic and candid.** Two renders at 720x720
   are byte-identical, md5 1a2b49da3008cc2b064efd4f41dca8e0. A different
   seed changes the frame: seed 933 gives md5
   e5da6ee8afb480bf44b40d23d4e2a3c8. First-frame state: t 0, q 0.219,
   failures 0, keeps 0, done false. PASS.
6. **The set completes at 6 keeps and the pictures decide.** Taps at
   six distinct event centers: keeps 6, done true, message "The
   pictures decide: the set is done." A seventh tap at an event center
   (q 0.892) adds nothing. PASS.
7. **Caption legible at desktop and phone widths.** "No.932 - Walk,
   Smell, Wait, Fail", "2004 · 07 · 31", and the hint, at 14 px on
   720x720 and 11 px on 390x844, clear of the window and the figures in
   renders at 1280x900, 720x720, and 390x844. PASS.
8. **Phone layout holds the composition.** At 390x844, isPhone true,
   full-bleed stage, no figure cut, the six strip slots and the tally
   fit, caption at the viewport top. PASS.
9. **Poster is the actual piece, under target, with no text.** Poster
   is the demo state at 720x720 rendered with the stock render-piece.js
   (?poster=1&demo=1: 3 kept frames from real event centers, 27
   failures), 40,174 bytes, under the 150 KB target, decodes cleanly
   (PIL: 720x720 RGBA). Caption suppressed in poster mode per the
   gallery poster contract (no text in posters). PASS.

## Warts

- At full gather the third figure is still partly occluded by the
  photographer, standing at his left edge. It reads as a layered plane
  in Webb's sense, so it was kept.
- The three kept thumbnails are near-twins at 78 px wide: same corner,
  different instants. Figure positions and shaft angle differ by a few
  pixels, which is all the format allows.
- A fresh ghost can land on a kept thumbnail's slot and peek out beside
  it as it dissolves. That is per the spec (ghosts around the kept
  frame), but it reads as overlap for its 4 second life.
- The photographer's raised arm reads as a diagonal bar at phone width;
  only the camera box clearly signals "camera to the eye".
- The empty strip is a large black band on frame one before any tap.
  It fills as the piece is used, and the empty slots are the honest
  record of a set not yet decided.
