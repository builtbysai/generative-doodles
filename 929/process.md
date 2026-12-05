# No.929 - The Goethe Engine

Prompt AW3 / PP1313, study #269 alex-webb (M3, color as structure: the
Goethe engine; "colour came out of the tension between light and dark").
Gallery date 2004 · 07 · 28. Gallery note: "Watch only: the sun drags
shadows across the color blocks; the blocks hold their weight as the
light moves."

## Driver

A slow sun parameter sweeps a street scene built from three load-bearing
color blocks against deep shadow, so the shadows lengthen and the block
saturation falls as the sun drops, until dusk fires one sign flicker per
cycle.

## Brief

Subject: a market street at the end of the day, composed the way Alex
Webb composes it: a red GIO sign, an orange rolling shutter carrying a
painted figure, a blue canopy over a market stall, all set against deep
shadow, with two pedestrians standing in the shadow zone.

Visual principle: color does structural work. Each block is geometry
first, drawn as architecture, and the shadow around it is what makes it
bear weight. The blocks stay; the tension between light and dark moves.

Computational mechanism: a sun engine with one phase parameter p in
[0, 1) over a 120 s cycle. Elevation is a sine hump (0 at dawn, 1 at
noon, 0 at dusk). Shadow length grows as elevation falls, block
saturation is coupled inversely to shadow length, and a hard-edged
shadow mass sweeps left across the frame as the day advances. The dusk
event (p crossing 0.84) fires a 0.9 s sign flicker exactly once per
cycle, then the sign glows steadily.

Artistic opportunity: the piece is a working demonstration of Webb's own
Goethe citation, that colour came out of the tension between light and
dark. The watchable behavior is the whole day passing across fixed
architecture.

## Acceptance criteria (measured)

1. Exactly 3 large color blocks, total area at least 0.20 of the stage.
   Measured via the QA hook: sign 0.076, shutter 0.122, canopy 0.042,
   total 0.240. Pass.
2. Shadow length: noon (phase 0.50) at most 0.08 of the stage; day
   ends (phase 0.05 and 0.95) at least 0.30. Measured: noon 0.060,
   phase 0.05 0.308, phase 0.95 0.308. Pass, a 5.1x range.
3. Saturation coupled inversely: 1.00 at noon, at most 0.75 at the day
   ends. Measured: noon 1.000, phase 0.05 0.705, phase 0.95 0.705,
   a drop of 0.295. Pass.
4. Shadow mass sweep edge moves at least 0.50 of the stage width
   across the day. Measured: 0.912 at phase 0.05 to 0.300 at phase
   0.85, a move of 0.612. Pass.
5. Dusk flicker fires exactly once per 120 s cycle, with at least 3
   pulses inside its 0.9 s window. Measured over 2 simulated cycles
   (dt 0.05): 2 starts, 10 pulses total, 5 per flicker; flicker window
   sampling (dt 0.02): 24 on samples, 21 off samples. Pass.
6. First frame deterministic: same seed renders byte-identical PNG.
   Measured: two renders at seed 929, md5 f5a3bccdea7197e08cc957cbcb4b015a
   both; seed 7 differs (07998d8c88c04328c624f60f5e8fb4d6). Pass.
7. Poster 720x720 under 150 KB, decodes, caption present at all three
   sizes. Measured: thumb.png 58,473 bytes, 720x720, read back and
   inspected. Pass.

## Mechanism details

Phase p = (0.15 + elapsed / 120) mod 1; first frame is fixed at p 0.15
(morning). Elevation = sin(pi * p), clamped to at least 0.02. Shadow
length = 0.06 + 0.32 * (1 - elevation)^1.5, in stage fractions. Shadow
angle runs from 55 degrees (morning, mostly downward) to 12 degrees
(dusk, mostly horizontal). Saturation = 1 - 0.35 * (1 - elevation).
Sweep edge = lerp(0.95, 0.30, clamp(p / 0.85, 0, 1)). Block colors are
desaturated toward their own gray by the saturation factor and warmed
slightly toward amber as elevation falls. Cast shadows are flat
parallelograms offset by the sun vector at 0.42 alpha. The shadow mass
is two flat layers (core 0.62 alpha, penumbra step 0.42 alpha) laid over
wall, street, and blocks alike, so the blacks never go flat. No
gradients anywhere; all fills are flat.

