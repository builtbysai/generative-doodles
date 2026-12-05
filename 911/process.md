# No.911 – Two Lanes, Never Blended

Prompt NW1 / PP1295, study #267 nazir-wayman (M1). Gallery date 2004 · 07 · 10.
Gallery note: "One frame, two lanes that never blend: held grainy film left, jittery phone video right, hard seam. Watch only."

## Driver

Two independent render lanes over one plaza geometry, each with its own grade
and motion system, separated by a hard 2px seam that no pixel crosses.

## Brief (written before code)

**Subject:** One frame split down the middle. Left: a held grainy black-and-white
street frame, a snowball-thrower on a brutalist plaza ("Shoot, process.").
Right: a jittery vertical phone-video clip of skaters at Muni at night
("Wonky Muni Nights"), glowing windows behind.

**Visual principle:** The separation is the identity. The film lane is a still
that only breathes; the phone lane is a loop that never holds still. Neither
lane is the main one; the split itself is the composition.

**Computational mechanism:** A split-screen dual renderer. The film lane draws
a seeded still from element lists (building, plaza slabs, thrower silhouette,
tree, snow) with a procedural grain field and a pulsing halation, then breathes
it with a slow zoom about the lane centre. The phone lane redraws every frame
from t: a window grid with deterministic flicker, a sodium-lit ledge, two
skaters on closed loop paths (6 s ollie, 9 s pusher), whole-lane jitter in
24 fps steps, and faint compression blocks. No drawing call reads a color from
the other lane; the two palette objects share no value.

**Artistic opportunity:** Wayman's grid runs two parallel products and refuses
to cross them. The generative version is the refusal made structural: different
content per lane, different palettes, different motion systems, one hard seam.

**Acceptance criteria (checkable):** (a) seam is a 2px hard edge with zero
blended pixels; (b) film lane mean luminance differs from phone lane by a
visible margin and the two lanes share zero hex values in their dominant
palettes; (c) film lane moves only by slow breathing, phone lane only by
jitter/loop; (d) frame one is fully composed at a fixed phase, deterministic
across loads with the same seed.

## Build-time gate

(a) Mechanism in one sentence: yes, driver above. (b) Executable rules, not
viewpoint and palette: the lanes are rule sets (grain density, halation pulse,
jitter steps, loop periods, flicker clock, clip regions) and the scene is a
rule-generated layout. Pass. (c) Interaction earned or bare reseed: watch-only
per the prompt; any control would blur the refusal. No interaction. Pass.
(d) Deserves space beside the strongest work: the split is a legible,
disciplined composition with a real mechanism behind it. Pass, subject to QA
below.

## Differentiation from No.905 "Two Lanes"

No.905 renders the SAME seeded scene twice, same cadence in both lanes, two
grades. This piece renders DIFFERENT content per lane (held still vs looping
motion buffer), different palettes (silver gelatin vs sodium orange and
phone-blue), and different motion systems (26 s breathing zoom and 13 s
halation pulse vs 24 fps jitter and 6 s / 9 s loops). If it had collapsed into
two grades of one scene, it would have been reworked; it did not.

## Mechanism

Layout: desktop centers a square frame (94% of the short side) on a near-black
ground; phones go full-bleed. Seam at the frame centre, a 2px solid black bar
drawn after both lanes, never feathered. Left and right lanes are exactly equal
(337 px each at 720).

Film lane (left): warm silver gelatin. Sky, brutalist slab with a window grid
(13% lit, dim warm; 8% boarded dark), plaza bands with converging joints, a
stocky coated thrower silhouette with arm raised back and a snowball in hand,
snow specks, a bare tree, a low foreground wall. Heavy grain: 4,200 seeded
1-2 px specks, black and warm white. Halation: concentric-ring glow around the
snowball and two lit windows, pulsing on a 13 s clock. Breathing: the whole
lane scales 1.05 + 0.018 sin(2 pi t / 26) about the lane centre. Nothing in the
lane ever translates.

Phone lane (right): sodium orange and phone-blue. Blocky night sky, a dark
building mass with 30 orange windows (three tones, 18% dark, 30% flickering on
a 2 Hz step clock), asphalt, a ledge with a sodium-lit top edge and a blue
shadow pool. Skater A ollies the ledge on a 6 s loop; skater B pushes across
the background on a 9 s loop, opposite direction. Whole-lane jitter: a
deterministic hash of the 24 fps frame index, amplitude 3 px. Compression
blocks: 60 faint chunky rects over the lower lane, brightness keyed to the
frame index. No grain anywhere in this lane.

Caption plate in-canvas, bottom left inside the film lane (title, date
"2004 · 07 · 10"); hint "Watch only" bottom right inside the phone lane. On
narrow frames the title wraps to two lines and stays inside the left lane.
No audio. No pointer handlers. No em dashes in visible copy.

## Variants compared (720x720, seed 911)

- **V1 (shipped):** grain 4,200, halation peak 0.16, jitter 3 px, black seam,
 warm film, phone glow 1.0. The film lane reads unmistakably as heavy-grain
 film; the snowball halation is a clear feature; the black seam reads as a
 cut.
- **V2:** grain 2,200, halation peak 0.08, jitter 1.5 px, white seam, cooler
 film. Rejected: the grain is too light to carry the film lane, and the white
 seam reads as a bright divider that competes with the lit windows instead of
 a cut.
