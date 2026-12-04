# No.900 — Taped Assembly

Study #265 calvin-leon, prompt CL6 / PP1284. Staged only; not pushed.

## Driver

The visible construction is the art, so the piece is a print-placement
system where every print lands on a tape hinge and the wall is never
finished.

## Brief

- **Subject:** A wall of physical 4x6 prints being arranged. Two 4x6s
  taped at the seam into one image, stage light above and crowd below,
  with offset overlapping prints around them. The seam, the overlap,
  and the tape are left in because they say "this was arranged."
- **Visual principle:** White backing, tape-beige, full-color prints,
  the white border as the frame language. The assembly grows from the
  center pair outward; prints land slightly uneven; the tape strips are
  the only straight lines.
- **Computational mechanism:** A print-placement system. Each print is
  a generated abstract tonal composition (a stage-light tonal field, a
  dense mark field, and four more tonal kinds) with a seeded recipe.
  Every landing print swings down on a tape hinge with damped pendulum
  motion and settles; a tap drops the next print from a finite queue,
  and a timer lands one on its own every so often. The remaining queue
  is a fanned stack of mini prints in the corner; the stack height is
  the count.
- **Artistic opportunity:** Leon's M7 takeaway is that the visible
  construction tells the viewer the arrangement is the art. The piece
  makes that literal: the mechanism is arrangement, the viewer gets to
  arrange, and the wall is a system that never completes.

## Acceptance criteria (checkable)

1. Center pair present at frame one with the taped seam visible.
2. Each tap lands exactly one new print with a visible swing and
   tape-hinge settle.
3. Prints land uneven: rotation and offset visibly nonzero.
4. Tape strips are the only straight lines.
5. Queue visibly finite or cycling, with a count.
6. Assembly never complete at frame one.
7. No frames, glass, or grids.

## Construction

- One self-contained `index.html`, canvas 2D only, no external assets.
  Palette is strict: backing `#F2EFE7`, print white `#FCFBF7`,
  tape beige `rgba(216,198,160,0.88)` with a darker torn edge.
- Prints are 4x6 landscape (6.4 x 4.27 assembly units) plus a 0.35
  white border. Six generated tonal kinds, each from a fixed seeded
  recipe (no per-frame randomness): `stage` (dark ground, warm beams
  fanning from a high point, one soft layered glow, sparse dots),
  `crowd` (620 short vertical strokes biased toward the bottom in six
  fleck colors on a deep blue ground), `pink` (tonal blobs and
  speckle), `amber` (warm ground, soft dark masses), `night` (deep
  ground, scattered light dots, one faint pale band), `chain`
  (jittered diagonal dashes in two directions, broken, never a grid).
  No people, no literal depiction, no photographic imagery.
- Center pair: `stage` above, `crowd` below, taped at the seam with
  one tape strip across the joint. Queue of 8 prints in fixed spots
  spiraling outward (left, right, top-left, bottom-right, top-right,
  bottom-left, far-left, far-right), kinds pink, night, amber, chain,
  stage, crowd, pink, amber. Two queue prints are pre-placed at frame
  one, so the wall opens mid-assembly: 4 prints on the wall, 6 in the
  stack.
- Tape: torn edges from fixed per-strip jitter, faint vertical fiber
  striations, one straight strip per print top edge (the hinge) plus
  the seam strip across the center pair. Tape strips are the only
  drawn straight-edged elements; print content is wedges with soft
  alpha, blobs, dots, and dashes. Print white borders are paper
  object edges, not drawn lines.
- Landing: a print swings from its top edge as a damped pendulum,
  angle 0.42 rad * exp(-2.4 t) * cos(7.0 t), about 1.1 Hz, settled by
  1.8 s, with a matching vertical settle. Reduced motion places
  instantly and disables the timer.
- Queue: 8 prints, finite. The remaining queue is a fanned stack of
  mini prints in the lower-right corner; the stack height is the
  count (6 at frame one, top mini showing the next print's base
  color). When the queue empties the corner shows one lone tape
  strip; the next tap lifts the outer ring off (0.9 s fade and rise)
  and restacks the queue, center pair untouched.
- Timing: first automatic landing at 8 s, then every 9 s, only when
  no print is swinging. Tap resets the timer to 9 s. A tap is a
  pointerdown/up with under 10 px movement in under 0.6 s.
