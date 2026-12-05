# No.926 - Outsider on the Inside

Prompt DS8 / PP1310, study #268 dante-sisofo (M8, human first, photographer
second; two modes, candid off-the-cuff then engaged embedding; the access
tool is a gift, an instax print handed to strangers before the frame; "the
gift comes before the frame"). Gallery date 2004 · 07 · 25. Gallery note:
"Two modes of one photographer: candid frames snatched from a distance in
crushed black and white, then the gift of a print, and the portrait opens
into warm color. Drag to step closer."

## Driver

A two-mode scene state driven by a proximity parameter. Drag moves the
photographer toward the subject; crossing the trust threshold flips the
scene from candid to engaged, and dragging back relaxes it to candid. The
gift, a small color print, is the only color in the piece, and it only
exists in the engaged mode.

## Mechanism

Proximity p runs 0 (far) to 1 (close). Drag distance sets the target: a
full approach takes 0.45 scene-widths of horizontal drag, and release holds
the position. The photographer travels from 0.10 to 0.47 of the stage
width (250.5 px at 720 px). The mode flips at p 0.62 and releases at p
0.55 (hysteresis, so the scene does not flicker at the threshold). Behind
the flip, two eases run at different rates: the gift exchange (2.2/s) and
the subject's turn (1.4/s), so the print starts moving before the subject
fully turns. The print interpolates hand to hand over 227 px, rotating
from -0.14 to 0.07 rad, and is drawn only while giftT is above 0.01.

Candid: crushed black and white paper, ink, and mid gray. The subject is
turned away, head offset left, gaze dot at the left edge of the face, one
arm hanging, one leg stepping away. The photographer stands far with the
camera raised to the eye. Faint viewfinder brackets frame the subject, the
frame being snatched. Two background figures stand with their backs
turned, unaware in both modes; they never join the exchange.

Engaged: the palette lerps to warm paper white, warm brown ink, and a
warm amber radial glow (0.38 alpha) pooled around the subject. The
photographer lowers the camera onto its strap and extends the arm with the
print. The subject turns to face the viewer, two gaze dots centered, left
arm reaching down to the print, right arm bent across the chest in mid
tone so it reads against the ink coat. The print itself is a small color
portrait: blue sky, warm skin, red shirt, white border.

The composition lives in a square stage, the largest square inside the
scene rect: the centered square on desktop, a width-sized square centered
vertically on a tall phone, with the wall extending above it and the
street below it. The caption plate sits at the stage top on desktop and
at the viewport top on phones. Grain is 1500 static specks per seed.

## Interaction

Drag to step closer or back away. Drag right moves the photographer
toward the subject; crossing the trust threshold flips candid to engaged;
dragging back relaxes the mode to candid. No tap, no reseed, no reload,
no audio. The hint line follows the mode: "Drag to step closer" in
candid, "Drag back to step away" in engaged.

## Variant comparison

Three variants rendered at 720x720, candid and engaged, and compared
visually.

- V1 (shipped): threshold 0.62, travel 0.10 to 0.47, glow 0.38, print
  0.085 stage-widths, subject 0.52 stage-heights. Engaged frame: figures
  separated, the photographer's arm reaches the print, the warm pool is
  visible, engaged PNG 144,992 bytes with caption.
- V2: threshold 0.55, travel 0.08 to 0.52, glow 0.55, print 0.105. The
  photographer crowds the subject until the two figures merge into one
  mass, the photographer's head hides behind the subject's arm, the print
  is squeezed between them. Engaged PNG 160,224 bytes, over the poster
  target. Rejected.
- V3: threshold 0.70, travel 0.12 to 0.42, glow 0.25, print 0.075. Clean
  separation, but the print floats mid-air between the hands because
  neither arm reaches it, and the warm pool is barely visible. Engaged
  PNG 128,155 bytes. Rejected.

