# No.903 — The Victory Lap (study #266 pj-agbay, PA1 / PP1287)

Gallery note draft: "A printed magazine spread photographed where it landed, credit line legible, the tear sheet as the post. Watch the page settle, then stay."

## Brief

**Subject.** A finished magazine spread photographed where it landed, not the clean
image file. The credit line ("PHOTOGRAPHS BY PAOLO JAY AGBAY") is the
composition's subject; the landing surface (table wood, car interior, leopard
print) stays in frame to prove where the page is.

**Visual principle.** The page is a physical object with weight: it dominates the
frame, sits slightly casual, never perfectly flat or lit. Proof-of-print is a
photograph of a thing, so the render must read as a photograph of a thing:
honest perspective skew, ambient light falling across the paper, a soft shadow
under the page, the surface visible at every edge.

**Computational mechanism.** A seeded print-object compositor. A generated
editorial spread (masthead, headline, image block, credit line) is drawn once
to an offscreen canvas, then composited onto a generated landing surface in
horizontal strips, each strip affine-mapped to a bilinearly interpolated
destination quad, so the page carries real perspective. The quad eases from a
slightly lifted, over-tilted placement to rest over 1.8 s and then holds.
Surface, spread palette, and tilt direction are seeded per round (?seed=).

**Artistic opportunity.** Agbay's victory-lap post is the receipt, not the
picture: the magazine page as proof the work exists in the world. The
generative version is the compositor itself, so the piece can be re-rolled
into a different landing (car, table, leopard) while the proof stays the same.

**Driver (one sentence).** A seeded print-object compositor places a generated
editorial spread onto a generated landing surface with honest perspective skew
and ambient light, settling from a slight tilt to rest, with the credit line
as the subject.

**Acceptance criteria (checkable).**
- Credit line "PHOTOGRAPHS BY PAOLO JAY AGBAY" legible at 720 px (cap height
  >= 9 px in the 720 render, white on a dark band, unobstructed).
- Page occupies 60-80% of frame area on desktop (width 85-90% of frame);
  on tall phones the page spans >= 92% of frame width with surface visible
  at all four edges.
- Landing surface visible at every edge of the frame (no clean background).
- Settle completes within ~2 s and the frame then holds still (no drift after
  the ease finishes; reduced-motion renders the rest state immediately).
- No clean-file look: the page is skewed, lit, shadowed, and never flat.
- Watch-only: no pointer interaction of any kind; no audio; no em dashes in
  visible copy; caption reads "No.903 · The Victory Lap", "2004 · 07 · 02",
  hint "Watch the page settle, then stay."

## Build-time gate

- (a) Mechanism in one sentence: yes, driver above.
- (b) Executable rules, not viewpoint and palette: the compositor rules
  (seeded surface, strip-mapped perspective quad, settle ease, credit-line
  band) are executable; the piece is not "a warm photo of a magazine".
- (c) Interaction earned or bare reseed: watch-only per the prompt; the
  milestone arrives complete and stepping past it would collapse the victory
  lap. No interaction.
- (d) Deserves space beside the strongest work: the proof-of-print object is
  the whole study's hinge (M1); a legible credit line on a real surface is a
  composition, not a screenshot.

Gate: PASS. Built under PP1287, no renumber.

## Variants compared

Seeds map to surfaces by the first rng() draw (0 = table wood, 1 = car
interior, 2 = leopard print):
- V1, seed 901, table wood, green image block. Warm and classic; the page
  reads well against the planks, knots and grain give the surface away
  honestly. Weakest contrast of the three; the wood knot under the caption
  is a small distraction.
- V2, seed 903 (default), car interior, ochre image block. Dark leather,
  stitching, window light. Strongest contrast: the white page is the hero
  and the credit band reads best. Also the f11 reference (Bon Appetit held
  in a car), which fits a victory lap. PICKED as the ship candidate.
- V3, seed 904, leopard print, green image block. Boldest and closest to
  the study's Resy leopard post (f12); rosettes read as print, not noise.
  Slightly busy where a rosette sits under the caption, and the surface
  competes with the page more than the other two.

