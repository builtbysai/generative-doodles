# No.916 "Conversational Distance"

Study #267 nazir-wayman, prompt NW6 / PP1300 (M6, close-range intimacy).
Date: 2004 · 07 · 15. Gallery note: "Portraits at conversational distance, wide lens, the gaze held. Drag to lean in slowly; rush and the frame blanks to grain."

## Title flag

This title duplicates No.906 "Conversational Distance" (Dec 4, PA4) verbatim.
Verbatim-title duplicates ship per precedent when flagged, and the title is kept
as prompted. The mechanisms differ: No.906 is a street-walk generator inside a
fixed intimacy radius; this piece is a speed-gated dolly with a grain-blank
reset. No renumbering, no retitling.

## Driver (one sentence)

A dolly parameter bound to drag with a speed gate: slow drags dolly closer with
rising grain and the gaze holds, fast drags trip the gate and the frame blanks
to grain and resets.

## Concept

Not an illustrated scene. The piece is a computational portrait system: four
street portraits (Chinatown elders, Odunde toddler, crosswalk "Genesis",
scaffolding kids) built as parametric tone fields, faces defined by analytic
features (head ellipse, hairline curve, brow bars, eye sockets, nose shadow,
mouth band, wrinkles), rasterized as a halftone dot field, the darkroom-print
grade Wayman works in. The camera is inside the conversation by construction:
the sheet is a 2x2 contact print, faces fill it, and the only way closer is a
slow drag. The gaze is a live layer: twelve pupils drawn each frame at the
transformed eye positions, tracking the visitor within a small range, never
looking away. Rushing breaks the trust the frame is built on, so the frame
blanks to grain and the dolly resets to zero.

## Construction

- Sheet: 900x900 offscreen canvas (browser), prerendered once at boot from the
  seeded RNG. Halftone: grid pitch 8px, dot radius = pitch * 0.56 * sqrt(1 -
  tone), black ink on #EDEAE3 paper. Static film grain (4,200 speckles) baked
  into the sheet from the same seeded stream.
- Panels (2x2, 438px, 12px gutters): elders, heavy-grain B&W, grey hair,
  wrinkle lines, per-face jitter on eyes/mouth; toddler, soft window light
  (contrast 0.70, light lifted toward the upper left) on an adult shoulder
  band; crosswalk, harsh sun (contrast 1.15), hood ring, two pedestrian
  silhouettes behind, script "Genesis" tattoo in light ink on the dark chest;
  scaffolding kids, beaded braids (vector curves with bead dots) and an X of
  scaffolding poles folded into the tone field behind the faces.
- Dolly: scale = 1 + dolly * 1.5 about the drag anchor, plus up to 60px pan.
  Drag down leans in, drag up leans out, 0.0016 dolly per px, clamped [0, 1].
  Dolly eases toward its target at 5/s. Vignette deepens with dolly
  (0.30 + 0.35 * dolly). Live grain overlay density = grainBase + 0.55 * dolly.
- Speed gate: pointer speed per move event (distance / event timeStamp delta).
  Threshold 900 px/s. Above it: blankT = 1, dolly target forced to 0, the
  frame draws dense grain only for ~1.1 s, then the print returns.
- Pupils: 12 anchors (6 faces x 2 eyes) in sheet coords, transformed to screen
  each frame, radius scaled by total scale, offset toward the pointer clamped
  to +/-2.5 px, with a white glint. Pupils are not drawn while blanked.
- Caption plate (895-899 convention, drawn last in draw()): title bottom-left,
  date under it, hint bottom-right, light ink on the dark ground. The square
  print fits inside (W, H-70) on desktop and fits the width on phones, so the
  caption always has a dark band below the print and never covers the artwork.
  Phones use width-fit, not cover crop: a cover crop cut faces mid-face, which
  read as a mistake; width-fit keeps all four portraits whole.
- Frame one: synchronous draw() at boot, dolly 0, fixed phase. No wall clock
  anywhere; the live loop only advances dt from rAF stamps.
- ?seed=: ?seed=N reseeds the whole piece (layout jitter is literal, but the
  baked film grain, live grain stream, and all stochastic marks derive from
  mulberry32(seed); default seed 916). Same seed, same frame one, verified by
  identical md5 across two renders (afa1a4872c8f924ad9ba452617ad74d9); seed 5
  renders a different frame one (md5 13914a332b290689150d9f158b55664a).
- Interaction: drag only. No tap, no reseed, no click-to-reload. No audio.

## Acceptance criteria, measured

Measured with a node harness driving synthetic pointer events through the
piece's real handlers (/tmp/test-916.js, state read via window.__cd916):

(a) Slow drag increases dolly and grain monotonically. 120 px/s drag, +120 px:
dolly 0.000 to 0.191 (target 0.192), grain 0.080 to 0.185. Continued slow drag:
dolly 0.498, grain 0.354. Full slow drag: dolly 1.000, grain 0.630. Grain
levels: dolly 0 = 0.080, dolly 0.5 = 0.355, dolly 1.0 = 0.630 (density
fraction; speckles per frame = density * 2400, i.e. 192 / 852 / 1512).
Monotonic, no blank triggered at 120 px/s. PASS.