The flicker: when p crosses 0.84 and the flag is armed, flickerT starts
at 0.9 s and the sign face alternates between a bright red and a dim
red at 12 Hz. The flag re-arms only when the phase wraps. After the
flicker, while p stays past 0.84, two flat red halo rects glow around
the sign.

The composition lives in a square stage, the largest square inside the
scene rect: centered square on desktop, a width-sized square centered
vertically on a tall phone, with the wall extending above it and the
street below it. The caption plate sits bottom right, right-aligned
over the dark street and shadow mass, clear of the pedestrians. Grain
is 1200 static specks per seed.

## Interaction

Watch only. No tap, no drag, no reseed, no reload, no audio. The sun
cycle runs on its own; reduced motion freezes the piece at the first
frame. The hint line reads: "Watch only: the sun drags the shadows".

## Variant comparison

Three variants rendered at 720x720 and compared visually at the first
frame, plus the sun states measured by the harness.

- V1 (shipped): cycle 120 s, dusk 0.84, shadow 0.06 to 0.38, sat drop
  0.35, sweep 0.95 to 0.30, sign 0.38, shutter 0.36, canopy 0.42.
  First frame: sign shadow reads as a cast shadow, mass edge cuts the
  shutter cleanly, all three blocks legible. Poster PNG 58,473 bytes.
- V2: cycle 90 s, dusk 0.80, shadow 0.06 to 0.45, sat drop 0.45,
  sweep 1.00 to 0.22, shutter 0.40. First frame nearly identical to V1
  (shadow 0.217 vs 0.189, saturation 0.754 vs 0.809); the heavier
  desaturation dulls the morning frame without adding anything at
  dusk. Poster PNG 61,504 bytes. Rejected.
- V3: cycle 150 s, dusk 0.88, shadow 0.06 to 0.28, sat drop 0.28,
  sweep 0.88 to 0.38, canopy 0.48. First frame nearly identical to V1,
  but the wider canopy runs 0.02 past the stage edge into the page
  ground, breaking the stage containment. Poster PNG 60,288 bytes.
  Rejected.

Refine rounds after the variant pick: (1) cast shadow alpha 0.55 to
0.42, the sign shadow had read as a fourth flat panel; (2) street
specks 40 to 28 and alpha 0.50 to 0.35, they read as scattered debris;
(3) rim light on the vendor and pedestrians raised to 0.80 alpha so
the figures in shadow stay legible; (4) caption moved from bottom
left to bottom right and the hint shortened to "Watch only: the sun
drags the shadows", because the long hint line clipped at the right
edge on a 390 px phone and the caption crossed the pedestrians legs
on desktop. The caption now measures its longest line and shrinks the
font if it would overflow.

## Frames checked

- First frame (phase 0.15) at 1280x900, 390x844, 720x720: inspected
  visually. Desktop: centered square, caption clear of the figures.
  Phone: full-bleed, stage centered vertically, caption fully inside
  the viewport at the bottom. Poster: 720x720, caption included.
- Noon (phase 0.50, t 42 s): shadows short (0.060), mass edge at
  0.568, colors at full saturation.
- Dusk (phase 0.86, t 85.2 s): mass covers the frame to sweep 0.300,
  sign glows with steady halo rects, blocks desaturated.
- Mid-flicker (phase 0.843, t 83.2 s): sign face bright orange-red,
  flickerT 0.50, flickerOn true.
- Night (phase 0.983, t 100 s): shadows longest (0.355), saturation
  0.668, sign glowing.

## Warts

- The sign cast shadow is still a hard-edged rectangle; it reads as a
  shadow only because it is offset down-right from the sign. At noon,
  when it is shortest, it tucks behind the sign and nearly vanishes.
- The vendor is a dark head and shoulders against the canopy; the rim
  light is the only thing separating the figure from the shade.
- The two pedestrians are simple silhouettes; their rim light is a
  single thin line and can be hard to see on the phone render.
- The dusk glow halo is two flat red rects; it reads as light spill
  rather than a halo, which is honest to the flat-fill rule but less
  soft than a real neon sign.
- The shutter figure halo is drawn as a stroked circle; at the first
  frame the mass edge cuts through it, which is intended (shadow
  pressing on the painting) but makes the halo read as broken.
- Caption uses a hyphen in "No.929 - The Goethe Engine", matching the
  house no-em-dash rule and the No.926 precedent.
