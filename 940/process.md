# No.940 - Night Calls

Prompt RN6 / PP1324, study #270 rebecca-norris-webb (M7, night driving as
doctrine: the windshield is the viewfinder, the road keeps the frame from
settling, and the sycamore quartet punctuates the sequence as the metaphor
for the father). A country road at night, seen through a rain-specked
windshield. The headlights are the only light. Drag to steer the wheel;
the road keeps the frame from settling. Gallery date 2004 · 08 · 08.
Gallery note: "Drag to steer: the headlights are the only light, and
every fifth passing group is the sycamore quartet."

## Brief

Subject: a country road at night, first person through a rain-specked
windshield, headlight cone the only light, verticals passing the window
on a slow irregular rhythm.

Visual principle: black as the ground and the headlight cone as the only
light source (M7, the car as the only studio); pale sycamore bark is the
one thing allowed to catch the light, so the quartet reads as four pale
trunks against the dark; rain on the glass is the membrane (M1), the pane
that keeps both sides.

Computational mechanism: an infinite road in perspective (vanishing point
at 0.42 stage height, dashes 3 m long and 12 m apart at 11 m/s), a seeded
stream of roadside verticals on an irregular 2.2 to 4.6 s rhythm, every
fifth group a sycamore quartet (four sycamores staggered 0.32 s apart on
the same side), and a steering model where drag shifts the car's lateral
position up to 2.5 m and the vanishing point up to 0.06 stage widths,
which changes which verticals pass near the cone and how lit they are,
while the rain smears with steering velocity.

Artistic opportunity: the quartet is the work's elegy in miniature, the
same device as the book's four vertical sycamore photographs, so the
night drive has a recurring figure worth steering toward, and the
headlight cone makes steering a way of looking, not a way of driving.

Driver: a slow night drive through a rain-specked windshield where the
headlights are the only light, drag steers the car toward or away from
the passing verticals, and every fifth group is the sycamore quartet.

## Interaction

Drag to steer left/right (pointer down, move, up, cancel on the canvas).
A 200 px drag sets steer target 0.656. Steering shifts the vanishing
point (0.50 to 0.56 at full right), moves the car's lateral position up
to 2.5 m, and smears the rain with steering velocity. Steering never
changes speed: the nearest dash is identical with steer 0 and steer 1
at the same time, and the car never stops. No click, key, audio, or
microphone handlers; no reseed, no reload. The hint line reads
"Drag to steer". Default seed 940; ?seed=N selects a variation,
?t=S sets the starting phase, ?variant=1..3 selects a build variant,
?poster=1 suppresses the caption plate, ?steer=V sets starting steer
for QA and deep links.

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): cone 0.38, speed 11 m/s, quartet every 5th group, 90
  rain drops. Balanced: the dark stays dominant, the first sycamore
  reads as a pale trunk at the right edge without crowding the frame,
  quartets recur every 17 to 19 s. PNG 109,078 bytes with caption.
- V2: cone 0.46, speed 14 m/s, quartet every 4th group, 60 rain drops.
  The wider cone floods the road and the faster speed feels hurried
  against "constant slow forward motion"; quartets every 12 to 16 s
  make the motif routine instead of a punctuation. PNG 109,877 bytes.
  Rejected.
- V3: cone 0.30, speed 8 m/s, quartet every 6th group, 130 rain drops.
  The narrow cone leaves the verticals too dark to catch the light,
  8 m/s drags, and the denser rain reads as static in the sky.
  PNG 109,766 bytes. Rejected.

Refine rounds after the variant pick: (1) the first render's trunks
were hairlines, a units bug (stage fractions passed where pixels were
expected), so all trunk, pole, mailbox, and canopy widths and heights
now scale by ST.w and ST.h; (2) the first sycamore arrived too close
(tArr 1.2, a 0.75-stage monument) and now arrives at tArr 2.4, a
0.38-stage trunk; (3) the sycamore branches floated above the trunk,
so their origin moved from 0.10 to 0.18 of trunk height, the trunk
top edge, and the branches shortened to 0.04 to 0.10 of trunk height;
(4) the bark patches read as dark windows, so they shrank to 0.3 to
0.6 of trunk width, 0.008 of trunk height, alpha 0.15 to 0.40; (5) the
rain read as stars, so the flecks dimmed to alpha 0.16, shrank, and
eight large lens drops with dark centres and bright rims were added;
(6) the horizon glow was a brown sunset band and is now a faint cool
haze at alpha 0.05.

