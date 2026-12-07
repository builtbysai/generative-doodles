# The Trail Is a Memory, calibration study

Ticket: calibration:trail-memory, Bug DIR bug:000070. Study only, no gallery number, no publishing.

Bar corrections in force: MSG bug:000064 (layout-safe first-draw pattern) and MSG bug:000065 (best frame must be a picture worth looking at beyond demonstrating decay). The field was built for accumulated structure, braided currents and a figure the trails build together, not one comet smear.

Layout-safe pattern MSG bug:000064 applies: resize() guards W/H under 2, redraws via requestAnimationFrame after resizing, first frame deferred to rAF after layout. See "Layout-safe pattern" below.

## Question

A moving point leaves a trail that fades. How long should the past stay visible before the picture becomes about the path instead of the point?

## Mechanism

140 agents move by one simple rule: follow a smooth flow field. Each step stamps a mark; marks fade by a fixed decay each frame, drawn as alpha 0.5 ^ (age / half-life). One variable: trail half-life (memory length). Same seed, same agents, same field in every sibling; only the half-life changes. One ink, pale warm #eadfc8 on near-black ground #141210, with a brighter head dot marking the point itself. Watch-only; tap reseeds the system.

The field is the gradient-perpendicular of a stream function, so the flow is divergence-free: no sinks, no attracting cycles, no pile-ups. Agents follow streamlines and the trails trace those streamlines. Three parts:

- A meandering jet running left to right. Stream function J * SIGJ * tanh((v - yc(u)) / SIGJ) with SIGJ 0.24; centerline yc(u) = 0.5 + 0.20 sin(2 pi 1.5 u + ph1) + 0.06 sin(2 pi 3.0 u + ph2), seeded phases. Velocity along the centerline with a sech-squared profile, strongest at the centerline.
- Two counter-rotating vortices at (0.24, 0.74) and (0.76, 0.26), stream function C exp(-d^2 / 2 SIGV^2) with SIGV 0.22, C about +0.34 and -0.34, centers and strengths jittered slightly by the seed.
- A weak rightward drift, 0.12, so nothing stagnates.

Agents are seeded uniformly across the whole field, not from one source. Speed per agent 0.75 to 1.25, step 0.0026 normalized units per frame at a fixed 60 fps timestep. An agent that leaves the frame or runs longer than 2400 steps respawns at a uniform seeded position with a fresh trail. The piece pre-rolls 2400 fixed steps (40 s) synchronously before the first paint, so the first frame is already the developed picture, then continues one fixed step per rAF tick in the browser. Seeded RNG only (mulberry32, fixed call order); no wall clock, no date calls, no unseeded random.

A small closed loop appears at bottom center in every frame, a saddle loop where the jet passes between the two vortices. It is the field's own convergence zone, not a placed feature, and it is part of the figure: the trails build a third, smaller system between the two big ones.

Field, agents, and decay definition in full are in index.html. Re-anchored in ig-inspiration/BRIEF.md: rule-based mark-making, one function, one ink, full image.

## Layout-safe pattern

Standing requirement from MSG bug:000064, after a real-device failure where the previous piece painted blank because layout size arrived late, resize cleared the canvas, and nothing redrew. This piece uses the required pattern: resize() guards W/H under 2, every resize redraws through requestAnimationFrame, and the first frame is deferred to rAF after layout. In headless renders without rAF the fallback calls the frame synchronously. The first frame is scheduled at the END of the IIFE, after every var assignment (the CAL6 trap: an early schedule draws blank mid-script under the synchronous fallback). The animation loop only runs when a real requestAnimationFrame exists, so the headless render cannot loop synchronously.

## Half-lives compared

Four candidate half-lives rendered at 720x720 from the actual piece, same field, same seed 20261206: 0.4 s (24 frames), 1.5 s (90 frames), 4 s (240 frames), 12 s (720 frames).

A second field seed, 20261207, was rendered at 4 s as a robustness check. Its frame is also rich: two vortex systems, a braided jet, and the saddle loop, with the jet meander phased differently. The structure comes from the field definition, not from one lucky seed. The default stays 20261206.

## Best-frame pick