- **V3:** grain 3,200, halation peak 0.11, jitter 2 px, black seam, phone glow
 1.35. Respectable but flatter than V1; the film lane loses presence.

Refine rounds on the shipped structure before the variant comparison: the
thrower was rebuilt from a stick figure into a stocky coated silhouette (filled
torso, thick limbs, head lowered onto the shoulders); lit film windows cut from
22% to 13% and dimmed; window sizes jittered in both lanes and 18% of phone
windows darkened; compression blocks cut from 90 to 60 and their alpha roughly
halved; streetlight glow re-ringed from 5 to 10 steps to kill banding; vignette
weakened so no corner arc reads.

## Acceptance criteria, measured

Measured with a node-canvas harness driving the piece's exposed API at
720x720, seed 911 (`/tmp/measure-911.js`).

(a) **Seam is a 2px hard edge, zero blended pixels** · PASS. 226 sampled rows
across the full frame height: 0 non-black pixels in the two seam columns
(359, 360). Mean absolute step between the lane pixels immediately either side
of the bar: **258.6** (of a 765 maximum), i.e. a step change, no blend zone.

(b) **Lanes differ in luminance and share no dominant hex** · PASS. Film lane
mean luminance **104.75**, phone lane **38.65**, difference **66.10** on a
0-255 scale. Top-10 exact dominant colors per lane share **NONE**: film
`#605c56 #34322e #969086 #8a847c #a29c92 #46433e #c6bcaa #262420 #423f39
#615e58`; phone `#141a2a #0e121c #121621 #ff9628 #0e111b #101626 #ff7814
#101420 #161926 #be601c`. (Note: with 32-wide bucket quantization the two
lanes share one coarse bucket, `#303030`; the exact colors are disjoint, so
the bucket overlap is a quantization artifact, not shared palette state.)

(c) **Motion separation** · PASS. At a 0.5 s delta, film lane changes **4.56%**
of pixels (slow breathing only) against phone lane **11.25%** (jitter plus
loop). Film figure centroid over 3 s shifts **1.70 px**, consistent with the
breathing zoom about the lane centre and no translation of the figure. Skater A
loop position u: t=0 **0.916**, t=3 **0.416**, t=6 **0.916** (6 s loop, exact).
Breathing scale: t=0 **1.0500**, t=3 **1.0619**, t=6 **1.0679** (26 s period).
Halation level: t=0 **0.940**, t=3 **0.862**, t=6 **0.359** (13 s period).

(d) **Frame one deterministic at a fixed phase** · PASS. Two independent
720x720 renders of frame one are byte-identical, md5
`d9524bf1b3c278042b131098f1006bf4`. Frame one is t=0: breathing scale 1.05,
halation level 0.94, skater A at u=0.916, jitter frame 0. A different seed
renders differently (seed 5 md5 `6118789fb3d56d3c206c97c7cbf4ecb7`).

## QA log

Rendered with `render-piece.js` at 1280x900 (qa-desktop.png), 390x844
(qa-mobile.png), and 720x720 (qa-thumb.png, also the poster thumb.png).
Inspected all three myself.

- Desktop: square frame centred on near-black ground; hard black seam; film
 lane reads as a grainy held frame with the thrower, lit windows, and
 snowball glow; phone lane reads as jittery night video with orange windows,
 ledge, and two skaters; caption plate and "Watch only" legible. Verdict:
 KEEP.
- Mobile: full-bleed, both lanes legible in the tall frame, caption wraps to
 two lines inside the left lane and stays legible, seam hard. Verdict: KEEP.
- Thumb (720x720): the split, both lanes, and the caption all read at poster
 size; the thrower and the skaters are identifiable. Verdict: KEEP.

## ?seed= meaning

Default seed 911; `?seed=N` overrides. The seed drives the grain field, the
film window lit/boarded pattern and sizes, the plaza joint offsets, the snow
specks, the thrower x position, the phone window tones/dark/flicker pattern,
and both skaters' loop phase offsets. Same seed, same frame one, byte for
byte; a different seed is a different print of the same system.

## Deviation note

The prompt's photographic frames are realized as generated procedural scenes
(brutalist slab geometry, silhouette figures, seeded grain and compression
blocks), per the creative-direction reset: no photographic or external assets,
everything drawn by the piece itself from the seed. The phone "video" is a
generated looping motion buffer, not footage.

## Poster note

thumb.png is the exact 720x720 frame-one render, **138,266 bytes** at 720x720,
under the 150 KB target. md5 `d9524bf1b3c278042b131098f1006bf4`, identical to a
fresh render.

## Warts

- The figures are graphic silhouettes, not people; the thrower reads best at
 arm's length and the skaters are deliberately small in-frame.
- Both window grids stay visibly gridded despite size jitter; the regularity
 is the brutalist/Muni architecture, but a second pass could break the grid
 further.
- The streetlight glow in the phone lane's top right is faint and still shows
 a whisper of ring structure at desktop size.
- Over 3 s the film lane changes 15.17% of pixels; that is the grain field
 riding the breathing zoom (every speck shifts up to ~4 px at the lane edge),
 not content motion. The 0.5 s discriminator (4.56% vs 11.25%) is the honest
 separation number.
