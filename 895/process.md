# No.895 – The Late Mail

Prompt CL1 / PP1279, study #265 calvin-leon. Gallery date 2004 · 06 · 24.

## Driver

An archive queue of aged film frames releases one frame at a time on a slow cadence, and each frame carries its capture date and its much later release date as fixed in-frame text, so the delay itself is the artwork.

## Mechanism

A seeded queue of three procedurally generated tonal "film frames." Each frame is drawn fresh from its own mulberry32 stream (seed derived from the piece seed and the frame index, so every frame is a pure function with no carried state): a sky band and a land band as layered gradients in a memory-color palette, one soft motif (a feathered sun disc or a window-light rectangle with a quiet mullion cross), 2,200 grain specks, dust specks, two to four hairline scratches, uneven edge wear, and a vignette. The 60 s loop gives each frame a 20 s slot: held for ~16 s, then a ~4 s crossfade into the next. Dust density is not decorative: it is computed from the frame's capture age (5 specks per month between capture and the June 2026 release), so the oldest frame is visibly the most worn. Each frame carries its date pair in small quiet white monospace low in the frame. Default seed 895; `?seed=` overrides it and regenerates the queue's surfaces (positions, wear, grain) while the date pairs stay fixed per frame index.

## Interaction

Watch-only. No pointer handling, no hint text. The piece is a release schedule, not an instrument.

## Acceptance criteria — measured

1. **Frame one re-render byte-identical.** Two independent 720×720 renders of frame one: md5 `1e3eab1b0a69a25655dc418e2d471d41` both times; a third render after staging matched again, and the time-sampling harness's t=0 hash equals the same value. PASS.
2. **Exactly 3 distinct frames across a 60 s cycle.** Sampled at t = 0, 8, 18, 28, 38, 48, 58 s (720×720): held frames at t=8 / 28 / 48 all hash-distinct; t=0 equals t=8 (hold is steady); mid-crossfade t=18 differs from both neighbours; t=58 (fade back to frame 1) differs from t=48. PASS.
3. **Dust count monotonic with capture age.** Frame 1: shot mar 2019, age 87 months, 435 dust specks. Frame 2: shot aug 2020, age 70 months, 350 specks. Frame 3: shot nov 2021, age 55 months, 275 specks. Strictly increasing with age. PASS.
4. **Only visible text is the date pairs + caption plate.** By construction: the only fillText calls are the per-frame date pair ("shot mar 2019 · released jun 2026" and its siblings) and the caption plate ("No.895 – The Late Mail" / "2004 · 06 · 24"). Verified in the desktop, mobile, and sampled-time renders. PASS.

Renders inspected: desktop 1440×900, mobile 390×844, thumb 720×720, plus loop samples at t=18/28/48. Two visual fixes were made during QA and re-gated: the sun disc's hard rim was replaced with a feathered radial falloff, and the first edge-wear pass (coarse blocks, read as crenellations) was replaced with fine, low-alpha segments.

## Deviation note

The prompt's photographic scene is realized as generated tonal frames — layered gradient fields with film grain, dust, and wear — not as literal photography and not as a depicted scene, per the project's creative-direction reset. No photographic assets exist in the piece; every pixel is computed.

## Files

- `index.html` — single self-contained piece, canvas 2D, no external assets, no audio.
- `thumb.png` — 720×720 render of frame one (198,399 bytes as rendered; poster quantization, if wanted, is a publish-step concern).
