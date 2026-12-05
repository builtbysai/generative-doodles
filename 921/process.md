# No.921 - Shoot First, No Viewfinder

Prompt DS3 / PP1305, study #268 dante-sisofo (M3, the camera is aimed by the
body not the eye: "shoot first and ask questions later"; the payoff is
surprise as the product; judge the frame by gesture and shape, not
alignment). Gallery date 2004 · 07 · 20. Gallery note: "Frames caught
without looking: a snake against City Hall, a flip over a bike rack, a hand
reaching into the lens. Watch only - the camera throws, you witness."

## Driver

A thrown-camera burst renderer: three procedural gesture scenes (snake
silhouette against City Hall, a figure flipping over a bike rack, a girl
reaching into the lens) are captured by a camera with a randomized throw
(rotation, tilt, crop offset, zoom, motion blur, exposure jitter, occasional
half-frame) that snaps a new frame every 2.4 seconds. There is no aiming
logic anywhere: every parameter of a burst comes from a seeded stream keyed
on the burst index.

## Mechanism

Three scene painters, each a pure function of (sceneSeed) drawing bold
silhouettes in crushed B&W against blown highlights: the snake is one thick
sinuous body with a head and eye crossing a columned City Hall facade with
pediment, steps, and a small witness figure; the flip is a tucked C-shaped
figure with head leading, legs kicked, arms reaching, above a three-hoop
bike rack with doorway slab and window grid behind; the reach is a large
foreshortened hand (tapered fanning fingers, thumb, forearm running out of
the frame) with the girl small and soft behind it (hair cap over a pale face,
one eye). Each burst draws its scene through the throw transform (rotate,
crop offset, zoom always above 1 so the frame is always cropped) in three
passes: one sharp full pass plus two ink-only ghost passes offset along a
blur direction, so motion blur is a smear of dark shapes and never a wash.
Static grain (2,600 specks, seeded), a vignette, and a thin print edge
finish the frame. During the 0.18 s snap, the old throw smears out with
triple blur while the new one lands under a white flash. Watch-only: no tap,
no drag, no reseed, no reload, no audio.

## Interaction

Watch only. Frames arrive in bursts from impossible angles; the viewer never
gets to compose, only to witness what the camera caught while not looking.

## Acceptance criteria - measured (node harness /tmp/qa921.js, via window.__qa)

1. **Frame one is fully composed at a fixed phase, deterministic across
   loads.** Burst 0 is the snake scene at t = 0, drawn synchronously at boot,
   never from a wall clock. Two independent fresh 720x720 loads of frame one:
   md5 14cc7135d05c8d8c914fd4f403fda731 both times; ?seed=42 gives a
   different frame (ea467b246aa1dba7d6aedfae821ed546). PASS.
2. **The throw is always a throw: rotation never near zero, the frame always
   cropped, never a composed shot.** Bursts 0-9 rotations: +16.48, +5.84,
   +14.84, -12.70, +13.69, -14.23, -13.31, +16.18, -17.22, -11.91 degrees.
   Minimum absolute rotation 5.84 deg (floor is 4), maximum 17.22 deg (cap
   is 18). Crop offsets ox -0.068 to +0.060 frame-widths, oy -0.068 to
   +0.076 frame-heights; zoom 1.100 to 1.174, always above 1. PASS.
3. **Frames snap at fixed intervals and hold between snaps.** Burst length
   2.4 s, snap 0.18 s. Frame hashes at t = 0.5 and t = 1.5 are identical
   (same burst, static grain); t = 2.3 vs t = 2.6 differ (across the snap);
   t = 2.4 is mid-snap (light fraction 0.818, the white flash). PASS.
4. **No horizon discipline, measurable.** Ground and step lines tilt with
   the throw: burst rotations above span -17.22 to +16.48 degrees with both
   signs in the first 10 bursts, and each scene carries its own off-level
   ground (flip ground band slopes, snake steps run diagonally). No burst
   lands within 4 degrees of level. PASS.
5. **Gesture reads as shape, not noise, in every scene.** Dark-pixel
   fractions at 720x720: snake 0.363, flip 0.294, reach 0.254 (all inside
   the 0.15-0.55 band); mean luminance 131.7 / 122.6 / 173.2. All three
   burst hashes are distinct, and each scene inspected visually: snake
   S-curve with head and eye, flip C-body over the rack hoops, reaching
   hand with fanning tapered fingers. PASS.
