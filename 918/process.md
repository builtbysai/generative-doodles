# No.918 – Train Speed

Prompt NW8 / PP1302, study #267 nazir-wayman (M4, the timestamp route: "taking the
train presents opportunities he would otherwise miss completely if he were to
drive"). Gallery date 2004 · 07 · 17. Gallery note: "The train window crops the
passing street; nothing is ever fully seen. Drag to slow the train, never to
stop it."

## Driver

A sideways-scrolling vignette spawner inside a window-crop mask with a
glass-reflection overlay; speed is locked to the train band and drag only
brakes within that band, never to zero.

## Mechanism

Twelve distinct procedural street vignettes (park, corner, parade edge,
storefronts, bus stop, lampposts, hydrant, scaffolding, crosswalk, newsstand,
mural wall, fence lot) form one route: a seeded shuffle of the twelve types,
each a pure function of (seed, vignette index), drawn as overexposed B&W
silhouettes against near-white sky and pale street bands, with a sidewalk band
and curb line grounding the lower half and world-locked pavement seams. The
route is 10,805 px long at 720 px window width (72.5 s per round at free
speed). The train window is the frame: a heavy dark border with a quiet sash
line, full-bleed on phones, a centered square on a near-black ground on
desktop. The glass overlay adds three soft diagonal light streaks, a faint
double image of the opposite window bleeding off the right edge, static film
grain, and an edge falloff. Interaction is drag-only: horizontal drag distance
sets a brake target (full brake at 0.35 window-widths of drag), the brake
eases toward it, and the clock rate scales between free speed and minimum
speed, so the train slows but never stops. No tap, no reseed, no reload, no
audio.

## Interaction

Drag to slow the train. Drag distance sets the brake; releasing eases back to
train speed. The train never stops and never reaches car speed.

## Acceptance criteria - measured (node harness /tmp/qa918.js, via window.__qa)

1. **Scroll speed stays inside the train band at all times, including drag.**
   Speed is window-widths per second: free 0.220, minimum 0.080 (variant 2).
   Measured px/s: at 720x720 (window 677 px) free 148.9, half-brake 101.5,
   maximum brake 54.2; at 1280x900 free 186.1, maximum brake 67.7; at
   390x844 free 85.8, maximum brake 31.2. Brake input is clamped to [0, 1],
   so out-of-range input still yields the same band endpoints. Minimum speed
   31.2 px/s at the smallest size, strictly above zero. PASS.
2. **Every vignette is cropped by the window edges.** Each vignette width is
   1.15 to 1.50 window-widths by construction (minimum measured width factor
   1.184; narrowest vignette 801.7 px against a 677 px window), so no
   vignette can ever fit fully inside the window at any sampled time. PASS.
3. **The route does not repeat within a round.** One round is the 12-vignette
   sequence: storefronts, parade, mural, crosswalk, scaffold, hydrant, park,
   lampposts, busstop, fence, newsstand, corner. All 12 types distinct, no
   repeats. Frame hashes at t=0 and t=round (72.5 s) are identical, and t=0
   differs from t=round/2, confirming one full pass before the route cycles.
   PASS.
4. **Frame one is fully composed at a fixed phase, deterministic across
   loads.** Frame one is the seam between vignette 0 (storefronts) and
   vignette 1 (parade) at 55% of the window width, computed from the route
   layout, so it is the same fraction at every size. Two independent
   720x720 renders of frame one: md5 405e973c3ad483df20d19f41842013da both
   times; same with ?seed=918; ?seed=42 gives a different frame
   (e98dc3b78c5cce6deb59d23ba3243016). PASS.

## Variants compared (720x720 renders, inspected)

- **V1** (band 0.160/0.055, frame 0.020u, glass 0.10, grain 1800): first
  working version. Frame one caught the scaffolding vignette alone, a bare
  grid over a large empty street band; the sash line read as a stray rule
  through empty space; the glass double image read as a floating pale slab.
  Rejected as a static composition.
- **V2** (band 0.220/0.080, frame 0.028u, glass 0.18, grain 2600): heavier
  frame reads as a train window; stronger glass streaks. After the fixes
  below, frame one is storefronts tailing out left with the parade banner
  and crowd entering right, sidewalk band grounding the street. KEPT.
- **V3** (band 0.120/0.040, frame 0.014u, glass 0.06, grain 1200): thin
  frame and faint glass made the window read as a plain border; the slower
  band felt like walking, not a train. Rejected.

Fixes made after the V1 inspection and re-gated: frame one pinned to the
storefronts/parade seam; a sidewalk band and curb line plus world-locked
pavement seams added so the street half is never empty; scaffolding poles
extended to the sidewalk with a sawhorse barrier; the glass double image
moved to bleed off the right edge; the sash line softened to 0.45 alpha; the
parade crowd lowered so no head is cut at the neck by the sash line.

## Fixed first-frame phase

t = 0, scroll offset = first vignette width minus 0.55 window-widths, so the
storefronts/parade seam sits at 55% of the window. Drawn synchronously at
boot, never from a wall clock. The live loop advances a clock at the train
band (brake scales the clock rate); draw(t) is a pure function of that clock.

## ?seed= meaning

`?seed=N` re-seeds the route shuffle, vignette widths, vignette interiors,
pavement seams, and grain. Default seed 918. The route order, the 12-type
catalog, the train band, and the frame-one seam fraction are unchanged by
seed. The caption plate, title, and date are fixed.

## Deviation note

None from the prompt's method. The prompt's photographic street scenes are
realized as generated B&W silhouette vignettes, not literal photography and
not depicted scenes, per the creative-direction reset. No photographic assets
exist in the piece; every pixel is computed. The "double image" in the glass
is a soft reflected rectangle, not a second rendered scene.

## Warts

- The parade crowd reads as three near-identical lollipop figures (big round
  heads, plain bodies). It is a stylization, and the figures are small in the
  frame, but the repetition is visible on the desktop render.
- The storefront windows are two large blank white rectangles; overexposure
  is the intent, but at desktop size they read slightly empty.
- The sash line crosses figures' bodies as they pass (by design, it is in
  front of the world), which can briefly read as a figure being cut in two
  at small sizes.

## Files

- `index.html` - single self-contained piece, canvas 2D, no external assets,
  no audio.
- `thumb.png` - 720x720 render of frame one, 84,062 bytes, md5
  405e973c3ad483df20d19f41842013da (identical to qa-thumb.png).
- `qa-desktop.png` - 1280x900 render, inspected: square window centered on
  dark ground, caption legible, seam composition holds, crowd heads clear
  of the sash line. PASS.
- `qa-mobile.png` - 390x844 render, inspected: full-bleed window, caption
  legible at phone width, crop is aggressive on the left storefront but the
  parade banner and crowd carry the frame. PASS.
- `qa-thumb.png` - 720x720 render, inspected: same as poster. PASS.
