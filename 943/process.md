# No.943 - Color First

Prompt HG1 / PP1327, study #271 harry-gruyaert (M1: "If you shoot in
color, the color has to come first. Otherwise it is just black and
white with color added." Underexposure as a saturation instrument. If
the scene works with saturation turned to zero, the composition is
wrong). Gallery date 2004 · 08 · 11. Gallery note: "Watch only: the
color decides first, and the world condenses inside it."

## Brief

Subject: a slow generative canvas where saturated color fields arrive
first, a hot red block, a cobalt window of light, ochre, and only then
do forms, figures, a table, a truck-like mass, condense inside them,
placed where the color leaves room.

Visual principle: three perlin-warped color blocks with hard-ish
edges, locked in a 4:3 frame on deep shadow black, carry the whole
picture. Forms are dark accents inside the blocks, never centered,
never protagonists: a standing figure in the red, a walker and a
doorway in the cobalt, a table in the ochre, a truck-like mass low in
the red. No gradients, no pastels, no more than 4 dominant hues
(signal red, cobalt, ochre, taxi yellow).

Computational mechanism: fixed render order, color fields first, then
forms placed in the fields' negative space and anchored to their
block. Blocks drift to freshly jittered rects on a seeded 20 to 40 s
clock, easing over 6 s, then re-lock; forms dissolve during the drift
and re-condense over 4 s after the lock. A periodic underexposure
pulse (47 s period, peak at phase 43 s) runs every scene color
through a luminance-multiply (0.75x) plus saturation-boost (1.6x)
transform, then releases. A grayscale self-check at layout build
requires at least one adjacent block pair whose luminance gap is
under 0.12, so those blocks merge in grayscale and only hue
separates them; a failing layout is re-rolled.

Artistic opportunity: the M1 mechanism is color as the load-bearing
structure, so the frame must read as a finished color picture before
any form is noticed, and the forms must read as accidents the color
left room for, not as subjects the color was painted around.

Driver: color decides the picture before anything exists in it, and
the world condenses inside the color, so a visitor who watches long
enough sees the blocks drift, the forms dissolve, and the color
re-decide the picture.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the only
listeners are resize on visualViewport and window. No audio, no
microphone APIs, no reseed, no reload. The hint line reads "Watch
only". Default seed is 943 (?seed=N selects a variation; the seed
drives drift jitter and event times, the layout rects are fixed per
variant).

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): 3 blocks, red / cobalt / ochre, yellow sign, 5 forms
  (standing figure, truck, walker, doorway, table). The ochre bottom
  band grounds the frame, the cobalt tower holds the right, and every
  form sits inside its color with clear space around it. PNG 20,952
  bytes with caption.
- V2: 2 blocks, red tall left / cobalt top right, yellow band below,
  3 forms. Sparser and cleaner at a glance, but the yellow band is a
  large empty field with no form in it, and the figure and truck still
  collide. PNG 20,914 bytes. Rejected.
- V3: 3 blocks with taxi yellow as the third block, ochre accent bar,
  truck prominent in the yellow. The yellow band is too bright as a
  load-bearing block, and the truck's wheels hang below the yellow
  block into black ground. PNG 19,871 bytes. Rejected.

Refine rounds after the variant pick: (1) the first build merged the
standing figure and the truck into one black mass, with the truck's
wheels crossing the red/ochre seam, so the truck moved left and up
and now sits fully inside the red block, clear of the figure; (2) the
seated figure read as an unreadable dark blob, so it became a walking
figure mid-stride with round-cap striding legs; (3) the standing
figure's head floated above its torso, so the head now touches the
torso; (4) the cobalt block was empty above the walker, so a dark
doorway was added, then shrunk from 0.10 x 0.22 to 0.08 x 0.19 of
stage width after it read as a black monolith.

## Acceptance criteria - measured (node harness /tmp/qa943.js, via window.__piece)

