# No.931 - Frame Within Frame

Prompt AW5 / PP1315, study #269 alex-webb (M5, frame within frame; the world
is cropped by architecture before the camera crops it; each nested frame has
its own exposure and its own event). Gallery date 2004 · 07 · 30. Gallery note:
"Tap to step one level deeper into the nested frame; the nesting never bottoms
out."

## Driver

A recursive frame tree where each node is a full scene with its own light and
event, and a tap pushes the camera one level deeper into the nested frame,
which becomes the world and spawns its own nests, with no cap on depth.

## Brief

Subject: Alex Webb's nested crops. A car window holds two men at dusk with a
market glowing behind it. A ferry window divides a warm-lit couple from a man
in shadow with the sea between. A shoe-shine mirror reflects its own dusk. A
painted Madonna in a rolling shutter is a framed image inside the frame while
real pedestrians cross in front of her.

Visual principle: borders inside borders. Each level is a complete picture
with its own light (dusk blue street, warm car interior, amber ferry, magenta
mirror, orange shutter), and the frame that holds the next level is an object
in the current world: a parked car, a window band, a mirror on a stand, a
shutter panel, a doorway. People stand in front of the frames, never behind
them, so every plane stays legible.

Computational mechanism: a recursive frame tree. drawLevel(depth, rect)
paints one level's scene, its frame furniture, and its foreground people, then
recurses into the nested rect. The nested rect is the stage scaled by the
level's own k around the level's center. A tap runs a 1.4 s eased push: the
view scales about the nested center while recentering on the stage, and at
trans = 1 the nested rect maps exactly onto the stage, so the commit frame
matches the fresh draw at the next depth. Depth is an integer with no cap.

Artistic opportunity: the piece is the act of choosing among crops. The
outermost frame is just the chooser, and every tap discards the world you
were in for the world inside it, with no way back except forward.

## Acceptance criteria, measured

- Nesting depth unbounded: 8 consecutive taps in the QA harness reached
  depth 8, one level per tap, no cap, state reported depth 8.
- Each level has its own light and event: levels 0 to 4 rendered at 720x720
  and inspected. Street: dusk blue sky, lit windows, flickering market glow,
  3 pedestrians crossing. Car: warm interior, two men, market glow flicker.
  Ferry: warm couple left, man in shadow right, sea shimmer streaks. Mirror:
  magenta reflected street, drifting sheen. Shutter: orange slats, painted
  Madonna, 2 pedestrians crossing in front. Renders at t = 6 and t = 12
  differ (md5 38e41194 vs c83fac18), so the events move.
- Transition is a slow push, not a cut: 1.4 s eased zoom. Mid-transition
  render at trans = 0.5 shows an intermediate scale with the "Stepping
  deeper..." plate. Seam measured: trans = 1 vs fresh depth 1, poster mode,
  6,654 of 518,400 pixels differ by more than 8 levels (1.3 percent), 923 by
  more than 60; the rest is 1 px edge rasterization plus a 30 px central
  glow resolving into the next scene.
- First frame deterministic: same seed rendered twice at 720x720 gives
  identical md5 (efed08e3...), twice.
- Caption legible at 1280x900, 390x844, and 720x720, inspected visually at
  all three sizes. Title, date, and "Level N · tap to step deeper" all
  present. No em dashes in any visible copy.
- Poster: 720x720, 111,693 bytes (under the 150 KB target), rendered from
  the actual piece at seed 931, t = 6, decoded and read back. Caption
  suppressed in poster mode per the gallery media contract (no text in
  thumbnails); the poster is the artwork only.
- Interaction: tap steps one level deeper, no way back except forward, no
  reseed, no reload, no audio. Reduced motion: tap steps instantly and the
  phase does not advance.

## Interaction

Tap to step one level deeper into the nested frame. The nesting never bottoms
out.

## Variant comparison

Three variants rendered at 720x720, t = 6, and compared visually.

- V1 (shipped): frame factor 1.12, push 1.4 s, border 0.035. The bigger
  frames make the inner worlds legible (the two men, the mirror, the Madonna
  all read at Level 1) while the street still reads around the car. Poster
  111,693 bytes.
- V2: frame factor 0.88, push 1.0 s, border 0.050. More of each world
  visible, but the car reads small and lost in the street, and the inner
  content is too tiny to read. Rejected.
- V3: frame factor 1.00, push 1.8 s, border 0.025. Same composition as V1
  at smaller scale, but the 1.8 s push feels slow. Rejected.

Refine rounds after the variant pick: (1) the first build filled each
level's whole surround with its frame furniture, so every level's own scene
was swallowed; rebuilt furniture as bounded objects (a car in the street, a
window band, a mirror on a stand) with a foreground pass so people stand in
front of the frames. (2) Per-level frame scales replaced the single global
scale: the street frame is small (0.44, a car window is a modest window),
the shutter frame largest (0.58). (3) The two men merged with the seat and
dashboard; added a warm pool behind them, lighter cloth, and moved the
dashboard to 0.94. (4) The tap commit jumped because the nested frame
centers are offset from the stage center; the push now recenters while it
zooms, and the drawn recursion depth went from 3 to 5 so the center glow
is about 20 px and the commit reads as a shimmer, not a pop. (5) The
Madonna was hidden behind the doorway frame; she moved left and the
doorway right, painted figure left, real doorway right.

## Warts

- At commit, 1.3 percent of pixels shift by more than 8 levels: 1 px edge
  rasterization on the frame borders and shutter slats, plus a 30 px central
  glow resolving into the next scene. Visible only if you freeze the exact
  commit frame; in motion it reads as a shimmer.
- At t = 0 the street pedestrians stand at the extreme left and right
  edges, half out of frame. They walk in by t = 6. The poster uses t = 6.
- The car is large and very dark on desktop; it reads as a car (wheels,
  headlight, roofline) but it dominates the street. That is the prompt's
  Level 1: the car window is the picture.
- The man in shadow on the ferry level is nearly a black shape by design;
  only his warm rim light separates him from the wall.
- The innermost picture is a warm glow, a hint of a deeper world, not a
  sixth scene. The nesting is unbounded logically, not visually.
