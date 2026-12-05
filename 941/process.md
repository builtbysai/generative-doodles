# No.941 - Words Last

Prompt RN7 / PP1325, study #270 rebecca-norris-webb (M2 words last,
pairing at the end; M3 poetry lives in the space between; M1 glass as
membrane; M5 the not-finding photograph; M6 birds as grief instruments).
Gallery date 2004 · 08 · 09. Gallery note: "Tap once to keep a pairing:
one image, one line, kept as a small diptych."
Caption: "No.941 · Words Last", "2004 · 08 · 09",
"Tap once to keep a pairing". Default seed 941. ?seed=N selects a
variation; ?t=S sets the starting phase in seconds (QA / deep link
only, default 0); ?variant=1..3 selects a build variant (default 1);
?poster=1 renders a committed diptych without the caption plate;
?poster=2 renders a strong single image (the murmuration at t=75)
without the caption plate.

## Brief

Subject: a slow sequence of photographs with no words at all, glass
panes, veiled rooms, ponds, murmurations, until near the end of each
120 second loop a single found line appears under one image, and one
tap keeps an image and a line together as a small diptych on a wall.

Visual principle: the photograph is half a sentence (M2/M3). The image
half is slow generative photography in four keys, teal glass, umber
veil, sepia pond, dusk flock; the text half is always ink-black on
paper-white, set small in an italic serif book hand, and the two halves
never touch, with a wide gap between them in the diptych, so the
meaning lives in the silence between.

Computational mechanism: a 120 s loop of four 30 s scenes in a seeded
order, each scene a closed-form drift on slow clocks with a 2 s
crossfade at every boundary; the line for the loop is fixed by
(SEED + loop) mod 12 from a bank of 12 original lines and fades in
under the image from t=100 to t=104; a tap freezes the current scene
at the tap time and pairs it with that loop's line as a diptych that
persists until the loop ends.

Artistic opportunity: the piece is the study's doctrine made
watchable, photographs first for a long time, words last, and the
visitor's single tap is the pairing decision itself, the edit that
Norris Webb says happens at the book's end, performed once, in the
room, by hand.

Driver: photographs drift by wordless for nearly two minutes, one found
line arrives near the end, and a single tap keeps one image with one
line as a small diptych on a wall for the rest of the loop.

## Interaction

One tap per loop, pointerdown on the canvas. The first tap in a loop
commits the pairing: the scene frozen at the tap time plus that loop's
line, shown as a diptych on a paper-white wall until the loop ends.
Further taps in the same loop do nothing; a tap in the next loop
commits a fresh pairing. A tap works at any moment, including during
the text phase (t=100 to 120). No click-to-reload, no reseed, no
audio, no microphone APIs. Most loops get no tap, and that is fine.
The hint line reads "Tap once to keep a pairing".

## Variant comparison

Three variants rendered at 720x720 at t=45 (veil scene) and compared
visually, plus diptych renders at t=80 after tap at t=45.

- V1 (shipped): diptych gap 0.16 stage, drift 1.0, text 0.030 stage,
  no wash. Neutral: each scene keeps its own palette, the teal glass
  stays teal and the dusk flock stays dusk. The 0.16 gap reads as the
  M3 wide gap without pushing the text to the frame edge. PNG 116,203
  bytes at t=45.
- V2: gap 0.10, drift 1.6, text 0.036, warm wash. The warm wash pushes
  every scene toward amber, flattening the glass teal against the veil
  umber, and the 0.10 gap crowds the diptych, the line sits too close
  to the print for the blind-spot doctrine. PNG 116,253 bytes.
  Rejected.
- V3: gap 0.24, drift 0.6, text 0.026, cool wash, heavier grain
  (1400 points). The cool wash greys the pond sepia and the flock
  horizon, the 0.24 gap pushes the diptych text toward the right edge
  at phone width, and the heavier grain reads as noise over the veil
  folds. PNG 127,918 bytes. Rejected.

Refine rounds after the variant pick: (1) frame one showed the
previous loop's last scene (glass) instead of the first scene (pond)
because the crossfade ran at t=0 with no previous loop, and inner
globalAlpha assignments in the scenes overrode the crossfade alpha so
the pond's tag mark leaked through at full strength; the crossfade now
skips when there is no previous loop, and every explicit globalAlpha
in a scene is multiplied by the fade alpha, verified by a clean pond
frame at t=0 and a blended pond-into-veil frame at t=31 with no ghost
elements; (2) the pond read as dangling wires over an empty gradient,
so branch reflections became wavy quadratic curves, shimmer streaks
and a soft light patch were added, branch count went 7 to 9 and leaves
grew; the veil chair was a solid dark block, so it became a side-view
profile (narrow back, seat, two legs) and the window shrank and dimmed
from 0.26 by 0.42 at alpha 0.30 to 0.20 by 0.34 at alpha 0.18; the flock
was scattered chevrons, so the band spread tightened from 0.16 to 0.10
and the band amplitude rose to 0.12 so it reads as one ribbon; (3) the
phone render left bare ground above and below a centered square, so
the image rect is now the full viewport on phones (field-like) and the
centered square on desktop, and the diptych print grew from 0.30 by
0.40 stage to 0.34 wide by 1.33 aspect.

