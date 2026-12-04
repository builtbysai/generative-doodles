# No.897 – The Seam

Prompt CL3 / PP1281, study #265 calvin-leon. Gallery date: 2004 · 06 · 26.

## Driver

Two render pipelines at different resolutions share one frame with a hard visible seam: a crisp full-color main field, and a narrow low-resolution magenta inset strip at the right edge that jitters like tape, and the resolution gap between the media is the subject.

## Mechanism

- Main field (left ~82% of the frame): a crisp, still, full-color tonal composition built from FLAT, HARD-EDGED shapes: an abstract head-and-shoulders mass of 13 overlapping discs/ellipses, each a single opaque fill in one discrete warm skin-adjacent tone (hair #22120a, face shadow #955939, head #be7953, face light #e5ab7d, highlight #f4cda6, rust rim #7a3b21) over a flat backdrop disc (#382216) and the deep warm ground (#150e0b), with fine static grain over the top. No gradients and no alpha-built shading anywhere in the field. The composition is laid out in a fixed-aspect square region derived from the min dimension of the main area (side = 0.92 × min(main width, viewport height)) and centered in the main area, so the form keeps its proportions at every viewport; the ground fills the rest. The field is a pure function of seed and viewport: identical on every frame.
- Inset strip (right ~18%): a separate small scene, a pink crowd-like speckle field (seeded hash per cell, sparse pale "head" cells) over a chain-link diagonal lattice suggestion (two diagonal wire families, period 6 cells, blended toward pale silver-pink), magenta-shifted throughout. It is rendered at 1/8 resolution by drawing one solid rect per low-res cell directly (no offscreen canvas), and the whole strip carries deterministic tape jitter: a whole-strip pixel offset plus a small per-step brightness gain, both closed-form functions of the step index (step = floor(t / 0.12 s)) and the seed.
- Seam: a hard 2 px near-black line (rgb 10,7,5) drawn last, over both fields. Never blended; there is no gradient across it.
- Layout: seamX = round(0.82 × VW); inset starts at seamX + 2; the inset stays at the right edge, full height, at every size. Full-bleed on all screens. The main-field composition sits in its fixed-aspect square region (see above) centered in the main area.

## Interaction

Watch-only. No interaction, no hint text.

## Determinism

Seeded PRNG (mulberry32) and a seeded 2D hash; default seed 7, `?seed=` overrides. Frame one is drawn synchronously at fixed phase (t = 0) before the animation loop starts; every later frame is a closed-form function of (t, seed).

## Measured acceptance criteria (720×720 render, node-canvas QA; re-measured after the refine below)

1. Frame one re-render byte-identical: PASS. Two independent renders of frame one both md5 e097e116aa92904dda74dec306f75dff.
2. Seam column pixels are the seam color with no gradient across it: PASS. All 1,440 seam-column pixels (columns 590–591, every row) are exactly rgb(10,7,5). Neighbour columns step hard and never carry the seam color: column 589 = rgb(21,14,11) (ground) at the sampled rows, column 592 = inset cell color (e.g. rgb(180,51,103) at row 50, rgb(158,46,89) at row 360). No intermediate values at the boundary.
3. Inset block size ≥ 6 px at 720 and inset changes over time while the main field holds: PASS. Block = 8 px at 720 wide; minimum interior same-colour run inside the inset measured 8 px. Between t = 1 s and t = 2 s (via the piece's drawAt hook), 92,160 / 92,160 inset pixels (100%) differ, and 0 main-field pixels differ (the grain is static, so the main field is unchanged in full, not just excluding grain); frame one vs t = 2 s main field also 0 differing pixels.
4. Main field is flat, not a gradient: PASS. A scanline through the head (y = 300) is dominated by the discrete palette tones (backdrop (56,34,22), rim (122,59,33), ground (21,14,11), face shadow (149,89,57), highlight (244,205,166), face light (229,171,125)); the only other values on the line are 1 px grain dots and anti-aliased shape edges. Shape-centre samples return the exact palette fills (backdrop (56,34,22), ground (21,14,11)).
5. Form aspect preserved on tall frames: PASS. The palette-shape bounding box measures aspect 0.952 at 390×844, 0.952 at 720×720, and 0.952 at 1440×900 — identical proportions at every viewport (before the refine, the mobile form stretched to the full frame height).
6. No text besides the caption plate: PASS. The only text drawn is the in-canvas caption plate ("No.897 – The Seam" / "2004 · 06 · 26"); the document title is "No.897 – The Seam".

Also rendered at 1440×900 (desktop) and 390×844 (mobile) and visually inspected: the main field reads as a sharp flat image (discrete hard-edged shapes, a legible abstract bust against its backdrop disc), the seam reads as a deliberate hard dark line, and the inset reads as genuinely lower resolution (hard-edged blocks), not blur. On mobile the composition sits as a compact square centered in the main area with ground above and below; the inset stays at the right edge, full height.

thumb.png: the 720×720 frame one, 82,227 bytes (under the 150 KB target, no quantization needed).

## Refine note (2026-12-04)

The first build's main field failed the visual gate: 30 alpha-layered ellipses accumulated into a smooth concentric radial gradient that read as a blurry planet, undercutting the piece's crisp-vs-blocky point, and on tall phone frames the form stretched into a tall thin ellipse. Refined in place, same prompt ID: (1) the layered-gradient form was replaced with 13 flat opaque shapes in discrete tones forming an abstract head-and-shoulders mass (backdrop disc, rust rim disc, shoulder mass cropped by the region's bottom edge, chest shadow, neck, chin shadow, head, hair mass, face shadow, ear notch, face light, highlight core, cheek disc), with small seeded placement jitter; the static grain is unchanged. (2) The composition now lives in a fixed-aspect square region sized from the min dimension of the main area and centered in it; ground fills the rest, so proportions hold at every viewport. The inset strip, seam, caption, determinism, and watch-only behaviour are untouched, and all criteria above were re-measured after the edit.

## Deviation note

The source prompt's photographic portrait and miniDV inset still are realized here as two generated tonal pipelines (a flat-shape tonal form; a hash-field low-res strip) rather than as photographic imagery, per the creative-direction reset: the subject is the resolution gap between the two media, not the photographed content.
