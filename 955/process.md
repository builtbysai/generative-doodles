# The Tile Is a Vote, calibration study

Ticket: calibration:tile-vote, Bug DIR bug:000060. Study only, no gallery number, no publishing.

## Question

A smooth field is sampled into tiles and each tile takes the majority value of its samples: at what tile size does the picture stop being the field and start being the tiling?

## Mechanism

One smooth two-value field, seeded. Field value f(u, v) over normalized canvas coordinates, ink where f is at or above 0.5, paper below:

f = 0.42 + w * sin(2*pi*(0.8u + 0.6v) + phase) + sum of three Gaussian bumps

The diagonal wave (amplitude w 0.09 to 0.13, phase seeded) carries the large shape. Three bumps bend it: positive bumps anchored near (0.30, 0.34) amplitude 0.30 width 0.20 and (0.70, 0.64) amplitude 0.28 width 0.22, and one negative bump near (0.58, 0.26) amplitude minus 0.26 width 0.16, which carves the bite out of the top edge of the dark mass. Anchors are fixed so the default seed always reads; the seed jitters each bump center by up to 0.05, amplitude and width by 0.85 to 1.15, and the wave phase. Field seed is mulberry32, default seed 20261206, fixed call order. The 0.5 contour has long sweeping curves from the wave plus local lobes from the bumps.

Aggregation: the canvas is divided into square tiles of pitch p (px at a 720px reference square, scaled by min(W,H)/720 so the tile count, and therefore the picture, stays the same on any viewport). Each tile takes 4 by 4 evenly spaced samples inside it; a tile is ink if 8 or more of the 16 samples are at or above 0.5, ties going to ink. Two inks only: warm near-black #26221d on warm paper #f3efe6. No dots, no segments, filled tiles only. No scene, no borrowed palette.

The one variable is tile pitch. Query param ?pitch= pins it; ?seed= pins the field seed; ?bare=1 hides the caption (judging sheet frames). Default pitch is 24, the best pick below. Watch-only still: no interaction, no motion. A deterministic still carries the question; motion would only distract from the boundary read.

Principle: the boundary belongs to the aggregation rule, not the field, following studies #996/#997 on partitions and mediators. Re-anchored in ig-inspiration/BRIEF.md: rule-based mark-making, one function, one ink, full image.

## Pitches compared

Nine candidate pitches rendered at 720x720 from the actual piece, same field, same seed: 6, 10, 16, 20, 24, 30, 36, 54, 90. Ink share stays near 54 percent at every pitch (53.8 to 54.7 percent), as a majority rule should: aggregation moves the boundary, it does not add or remove ink. Tile counts across at 720: pitch 10 gives 72 tiles, 24 gives 30, 36 gives 20, 54 gives 14, 90 gives 8.

## Best-frame pick

Best pitch is 24 (30 tiles across). At thumbnail size the staircase is unmistakable on every edge, the notch at the top of the dark mass, the long bottom-right curve, the left edge, yet the diagonal mass still reads as the field's own shape: you can still see the curve through the steps. That is the boundary made legible, both reads in one frame. Pitch 20 is close but the steps are still shy at thumbnail size; pitch 30 is close but the notch is already squaring into a tab. 24 is the pitch where the field read and the tile read hold each other in balance, and the frame stands alone as a bold diagonal composition at thumbnail size.

## How each sibling reads

Pitch 10 (fine): the boundary is nearly smooth, steps visible only on close inspection. The picture reads as the field, a two-tone abstract with one sweeping dark mass. The floor of the range: the tiling has not yet announced itself.

Pitch 24 (best): the contour is visibly stepped everywhere while the field's shape stays intact. The boundary between field-read and tile-read is the picture.

Pitch 36 (medium): chunky blocks, the shape still recognizable but the steps now dominate the read; the top notch has become a protruding square tab. The tile read is winning.

Pitch 54 (coarse): big blocks, 14 across; the diagonal mass is still there as a ghost, but the picture is now a block arrangement first and a field second. The far end of the range: the tiling has taken over.

The siblings visibly move the boundary from field to tile, from smooth at 10 to blocks at 54.

## QA measurements

Rendered from the actual piece with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, and 720x720 for the default pitch, and at 720x720 for all nine candidate pitches, and every render inspected visually. The render tool takes an optional query-string argument for ?pitch= renders (backward compatible; seed-only renders reproduce the shipped density-figure best frame byte for byte).

Stills at 720x720, md5 and bytes:
- p-fine.png, pitch 10: fc01033434ff6ab2420c35b02440972c, 4,641 bytes
- best.png, pitch 24: 56f1782fb107723fc586e0e845a88eba, 4,181 bytes
- p-medium.png, pitch 36: 386872a649209ca62938220760a9f646, 4,036 bytes
- p-coarse.png, pitch 54: d0daa1249474211e4d88cce118226735, 3,914 bytes

Determinism: best frame rendered three times at 720x720 (two explicit re-renders plus the default render with no ?pitch= pin), md5 56f1782fb107723fc586e0e845a88eba every time, so the default is the best pick. Each still is byte-identical to a fresh render of the same params.

Phone 390x844: full-bleed field, notch and diagonal mass read, nothing clipped or detached. Desktop 1280x900: same composition (pitch scales with the viewport), nothing clipped. The field stretches with the viewport aspect, so the square is the intended frame and the other sizes are the same picture reframed, not a different one. Thumbnail check: the five pitches 16, 20, 24, 30, 36 downscaled to 180px side by side, the step from smooth to blocky reads clearly across the row.

## Warts

The field is a single connected dark mass, so the fine end is a fairly plain two-tone abstract with no interior detail. The question is about the boundary and the boundary is all there is; there is no second feature to look at. At pitch 36 and coarser the top notch reads as a square tab glued onto the mass rather than as the field's edge, which is the tiling doing its work, but it is the least faithful part of the coarse read. The dark mass touches three frame edges, so the field is cropped by the frame; on a tall phone the vertical stretch makes the mass dominate more than on the square. Ink share is 54 percent, slightly ink-heavy; a lighter balance might read more openly, but the current balance keeps the diagonal mass as the figure against the paper corners. The caption chip sits over the artwork at bottom left on the live piece; it does not appear in the stills, so Bug judges the bare field.

## Judge bar

Met, in my judgment. The best frame stands alone at thumbnail size, and the siblings visibly move the boundary between field-read and tile-read from smooth at pitch 10 to blocks at pitch 54. Bug judges the images; this stays a study until he passes it.
