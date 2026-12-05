# No.934 - Born Under a Bad Sign

Prompt AW8 / PP1318, study #269 alex-webb (M1-M7, the finale piece, in the
blues key: five planes, full frame, a mirror inset running its own weather,
a tropical corner at the edge of unreadability, the M4 engine inside the
M1 frame; the picture asks its question and the loop never answers).
Gallery date 2004 · 08 · 02. Gallery note: "Watch only: five planes and
one long shadow sweep; the picture asks its question and the loop never
answers."

## Brief

Subject: a tropical street corner stacked five planes deep, a figure
caught mid-step between a painted wall and a real body, with a mirror
inset running dusk rain while the street runs noon sun.

Visual principle: color as load-bearing structure (M3), hot reds, sky
blues, and dusty terracottas set against deep shadow, with Albert King
blue in the low end; density held one element short of chaos (M2), so
every plane stays legible and the question stays unanswered.

Computational mechanism: five planes on independent clocks (walk 34 s,
cyclist 23 s, sign glow 31 s, tram 41 s, mirror weather 53 s), plus one
global event, a hard diagonal shadow that sweeps the whole frame once
per 240 s cycle and flips figure and ground under the band (M4).

Artistic opportunity: the finale of the Webb study gets to use the whole
machine at once, and the shadow sweep gives the still composition a
single long event worth watching for, the way the blues gives a song
one long note worth waiting for.

Driver: five stacked color planes fill the frame on independent clocks,
and once per 240-second cycle a hard shadow sweeps the whole frame and
flips figure and ground, so the picture asks its question and the loop
never answers.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the only
listeners are resize on visualViewport and window. No audio, no
microphone APIs, no reseed, no reload. The hint line reads "Watch only".

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): sweep 12 s of a 240 s cycle, figure scale 1.0, sun
  boost 1.0. Balanced: the walker is prominent in red, the tram sits
  fully inside the frame, the vendor's head clears the awning, the
  mirror reads as its own weather. PNG 69,895 bytes with caption.
- V2: sweep 8 s, figures 1.15x, sun boost 1.25. The bigger figures
  crowd the doorway (the standing figure's head nearly touches the
  doorway top) and the vendor's head pushes back into the awning
  stripes; the 8 s sweep feels rushed against the 240 s cycle.
  PNG 71,033 bytes. Rejected.
- V3: sweep 16 s, figures 0.9x, extra dog at the right edge. The
  smaller figures lose presence against the wall, and the second dog
  reads as a dark smudge at the frame edge rather than an animal.
  PNG 70,056 bytes. Rejected.

Refine rounds after the variant pick: (1) the caption plate covered the
sun, so the sun moved from stage x 0.14 to 0.50; the tram was cut at the
right edge and the cyclist crowded the doorway figure's legs, so the
tram phase moved from 28.5 to 19.55 and the cyclist phase from 5.75 to
17.25, and the cyclist grew from 0.045 to 0.055 stage-widths; the
vendor's head intruded into the awning, so the awning moved up from
y 0.70 to 0.665 and the vendor shrank from 0.13 to 0.10 stage-heights;
(2) a bare ground-colored band showed between the wall bottom (0.76)
and the street top (0.86) at the left and right edges, 16 of 180
samples unpainted on each side, so the street now starts at 0.76 and is
drawn before the stall and cyclist; (3) the shadow band's slant made a
diagonal wedge visible in the desktop margins at t=0, so the sweep now
starts fully off-frame left (center -0.45) and ends fully off-frame
right (center 1.45), leaving frame one clean while the poster frame at
t=6 keeps the band centered at 0.50.

## Acceptance criteria - measured (node harness /tmp/qa934.js, via window.__piece)