## Acceptance criteria - measured (node harness /tmp/qa940.js, via window.__piece)

1. **Forward motion is constant and slow.** Speed 11 m/s; nearest
   dash 12 m at t=0, 6.5 m at t=0.5, 1 m at t=1.0 (next dash 13 m),
   an 11 m advance per second. Dashes 3 m long, 12 m apart. PASS.
2. **Steering steers, never brakes or stops.** The group-1 sycamore
   at t=2.0 (4.4 m ahead): steer 0 gives screen x 0.872 and lit 0.40;
   steer +1 (toward it) gives screen x 0.641 and lit 0.87; steer -1
   gives screen x 1.103 (off frame) and lit 0. Vanishing point moves
   0.50 to 0.56 at full right. Nearest dash identical at steer 0 and
   steer 1. A 200 px drag sets steer target 0.656. PASS.
3. **Quartet recurs recognizably, every Nth pass.** Quartet every
   5th group; first quartet groups arrive at 16.63, 35.61, 52.27,
   70.56, 89.38, 106.67 s, gaps 16.65 to 18.98 s, an irregular
   rhythm. Four sycamore members per quartet, staggered 0.32 s,
   same side. PASS.
4. **Rain smears with steering.** rainSmear(vel) = 1 + 6 * |vel|:
   1 at rest, 4 at vel 0.5, 7 at vel 1 or -1, and the streak tilt
   follows the sign of the velocity. PASS.
5. **Frame one is deterministic.** Two renders of the default frame
   at 720x720 are byte-identical, md5
   057a4208de579a5203533e6a2108cc33. A different seed changes the
   frame: seed 941 gives md5 c8a02045ac292cdf68fd0aed7f9afd3d.
   PASS.
6. **Interaction is drag only.** Listeners registered:
   canvas:pointerdown, pointermove, pointerup, pointercancel,
   vv:resize, win:resize. No click, mouse, key, or audio listeners.
   PASS.
7. **Caption legible at desktop and phone widths.** "No.940 · Night
   Calls", "2004 · 08 · 08", and "Drag to steer" on a dark plate at
   14 px / 10 px on 720x720, clear of the road and the sycamore in
   renders at 1280x900, 720x720, and 390x844. No em dashes anywhere
   in the files (grep count 0). PASS.
8. **Phone layout holds the composition.** At 390x844, isPhone true,
   the stage is full-bleed 390x844, the road triangle, the horizon,
   and the passing sycamore all stay inside the frame, the caption
   sits top centre. PASS.
9. **Poster is the actual piece, under target, with no text.**
   Poster is the quartet frame at t=14.63 (quartet member 25.5 m
   ahead, lit 0.54, screen x 0.76), rendered with ?poster=1
   (caption suppressed), 720x720, 106,738 bytes, under the 150 KB
   target, decodes cleanly as RGBA, md5
   3b5937f4d820c5d1eea0a11faf4a7fef. PASS.

## Warts

- At full steer toward a close vertical, the trunk fills the frame
  like a pale wall (t=2.0, steer 1: the sycamore is 4.4 m away and
  lit 0.87); it is the correct payoff for steering into a pass, but
  as a still it reads as a flat beige slab, not a tree.
- The sycamore crowns are five short straight lines fanning from the
  trunk top; at thumbnail size they read as a bare crown, but at
  full size they are visibly a fan, not branches.
- The small rain flecks still sparkle in the sky region at 720 and
  can read as stars for a beat before the lens drops register as
  water on glass.
- On a wide desktop the stage is a centered square with black ground
  margins left and right; the margins read as night, which suits
  the piece, but the composition does not use the full width.
- Unlit verticals on the far side are near-black silhouettes with
  only a faint rim; a mailbox passing unlit is nearly invisible
  until it catches the cone.

## Gallery note

Drag to steer: the headlights are the only light, and every fifth
passing group is the sycamore quartet.

## Caption

No.940 · Night Calls
2004 · 08 · 08 · Drag to steer