(b) Fast drag above the threshold triggers blank-and-reset. Threshold 900 px/s.
800 px/s drag: no trip (blank 0.000). 1000 px/s drag: blank 1.000. 7500 px/s
drag (300 px in 40 ms): blank 1.000, dolly target forced to 0, dolly 1.000 to
0.001 after 1.2 s recovery, grain back to 0.081. PASS.

(c) Gaze holds below the threshold. 12 pupil anchors; pupils drawn at the
transformed eye positions at dolly 0, 0.5, and 1.0 (visually inspected in the
harness renders /tmp/t05.png and /tmp/t10.png: pupils with glints stay
forward-facing on the visible faces at every held dolly position, tracking the
pointer within +/-2.5 px). No pupil is drawn while blanked. PASS.

(d) Frame one is fully composed at a fixed phase, deterministic across loads
with the same seed. Two renders at seed 916, md5 afa1a4872c8f924ad9ba452617ad74d9
both times; seed 5 differs. PASS.

## Variants compared

All rendered at 720x720 from the same code, PARAMS only:

- V1: pitch 6, contrast 1.00, grainBase 0.10, vig 0.22. Balanced, but the dot
  field felt neither print-like nor fine; faces slightly flat.
- V2: pitch 5, contrast 0.88, grainBase 0.14, vig 0.18. Finest dots, softest
  grade; the toddler panel washed out and the elders lost their heavy-grain
  bite. Rejected: too soft for a darkroom B&W grade.
- V3 (kept): pitch 8, contrast 1.12, grainBase 0.08, vig 0.30. Coarsest
  halftone, strongest contrast; reads most like a printed contact sheet and
  the faces hold the most presence at every size. Kept.

Two rounds of visual fixes before the variant comparison: the elders and the
kids merged into single wide heads (faces too large, too close), the
"Genesis" tattoo sat under the caption strip, and the crosswalk hood ring was
a heavy black halo. Fixed by separating the paired faces (smaller, offset
vertically, per-face jitter), moving the tattoo up, and tightening/lightening
the hood ring. After the comparison, two more fixes: wavy hairlines (the
straight hairline read as a cap) and an adult shoulder band under the toddler
(the toddler's own shoulder triangle floated). The layout fix: the caption
strip overlaid the bottom of the print at 1280x900 and the phone cover crop
cut faces mid-face; the print now fits inside (W, H-70) on desktop and fits
the width on phones, caption on the dark ground below.

## QA inspection verdicts

- qa-desktop.png (1280x900): PASS. Square print centered on dark ground,
  all four portraits whole, "Genesis" fully visible, caption legible
  bottom-left and bottom-right, pupils visible with glints.
- qa-mobile.png (390x844): PASS. Print width-fit, all four portraits whole,
  caption legible below the print on dark ground. The print is smallish on a
  tall phone (227 px dark bands top and bottom); accepted, since the
  alternative cut faces mid-face.
- qa-thumb.png (720x720): PASS. Same as the poster before quantization.
- Dolly renders (harness): dolly 0.5 zooms cleanly into the faces with the
  gaze holding; dolly 1.0 is mostly abstract halftone grain at 2.5x, which is
  the honest end of leaning into a print; blank render is a full grain field
  with the caption still legible.

## Poster

thumb.png, 720x720, 136,524 bytes (under the 150 KB target), decodes cleanly.
Rendered from the actual piece at frame one, seed 916, then palette-quantized
to 32 colors with PIL (the raw render is 800,135 bytes; the grain field is
incompressible as full-color PNG). Quantization is visually indistinguishable
at poster size; no text, badges, or UI chrome added beyond what the piece
itself renders.

## Deviations from the prompt

- Phone layout is width-fit, not full-bleed cover: the prompt's "faces fill
  the frame" is kept (faces fill the width), but a cover crop cut faces
  mid-face, so the centered-print rule takes precedence.
- The "Genesis" tattoo is light script on the dark chest rather than dark
  script on skin: the figure wears a hoodie, so the chest is dark and the
  tattoo only reads in light ink.
- The toddler's carrier is an abstract dark shoulder band, not a drawn adult:
  the parametric face system has no full-body figure; the band is the
  shoulder the toddler sits on.
- At full dolly the image goes abstract (giant halftone dots): accepted as
  the end state of leaning into a print, not a defect.

## Warts

- The faces are schematic by construction: symmetric features, bar mouths,
  flat hair caps. The halftone grade carries them, but at gallery size they
  read closer to icons than to Wayman's photographs. A future refine could
  break symmetry harder (tilted heads, varied eye spacing).
- The toddler's carrier band can read as a bench or ledge at first glance;
  the "on a shoulder" reading needs the face above it.
- At dolly 1.0 the composition is abstract grain; a visitor who leans all the
  way in loses the portraits entirely until they lean back out.
- The elders' grey hair still reads slightly cap-like despite the wavy
  hairline.