- Canvas size comes from the Visual Viewport API with resize
  listeners on both `visualViewport` and `window`; `draw()` pins
  `canvas.style.width` and `canvas.style.height` in px every frame.
  Phones are detected via `window.screen` min dimension under 700 px
  with the aspect fallback. The wall is field-like: on phones it fits
  the frame-one width and later prints bleed past the frame; on
  desktop the full-grown wall fits (19.8 x 15.0 units).
- Frame one is a synchronous draw from the seeded initial state. No
  drawn state derives from `Date.now()`; the live loop runs on a
  fixed 1/30 s timestep accumulator fed by rAF timestamps. No audio:
  sound is not this piece's core mechanic. No flicker source; the
  only motion is the ~1.1 Hz hinge swing.

### Seed meaning

`?seed=N` re-seeds every random draw: print-kind recipes, beam
angles, mark placement, tape torn edges, and spot rotations all
change. Default seed is 90012. Seed 7 changes 9.27% of pixels
against the default at 720x720.

### Interaction

Tap anywhere to place the next print from the queue. Nothing else
interacts; there is no drag, no reseed, no reload.

## Variants compared

All three rendered at 720x720, 1280x900, 390x844 and inspected.

- **V1:** Baseline. Tape alpha 0.88, hinge tape 0.85 units, rotation
  spread from the spot table, stage glow as two hard circles (alpha
  0.75 / 0.5), night band alpha 0.10, stack minis 46x32 px, tape
  fibers diagonal at alpha 0.10. Problems found on the visual pass:
  the stage glow read as a hard moon disc; the night band read as a
  dark stain; the tape fibers read as scratches; the stack was too
  small to read as a count.
- **V2:** Stage glow rebuilt as three concentric circles
  (1x / 1.8x / 2.8x radius, alpha falloff), beam alpha 0.10-0.18,
  night band alpha 0.05 / 0.07, pink blobs strengthened to 0.14-0.30,
  fibers vertical at alpha 0.06, stack minis 64x44 px with wider
  fan offsets, seam tape shortened to OW + 0.3, fit changed to honest
  full-growth divisors (19.8 x 15.0, phones W / 17.6). Clearly
  stronger than V1: the glow reads as light, the stack reads as a
  queue.
- **V3:** V2 with smaller prints (6.0 x 4.0 units), wider rotations
  (up to 4.8 degrees), heavier tape (alpha 0.92, hinge 1.0 unit).
  Nearly identical to V2 at gallery sizes; the smaller prints lost a
  little presence and the wider rotations added nothing. V2 won.
- **Final (V2 + glow softening):** The V2 glow core still showed a
  faint disc edge at large sizes, so the core alpha went 0.30 to 0.16
  (small spot 0.22) and the halo radii widened to 2.2x / 3.6x. The
  glow now reads as light at every size. This is the staged version.

## Acceptance measurements

Measured with a node harness that pumps the piece's real rAF loop
and taps through the real pointer handlers, plus pixel-diffing the
renders (threshold 12 per channel).

- Center pair at frame one: stage print above, crowd print below,
  seam tape across the joint. Visible in all three QA renders.
- One tap, one print: a tap changed 13.13% of pixels against the
  pre-tap frame (about one print area); six sequential taps landed
  six prints; settled frame vs settled frame + 2 s changed 0.00%
  (no drift, no double landing).
- Swing visible and settled: swing frame vs settled frame changed
  5.34%; swing is 0.42 rad initial, ~1.1 Hz, damped, settled by
  1.8 s.
- Uneven landing: center pair rotations +1.2 and -1.0 degrees;
  queue spots -3.0, +2.6, +1.8, -2.2, -1.5, +3.4, -2.0, +1.2
  degrees, all nonzero, range 1.2-3.4 degrees, with spot offsets up
  to 0.25 units off the grid.
- Tape only straight lines: verified by inspection; content is
  wedges, blobs, dots, dashes, strokes. No frames, glass, or grids;
  the `chain` kind is jittered broken dashes, not a grid.
- Queue finite with a count: 8 prints; the corner stack shows 6
  minis at frame one and shrinks one mini per landing (stack region
  changed 11.1% between full and empty). Empty queue shows a lone
  tape strip; the next tap cycles the outer ring off and restacks
  (verified: post-cycle wall is center pair + two pre-placed prints,
  queue back to 6).
