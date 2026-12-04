# No.909 — 1994 Meets 2024 (PA7 / PP1293, study #266 pj-agbay)

## Brief

**Subject:** One hard direct flash against a plain wall. A figure in a period cap and a plain
white tee, centered, nothing else. The frame reads as both 1994 and 2024 at once.

**Visual principle:** The flash falloff IS the background. Flash-white at the center falls
steeply and hard-edged to tile-grey at the edges; the figure sits inside the bright pool and
is lit flat by the same single light, so wall and figure share one falloff field. The cap's
color is the only saturated color in the frame.

**Computational mechanism:** A single hard point light against a flat wall shader with steep
falloff. One radial falloff function drives the wall gradient, the darkening overlay across
the figure, and the once-per-cycle flash pop (a slow test pop on a fixed timer). The figure
is a minimally posed silhouette form: head mass, flat period cap, neck, square shoulders,
white tee. No second light, no rim, no softbox.

**Artistic opportunity:** The flash as time machine. One light, one wall, one accent, and the
photograph's date becomes undecidable: the technique is 1994 and the frame is 2024. The
generative version of that is the falloff field itself, computed, not photographed.

**Driver (one sentence):** A single hard point light against a flat wall shader with steep
falloff — the frame is one radial falloff field plus a minimally posed figure (period cap as
the single saturated accent); the flash pops once per slow cycle like a test pop. One light
does the time travel.

## Acceptance criteria (checkable)

- [x] Exactly one light source: a single radial falloff field; no rim, softbox, or second light.
- [x] Falloff steep and hard-edged: center flash-white, edges tile-grey, transition visibly
      steep rather than a soft vignette.
- [x] Figure minimal and centered: head, cap, neck, shoulders, white tee; no facial features,
      no identifiable portrait, no era costume beyond the one cap.
- [x] Cap is the only saturated color in the frame; wall, tee, and skin tones are neutral.
- [x] Flash pop once per slow cycle (6 s), a smooth test pop, far under 14 Hz; nothing else moves.
- [x] Watch-only: no click, no tap, no reseed control.
- [x] Deterministic first frame at a fixed phase (t = 0, pop at peak); ?seed= varies grain/cap
      tilt only.
- [x] Caption in-canvas: "No.909 — 1994 Meets 2024", "2004 · 07 · 08",
      "Watch the flash pop once per cycle."

## Build-time gate

- (a) Mechanism in one sentence: yes, driver above.
- (b) Executable rules, not viewpoint/palette: the gate is the falloff function and the
      one-light rule, both executable; the palette is constrained to flash-white / tile-grey /
      one cap accent.
- (c) Interaction earned or bare reseed: watch-only per the prompt; the single light is the
      whole trick and moving anything else would dilute it. No interaction.
- (d) Deserves space beside the strongest work: the falloff field must read as a photograph
      taken with one hard flash, not as a gradient demo; the figure must read as a person, not
      a pictogram. Judged on the renders below.

Gate verdict: PASS (see QA notes).

## Variants compared

Rendered at 720x720, actual piece script, seed 909. All three share the same figure geometry
and pop shape; they differ in falloff steepness (power k), cap accent, and pop period.

- **V1 — steep k=3.5, cap crimson #c22e1f, period 6 s.** Hard edge, bright pool tight around
  the figure, cap reads as a clear period accent. The wall goes convincingly tile-grey at
  the corners without going black.
- **V2 — medium k=2.2, cap forest green #1f7a4d, period 8 s.** Softer, more photographic
  falloff, but the edge reads as a vignette rather than a hard flash; the green cap is
  handsome yet quieter against the grey and the "hard flash" claim weakens.
- **V3 — very steep k=5.0, cap ochre #d99000, period 5 s.** The pool is too tight: the
  shoulders fall into grey, the figure separates from the wall, and the ochre cap competes
  with the flash-white instead of punctuating it.

Chosen: **V1**. Steepest falloff that still keeps the shoulders inside the bright pool;
crimson cap is the single saturated accent and the only warm note; 6 s period makes the pop
a slow test pop, not a pulse.

## Build notes

- Wall: full-canvas radial field from the falloff function, sampled into gradient stops.
- Figure drawn in flat neutral tones, then one darkening overlay using the same falloff
  function unifies wall and figure under the single light.
- Pop: smooth decay over 0.6 s at the top of each 6 s cycle (peak at t = 0, so frame one
  is the flash at full pop). Extra white bloom at the flash center, amplitude 0.22.
  Reduced motion holds the base frame with no pop.
- Grain: seeded, very low alpha, film honesty only; never over the cap.
- Cap: flat period cap, low crown plus short brim (brim side varies with ?seed=), tiny
  button; the only saturated shape in the frame.
- The figure stands closer to the flash than the wall does, so its light is L x 1.35
  clamped (inverse square): that is what keeps the white tee readable against the
  white wall.

## Refine rounds (after the variant choice)

Round 1, visual misses on the first V1 render, all fixed and re-rendered:
- Cap highlight was a large salmon ellipse reading as a separate blob; shrunk to a small
  soft highlight in the cap's own lighter tone.
- Brim floated detached below the crown (dome bottom edge sat above the brim); crown
  lowered so dome and brim meet.
- Head shading was patched ellipses reading as blobs; replaced with one smooth radial
  grade (lit center to a slightly deeper edge), true to flat frontal flash.
- Shoulders as a full ellipse bled the tee into the wall (same light, same tone, no edge);
  restored the flat bust-crop bottom edge.

Round 2, found by pixel scan after the re-render:
- A faint phantom arc ghosted outside the tee: the figurePath clip batched several
  ellipses in one path without moveTo, so canvas joined subpaths with straight chords
  and the clip region was wrong (the bright tee in round 1 was partly an accident of
  that bug). Fixed with a moveTo before every arc, per the node-canvas lesson.
- With the clip fixed, the tee honestly washed into the wall (same light, near-equal
  albedo). Fixed honestly, not by faking an edge: the figure stands closer to the flash
  than the wall, so its light is L x 1.35 clamped (inverse square). The tee now reads
  bright against the wall at every size, and the phantom arc is gone (pixel scan at
  y=600 shows only the two real tee edges).
- Mach banding: the wall/overlay gradients used 8 stops and ringed faintly on the steep
  falloff. Both now sample the falloff function at 26 stops; the scan is clean.

## QA

- Rendered with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, 720x720;
  all three inspected after the final build (see renders/).
- Desktop 1280x900: figure centered and well sized, bright pool tight, cap crimson and
  legible as a flat cap with brim, tee a rounded dome mass readable against the wall,
  caption bottom-left clear of the figure.
- Mobile 390x844: full-bleed wall, figure fills the frame, shoulders inside the pool,
  caption clear.
- Thumb 720x720: representative frame (t = 0, pop peak); poster saved as thumb.png.
- Pop verified by evaluation: pop = 1.000 at t=0, 0.250 at t=0.3, 0.000 from t=0.6,
  1.000 again at t=6 and t=12. Exactly one smooth pop per 6 s cycle, far under 14 Hz.
- ?seed= verified: seed 5 render differs from seed 909 (grain and cap tilt/brim side).
- Poster: thumb.png, 720x720, 127,423 bytes (under the 150 KB target), lossless
  re-encode of the 720x720 render; verified decodes cleanly (PIL open + verify).

## Gallery note draft

One hard direct flash against a plain wall, a period cap the only saturated accent. Watch
the flash pop once per cycle.
