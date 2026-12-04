# No.902 The File Folder

Study #265 calvin-leon, prompt CL8 / PP1286. The video thumbnail as a
graphic object: a singer's face under heavy white brush-stroke erasure,
an orange tape strip on black above, a handwritten number in the corner.
The cover is a file folder, not a still.

## Driver

A generated tonal portrait-form is filed like a roll, erased, taped, and
numbered, and each tap re-marks the file.

## Brief

- Subject: a file folder cover. Black ground, a dark folder card, an
  abstract tonal portrait-form (head and shoulders as soft grey masses,
  no features, never a literal or recognizable face) centered under heavy
  white erasure, an orange tape strip as the top margin, a small
  handwritten number fixed in the bottom-right corner.
- Visual principle: the thumbnail treated as a filed object, not a
  preview frame. Three flat white brush bands cross the portrait-form
  like white-out strokes, overshooting the head on both sides; the tape
  is the only color; the number is the only handwriting.
- Computational mechanism: a cover renderer with a stroke-accumulation
  layer. The portrait-form is layered flat-alpha ellipses clipped to a
  head oval. Each erasure pass is one seeded brush path (a stroked
  polyline with ragged edge discs) stored in cover-normalized units.
  Frame one carries three passes. Each tap appends exactly one new pass
  from the continuing seeded stream and increments the corner number.
  The tape's lower edge is a closed-form slow sine flutter.
- Artistic opportunity: erasure as the subject. The face is never shown
  clean, so the portrait exists only as what the white-out leaves
  behind, and every tap visibly re-marks the file while the number
  keeps the count.

Acceptance criteria (checkable):

- The face-form is never shown clean at any point; frame one already
  carries erasure. Measured: 75.0% of the head ellipse is white at
  frame one.
- Each tap adds exactly one new erasure pass with a randomized brush
  path. Measured in a harness: passes 3 to 4, total white pixels
  30,287 to 32,664 (+2,377, +7.8%), head coverage 75.0% to 76.9%.
- The corner number changes with each pass. Measured: 03 to 04 after
  one simulated tap (number-box white pixels 193 to 167 as the digits
  redraw).
- The orange tape strip is fixed as the top margin. It is drawn every
  frame at the folder's top edge, straddling it, at a fixed slight
  tilt.
- Faint tape-edge flutter is present but subtle. Measured: between t=0
  and t=2.08 s (flutter peak, 0.12 Hz) 3.12% of tape-band pixels change,
  while a control band over the face changes 0 px. Flutter amplitude
  2.2 px at 720 scale.
- The number is small and fixed in its corner. Two slanted stroke-font
  digits, bottom-right inside the folder, position fixed; only the
  value changes.

## Construction

