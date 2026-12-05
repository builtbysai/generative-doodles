# No.935 - The Membrane

Prompt RN1 / PP1319, study #270 rebecca-norris-webb (M1, glass as
membrane; M4, confusion as method). Gallery date 2004 · 08 · 03.
Gallery note: "Rain on the pane, lamplight and streetlight trading
focus for forty seconds, and the same figure doubled in the glass.
Watch only."

## Brief

Subject: a nighttime street seen through a rain-specked pane that
never clears. On one side a lit interior, a figure at a window; on
the other rain, reflections, the same figure doubled. Neither side
ever wins focus.

Visual principle: glass as membrane (M1). Warm lamp-amber interior
against cold rain-blue exterior, water droplets distorting the far
side into soft blobs while the near side stays sharp, then the
sharpness swapping slowly back. The pane edge is always implied at
the borders. Foreground and background refuse to separate (M4):
the confusion is the picture, not a failure of it.

Computational mechanism: two layered scenes, interior and exterior,
each drawn as a soft pass (gradient blobs, no fine lines) under a
sharp pass crossfaded by a focus value f(t) = 0.5 + 0.25 sin(2 pi
(t + 10) / 40), so interior sharpness runs 0.25 to 0.75 and exterior
sharpness runs the opposite way, never reaching 0 or 1. A slow
lateral drift pans the camera, 0.022 stage widths on a 120 s sine,
with the far exterior drifting half as far as the near interior.
Thirty-two seeded droplets sit on the pane as lenses, each tinted by
a computed behind-color (amber near the lamp, blue over the street,
dark over the figure); four of them are slow runners that slide down
the pane on a 90 s cycle and fade at the end of each run. The
doubled figure is a soft ghost on the street side, flipped, always
out of focus, drifting with the near side because it lives on the
glass.

Artistic opportunity: the study's first prompt gets to state the
membrane plainly, with no other mechanism competing: one pane, two
worlds, one slow breath between them. The poster frame is the
mid-swap moment at t=10, when neither side is sharp.

Driver: a rain-specked pane holds a warm interior and a cold street
in the same frame while focus breathes between them on a 40-second
sine that never resolves, so the viewer keeps watching for the side
that never wins.

## Interaction

Watch only. No pointer, touch, click, mouse, or key handlers exist;
the only listeners are resize on visualViewport and window. No
audio, no microphone APIs, no reseed, no reload. The hint line reads
"Watch only".

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): focus range [0.25, 0.75], drift amp 0.022, 32
  droplets, lamp 1.0. Balanced: the lamp glows warm, the street
  reads cold and wet, the beads read as water on glass, the ghost is
  a faint second figure. PNG 180,805 bytes at t=0 before refine
  rounds.
- V2: focus range [0.10, 0.90], 70 droplets, drift amp 0.030. The
  70 beads read as bubbles again, and 0.90/0.10 nearly resolves each
  side in turn, breaking "never fully resolving". PNG 193,089 bytes.
  Rejected.
- V3: focus range [0.35, 0.65], 30 droplets, drift amp 0.015, lamp
  0.85. The breathing is barely legible, the frame reads flat and
  murky at t=0, and the ghost nearly vanishes. PNG 180,622 bytes.
  Rejected.

Refine rounds after the variant pick: (1) droplets 48 to 32, smaller
and fainter lenses, mist dots 260 to 120, defocused building blobs
smaller and fainter, figure taller (0.44 to 0.52 stage heights) with
arms hanging instead of one raised arm that read as an antenna, rim
light tightened to hug the silhouette; (2) lit windows moved onto
the building faces (y 0.48 to 0.72) after they floated in the sky,
runner trails shortened and fainter, moon and streetlamp soft glows
reduced, ghost re-weakened after it read as a pale monolith;
(3) ghost head blob reduced, sky and street extended past the stage
on phones, grain 900 to 450 dots (poster 173,398 to 164,868 bytes).

## Acceptance criteria - measured (harness /tmp/qa935.js and
/tmp/qa935-pixels.js, via window.__piece and pixel sampling)

