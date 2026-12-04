# No.905 — Two Lanes (study #266 pj-agbay, prompt PA3 / PP1289)

## Brief (written before code)

**Subject:** One street food-cart scene, a storefront row, a vendor, a pedestrian,
rendered twice side by side: the same seeded layout in both lanes, never the
same grade.

**Visual principle:** Two grades that never cross. The left lane is
film-personal (tungsten warmth, heavy grain, flash falloff into dark edges).
The right lane is commercial-digital (high-key, clean saturated color, crisp
edges, no grain). The seam between them is one hard vertical line. Neither
lane dominates; the split itself is the composition.

**Computational mechanism:** Two independent render pipelines fed by one
seeded scene model. Each pipeline owns its own palette table, grain field,
and light model (film: radial flash falloff plus warm wash; digital: top
light plus lifted whites). The pipelines share nothing except a 24-second
cadence clock and the scene geometry. No color constant is referenced by
both pipelines.

**Artistic opportunity:** Agbay runs two practices in one feed that refuse
to blend. The generative version is the split pipeline itself: the viewer
compares the same moment in two media, and the refusal to merge is the
piece, not a limitation of it.

**Driver (one sentence):** Two independent render pipelines with different
grain and grade profiles, synced only in cadence, divided by a hard seam,
render the same seeded street scene twice with no shared color state.

**Acceptance criteria (checkable):**
1. The seam is one hard vertical line; sampling pixels across it shows a
   step change with no blend zone wider than the line itself.
2. The lanes are measurably different in grade: mean lightness and mean
   warm/cool balance sampled per lane differ by a clear margin (film lane
   darker and warmer, digital lane brighter and cooler).
3. Neither lane dominates: seam sits at 45-55% of the width (0.50 shipped).
4. Both lanes advance on the same 24 s cadence but independently: the
   pedestrian crosses and the steam rises on the same clock, each lane
   rendering its own motion in its own grade.
5. Zero shared color state: the two palette objects contain no common
   color value, and no drawing call reads a color from the other lane.
6. Watch-only: no pointer handler, no control, no click-to-reload.
7. Caption is drawn in-canvas: title, date 2004-07-04, hint, legible at
   390x844.

## Build-time gate

(a) Mechanism in one sentence: yes, driver above.
(b) Executable rules, not viewpoint and palette: the pipelines are rule
    sets (grain density, vignette falloff, palette tables, clip regions,
    cadence clock) and the scene model is a rule-generated layout. Pass.
(c) Interaction earned or bare reseed: watch-only per the prompt; a blend
    control would erase the piece. No interaction. Pass.
(d) Deserves space beside the strongest work: the split-grade diptych is a
    legible, disciplined composition with a real mechanism behind it.
    Pending visual QA below. Pass, subject to QA.

Gate verdict: PASS (brief stage). Visual QA verdict recorded below after
renders.

## Variants compared

V1: seed 905, seam 0.50, cadence 24 s, film grain 800 dots, vignette 0.55.
V2: seed 907, seam 0.47, cadence 16 s, film grain 1400 dots, vignette 0.65.
V3: seed 911, seam 0.53, cadence 32 s, film grain 450 dots, vignette 0.45.

Comparison (all rendered 720x720 and inspected): all three read as the
split-grade diptych, but V1 has the best static composition. In V2 the cart
sits low-left in the film lane and the vendor is half hidden behind it; in
V3 the cart crowds the seam and the vendor stands on the seam edge. V1
centers the cart in each lane with the vendor clearly beside it, and its
grain/vignette level is the most film-like without going muddy (V2's 1400
dots read as noise, V3's 450 read as almost clean). V1 shipped, with one
refine round after first inspection: steam tightened to the cart (rise
0.13 to 0.09 of scene height, radius and alpha reduced) after the first
render showed the puffs reading as stray bokeh circles over the buildings,
and the pedestrian start moved from 0.10 to 0.14 so frame one does not
clip it against the left edge.

## QA notes

Rendered with node render-piece.js and inspected at 1280x900, 390x844,
720x720, plus a mid-cycle frame (t=12 s, phase 0.5).

- 1280x900: split reads immediately; hard seam; film lane warm, grainy,
  dark corners; digital lane bright and clean. Caption legible.
- 390x844: diptych holds full-bleed; caption legible; window grids get
  dense in the narrow lanes but stay coherent. Vendor stands tight to the
  cart edge (slight wheel overlap at this width); reads as beside the cart.
- 720x720 (poster frame): strongest static composition of the three
  variants; steam now sits over the cart instead of floating on the
  buildings.
- Mid-cycle: pedestrian is mid-crossing at the same relative position in
  both lanes, confirming the shared 24 s cadence with independent
  rendering. Steam puffs present in both lanes at phase 0.5.
- Measured acceptance checks on the 720 frame: film-lane mean RGB
  (95, 66, 38) vs digital-lane mean (197, 197, 194): darker and warmer
  by a wide margin. Seam row pixel scan shows a 2 px dark line
  (13, 11, 9) with a step change to digital sky on one side and film
  sky on the other, no blend zone. Palette audit: the FILM and DIGITAL
  objects share zero hex color values. Seam at 0.50: 50/50 area.
  No pointer handlers in the file; watch-only. No em dash in index.html.
  ?seed= verified meaningful: seeds 905/907/911 produce different
  layouts (V1/V2/V3 renders).

Gate verdict: KEEP. Visual merit (the split is legible at every size,
frame one is a complete composition) and computational merit (two
independent pipelines, one seeded model, shared cadence clock, zero
shared color state) both pass.

Warts: the film-lane pedestrian is a near-black silhouette at frame one
and is easy to miss until it crosses into open street; the film lane's
soft blotches read as faint bokeh rings in the sky at desktop size; on
phones the vendor overlaps the cart wheel by a few px. None of these
break the piece; the pedestrian's near-invisibility in the dark lane is
arguably the grade working as specified.

## Poster

720x720 render of the actual piece, saved as thumb.png: 92,307 bytes,
under the 150 KB target. Decodes clean (PIL load, RGBA 720x720). No text,
badges, or UI chrome in the poster frame beyond the piece's own in-canvas
caption.

## Gallery note draft

Two render lanes run side by side and never share a grade: film grain on
the left, polished digital on the right. Watch both lanes advance on the
same cadence.
