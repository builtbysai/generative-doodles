# No.925 – Just Make the Damn Photo

Prompt DS7 / PP1309, study #268 dante-sisofo (M7, amateur forever: "just make
the damn photo", replace quality judgment with volume, the practice is play,
kept daily). Gallery date 2004 · 07 · 24. Gallery note: "The shutter is always
available. Tap to make the photo now, no preview, no undo. The wall keeps
everything, good and bad, in the order it was made."

## Driver

A shutter engine over a live street scene. Every tap commits the scene's
frame at tap time onto a chronological contact sheet that keeps everything
in order. No preview, no retake, no cull, no delete path, no quality score.
The count climbs.

## Mechanism

The live scene is one pure function of (seed, rect, time): three seeded
buildings with varied windows, a sidewalk, a crosswalk, a bench, a lamppost,
a hydrant, five walkers spread across the width at seeded speeds and lanes,
a trotting dog, pigeons pecking, and a cyclist with motion streaks crossing
every 16 seconds. The scene plays on the left (desktop) or on top (phone).
The contact sheet is a dark board on the right (desktop) or below (phone).
Each tap pushes one {t} onto an append-only list; each kept frame re-renders
the scene at its tap time into its cell, in order, left to right, top to
bottom, with a white print border and a frame number. The sheet reflows as
it grows: columns increase and cells shrink so every frame stays visible,
nothing scrolls away, nothing is ever removed. The live panel carries a
heavy black frame and a LIVE tag; the sheet is a dark board with white-edged
prints, so the two sides are visibly distinct. Reduced motion: the clock
holds still and each tap advances it 2.5 seconds, so every tap still catches
a new moment.

## Interaction

Tap to make the photo now. Tap is the only interaction. No reseed button,
no reload, no audio.

## Acceptance criteria - measured (node harness /tmp/qa925.js, via window.__qa)

1. **Each tap appends exactly one frame, in order, count climbs.**
   Taps at 2.5, 6.0, 9.5, 13.0, 17.5, 21.0, 24.5, 29.0 seconds give
   count 1 through 8 and frameTimes exactly [2.5, 6, 9.5, 13, 17.5, 21,
   24.5, 29]. PASS.
2. **No delete path exists.** The source contains no splice, pop, shift,
   length reset, or frames reassignment; frames is written only by
   `frames.push` inside commit and the one `var frames = [];` declaration.
   Verified by regex over index.html. PASS.
3. **A kept frame is the scene at its tap time.** Two fresh loads with the
   same tap times and the same draw time produce byte-identical renders
   (md5 c0763fb757c02ed9f3b783949971f792 at 720x720). PASS.
4. **The sheet keeps everything and fits the panel at any count.**
   Layout measured at 720x720, 1280x900, and 390x844 for n = 1, 8, 12, 25,
   40, 100: rows x cell height always fits the panel, and cell aspect
   matches the live panel aspect within 0.01. Examples at n = 8: 720x720
   is 3 cols x 3 rows of 80.7 x 142.0 px; 1280x900 is 3 x 3 of
   148.7 x 178.4 px; 390x844 is 4 x 2 of 85.3 x 96.0 px. PASS.
5. **Frame one is fully composed at a fixed phase, deterministic across
   loads.** Two independent 720x720 renders of frame one: md5
   3d1968dc5021b7ad1050972e5f87c6cb both times; ?seed=42 gives a different
   frame. Frame one pins a walker mid-frame at 0.35 of the width, a waving
   walker at 0.55, the dog by the hydrant at 0.72, and the cyclist
   off-screen left (enters at t = 2). Drawn synchronously at boot, never
   from a wall clock. PASS.
6. **The live scene moves and the sheet does not move on its own.**
   Frame md5 at t = 0 differs from t = 8; the sheet changes only on tap.
   PASS.
7. **Live scene and sheet are visibly distinct and correctly placed.**
   Desktop 1280x900: live {x:36, y:36, w:690, h:828}, sheet {x:744, y:36,
   w:500, h:828}, gap present, no overlap. Phone 390x844: live full-bleed
   {x:0, y:0, w:390, h:439}, sheet full-bleed below {x:0, y:439, w:390,
   h:405}. PASS.
8. **No reload path, tap is the only interaction.** pointerdown is the only
   input listener; no reload, no location.href. PASS.

## Variants compared (720x720 developed renders, 8 taps, inspected)

