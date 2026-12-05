# No.945 - The Souk Wait

Prompt HG3 / PP1329, study #271 harry-gruyaert (M3, the wait
doctrine). Gallery date 2004 · 08 · 13. Gallery note:
"Watch only: the place is composed in ten seconds; the waiting
does the rest."

## Brief

Subject: a Morocco market wall held as a fixed frame, ochre
plaster, a dark arched doorway, a barred window, an indigo
cloth, a parked red truck, a seated veiled figure in indigo,
under a storm sky. The place is composed fully in the first
ten seconds and never changes. Then, on their own schedule,
three waits arrive: a shaft of light crosses the wall, a
figure crosses the ground, and the seated woman stands and
turns to face the wall, revealing the baby no one knew was
there. When all three waits align, the frame holds complete
for about thirty seconds, then slowly resets to the place and
the events re-queue in a different order.

Visual principle: the place is the composition (M3). Four
colour blocks carry the picture, ochre wall, storm
blue-grey sky, indigo robe, red truck, and nothing in the
frame moves except light and small life. The seated figure
is a faceless indigo mound, no protagonist, no face. The
reveal is the waiting composing the picture: the baby is
not placed, it is uncovered when the woman turns.

Computational mechanism: a scene graph of the place plus a
queue of three events with randomized long delays. Each
cycle is generated from the seed and the cycle number: the
three events are shuffled, then spaced by gaps of 60 to 240
seconds. Event state is a pure function of elapsed seconds,
so the whole cycle is deterministic per seed. An internal
completeness meter counts fired events and is never shown.
When all three have fired, the completed frame holds for 30
seconds, then a 12 second crossfade resets to the place and
the next cycle re-queues in a new order.

Artistic opportunity: the study's anecdote is a photograph
that could not be composed, only waited for. The piece gets
to be that wait: a finished picture at frame one that stays
finished while nothing happens, and then, minutes later,
completes itself in a way the viewer did not expect, and
lets the completion go.

Driver: a fixed market place holds its four colour blocks
while three waited-for events arrive minutes apart, and the
stand-and-turn reveal completes a picture the waiting
composed, not the maker.

## Acceptance criteria

- The place is composed by t = 10: the settle haze is 0.10
  at t = 0, 0.05 at t = 5, and exactly 0 at t = 10 and after,
  measured by the harness. The t = 0 and t = 12 renders show
  the same composed place.
- Event gaps are 60 to 240 seconds, measured for cycles 0
  and 1. Cycle 0 order cross, light, turn: cross 69.7-83.7,
  light 299.9-324.9, turn 564.6-574.6; gaps 69.68, 216.25,
  239.67 seconds. Cycle 1 order light, cross, turn: light
  156.2-181.2, cross 357.9-371.9, turn 583.2-593.2; gaps
  156.17, 176.78, 211.21 seconds. The order differs between
  cycles.
- Hold is exactly 30 seconds: the harness samples the hold
  phase from t = 575 to t = 605, with light, turn, and baby
  all at 1 throughout.
- Reset is exactly 12 seconds: at 6 seconds into the reset
  light, turn, and baby are all 0.500, and at the start of
  cycle 1 all three are 0.
- The baby is never visible before the turn event, is fully
  visible during the hold, and fades with the reset. The
  crosser is visible during the cross event and gone 2
  seconds after it ends. Verified by the harness, 34 checks,
  all passing.
- Determinism: three 720x720 renders of the default seed at
  t = 12 in poster mode produce identical files, md5
  a400389bbb887ce800160ff1c01afdce.
- First frame is synchronous and fixed: draw(T0) runs at boot
  with T0 = 0; no Date.now is used for drawn state. Event
  state is a pure function of elapsed seconds.
- Poster: thumb.png is 720x720 PNG, 74,652 bytes, under the
  150 KB target; it shows the composed place at t = 12 with
  no caption plate and no UI chrome, and it decodes back
  cleanly (read and inspected).
- Caption legible at all sizes: rendered and inspected at
  1280x900, 390x844, and 720x720; the plate reads
  "No.945 · The Souk Wait" / "2004 · 08 · 13 · Watch only"
  at every size, adjacent to the artwork.
- Event frames verified visually: the mid-cross render at
  t = 76.7 shows the small figure with the red scarf
  crossing the ground; the hold render at t = 590 shows the
  woman standing as a tall indigo column facing the wall,
  the cream bundle on the step beside her, and the warm
  light shaft across the wall.

## Interaction

Watch only, and deliberately so. No pointer, touch, click,
or key handlers exist; the only listeners are resize on
visualViewport and window. No buttons, no progress, no
countdown, no skip, no reward for impatience. No audio, no
microphone APIs, no reseed, no reload. The hint line reads
"Watch only". Default seed is 945 (?seed=N selects a
variation; ?poster=1 suppresses the caption plate for the
poster; ?t=S sets the starting phase for QA and deep links
only).

## Variant comparison

Three variants rendered at 720x720 at t = 12 in poster mode
and compared visually.

- V1 (shipped): doorway left, truck right, woman left of
  centre, indigo cloth right, storm break at the right. The
  balanced souk wall: the door, the figure, and the truck
  make three beats across the frame, and the cloth answers
  the robe in indigo.
- V2: mirrored, doorway right, truck left, woman right of
  centre, cloth left, break at the left. The mirror holds,
  but the truck crowds the left edge and the figure sits
  too close to the doorway, so the three beats blur into
  two. Rejected.
- V3: sparse, no cloth, smaller truck, woman near centre,
  break at the right. The place survives, but the wall
  goes slack without the cloth, and the smaller truck loses
  the red block that anchors the right side. Rejected.

Refine rounds after the variant pick: (1) the first V1
render had flat saucer clouds and a woman who read as a
blue cone with a detached ball head, so the clouds became
merged multi-blob clusters, the head was lowered to overlap
the shoulders, the robe widened into a seated mound with a
knee bump, and the wall patches became soft blobs; (2) the
first phone render stretched the whole place vertically, so
door, window, cloth, truck, woman, and crosser are now
sized from the stage width, and on phones the place is laid
out on a centred square with sky and ground extending above
and below, plus extension clouds and stones so those fields
do not go flat; (3) a pale vertical streak on the wall was
traced to the weather stain and the stain was removed, and
the ground patches were softened.

## Warts

- The seated woman is still a stylised mound: at poster
  size she reads as a veiled figure, but the head is small
  and the knee bump is subtle, so at a glance she can read
  as a blue tent before she reads as a person.
- The standing woman in the hold frame is a narrow indigo
  column, slightly totem-like; widening her further would
  break the seated mound, so the thinness is accepted.
- The baby bundle reads as a small cream oval with a dark
  cap; at thumbnail size it is a bundle, but it is close
  to reading as a hat left on the step.
- The clouds still carry a faint disc outline at the top
  edge where clusters are cut by the frame; the merged
  blobs only partly break the ellipse.
- On tall phones the ground extension below the square is
  long and mostly empty dust, and the sky extension above
  is a dark storm band; the extension clouds and stones
  only partly fill them.
- The full cycle is about 617 seconds, so a visitor who
  arrives at t = 0 waits over nine minutes for the
  completion; that is the doctrine, but it means most
  visits will see only the place and perhaps one event.

## Caption text

Title: "No.945 · The Souk Wait"
Sub: "2004 · 08 · 13 · Watch only"
