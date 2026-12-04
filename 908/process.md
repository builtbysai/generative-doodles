# No.908 — The Old Fashioned Way (PP1292, study #266 pj-agbay)

## Brief

**Subject:** Kielbasa coils over a steaming vat in a working kitchen, shot on film with the flash fired straight into the steam. The vat is low and dominant, the coils are stacked on it, the steam rises through the flash. No styling props, no clean surfaces.

**Visual principle:** Honest documentary light. The flash is the only hard light: it catches the vapor and the fat, falls off fast, and leaves the room in warm tungsten murk. The coil stack is a static anchor; the steam is the only moving thing, and it reads as work, not atmosphere.

**Computational mechanism:** A steam-particle system lit by a pulsing direct-flash light source. Particles spawn across the vat mouth, rise with a slow wander, and grow and fade over their life; each particle's brightness is computed from its distance to the flash point and multiplied by a slow flash pulse. The coil stack is drawn once from seeded geometry and never moves. Film grain is scattered over the whole frame.

**Artistic opportunity:** Agbay's heritage-food documentary covers a kitchen the way it covers a neighborhood. The generative version can do what a still cannot: keep the steam working and let the flash keep firing, so the viewer watches the room prove itself over time.

**Driver (one sentence):** A steam-particle system lit by a pulsing direct-flash light source, rising from a static coil-stack anchor over the vat, with film grain over the whole frame.

## Relevance

Heritage food covered like a neighborhood being documented: the steam, the coil, and the vat are the subject, and the flash fired into the kitchen is honest about the room. The generative version is the lit-particle system: steam as work, flash as the light that proves it.

## Acceptance criteria (checkable)

1. Steam particles rise continuously from the vat mouth, visible at frame one.
2. The flash pulse visibly relights the steam on a slow cycle (period 5-9 s, well under 14 Hz).
3. The coil stack is a static anchor, low and dominant in the frame; the vat mouth sits in the lower half.
4. Film grain covers the whole frame.
5. No styled surfaces, no props, no clean marble; the flash source (the burst glow at the top of the frame) is visible, not hidden.
6. Watch-only: no pointer interaction of any kind.
7. Caption in-canvas, bottom-left: "No.908 – The Old Fashioned Way", date "2004 · 07 · 07", hint "Watch the steam rise and the flash pulse."

## Build-time gate

- (a) Mechanism in one sentence: a steam-particle system lit by a pulsing direct-flash light source, rising from a static coil-stack anchor over the vat, with film grain over the whole frame. PASS.
- (b) Executable rules, not viewpoint/palette: particle spawn band, rise speed, growth and fade envelopes, brightness from distance to the flash point, flash pulse period, coil geometry from seeded parameters, grain count and alpha range. PASS.
- (c) Interaction earned or bare reseed: watch-only per the prompt; rearranging the kitchen would stage what the piece insists is documentary. No interaction. PASS.
- (d) Deserves space beside the strongest work: the lit-steam field over a dominant vat is a strong single image; the pulse gives it a reason to be a living piece rather than a still. PASS (judged at QA; see below).

Gate verdict: PASS, build as experiment.

## Variants compared

- V1: 90 steam particles, flash period 7 s, 3-coil stack + draped coil. Steam read as a thin band with a gap above the coils; background wisps rendered as flat ellipses with visible hard edges (read as atmosphere, forbidden by the prompt); the flash burst rendered as a hard-edged disc that read as a moon; the draped coil read as a V/checkmark; the vat-body sheen read as a separate oval smudge.
- V2: 160 steam particles, flash period 5 s, 3-coil stack + draped coil. Steam field much more continuous and work-like; same wisp/flash/drape defects as V1.
- V3: 60 steam particles, flash period 9 s, 4-coil taller stack + draped coil. The taller 4-coil stack read best as a stack; steam too sparse.
- V4 (refine of V2+V3): 160 particles, 7 s period, 4 coils, wisps rebuilt as radial-gradient blobs, flash burst shrunk to a small hot core with soft spill only, coil inner ring softened (0.55 to 0.35 alpha) with a lower shadow arc added for tube roundness, steam fade envelope quickened (exponent 0.7 to 0.55), vat sheen dropped to 0.045. Steam now reads as a rising column; flash reads as a flash pop.
- V5 (final): V4 with the draped coil rebuilt as a true half-ellipse U (the quadratic version still pointed) and the vat sheen kept at 0.045. The drape now reads as a coil loop hanging over the rim at all three sizes.

Winner: V5. Shipped parameters: 160 particles, 7 s flash period, 4 coils, steamMaxA 0.34.

## QA notes

- Rendered with node render-piece.js at 1280x900, 390x844, 720x720; all three inspected.
- 720x720: vat low and dominant, 4-coil stack with fat glisten and sear blotches, steam column rising through the flash, flash dot visible at top center, grain over the whole frame, caption legible bottom-left. PASS.
- 1280x900: composition holds; steam column widens but stays a working column over the vat; drape reads as a loop over the rim. PASS.
- 390x844: full-bleed, vat dominant in the lower half, coils and steam read; tall-phone dark space above the steam, same class of wart as No.900-902. PASS.
- Motion verified: a test render at t=3.5 (flash minimum) is visibly dimmer in steam and flash dot than frame one, with the coil stack byte-identical in position (md5 differs, confirming the time-driven path); flash period 7 s is ~0.14 Hz, far under the 14 Hz limit. Reduced motion freezes the piece at frame one (no rAF loop).
- Caption in-canvas, 895-899/901 convention, en dash (no em dash): "No.908 – The Old Fashioned Way   2004 · 07 · 07" + "Watch the steam rise and the flash pulse."
- Poster: thumb.png is the 720x720 render of the actual piece, 720x720, 283,742 bytes, decodes OK. Over the 150 KB target but under the 300 KB warn line; the weight is the full-frame film grain (same cause as No.899, where quantize was rejected for banding the haze).
- No interaction of any kind (watch-only per the prompt); no audio; no em dashes in visible copy; ?seed= default 908.

## Gate verdict

KEEP. Visual merit (lit steam column over a dominant vat and coil stack, honest documentary light) and computational merit (distance-lit particle system with a slow flash pulse, seeded static coil geometry) both present. Ready to publish as No.908.

## Warts

- Poster 283,742 B, over the 150 KB target (under the 300 KB warn line); grain-driven, same as No.899.
- On tall phones the coil stack is small in the frame with dark space above the steam and below the vat; the composition holds but the piece reads smaller than on desktop.
- The steam column's left/right edges on desktop are a soft cloud bank rather than a narrow plume; reads as steam over a vat, not as a defect.