Single self-contained index.html, canvas 2D only, no external assets, no
audio (sound is not this piece's core mechanic). Palette is strict:
ground #000000, folder #151514, head greys #4c4c48 / #6a6a62 /
#2e2e2a with a #333330 hair cap, shoulders #2b2b28, erasure white
#f4f4ee, tape orange #e86a1c with #c85a12 lower band and #f59a4b
highlight, number ink #f2f2ec. No gradients, no shadowBlur, no
ctx.filter anywhere.

The cover is a centered portrait folder card on desktop (width the
smaller of 0.80W and 0.66H, height 1.22x width). On phones it goes full
width and 0.92H, and the portrait-form unit scales up (u = 1.45W) so
the face stays the subject on tall frames. Canvas size comes from the
Visual Viewport API with resize listeners on both visualViewport and
window; the canvas CSS size is pinned in px inside draw() every frame.
Phone detection uses window.screen physical size (min dimension under
700 px) with aspect ratio only as fallback.

The portrait-form is tonal masses only: shoulders as a broad dark dome
with a slightly lighter chest mass, a short dark neck column in the
shoulders' own tone, and a head oval filled with a lit left side, a
shadow right side, a forehead light, and a dark cap over the top, all
clipped to the head ellipse. No eyes, nose, mouth, or hair detail.

An erasure pass is one brush path: a stroked polyline across the head
(±0.256u from head center) with slight slope and sinusoidal wobble,
drawn as a single flat band with round ends, plus faint small discs
along the band edges for a ragged brush edge and a few dry-brush flecks
tight to the path. Passes are stored in cover-normalized units (offsets
in fractions of u from the head center), so they survive resize. The
three frame-one passes are spread evenly across the head so the bands
read as separate strokes with grey showing between them. Tap passes
are random within the head band, with about a quarter dipping to the
lower head and shoulders. Passes cap at 48; past that the oldest tap
pass recycles.

The corner number is drawn with a small stroke font (3x5 grid digits)
with a slight handwritten slant and per-digit jitter seeded by the
pass count, so a given number never shimmers between frames. The
number equals the pass count, zero-padded to two digits.

The tape is a filled path across the folder top: straight top edge,
wavy torn bottom edge, a darker lower band, and a thin highlight along
the top. Its flutter is closed-form: the bottom edge wave and a tiny
rotation wobble, both sines at 0.12 Hz and 0.06 Hz, amplitude 2.2 px at
720 scale, far below the 14 Hz flicker limit. prefers-reduced-motion
sets the flutter to zero. Frame one is the synchronous draw at t = 0;
no Date.now anywhere.

Title, gallery date, and hint live in a small DOM caption
("No. 902 · The File Folder", "2004 · 07 · 01", "Tap to re-mark the
file."), not on the canvas, so the poster stays free of text. The
caption sits in the bottom margin strip; on phones it overlays the
folder's bottom edge, outside the artwork's focal area.

## Seed

?seed=N reseeds the mulberry32 stream (default 902). It sets the paper
grain, the three frame-one erasure paths, and the splatter, and tap
passes continue the same stream, so the same seed plus the same tap
count reproduces the same image. The digit jitter is seeded separately
by the pass count.

## Interaction

Tap only: a quick tap (held under 0.35 s, moved under 2% of the short
side) adds exactly one erasure pass and increments the corner number.
No drag, no reload, no other gesture. The interaction is earned: the
mechanism is re-marking the file, and the folder gets re-marked.

## Variants compared

- V1: erasure as overlapping white discs along a path, passes stored in
  absolute px. Rejected on sight: the discs read as a blobby cloud,
  and the passes were generated against the 720 default cover, so at
  1280x900 and 390x844 the strokes drifted off the face entirely and
  the head stood bare. Lesson recorded in the code: passes must be
  cover-normalized.
- V2: stroked bands, normalized passes. Resize fixed, but the bands
  tangled into a scribble knot (slope up to ±0.17, wobble up to 0.22 of
  headRy), the edge discs read as a soap-bubble halo, the neck was a
  floating ball, and a folder tab poked above the tape like a smudge.
  Reworked, not shipped.
- V3: gentle slope and wobble, bands spread evenly, subtle edge discs,
  neck as a trapezoid, tab removed. Three distinct bands, head coverage
  70.7%. Still weak: the neck read as a pedestal column, and the top
  two bands touched at the left edge.
- V4 (ship): wider band spread (±0.42 of headRy), narrower and darker
  neck in the shoulders' own tone, shoulders raised, stronger tonal
  contrast in the head. Head coverage 75.0%, bands distinct with grey
  between them, neck recedes into shadow under the chin. Winner on the
  visual read at all three sizes.

## QA log

- Rendered with render-piece.js at 1280x900 (qa-desktop.png), 390x844
  (qa-mobile.png), 720x720 (thumb.png). All three show the folder card,
  the grey portrait-form under three white bands, the orange tape
  across the top, and 03 in the bottom-right corner. Nothing is
  clipped on mobile; the face is large and centered there.
- Determinism: thumb.png rendered twice and byte-compared with cmp;
  identical. Frame one is the synchronous draw at t = 0; grep confirms
  no Date.now, no gradients, no shadowBlur, no ctx.filter, no external
  assets, no audio.
- Acceptance measurements (node harness, 720x720): frame one head
  erasure coverage 75.0% (17,996/23,997 px), face-region coverage
  44.3%; after one simulated tap, passes 3 to 4, white pixels +2,377
  (+7.8%), head coverage 76.9%, number 03 to 04. Tape flutter: 3.12%
  of tape-band pixels change from t=0 to the 2.08 s peak; face control
  band 0 px. The after-tap render shows the fourth band crossing the
  lower head and the number reading 04.
- Poster: thumb.png, 720x720, 32,400 bytes (under the 150 KB target),
  decodes cleanly, no text, badges, or UI chrome (the caption is DOM,
  not canvas).

## Deviations

- The handwritten number sits bottom-right of the folder, not
  top-right: the tape occupies the top margin.
- The folder tab sketched in V1/V2 was removed; it poked above the
  tape and read as a smudge. The tape alone carries the top margin.
- The NECK color constant is defined but unused after V4 (the neck is
  drawn in the shoulders' tone); harmless leftover, left in place.
- The phone cover is full width but only 0.92H tall, leaving the
  caption strip at the bottom; the portrait-form scales up instead of
  shrinking into the tall frame.

## Warts

- The three frame-one bands still touch slightly at the left edge
  where wobble and slope meet; it reads as overlapping white-out,
  which is honest to the mechanism, but the left ends are the messiest
  part of the drawing.
- The hair cap's bottom edge is a visible curved line across the upper
  head; it reads as hair at full size but can look like a skullcap in
  the thumbnail.
- The folder's lower third is empty black; the number is the only
  anchor there. Intentional (a file folder body), but the composition
  is top-weighted.
- After many taps the erasure can cover the whole head; passes cap at
  48 with the oldest tap pass recycling, and the number grows to three
  digits past 99, shifting left inside its corner box.