1. **Five planes present, full frame, no bare margin.** Sky, buildings
   plus tram, painted wall, stall, street: all five drawn at every
   frame. Edge check at 720x720: 180/180 samples painted on all four
   stage edges (a sample counts as painted when it differs from the
   page-ground color #0d1526). PASS.
2. **Shadow sweep crosses the whole frame exactly once per 240 s
   cycle, and flips figure and ground.** Sweep duration 12 s; center
   -0.45 at t=0, 0.50 at t=6, 1.43 at t=11.9, null at t=120. flipAt is
   1 under the band core at t=6, x=0.5, and 0 away from the band and
   everywhere at t=120. Measured pixels: the walker's shirt is
   rgb(217,58,43) red at t=0 and rgb(78,89,114) blue-grey at t=6 under
   the band, flip 0.81 at the walker's position. PASS.
3. **Loop combination never repeats within a viewing.** Plane periods
   34, 23, 31, 41, 53 s; LCM 52,677,866 s (609.7 days), far beyond a
   3600 s viewing window. PASS.
4. **Density one short of chaos: 15 legible elements.** Sky plus sun,
   heat bands, mirror inset with rain and reflected figure, tram, red
   sign, lit windows, terracotta wall with cracks, doorway figure,
   poster, orange shutter with painted figure, striped awning, sugar
   webs, vendor, cyclist, walking figure, dog, three puddles. All 15
   readable at 720x720, no face hidden by overlap at t=0. PASS.
5. **Palette as specced.** Hot red sign and red shirt, sky blue sky
   and mirror weather contrast, dusty terracotta wall and buildings,
   shadow black doorway and dog, Albert King blue street band
   (gradient #1d4e89 to #122a4a) in the low end. PASS.
6. **Frame one is deterministic.** Two renders of the default frame at
   720x720 are byte-identical, md5 9d1fe1a3a69eeb6a2b7ec1838a796f53.
   A different seed changes the frame: seed 935 gives md5
   59f33996d345d6629c241908cf847446. PASS.
7. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. PASS.
8. **Caption legible at desktop and phone widths.** "No.934 - Born
   Under a Bad Sign", "2004 · 08 · 02", and "Watch only", at 14 px on
   720x720 and 11 px on 390x844, clear of the sun, the figures, and
   the mirror in renders at 1280x900, 720x720, and 390x844. The
   caption uses a hyphen in place of the em dash in the title, per the
   no-em-dash rule. PASS.
9. **Phone layout holds the composition.** At 390x844, isPhone true,
   the stage is a 390x390 square at y 227, the sky extends above it
   and the street below it, no figure is cut, the tram, cyclist,
   walker, dog, and mirror all stay inside the frame. PASS.
10. **Poster is the actual piece, under target, with no text.** Poster
    is the mid-sweep frame at t=6 (band center 0.50, walker and vendor
    flipped under it), rendered with ?poster=1 (caption suppressed),
    720x720, 68,847 bytes, under the 150 KB target, decodes cleanly
    as RGBA. The caption is suppressed in poster mode because a plate
    over this full-frame composition would cover the sun and the
    mirror; the piece page itself carries the caption. PASS.

## Warts

- The vendor's head is a small dark disc with a hair cap, drawn over
  the awning's bottom edge; it reads as a head, but the cap line is
  only 2 px at 720 and can look like a dark dot at thumbnail size.
- The dog is a pure silhouette with no face; at 390 px wide its legs
  merge into one dark mass and only the body, head, and tail read.
- The walker's street reflection is a flat red bar, not a mirrored
  figure; it reads as a reflection at full size and as a shadow at
  thumbnail size.
- The painted figure inside the shutter arch is deliberately flat, a
  cream disc over a blue rect; it reads as a painted saint, but the
  arch outline is thin and can be missed at phone width.
- On a wide desktop the stage is a centered square with dark ground
  margins left and right; the margins read as deep shadow, which suits
  the piece, but the composition does not use the full width.
- The mirror's rain is subtle at 720 and nearly invisible at 390; the
  dusk-magenta weather still reads through the color shift alone.