1. **Focus breathes on a 40 s sine and never resolves.** focusAt
   is 0.750 at t=0, 0.500 at t=10, 0.250 at t=20, 0.500 at t=30;
   range [0.25, 0.75], never 0 or 1. Pixel proof: the lamp-glow
   pixel is rgb(209,164,84) at t=0 and rgb(106,74,33) at t=20,
   while the streetlamp-glow pixel is rgb(111,128,145) at t=0 and
   rgb(176,195,211) at t=20, the two sides breathing in opposite
   phase. PASS.
2. **Slow lateral drift, far side half the near side.** driftAt is
   0.0000 at t=0, 0.0220 at t=30, 0.0000 at t=60; period 120 s.
   The figure's left edge moves from stage x 257 at t=10 to 264 at
   t=30 at equal focus 0.5, exactly the expected 7.4 px shift for
   the 0.011 drift difference. PASS.
3. **Droplets distort the far side; runners slide.** 32 droplets,
   4 runners on a 90 s cycle with fading trails, sizes 0.003 to
   0.016 stage widths. Lens tint follows the behind-color rule:
   amber near the lamp, blue over the street, dark over the figure.
   PASS.
4. **Both worlds present, full frame, no bare margin.** Interior
   (lamp, wall, picture, table, figure), exterior (sky, moon, four
   building masses, lit windows, streetlamp, wet street, rain),
   ghost, droplets, pane edge. Edge check at 720x720: 180/180
   samples painted on all four stage edges (a sample counts as
   painted when it differs from the page-ground color #070a12).
   PASS.
5. **Palette as specced.** Lamp-amber vs rain-blue, black gaps.
   Measured at t=0: lamp glow rgb(209,164,84), wall
   rgb(56,35,23), street rgb(26,38,52), sky rgb(9,13,24),
   figure coat rgb(16,11,8), ghost rgb(33,49,67), window sky
   rgb(6,13,25). PASS.
6. **Frame one is deterministic.** Two renders of the default frame
   at 720x720 are byte-identical, md5
   3865946fdfa1b56746c4cac3fbc453d3. A different seed changes the
   frame: seed 936 gives md5 6339a6063640f86188dd8437fdfb0771.
   PASS.
7. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. PASS.
8. **Caption legible at desktop and phone widths.** "No.935 · The
   Membrane", "2004 · 08 · 03", and "Watch only", top right on
   desktop and top center on phones, clear of the lamp, the figure,
   and the streetlamp in renders at 1280x900, 720x720, and
   390x844. The caption uses a middot separator, no em dash
   anywhere in the files. PASS.
9. **Phone layout holds the composition.** At 390x844, isPhone
   true, the stage is a 390x390 square centered vertically, the
   sky extends above it and the street below it, no figure is cut,
   the lamp, figure, ghost, and streetlamp all stay inside the
   frame. PASS.
10. **Poster is the actual piece, under the warn line, with no
    text.** Poster is the mid-swap frame at t=10 (both worlds at
    focus 0.5, neither side sharp), rendered with ?poster=1
    (caption suppressed), 720x720, 164,868 bytes, decodes cleanly
    as RGBA, top-right corner pixel rgb(5,9,19) confirming no
    caption plate. It is over the 150 KB target: the size floor
    was measured at 156,020 bytes with the grain removed entirely,
    so the target is unreachable without harming the artwork;
    it stays well under the 300 KB warn line. PASS with note.

## Warts

- The ghost reflection is the weakest element: at thumbnail size
  it reads as a pale upright smudge more than a doubled figure,
  and its head can read as a separate pale dot.
- The figure is a pure silhouette with no face, and its arms are
  simple lines that nearly vanish at 390 px wide.
- The interior wall is a large flat brown field; the picture frame
  and table are small, and the lower left can read as empty at
  thumbnail size.
- Droplets are an approximation: each lens blob samples a computed
  behind-color, not a true refraction of the scene beneath it.
- The focus crossfade is a soft/sharp blend, not optical blur: at
  mid-focus both worlds carry a faint double edge on hard lines.
- Poster is 164,868 bytes, over the 150 KB target (floor 156,020
  bytes with grain removed).
- On a wide desktop the stage is a centered square with dark
  ground margins left and right.

## Caption

Title: "No.935 · The Membrane". Date: "2004 · 08 · 03". Hint:
"Watch only". Default seed 935. ?t=S sets the starting phase in
seconds (QA / deep link only, default 0). ?variant=1..3 selects a
build variant (default 1). ?poster=1 suppresses the caption plate
for the poster.
