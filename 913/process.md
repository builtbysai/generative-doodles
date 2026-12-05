# No.913 – Test Print #4 (study #267 nazir-wayman, NW3 / PP1297)

Gallery note: "A darkroom test print, photographed as the post: five wasted sheets, soft focus kept. Drag to rack the enlarger focus."
Date: 2004 · 07 · 12.

## Driver

A print-object renderer with an enlarger-focus parameter bound to horizontal drag: the portrait is diffused by K offset copies on a ring of radius r, r falls as focus rises, but r never reaches 0, so the missed focus is the content, and five test strips in the print's bottom border darken monotonically with the same parameter.

## Acceptance criteria, measured

Measured at 1280x900 with the piece's own QA hook (`window.__qa.acutance`, a 3-px smoothed gray profile across the left window-mullion edge, local x=146, y=120). Control sharp = the same scene rendered with blur radius 0.

(a) Maximum achievable edge sharpness stays below threshold at every drag position.
Threshold set before measuring: peak adjacent-pixel gray gradient below 50% of the control sharp render at every focus value; edge width (20% to 80% of the step) at least 2x the control.

| focus | blur r (print-local px) | peak gradient | % of control | edge width |
|---|---|---|---|---|
| control sharp (r=0) | 0 | 21.44 | 100% | 1 px |
| 0.00 (softest) | 8.0 | 5.56 | 26% | 5 px |
| 0.35 (frame one) | 5.9 | 6.22 | 29% | 4 px |
| 0.50 | 5.0 | 7.22 | 34% | 4 px |
| 1.00 (sharpest reachable) | 3.5 | 9.56 | 45% | 3 px |

PASS. The sharpest reachable frame peaks at 45% of the control gradient with a 3 px edge transition against the control's 1 px, and reads soft in the f=1 render (inspected). The edge step itself is conserved across focus (35.5 to 38.5 gray levels), as expected: blur spreads the edge, it does not erase the mullion.

(b) Test-strip tones update monotonically with the drag parameter.
Strip tone formula: tone_i(f) = clamp(232 - 24*i - 36*f). Measured (`__qa.stripTones`):

| focus | strip 1..5 |
|---|---|
| 0.0 | 232, 208, 184, 160, 136 |
| 0.5 | 214, 190, 166, 142, 118 |
| 1.0 | 196, 172, 148, 124, 100 |

PASS. Every strip falls exactly 18 gray levels per 0.5 of focus, strictly monotonic. An amber caret marks the strip nearest mid-gray and moves as focus changes (strip 4 at frame one, strip 3 at full focus).

(c) Print border, rotation, and wasted sheets present in every frame.
PASS. Border, rotation (-2.2 deg), and the four wasted sheets are static layers drawn before the portrait on every draw; all four sheets are visible in the inspected desktop, mobile, and thumb renders.

(d) Frame one fully composed at a fixed phase, deterministic across loads with the same seed.
PASS. Frame one is focus 0.35 (blur r=5.9), drawn synchronously at boot, never from a wall clock. Two fresh node renders at seed 913 are byte-identical (md5 82c765afd2a0cd18532597d8ab8438d7); seed 999 renders differently (e41ba76ce11135bacc2fdf6c4ddd4ee4), confirming the seed drives the layout. The in-draw determinism check (redraw at same focus, same buffer) also passes.

Drag behaviour, simulated through the pointer listeners: pointerdown at x=400, move to x=800 (dx +400 at W=1280) moves focus 0.35 to 0.975; after pointerup, further moves leave focus unchanged. No tap, no reseed, no click-to-reload, no audio.

## Variants compared

All rendered at 720x720, frame one (focus 0.35), inspected visually:

- A: blur 3 to 12, 9 diffusion copies. Portrait holds together but the mullion ghosts are coarse and the face is washed at frame one.
- B: blur 2 to 8, 13 diffusion copies. Sharpest of the three at frame one while still clearly soft; braid strands and beads read; smoothest diffusion. Chosen as the base.
- C: blur 6 to 18, 9 diffusion copies. Too washed; the portrait dissolves into the window light and the kid barely reads.

After choosing B, the acutance measurement showed its sharpest reachable frame at 68% of the control gradient, too close to sharp for the brief's "missed focus kept". BLUR_MIN was tightened 2 to 3.5 (final range 3.5 to 8, 13 copies); sharpest reachable fell to 45% of control and the f=1 frame was re-inspected and still reads soft. Grain was cut 1500 to 1000 specks while chasing the poster size target (see warts).

## Fixed first-frame phase

focus = 0.35, blur radius 5.9 print-local px. Boot draws synchronously; there is no animation loop, the piece only redraws on resize or drag.

## ?seed= meaning

`?seed=N` picks the grain and scratch layout (and the wasted-sheet blotch positions). Default 913. Same seed, same print; the composition, focus range, and strip tones do not change with seed.

## Deviations from the prompt

- The confession is shortened to two lines for the handwritten note ("5 sheets of 16x20 to learn my lens missed focus... / trying to be more intentional."). The full quote's middle clause about fstops and the viewfinder is dropped; a note beside the print cannot carry the whole caption legibly.
- The test strips sit in the print's bottom white border (a test-strip margin) rather than as separate loose strips on the table, so they stay inside the print object at every size.
- The print is photographed from directly above with a slight rotation, not at a casual oblique angle, so the border, strips, and note all stay legible on a phone.

## Differentiation from No.903 "The Victory Lap"

No.903 composites a finished spread onto a landing surface and settles. This piece never settles: it is a darkroom print with a live enlarger-focus parameter, test strips that track the parameter, and a confession note. There is no reprint and no clean file; the print object is the whole piece.

## Warts noticed

- The hair cap's edge reads slightly hard across the forehead at maximum focus; the diffusion softens it at frame one but a careful look at f=1 still finds the cap line.
- The face is very pale and a little mask-like at frame one; the chin and jaw read as a light bulb shape against the shoulders. Acceptable for a missed-focus print, but it is the weakest shape in the composition.
- Poster is 176,038 bytes at 720x720, over the 150 KB target (under the 300 KB warn line). The soft photo-like gradients compress poorly as PNG; cutting grain 1500 to 1000 saved only about 9 KB. The thumb is a lossless RGB re-encode of the actual 720 render (pixels verified identical to the render), not a re-render.
- The top-left wasted sheet had to be moved twice: first it washed out the caption plate's first characters (white on white), then it fell fully off-canvas. It now peeks in at mid-left, clear of the plate, at all three sizes.

## QA inspection verdicts

- Desktop 1280x900 (`qa-desktop.png`): PASS. Plate fully legible, print centered with border and rotation, all four wasted sheets visible, test strips and caret visible, note legible, portrait soft with braids, beads, mullions, and scratches all reading.
- Mobile 390x844 (`qa-mobile.png`): PASS. Same composition scaled down; plate, note, strips, and all four sheets legible; nothing clipped except the intended sheet edges.
- Thumb 720x720 (`qa-thumb.png`, identical to `thumb.png`): PASS. Representative frame-one render; caption plate carries into the poster as the piece renders it.
