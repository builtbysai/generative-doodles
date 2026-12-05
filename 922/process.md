# No.922 – One Dial

DS4, PP1306, study #268 dante-sisofo. One night scene (smoke over a hotel
sign, a construction site, a face half lost in black) tone-mapped by a single
exposure-compensation parameter that the drag rides linearly. No presets, no
filters, no auto-exposure, no other controls.

## Creative brief

- Subject: a night street at the moment the exposure dial is pushed too far.
- Visual principle: high-contrast black and white as a limitation engine;
  one luminous subject (the hotel sign) against a background that crushes.
- Computational mechanism: a tone-mapping LUT driven by one parameter d in
  [0,1]; v' = (1-d)*v + d*sigmoid(K*(v-T)), K=45, T=0.62. At d=1 the frame
  is two values with a hairline grey between.
- Artistic opportunity: the same scene is two photographs at once, a readable
  night scene at the low end and a graphic two-value print at the high end,
  and the visitor chooses where on that line the frame sits.
- Driver, in one sentence: the drag is the exposure dial.

## Acceptance criteria (measured)

- At dial 1.0 the frame is two values with a hairline grey: 1280x900,
  94.74% of pixels <= 8, 4.66% >= 247, 0.60% between. PASS.
- The highlights hold at the extreme: the hotel sign panel, the scaffold
  work lamp and the eye are still white at dial 1.0 (visible in the d100
  render). PASS.
- Drag maps linearly to the dial: simulated pointerdown at x=100, move to
  +0.5 span (0.45*W) moves dial 0.450 to 0.950; +1.0 span clamps at 1.000.
  PASS.
- Frame holds on release: dial reads 1.000 after pointerup, unchanged.
  PASS.
- Frame-one determinism: two renders at the default dial are md5-identical
  (c6b05883f0322ddb1fe22e7048514286). PASS.
- ?seed= changes the variation: seed 123 render differs from seed 922;
  seed 922 is byte-identical to the default render. PASS.
- No em dashes in visible copy (grep count 0). PASS.
- Poster: 720x720, 68,711 bytes (under the 150 KB target), decodes as RGBA,
  rendered from the actual piece at dial 0.75 with ?poster=1. PASS.

## Variant comparison

Three parameter variants rendered at 1280x900, default dial and dial 1.0,
and inspected visually.

- V1 (dial 0.45, K 45, T 0.62, 7 smoke blobs, glow 0.18): frame one reads
  as a night scene, face and sign legible, dial has travel both ways.
  Default: 60.97% black, 37.61% mid. Extreme: 0.60% mid. CHOSEN.
- V2 (dial 0.55, K 60, T 0.60, 9 smoke blobs, glow 0.22): frame one
  already heavily crushed (64.93% black), smoke heavier, less room to
  explore the low end. Rejected.
- V3 (dial 0.35, K 35, T 0.66, 5 smoke blobs, glow 0.14): frame one
  brightest (52.07% black, 46.61% mid) but the crush at the high end feels
  no different from V1 (0.67% mid) and the scene reads flatter. Rejected.

## Build history (refine rounds)

- v1: face nearly invisible at frame one (face value #545452 crushed below
  the sigmoid threshold), nose highlight floated as a detached white
  triangle, smoke stained the sign panel black at the extreme.
- Refine 1: face lightened to #7d7d7a, black overlay cut from 62% to 45%
  of the face width, smoke brightened to 170-215 so lit smoke merges with
  the panel instead of staining it. Extreme mid fell 0.81% to 0.47%.
- Refine 2 (visual miss): the pavement was painted over the lower two
  thirds of the face, leaving a grey dome. Moved the face draw after the
  pavement so the figure sits in the foreground.
- Refine 3: crown was a flat horizontal top; redrew the face path with a
  curving crown, moved the rim light start to the brow, narrowed the nose
  highlight slab, shrank the cheek crescent. Face now reads as a looming
  profile with eye, rim-lit nose, lips and chin.

## Dedupe note

No.913 "Test Print #4" is also a single-parameter drag, but it drives
enlarger FOCUS (sharpness). No.922 drives EXPOSURE (tone crush). Different
parameter, different visual: here the background crushes to black while the
highlights hold, and at the extreme the frame is two values. The crush and
hold are the whole piece.

## Poster

Rendered from the actual piece at dial 0.75 (EV +1.0) via ?poster=1, which
suppresses the caption plate and dial track so the poster carries no text
or UI chrome. The HOTEL lettering visible in the poster is the artwork
itself (the sign), not a caption. 720x720, 68,711 bytes.

## Warts

- The face is schematic: the cheek crescent still reads slightly leaf-like
  at desktop size, and the chin shadow is a hard-edged dark slab.
- The crane reads as a faint diagonal line at phone width; the mast is
  barely visible against the sky.
- The scaffold work lamp halo is large relative to the lamp and can read
  as a small moon.
- At dial 0 the scene is flat grey (identity tone map); the low end of the
  dial is a proof of the mechanism, not a second composition.
- The face bottom edge is a straight crop where the figure meets the
  bottom of the frame.