1. **Color first, forms second.** Render order in draw() is ground,
   then the three warped blocks, then the accent, then the forms; the
   forms are anchored to block rects and ride them. PASS (code order
   plus visual inspection at all three sizes).
2. **Never more than 4 dominant hues.** Pixel sampling of the t=0
   frame at 720x720 finds dominant hue buckets 330 (signal red,
   13,459 px), 210 (cobalt, 12,421 px), 30 (ochre plus taxi yellow,
   8,231 px); the only other bucket is 0 with 259 px of red
   antialiasing. Four hues, plus deep shadow black. PASS.
3. **Grayscale self-check passes.** Adjacent block luminance gaps:
   red/cobalt 0.0864, red/ochre 0.2140; minimum 0.0864, under the
   0.12 threshold, so red and cobalt merge in grayscale and only hue
   separates them. Zero re-rolls needed. PASS.
4. **Blocks drift and re-lock every 20 to 40 seconds.** First event
   at 20.22 s; the next nine gaps are 32.72, 23.79, 32.98, 30.86,
   36.15, 34.45, 30.84, 33.30, 31.46 s; 118 events in the first hour.
   Drift duration 6 s, eased. PASS.
5. **Forms dissolve and re-condense.** Form alpha is 1.0 at t=0,
   0.0 mid-drift (first event plus 3 s), 0.0 one second after the
   lock, and 1.0 five seconds after the lock. PASS.
6. **Underexposure pulse darkens 25 percent and deepens saturation.**
   Pulse is 0 at t=0, 0.5 at t=41 s, 1.0 at t=43 s, 0.259 at t=46 s,
   period 47 s. Mean frame luminance at t=43 is 0.7581x the t=0
   value (target 0.75x); mean saturation is 1.2536x. The t=43 render
   visibly reads as the same picture underexposed. PASS.
7. **Frame one is a finished picture.** All five forms are condensed
   (alpha 1.0), the pulse is 0, the first drift event is 20.22 s
   away; the 720x720, 1280x900, and 390x844 renders all read as a
   complete color picture. PASS.
8. **Frame one is deterministic.** Two renders of the default frame
   at 720x720 are byte-identical, md5 6754fd81ec8cff9b644475495c8cba2a.
   PASS.
9. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. No
   Date.now in the piece; the frame is a function of the seed and t
   only. PASS.
10. **Caption legible at desktop and phone widths.** "No.943 ·
    Color First", "2004 · 08 · 11", and "Watch only", at 15 px on
    720x720 and 13 px on 390x844, clear of every form in renders at
    1280x900, 720x720, and 390x844. The caption uses middle dots,
    per the no-em-dash rule. PASS.
11. **Poster is the actual piece, under target, with no text.**
    Poster is the frame-one render with ?poster=1 (caption
    suppressed), 720x720, 15,985 bytes, under the 150 KB target,
    decodes cleanly as RGBA. Poster rendered with seed 943 (the
    default variation) rather than the literal seed 1, so the poster
    shows the piece as visitors see it. PASS.

## Warts

- The figures are graphic silhouettes by design; the standing
  figure's head is a plain disc and its legs are two thin bars, so at
  a glance it reads as a pictogram rather than a person.
- The doorway in the cobalt block is a flat black slab; it anchors
  the blue, but it has no detail and can read as a hole punched in
  the color.
- The walker's striding legs cross into an A shape at thumbnail size;
  it reads as walking at full size and as a small stick figure at
  390 wide.
- On tall phones the color fields stretch vertically into tall
  bands, and the cobalt block ends at 86 percent of the height with
  black ground below; the composition stays coherent but the lower
  right corner is bare black.
- The first drift event comes at 20.22 s, so a visitor watching for
  under twenty seconds sees a still picture; that is the honest pace
  of the mechanism, and the pulse at 40 s is the first visible change.
- The truck's headlight is a single taxi-yellow dot; it is the only
  yellow note on the red block besides the accent bar, and it can read
  as a speck at phone width.

## Caption

No.943 · Color First
2004 · 08 · 11 · Watch only
