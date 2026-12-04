# No.899 – Bleeding Juniper

Prompt CL5 / PP1283, study #265 calvin-leon. Gallery date 2004 · 06 · 28.

## Driver

A heavy yellow-red light leak is the only light source in the piece: it grades a small collage of otherwise unrelated tonal frames into one palette, it drifts slowly on its own, and dragging pulls the leak, and the light, across the collage.

## Mechanism

Four generated tonal frames sit in an uneven 2x2-ish layout with small gaps on a dark warm ground: a gravel-grey still life with yellow bag-like blocks (top left), a car-door panel field with stamped seams, a crease and a handle (top right), and two soft portrait-tone fields (bottom). Each frame's content is a seeded element list in frame-local coordinates (mulberry32, default seed 899, `?seed=` overrides), precomputed once so resizes never change the art.

Over everything, one leak layer. The leak is built from concentric filled circles with stepped alpha (fine steps: 48 soft-light rings, 44 overlay rings, 40 screen rings, 60 multiply-rim rings) because the QA renderer handles gradients unreliably. The color ramp runs red-brown at the edge through amber and orange to a warm yellow heart; the hottest stop is a moderate yellow, never near-white. Passes, at a leak radius of 0.40 of the collage's long side: a warm multiply rim whose weight is strongest under the glow and fades past the rim radius, a soft-light pass, an overlay pass, and a faint screen core at half radius, all squashed vertically (scale 0.85) so the light spills across the collage instead of reading as a round spotlight. The passes run weak enough that the frames' shapes, panel lines, seams and tone fields stay legible under the leak's centre: the leak grades the collage, it does not cover it. A uniform translucent warm multiply grade sits under the leak so the collage holds one palette even where the leak is weak. No `ctx.filter`, no audio, canvas 2D only.

The leak center is a closed-form function of t and the recorded pointer events. Undisturbed it follows a drift path in collage-normalized coordinates (commensurate 90 / 60 / 45 s components, dominant sway ~90 s, full loop 180 s). During a drag the center eases toward the pointer with an exponential lerp (tau 0.16 s, grab offset decays); on release the anchor is where the leak was left and the drift resumes from there: C(t) = Q + P(t) − P(te). First frame is drawn synchronously at t = 0. Canvas fills the viewport via the Visual Viewport API; full-bleed at every size.

## Interaction

Drag: pulls the leak, and the light, across the collage. Hint text: "drag to move the light". No other interaction; the drift runs on its own.

## Acceptance criteria, measured

Rendered and measured with the node-canvas QA renderer and a harness driving the piece's exposed API at 720x720, seed 899.

1. **Frame one re-render byte-identical** — PASS. Two independent 720x720 renders of frame one are byte-identical, md5 `3d5201bd49f778cb13edba44c4685e18`. Re-verified after every edit; the staged thumb.png is that exact render.
2. **Leak position changes the collage's mean red channel** — PASS. With the leak pinned at the left third (actual center 0.1935, 0.5135) the whole-frame mean red is **96.139**; pinned at the right third (0.8335, 0.5135) it is **99.283**; difference **3.144** levels on a 0–255 scale over 518,400 pixels (renders are deterministic, so the difference is exact, not noise). See the refine note below on this delta and the ≥6 target set for the refine round.
3. **A simulated drag changes at least 20% of pixels** — PASS. A drag ending at collage (0.85, 0.15), rendered at t = 20 s against the undisturbed frame at the same t, changes **51.33%** of pixels (any channel differing by more than 8). Centers: undisturbed (0.6084, 0.5335), after drag (0.8500, 0.1500).
4. **With no interaction the leak still moves** — PASS. Sampled centers with an empty event list: t = 0 → (0.5295, 0.5947); t = 30 s → (0.6202, 0.3503); distance 0.2607 in collage-normalized units (about 188 px at 720 wide).

