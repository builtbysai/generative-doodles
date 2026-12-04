# No.898 – Perforation Strip

Prompt CL4 / PP1282, study #265 calvin-leon. Gallery date 2004 · 06 · 27.

## Driver

A Super 8 film strip, sprocket holes kept as the left margin, shows three frames at a time from a seeded 12-frame roll, and tapping advances the window exactly three frames, with two favorite frames recurring later in the roll like a souvenir being re-handled.

## Mechanism

A horizontal black strip crosses the middle band of a quiet dark ground (#1c1915), full width at every viewport size. At the strip's left edge sits a single column of rounded-rect sprocket holes, filled with the ground colour so they read as punched holes; the perforation geometry is constant by construction (see criteria). Three frame windows sit to the right of the sprocket column behind a fixed clip, so the roll slides behind the window rather than the window moving.

The roll is 12 frames generated from a mulberry32 PRNG (default seed 898; `?seed=` overrides). Each frame is a tonal landscape stored as size-independent fractions: a daylight sky gradient from one of six palette families, four layered mountain bands as seeded ridge polylines, an occasional pale sun, and one accent shape standing on the third ridge — either a pink block "jacket" (#e2608c) or a pale disc "cow" (#f2ecd8). Frame contents carry gentle film jitter: a sub-pixel offset (max ~0.9 px) that is a closed-form sum of sines in t and the roll index. The strip, the frame edges, and the sprocket column are drawn outside the jitter transform and stay steady.

Positions in the roll are 0-based. The favorites are exact recurrences, not redraws: roll position 10 is the same frame object as position 2, and position 11 is the same object as position 7.

## Interaction

Tap (pointerdown, with mousedown/touchstart fallback) records an event in a tap list. The slide offset is a closed-form function of that event list and t: each tap contributes exactly 3 frames, eased with a smoothstep over 0.4 s. The window position is the offset modulo 12, so the roll wraps. Hint text: "tap to advance the strip", small, in the template hint place. No audio, no mic.

Determinism: frame one is drawn synchronously at fixed phase (draw(0) boot pattern via resize at t=0); the animation loop is a plain function declaration; elapsed real time only sets the phase t, and every moving quantity (jitter, slide) is a closed-form function of t and the recorded tap events.

## Measured acceptance criteria

Rendered and measured with `~/workspace/tools/render-piece.js` (node-canvas) plus a Node harness reading the piece's QA hook (`window.__perforationStrip`).

1. **Frame one re-render byte-identical — PASS.** Two independent 720×720 renders of frame one are byte-identical: md5 `740d9ebab894d6777c0badeb44adc108` (23,727 bytes). `thumb.png` is that frame.
2. **Sprocket holes per visible frame height constant and evenly spaced — PASS.** Pitch = frame height / 4 exactly, i.e. 4 holes per frame height; the strip pads half a pitch above and below the frames, giving exactly 5 holes per strip height at every size. Measured: desktop 1440×900 — frame height 326.15 px, pitch 81.5368 px, spacings [81.5368, 81.5368, 81.5368, 81.5368]; 720×720 — frame height 161.72 px, pitch 40.4301 px, spacings all 40.4301; mobile 390×844 — frame height 82.81 px, pitch 20.7018 px, spacings all 20.7018.
3. **Tap advances exactly 3 frames; 4 taps return to the start window — PASS.** Window start (settled, 0.5 s after each tap): start 0 → tap 1 → 3 → tap 2 → 6 → tap 3 → 9 → tap 4 → 0. Mid-slide check: at t = tap + 0.2 s (half of the 0.4 s slide) the offset is exactly 1.500 frames (smoothstep midpoint). Total offset after 4 taps: 12 frames = one full roll.
4. **Frames at roll positions 10 and 11 equal positions 2 and 7 — PASS.** Roll length 12; the first 10 frames have 10 unique signatures; signature[10] === signature[2] and signature[11] === signature[7] (identical serialized frame parameters, same object by construction).

Visual check (fly's renders at 1440×900, 390×844, 720×720): sprockets read as a punched column at the strip's left edge; the three frames read as a sequence on one continuous strip, not a slideshow; the strip stays horizontal on the tall phone frame; accents sit on the ridges. Poster: 720×720, 23,727 bytes, under the 150 KB target.

## Deviation note

The prompt's photographic summit frames are realized as generated tonal landscapes (layered mountain bands in daylight tones with one abstract accent shape per frame) per the creative-direction reset: no photographic or external assets, everything drawn from the seeded roll.