Refine rounds after the variant pick: (1) faces were invisible against
the pale wall, so every head got a hair cap and an ink outline; the
caption's third line overlapped the doorway, so the caption moved up and
the doorway became a narrower mid-tone panel with a handle; the
subject's receiving arm crossed the photographer's head, so it moved to
chest height; (2) the hair cap was drawn under the face disc and vanished,
so it is now drawn over the top third of the face; the subject's bent
right arm was ink-on-ink against the coat, so it is now mid tone;
(3) the raised arm pointed down instead of up to the camera, so its
rotation changed from -1.05 to -2.1; (4) on tall phones the figures were
cut off at the edges, so the composition moved into a centered square
stage with the wall and street extended; that round also caught a real
bug, the ground shadows were drawn at doubled coordinates and landed
off-canvas on square renders and as floating smudges on phones, so the
shadow arc is now centered at local (0, 0) after translate and scale.

## Acceptance criteria - measured (node harness /tmp/qa926.js, via window.__qa)

1. **Trust threshold flips the mode, both directions, with hysteresis.**
   Engage 0.62, release 0.55. Measured at 720x720: p 0.61 stays candid,
   p 0.62 engages, p 0.56 stays engaged, p 0.55 releases, p 0 returns to
   candid with giftT and turnT back to 0. PASS.
2. **Drag moves the photographer the full travel and clamps.**
   Photographer x 89.7 px at p 0, 340.2 px at p 1, travel 250.5 px at
   720x720; subject fixed at 495.9 px. A drag of +0.45 scene-widths
   (305 px) takes p from 0 to 1; the reverse drag returns it to 0. Drags
   of +/-100,000 px clamp to 1 and 0. PASS.
3. **The gift exchange is visible and travels hand to hand.**
   Print center (175.0, 510.5) at the photographer's hand, (397.3,
   464.8) at the subject's hand, 227 px apart. Mid-transfer at p 0.62,
   giftT 0.5: print at (363.8, 487.6), the exact midpoint of the hands
   at that proximity, rotation -0.035, alpha 1. Print size 57.5 by 71 px
   at 720x720. PASS.
4. **Gaze targets change per mode.** Gaze reads "away left" at p 0 and
   "toward viewer" at p 0.62; the candid pose has a single gaze dot at
   the face's left edge, the engaged pose has two centered dots. PASS.
5. **Frame one is deterministic and candid.** Two renders of the default
   frame at 720x720 are byte-identical, md5
   09b01b12f69aab0114ce3a6e39bcb911. Frame-one state: p 0, engaged false,
   giftT 0, turnT 0. A different seed changes the frame: seed 927 gives
   md5 4fc79d55384066ae7c4fa3db6e2c3911. PASS.
6. **Caption legible at desktop and phone widths.** "No.926 - Outsider
   on the Inside", "2004 · 07 · 25", and the mode hint, at 14 px on
   720x720 and 11 px on 390x844, clear of the doorway and the figures in
   renders at 1280x900, 720x720, and 390x844. PASS.
7. **Phone layout holds the composition.** At 390x844, isPhone true, the
   stage is a 390x390 square at y 227, no figure is cut, the viewfinder
   brackets and the notice poster stay inside the frame. PASS.
8. **Poster is the actual piece, under target, with no text.** Poster is
   the engaged frame at 720x720 rendered with ?poster=1 (caption
   suppressed), 138,976 bytes, under the 150 KB target, decodes cleanly.
   PASS.

## Warts

- At full engagement the print's top-left corner crosses the
  photographer's face by about 15 px at 720, covering the lower-right
  edge of the head. It reads as the print held up between them, so it
  was kept.
- At exactly turnT 0.5 the cross-faded double heads and double camera
  read as motion blur; the ghost is strong at the midpoint and clears
  within a few frames either side.
- The background figure at 0.58 stage-width sits partly behind the
  subject's legs in both modes, so on phones it is mostly a pair of legs
  and a bag at the subject's feet.
- The candid photographer's bracing arm reads as a relaxed diagonal bar;
  only the raised arm clearly signals "camera to the eye".
- The tall phone wall above the stage is empty except for brick courses
  and the caption; it reads as a tall wall and was kept.
- The bent right arm crosses the coat as a flat mid-tone bar; it signals
  "holding" but no hand is drawn at its end.