## Acceptance criteria - measured (node harness /tmp/qa941.js, via window.__piece)

1. **Four scenes, 30 s each, 120 s loop, seeded order.** sceneAt:
   t=0 pond, t=45 veil, t=75 flock, t=105 glass; loop 0 order
   [pond, veil, flock, glass] for seed 941. PASS.
2. **The line arrives once, near the end, under the image.** At t=99
   the strip pixel (360,649) is glass rgb(19,67,75), no strip yet; at
   t=110 the strip is paper rgb(247,242,232) and text pixels read dark,
   (350,623) rgb(81,80,77) and (450,623) rgb(76,75,73). Text fade runs
   t=100 to 104. PASS.
3. **One tap per loop, further taps do nothing.** tapAt(45) true,
   tapAt(50) false; tapAt(130) true in loop 1, tapAt(135) false.
   PASS.
4. **Diptych persists for the rest of the loop, then the silence
   resumes.** After tap at 45, state tapped at t=80 and t=119, wall
   paper rgb(247,242,232) at (30,30); at t=121 in loop 1 state
   tapped false and (30,30) is image color rgb(156,164,140). PASS.
5. **Tap freezes the current scene.** Print pixel (150,360)
   rgb(110,83,54), identical at t=80 and t=100 after a tap at 45.
   PASS.
6. **Tap during the text phase commits.** tapAt(105) true; draw at
   t=110 shows the diptych with the frozen glass scene and the loop 0
   line. PASS.
7. **Frame one is deterministic.** Two renders of the default frame at
   720x720 are byte-identical, md5 b463ca3896e01f8e06642cd4b0120c1c.
   A different seed changes the frame: seed 942 gives md5
   a9b3fc29277c1822f2b7b757972d861b. PASS.
8. **Interaction is one tap only, no audio, no reload.** Listeners
   registered: vv:resize, win:resize, canvas:pointerdown only; no
   click, key, or audio handlers. PASS.
9. **Caption legible at desktop and phone widths.** "No.941 · Words
   Last", "2004 · 08 · 09", and "Tap once to keep a pairing", at 14 px
   on 720x720 and 11 px on 390x844, clear of the figures in renders
   at 1280x900, 720x720, and 390x844. No em dashes anywhere in the
   folder (grep exit 1). PASS.
10. **Phone layout is full-bleed.** At 390x844, isPhone true, the image
    rect is the full 390x844 viewport, the pond fills the whole frame,
    the caption sits top-center over the image, and the diptych holds
    its layout with a legible 12 px line. PASS.
11. **Text bank never describes the image.** 12 original lines; none
    mentions glass, veil, water, pond, birds, flock, or any scene in
    the piece. Loop 0 line: "He kept the ticket, not the journey."
    Loop 1 line: "Morning comes in through the back door." PASS.
12. **Poster is the actual piece, under target, with no text.** Poster
    is the murmuration single image at t=75 (?poster=2), 720x720 RGBA
    PNG, 68,557 bytes, under the 150 KB target, decodes cleanly. The
    committed diptych (?poster=1, 53,268 bytes) was rendered and
    compared: at poster scale it is mostly blank paper with a small
    print, so the flock, the piece's strongest single frame, is the
    poster; the piece page itself carries the diptych state. PASS.

## Warts

- The pond's middle is deliberately empty, and at desktop size it can
  read as a bare sepia gradient between the branch reflections at the
  top and the ripples and leaves below; the emptiness is the M5
  not-finding quality, but a first glance can feel unfinished.
- The doubled glass figure reads as a pale monolith at small sizes;
  the head only separates from the shoulders at full size, and inside
  the diptych print it is a ghostly column rather than a person.
- The veil window still reads as a pale rectangle with a cross at
  print size, more diagram than window.
- The flock birds are uniform chevrons with no individual variation
  beyond size; at 390 px wide the smallest birds are 2 px marks.
- On the tall phone the diptych print is 133 px wide and the line sits
  at the 12 px minimum; the layout holds but the pairing feels
  smaller than on desktop.
- The white tag mark on the pond rim is abstract to the point of
  illegibility at phone width, a dash and a scratch rather than a tag.
- The caption plate covers the top-left branch reflections of the pond
  at desktop size; the branches pass behind the plate.