- Assembly never complete at frame one: 4 of 10 prints on the wall,
  6 in the stack. Full 10-print wall verified in a separate harness
  run: all prints fit inside the 720x720 frame.
- Automatic landing: 0 to 9 s changed 10.16% of pixels (one print
  landed on the timer at 8 s).
- Determinism: frame one rendered twice with `cmp`, byte-identical.
- Poster: `thumb.png` 720x720, 104,321 bytes (under the 150 KB
  target), decodes clean. The poster now carries the visible caption
  (title, date, hint) as part of the piece, matching shipped
  siblings No.895-899; this supersedes the earlier staged note that
  the poster was text-free. No badges or UI chrome.
- No em dash in the piece. No AI-signature copy.

## QA log

- Rendered with `node ~/workspace/tools/render-piece.js`:
  `qa-desktop.png` 1280x900, `qa-mobile.png` 390x844,
  `qa-thumb.png` 720x720, `thumb.png` copy of the 720 render.
- Desktop: assembly centered, full wall fits, tape reads. Mobile:
  assembly centered width-wise with blank backing above and below;
  stack readable. Square: the poster composition.
- Reduced-motion path is code-reviewed (instant placement, timer
  off), not exercised in a browser harness here.

## Refine round — visible caption (2026-12-04)

Fly's gate passed the artwork but found one miss: the staged piece
carried no visible caption. Every shipped sibling (No.895-899,
verified live) shows its number, title, formula date, and
interaction hint in the piece; this version had only the `<title>`,
so the tap interaction was undiscoverable.

Fix, artwork untouched: a canvas-drawn caption in the piece's own
voice, added as `drawCaption()` called last in `draw()`, after the
prints and the queue stack. Muted warm ink straight on the backing
(`rgba(74,63,46,...)`, title 0.72 / date 0.50 / hint 0.55), no plate,
following the live No.899 layout (title + date bottom-left, hint
bottom-right). Text: "No.900 – Taped Assembly" (13px), "2004 · 06 · 29"
(11px), "Tap to place the next print." (11px, right-aligned). The
bottom corners are bare backing at every size (prints end well above
them; the queue stack sits higher in the right corner), so the
caption never covers a print. No em dash; the separator is the en
dash used by the siblings.

Verification: re-rendered with `node ~/workspace/tools/render-piece.js`
at 1280x900, 390x844, 720x720 (overwrote qa-desktop.png,
qa-mobile.png, qa-thumb.png, thumb.png). Caption legible in all
three renders, clear of prints and stack in each. Pixel-diff against
the pre-refine renders (threshold 12 per channel): 0 px changed
outside the caption areas at all three sizes (desktop 0.124% total,
mobile 0.433%, thumb 0.275%, all of it the caption itself). Layout,
seed behavior, and deterministic frame one are otherwise unchanged.
New `thumb.png`: 720x720, 104,321 bytes. Still staged; not pushed.

## Deviations

- Frame one pre-places two queue prints (left pink, right night)
  so the wall opens mid-assembly instead of as a bare pair; the
  prompt's growth order is preserved (later prints land further out).
- "Tape strips are the only straight lines" is read as drawn
  straight-line elements; the white print borders are paper object
  edges.
- The queue stack's top mini shows only the next print's base color,
  not its pattern; the count reads by height, the kind is hinted.

## Warts

- On tall phones the landscape wall sits centered with large blank
  backing above and below; it reads as wall, and the piece is at its
  best on square and desktop.
- The seam tape is drawn last, on top of everything, so it crosses
  the two pre-placed side prints; it reads as one long tape strip
  holding the assembly and was kept deliberately.
- The stage print's soft glow still has a faint disc edge at its
  core on the 1280 render; at gallery sizes it reads as light.
- The night print's pale band blob is barely visible and contributes
  little.
- The amber kind's blobs can read as flat ellipses at large sizes.

## Proposed gallery note (for fly at publish)

"Two 4x6s taped at the seam, stage light above, crowd marks below,
the wall still growing. Tap to place the next print."

Title: Taped Assembly. Date: 2004-06-29, displayed "2004 · 06 · 29".