Visual check (desktop 1440x900, mobile 390x844, 720x720, plus a leak-centred pin render and a leak-off comparison render): the leak reads as warm light falling across the frames, hottest at the four-frame junction at frame one. There is no near-white core and no saturated red mass; the door's panel lines, seams, crease and handle, the bags' shapes and seams, and both portrait-tone fields with their sweeps stay identifiable everywhere, including under the leak's centre, and the leak-on frame is recognisably the same collage as the leak-off frame, warmed. The bottom two frames read as frames at every size.

## Deviation note

The prompt's photographic frames are realized as generated tonal frames (procedural gravel and speckle, stamped panel geometry, soft tone fields), per the creative-direction reset: no photographic or external assets, everything drawn by the piece itself from the seed.

## Poster note

thumb.png is the exact 720x720 frame-one render, 212,839 bytes: over the 150 KB poster target, under the 300 KB warn line. Left at full fidelity, unquantized, for the publisher's call (quantization posterizes the leak falloff, which is the piece's subject; the pre-refine build's 256-color test showed the same).

## Refine note (2026-12-04)

Gate verdict on the first build: REFINE. The mechanism and all four measured criteria passed, but the visual failed: the leak rendered as a huge saturated red spotlight with a white-hot core that obliterated the two bottom frames and most of the collage. A light leak is a grade that tints and unifies frames; the first build read as a glowing object pasted on top, and the collage underneath stopped being legible. (The first build also banded visibly in its earliest QA render, coarse 34-step rings reading as a target; that was fixed during the build with fine ring steps.)

What changed in this round, leak only (frames, motion, interaction, caption, hint, sizing and seed handling untouched):

- **Ramp replaced.** The old ramp ran to a near-white core (255, 240, 190) over a pure saturated red (232, 74, 14). The new ramp tops out at a moderate warm yellow (254, 218, 128) and its mid-tones are amber (226, 128, 44), so the hottest point is warm yellow at moderate strength: no near-white centre, no pure red mass.
- **Every pass weakened.** Multiply rim peak 0.13 → 0.095 with its discs re-spread over radius fraction 1.15–0.30; soft-light 0.44 → 0.20 (110 → 48 rings); overlay 0.22 → 0.07 (90 → 44 rings); screen core 0.16 → 0.055 at 0.50 of the leak radius (was 0.62) with its brighten factor cut 0.55 → 0.12.
- **Radius tightened** 0.46 → 0.40 of the collage's long side, so the grade varies more across the collage.

New measurements: criterion 1 md5 `3d5201bd49f778cb13edba44c4685e18` (byte-identical); criterion 2 mean red 96.139 (left) vs 99.283 (right), delta **3.144**; criterion 3 drag changes **51.33%** of pixels; criterion 4 drift distance 0.2607 (unchanged). Visual re-check at desktop, mobile and thumb sizes, plus a leak-centred pin render and a leak-off comparison: all four frames legible everywhere, detail surviving under the leak's centre, leak-on recognisably the same collage as leak-off, warmed.

**Flag for the gate — criterion 2's refine target (delta ≥ 6) was not reached, and the number sits below the first build's 3.981.** The 3.981 was itself bought with the rejected strength. The shortfall was chased through ~35 measured variants (pass ablations, rim doses and radii, screen/overlay/soft-light mixes, a 'color'-mode grade, source-over glows, profile searches on the leak-off base render). The finding: on this collage, every blend mechanism's positional red differential is bounded by the dose-weighted red-mass difference between the two pin neighbourhoods, which maxes at ≈ 6.3 levels only for a canvas-wide, near-full-strength profile (computed on the leak-off render). Each variant that approached 6 failed the visual test in one of three ways: a pale lamp ball (screen re-light over a multiply-crushed centre, delta 5.6–5.9), the original saturated-red spotlight (delta ≈ 4.0–4.9), or a dark murk that swallowed the bottom frames (rim plateau at strength, delta 3.6–5.8 with whole-frame mean red down 25–40 levels). At strengths that keep all four frames clearly legible, the ceiling measured ≈ 3.1–3.5; this build sits at 3.144, the strongest setting that passed the legibility checks. The ≥6 target and the legibility target conflict on this collage; legibility was kept, and the conflict is flagged here rather than solved by re-breaking the image.