- **V1** (live 0.58, frame 0.020u, glass 0.10, grain 1400, 5 walkers,
  cyclist every 16 s): balanced split, sheet cells large enough to read as
  little photos, cyclist visible in most kept frames. KEPT.
- **V2** (live 0.54, frame 0.028u, glass 0.16, grain 2200, 7 walkers,
  cyclist every 12 s): the narrower live panel made the caption plate and
  the LIVE tag overlap at 720 px, and 7 walkers tangled into a knot with
  the cyclist mid-frame. Rejected.
- **V3** (live 0.62, frame 0.014u, glass 0.06, grain 900, 4 walkers,
  cyclist every 20 s): the clearest single cyclist moment, but the scene
  felt sparse and the narrower sheet cramped the kept frames. Rejected.

Fixes made after the first V1 inspection and re-gated: walkers spread
across the width instead of seeded at random (they had bunched into one
knot); cyclist re-timed so frame one does not catch a stray wheel at the
frame edge; lamppost moved to 0.88 of the width so its pole no longer
pierces the caption plate; hydrant shrunk; crosswalk bars re-anchored to
the street band (the first version placed two of five bars off-panel);
buildings varied in width, height, and window count with some dark windows;
the wave redrawn as a steep raised arm instead of a diagonal slash; the
empty-sheet slots fill as many rows as fit; the LIVE tag moved to the
bottom right of the live panel so it can never collide with the caption
plate at any size.

## Fixed first-frame phase

t = 0, walker pinned at 0.35 of the live width, waving walker at 0.55 with
arm raised for the first 2.5 seconds of its 18-second wave cycle, dog at
0.72 by the hydrant, cyclist off-screen left. Drawn synchronously at boot,
never from a wall clock. The live loop advances a clock in real seconds;
draw(t) is a pure function of that clock plus the append-only frames list.

## ?seed= meaning

`?seed=N` re-seeds the walker speeds and directions, the dog phase, the
building heights and windows, the pavement seams, and the grain. Default
seed 925. The frame-one pinning (walker positions, wave, dog, cyclist
entry), the sheet behavior, the caption plate, title, and date are fixed.

## Dedupe note

No.907 "The Grab" is a 4-frame FIFO tap shooter. This piece is an
unbounded chronological contact sheet beside a live scene, with a climbing
count: frames never drop off, the sheet reflows instead of forgetting, and
the live scene and the sheet are visibly distinct panels.

## Deviation note

None from the prompt's method. The prompt's photographic street scenes are
realized as generated B&W silhouette vignettes, not literal photography and
not depicted scenes, per the creative-direction reset. No photographic assets
exist in the piece; every pixel is computed.

## Warts

- The figures are lollipop silhouettes: big round heads, plain bodies. The
  style is consistent, but two walkers crossing read as one two-headed
  figure for a moment, and the dog reads as a black dash at phone size.
- The pigeons are two dots and a head at most sizes; they read as specks
  until you look closely.
- At some clock times the cyclist exits half-cut at the frame edge; that is
  honest motion at a random moment, but a kept frame can catch the
  half-cyclist.
- The bench reads as a small table at phone size.

## Files

- `index.html` - single self-contained piece, canvas 2D, no external assets,
  no audio.
- `thumb.png` - 720x720 developed render (taps at 2.5, 6, 9.5, 13, 17.5,
  21, 24.5, 29 s, clock 31 s), 84,445 bytes, md5
  c0763fb757c02ed9f3b783949971f792, decodes as 720x720.
- `qa-desktop.png` - 1280x900 frame-one render, inspected: caption legible,
  crosswalk reads, walkers spread, waver visible, empty slots fill the
  sheet, no stray wheel at any edge. PASS.
- `qa-mobile.png` - 390x844 frame-one render, inspected: full-bleed live
  scene on top, sheet below, caption legible at phone width, LIVE tag
  clear of the plate. PASS.
- `qa-thumb.png` - 720x720 frame-one render, md5
  3d1968dc5021b7ad1050972e5f87c6cb, inspected: same composition as desktop.
  PASS.
- `qa-dev-v1.png` - 720x720 developed render, identical to thumb.png.
  PASS.
- `qa-dev-desktop.png` - 1280x900 developed render, inspected: 8 frames
  in order, cyclist caught in frames 1-3 and 7-8, count reads 8 MADE.
  PASS.
- `qa-dev-v2.png`, `qa-dev-v3.png` - rejected variants, kept for the
  comparison record.
