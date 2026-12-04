# No.910 "The Whole Roll"

Study #266 pj-agbay, prompt PA8 / PP1294 "The Whole Roll" (after Agbay's Substack roll series, M9).
Date: 2004 · 07 · 09. Gallery note draft: "The whole roll in order: the good, the bad, the test shots, the double exposures. Tap to advance one frame."

## Brief

**Subject.** Agbay's Substack roll series publishes every frame of a 36-frame roll: the good, the bad, the ones he wishes he exposed better, the test shots, the double exposures, the cat. Nothing is edited out; the roll is the unit of publication, not the portfolio edit.

**Visual principle.** A horizontal film strip, perforations at the edge, film border visible on every frame. Per-frame honesty: test shots thin, doubles ghosted, the good ones full. No selects, no hero frame; the current frame sits centered with its neighbours peeking, leader film before frame 1 and after frame 36.

**Computational mechanism.** A roll of 36 generated frames with exposure variance by seeded rule in fixed order (20 good, 8 thin, 7 double, 1 cat). Tap advances the window exactly one frame; the window stops at frame 36. No frame is ever removed, reordered, or skipped.

**Artistic opportunity.** Completeness as honesty: the bad frames are the contract. The generative version makes the roll itself the artwork, stepped by the viewer one frame at a time, bad frames included.

**Driver (one sentence).** A roll of 36 generated frames with exposure variance (thin, double-exposed, good) in fixed order, film borders and perforations visible; tap advances the window exactly one frame, and no frame is ever removed, reordered, or skipped.

**Acceptance criteria (checkable).**
1. Exactly 36 frames in fixed seeded order; same seed gives the same roll (type counts 20 good / 8 thin / 7 double / 1 cat).
2. Tap advances the window exactly one frame, verified by harness (pointer events dispatched, frame counter read back).
3. Frame types include thin, double, and good by rule; thin reads washed, double reads ghosted (two scenes), good reads full.
4. Film border plus perforations visible on every frame, including leader frames.
5. No frame ever removed or reordered; window stops at frame 36, hint becomes "End of roll."
6. Caption drawn in canvas (899 convention): "No.910 – The Whole Roll", "2004 · 07 · 09", current frame "frame 01 / 36", hint "Tap to advance the roll one frame."
7. Deterministic first frame at fixed phase (window on frame 1, no wall clock); ?seed= re-rolls the roll; ?frame=N is a QA-only start position.

## Build-time gate

(a) Mechanism in one sentence: yes, the driver above.
(b) Executable rules, not viewpoint/palette: yes. 36 frames; seeded shuffle of a fixed type multiset; tap = window +1 frame, clamped at 36; strip slides as one unit (band, perforations, frames, edge numbers).
(c) Interaction earned, not bare reseed: yes. Stepping the roll frame by frame IS the publication contract; the tap is the only way the roll advances, and it advances exactly one frame.
(d) Deserves space beside the strongest work: yes, if the frames read as photographs and the strip reads as film. Gate on the renders: strip must read as a film strip at first glance; at least one thin, one double, and one good frame visible in the first window; the cat frame must read as a cat.

Gate verdict: PASS (see QA below).

## Variants compared

- V1 "wide strip" (shipped): frameH = H*0.44 desktop, ~2.2 frames visible, dark ground #14110e, counts good 20 / thin 8 / double 7 / cat 1. Reads as a film strip at first glance: band, perforations, borders, neighbours peeking, leader at both ends.
- V2 "one frame": frameH = H*0.68 desktop, ~1.1 frames visible, same dark ground and counts. The frame fills the width but the roll-ness is gone: no neighbour, no strip feel, reads as one big photograph with sprocket holes. Rejected.
- V3 "light table": light ground #d8d2c4 with dark band, same wide-strip geometry, heavier bad mix (good 13 / thin 12 / double 10 / cat 1). Perforations pop, but the hint text (light grey on light ground) is nearly invisible at the bottom right, and the piece reads as a contact sheet on paper rather than film. Rejected.

Winner: V1. Two fixes after the comparison: the window scene's plant was one merged blob (leaves separated), and thin frames were over-washed (scene alpha 0.55 to 0.65, white wash 0.28 to 0.20) so test shots stay legible.

## QA

- Renders: node ~/workspace/tools/render-piece.js at 1280x900, 390x844, 720x720, all inspected. Desktop: strip centered, frame 1 (thin window test shot) centered with frame 2 peeking right and leader left; caption and hint legible. Mobile: frame nearly full width, neighbour peeking, leader at left; pixel-checked band y 278..566, frame 1 left border x=27, centered. 720x720: same as desktop at smaller scale.
- Frame spot checks (render-frame910.js with ?frame=N): frame 2 good (table scene, full exposure, plates/bottle/glass legible); frame 5 double (window + table ghosted, two scenes visible); frame 24 cat (silhouette on the sill, ears and curled tail read instantly); frame 36 good (window, B and W family) with hint "End of roll." and leader visible both sides.
- Tap: harness /tmp/qa910.js dispatches real pointerdown/pointerup through the captured listeners and steps the animation clock. Start frame 1; 1 tap to frame 2, float exactly 1.000; drag does not advance; long hold (>0.35 s) does not advance; 34 more taps reach frame 36, float exactly 35.000; tap past the end stays at 36. Re-run on the final file: identical results.
- Roll audit: types() dump gives exactly thin 8, good 20, double 7, cat 1; frame 1 is thin; cat is frame 24.
- Poster: 720x720 render of frame 24 (the cat, the roll's signature frame) saved as thumb.png; 21,885 bytes, 720x720 PNG, decodes (verified with PIL + file). Well under the 150 KB target. Caption in poster reads "frame 24 / 36", per the settled captions-in-poster convention.
- Reduced motion: advance() jumps with no slide when prefers-reduced-motion matches. No audio. No em dashes in visible copy (en dash in the title, per the 899 live convention).

## Warts

- Frame 1 is a thin test shot by rule, so the gallery first frame is washed out; the poster uses frame 24 (cat) instead, which the brief allows as a representative frame.
- The table scene's plates read as large white ovals; naive but legible as a photograph.
- On tall phones the strip sits mid-screen with dark ground above and below; inherent to the strip format, same character as No.902's empty lower third.
- The hint shortens to "Tap to advance one frame." below 480 px wide so it never touches the caption plate; full text on desktop and poster.