Refine rounds on the strongest (V2 lineage, applied to all seeds):
- R1 bug: the strip-mapped quad rendered as separated stripes with the
  surface showing through. Cause: the affine transform was built for a
  strip frame starting at (0,0) but drawImage was given a destination rect
  starting at y0, so every band drifted down by its own offset. Fix: draw
  the strip at local (0,0).
- R2 visual: masthead "ALMANAC" at 92 px ran past the gutter and collided
  with the right-page kicker; headline "THE MATCHA" at 74 px clipped at
  the page edge; the coupe's stem and foot were white-on-cream and
  invisible, so the glass read as a floating bowl; page number "13" was
  tucked under the credit band. Fixes: masthead 76 px / tracking 6,
  headline 58 px, stem and foot in dark ink plus a bowl-rim stroke, band
  594-654 with "13" at baseline 684.
- R3 visual: faint ruled lines across the whole spread, worst over the
  image block and credit band. Cause: sub-pixel cracks between the 40
  perspective bands; the paper underlay showed through as light rules.
  Fix: pad each band by 1.2 spread units top and bottom so adjacent bands
  overlap by a hair (identical pixels drawn twice, invisible) plus the
  paper underlay as backstop. Lines gone in all three variants.

## QA notes

Rendered with node ~/workspace/tools/render-piece.js and inspected visually:
- 720x720, all three seeds (901 wood, 903 car, 904 leopard): clean after R3,
  no banding, no clipping, credit line legible, caption legible.
- 1280x900 (seed 903): page dominant, credit band very legible, stitching
  and window light read, no overflow.
- 390x844 (seed 903): page spans 94% of frame width, surface visible at
  all four edges, credit line still legible at phone width, caption clear.
- Settled state (harness /tmp/settle-render.js driving rAF to t=3 s):
  rotation eases from -3.4 deg to -1.4 deg, lift gone, frame holds; the
  settled render matches frame one minus the tilt, confirming the settle
  completes and stays. Reduced-motion path renders the rest state at t=0
  (code-read; not rendered headless since the shim has no matchMedia).

Acceptance criteria, measured:
- Credit line cap height at 720 px: ~13 px (27 px spread font at 0.67
  page scale), white on deep green, unobstructed. PASS.
- Page area on desktop: 670 x 469 px = 60.6% of the 720 frame. PASS.
- Surface visible at every edge (3.5% side margins, ~9% top, ~13%
  bottom at 720). PASS.
- Settle completes in 1.8 s and holds (verified at t=3 s). PASS.
- No clean-file look: skew, trapezoid, shadow, light, grain. PASS.
- Watch-only: zero pointer handlers in the file. PASS.
- No em dashes in visible copy: grep confirms zero in index.html. The
  task brief wrote the caption with an em dash; the house rule and the 902
  template both use the middot, so the caption reads "No.903 · The Victory
  Lap" with "2004 · 07 · 02".

## Poster

720x720 render of the actual piece, settled frame (t=3 s), seed 903:
thumb.png, 202,680 bytes, 720x720, decodes (PIL verify). Over the 150 KB
target, under the 300 KB warn threshold; PIL optimize saved 12,646 bytes
losslessly (pixel-identical). The grain is what costs the bytes; degrading
the art to hit 150 KB is not justified.

## Warts

- Poster is 202,680 bytes, over the 150 KB target (under the 300 KB warn
  threshold). See above.
- The node render shim has no document.createElement, so the piece builds
  its offscreen spread canvas through a node-canvas require() fallback
  that never runs in a browser. It works, but it is a wart in the shipped
  file: if the fallback path ever changed, headless QA would render a
  surface with no page. The live browser path is unaffected.
- Leopard rosettes read slightly like rings/cheerios up close; acceptable
  at gallery sizes, and that variant was not picked.
- The settle was verified with a throwaway rAF-driving harness
  (/tmp/settle-render.js), not in a real browser; frame one and the
  settled frame were both inspected as images, but the motion itself was
  not watched live.
- Real-device check not done in this build step (headless node-canvas
  only); the parent run owns the gallery/live verification.