6. **Half-frames occur but never eat frame one.** Bursts 4 and 9 of the
   first 10 take the mis-advanced 7% black strip (2 of 10, near the 33%
   rate minus the burst-0 exclusion); burst 0 is forced half-free so the
   gallery thumbnail keeps the snake's head. PASS.

## Variants compared (720x720 renders, inspected)

- **V1** (rot +-10 deg, burst 3.0 s, blur 2 passes, grain 1500, no
  half-frames): first working version. After the mid-pass fix it is properly
  crushed black and the snake reads, but the throw is gentle: columns near
  vertical, the frame reads as a slightly tilted composed shot, and the 3.0 s
  bursts feel slow. Rejected: too composed for "frames look thrown".
- **V2** (rot +-18 deg, burst 2.4 s, blur 3 passes, grain 2600,
  half-frames on): strong throw, crushed blacks, a visible blur echo off
  the snake, head with eye in frame, all three scenes read as gesture.
  KEPT.
- **V3** (rot +-26 deg, burst 1.8 s, blur 4 passes, grain 3600,
  half-frames on): the tilt overwhelms the gesture (snake a heavy knot at
  top-left, columns leaning hard, triple-image blur reads as a printing
  error), and the poster is 185,846 bytes, over the 150 KB target.
  Rejected: throw overwhelms the gesture.

Fixes made after the V1/V2 inspection and re-gated: ghost blur passes
redrawn as ink-only (the first build re-drew the whole scene including its
pale background at low alpha, washing the crushed blacks grey); the snake
kept inside the frame (x range 0.06-0.80, head now visible with its eye);
the mid-pass index fixed to floor((passes-1)/2) after finding even pass
counts had no full pass at all (V1 rendered entirely grey, V3 only dark by
ink stacking); the reach hand rebuilt from parallel round-cap strokes to
tapered fanning quads with varied lengths, the white fingertip dots removed
(they read as holes), and the girl's face made concentric with its hair cap
(it read as two separate balls); burst 0 forced half-free so the half-frame
strip never covers the poster's snake head.

## Fixed first-frame phase

t = 0, burst 0, snake scene, throw from the seeded burst-0 stream
(rot +16.48 deg, zoom 1.161, blur 0.0110u). Drawn synchronously at boot,
never from a wall clock. The live loop advances a clock in real seconds;
draw(t) is a pure function of that clock, so any sampled time is
reproducible.

## ?seed= meaning

`?seed=N` re-seeds the scene order shuffle, every burst throw (rotation,
crop, zoom, blur, exposure, half-frame), scene interiors, and grain.
Default seed 921. The burst length, snap length, scene catalog, caption
plate, title, and date are unchanged by seed.

## Deviation note

None from the prompt's method. The prompt's photographic gesture scenes are
realized as generated B&W silhouette scenes, not literal photography and not
depicted scenes, per the creative-direction reset. No photographic assets
exist in the piece; every pixel is computed. The "snake" is a drawn
silhouette, not a depicted animal photograph.

## Warts

- The reach scene's middle band is a large empty blown field; the diagonal
  from the girl's face (top-left) to the hand (bottom-center) carries it,
  but at desktop size the emptiness is noticeable.
- The flip figure is a stylized C-shape: the head, tucked body, and kicked
  legs read as a flip, but the arms are two plain strokes and the figure
  leans abstract at small sizes.
- The pediment is cropped to a sliver at the top edge on phones; the thrown
  crop is the intent, but the City Hall read is weaker on mobile.
- The caption chip overlaps the reach scene's window frame corner; the chip
  is legible and the frame is background, so it is cosmetic only.

## Files

- `index.html` - single self-contained piece, canvas 2D, no external assets,
  no audio.
- `thumb.png` - 720x720 render of frame one, 143,391 bytes, md5
  14cc7135d05c8d8c914fd4f403fda731 (identical to qa-thumb.png), decodes
  720x720.
- `qa-desktop.png` - 1280x900 render, inspected: square frame centered on
  dark ground, snake S-curve with head and eye, caption legible. PASS.
- `qa-mobile.png` - 390x844 render, inspected: full-bleed frame, snake and
  head read, caption legible at phone width. PASS.
- `qa-thumb.png` - 720x720 render, inspected: same as poster. PASS.