Best half-life is 4 s. At thumbnail size the frame reads as a complete figure: two nested vortex systems anchoring opposite corners, a braided jet crossing the middle, and the small saddle loop bottom center tying them together. The trails are long enough to braid and short enough to stay separable, so the point and the path share the picture. That is the half-life where the past stays just long enough to build a figure without swallowing the present. 1.5 s is close but the jet streaks stay thin and the vortices read as outlines rather than systems. 12 s is close in the jet but the vortices saturate into solid bright discs and the path swallows the point.

## How each sibling reads

0.4 s (short, t-short.png): the point dominates. Short dashes, sparse frame, the vortices read as dotted rings and the jet as a few lonely streaks. The floor of the range: memory too short to build anything, the picture is about the points.

1.5 s (medium, t-medium.png): currents appear. The vortices read as nested loops, the jet streaks lengthen and start to braid, the saddle loop closes. The picture is about the field, but the jet is still thin and the vortices are outlines.

4 s (best, best.png): braided currents across the whole frame. Both vortex systems complete, the jet braids through the middle, the saddle loop ties the systems together. Every region present, every trail separable. The point and the path share the picture.

12 s (long, t-long.png): the path swallows the point. The vortices fill into solid bright discs, the jet thickens into ribbons, and the frame stops gaining structure and starts gaining mass. The far end of the range: more memory stops adding figure and starts adding weight.

The siblings visibly change the picture as memory length changes: the vortices go from dotted rings to nested systems to solid discs; the jet goes from lonely streaks to braided currents to ribbons; the saddle loop exists only at 1.5 s and above.

## QA measurements

Rendered from the actual piece with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, and 720x720 for the default 4 s, and at 720x720 for all four candidate half-lives, and every render inspected visually.

Stills at 720x720, md5 and bytes:

- t-short.png, 0.4 s: 877eb4b0a08e3e791206d21262f4afe1, 169,330 bytes
- t-medium.png, 1.5 s: 1dff19a7ba69aaacf2d13f671b08e3f5, 327,365 bytes
- best.png, 4 s: f867d2f1ddd89e92276e773a15f22d12, 393,902 bytes
- t-long.png, 12 s: f556e2775abad099d57da1fc22ccc23a, 401,294 bytes

Determinism: the best frame rendered three times at 720x720 (default with no query string twice, pinned 4 s once), md5 f867d2f1ddd89e92276e773a15f22d12 every time, so the default is the best pick. Each still is byte-identical to a fresh render of the same params.

Phone 390x844: full-bleed field, all three systems read, nothing clipped. The vortices elongate into tall ovals on the tall frame; they stay legible, but the square is the intended frame and the phone is a reframing. Desktop 1280x900: same composition, nothing clipped. Thumbnail check: the four half-lives downscaled to 180 px side by side, the step from points to currents to discs reads clearly across the row, and 4 s holds its three systems at that size.

Grep checks on the piece: em dashes 0, date calls 0. No em dash in any visible copy.

## Warts

The first build of this piece had a real field with sinks: agents piled onto attracting cycles and the frame showed two bright dotted rings with an empty middle. Rebuilding the field as a stream function fixed it; the first version is documented here, not hidden, because the fix is the mechanism. A second bug in the same round: the stride that caps drawn segments skipped points instead of connecting sampled points, so long trails came out dashed; the draw loop now connects sampled points and the trails are continuous at every half-life. On a tall phone the vortices stretch into tall ovals; the square is the intended frame. At 12 s the vortices saturate into solid discs, which is the honest far end of the range, not a defect, but it means the long sibling is a warning, not a candidate. The caption sits over the artwork at bottom left on the live piece; it does not appear in the stills, so Bug judges the bare field. Tap-to-reseed is untested in headless renders (no pointer events there); it is a one-line re-init plus pre-roll and redraw, same path as the first frame.

## Judge bar

Met, in my judgment. The best frame stands alone at thumbnail size as a three-system figure built entirely from accumulated trails, and the siblings visibly change the picture as memory length changes: the vortices go from dotted rings to nested systems to solid discs, the jet from lonely streaks to braided currents to ribbons. Bug judges the images; this stays a study until he passes it.
