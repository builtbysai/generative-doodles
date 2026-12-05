# No.928, Short of Chaos (AW2, PP1312, study #269 alex-webb)

## Brief

Subject: a tropical street corner in the manner of Alex Webb, a frame that gets
richer with every push and stops exactly one short of chaos.

Visual principle: layered composition in five or six planes (M1), each element
in its own readable slot, color blocks as structure (M3), a hard shadow
bisecting the frame with the subject inside it (M4). The palette is saturated
tropical and never changes, only the density does.

Computational mechanism: a pool of 13 addable elements, each with a fixed slot
and a legibility weight; drag distance accumulates and each 56 px step adds
exactly one element in a seeded order; a cumulative score is checked against
a hard legibility floor of 0.80, and any addition that would cross the floor
is refused with a visible flash; release fades the elements out in reverse
order and the frame settles back to its open state.

Artistic opportunity: the tension at the threshold. The frame asks its
question louder with each added element, and the refusal is the picture
answering back: it will not spill over.

Driver: a tropical street corner fills plane by plane as the visitor drags,
and a hard legibility floor refuses the next element before the frame can tip
into chaos, so the picture always stops exactly one short.

## Acceptance criteria (measured)

1. Open state: 0 added elements, base scene only (sky, sun, wall, shadow,
   window, street). Verified in the 1280x900, 390x844, and 720x720 renders.
2. Pool: 13 addable elements. Pairwise slot overlap measured 0.00, limit
   0.05, so no two elements ever overlap another element's event.
3. Legibility floor: capacity 0.80. With seed 928 the addition order is
   taxi, cyclist, poster, palm, vendor, sign, shutter, passerby1, birds,
   laundry, passerby2, reflection, dog. 10 elements add cleanly, score
   0.80, and the 11th (passerby2, weight 0.09, would reach 0.89) is refused.
   The refusal draws a red meter outline and ghosts the refused slot.
4. One element per gesture step: a single 300 px pointermove adds exactly 1
   element; a 60 px step per pointermove adds exactly 1 element; drag counts
   measured 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, then refusal.
5. Release settles: after pointerup, count returns to 0 within 0.98 s
   (reverse-order fade, 0.07 s stagger, 0.35 s each), inside the 1.2 s limit.
6. Determinism: two fresh renders of the open state at 720x720 with seed 928
   are byte-identical (md5 cdfdd82c26b924b4acf95dbfc7d26dec, both runs, and
   the house renderer agrees). Note: the v1 process note recorded
   0f16ab83b8a2949ba6186dd914f6cdf2 for the v1 open state, but that hash does
   not reproduce from the staged v1 build; the same harness measures
   0c3624b3cd832505c533520a856146f7 for v1 (two runs identical) and
   reproduces the staged v1 poster byte-identically, so the v1 hash was a
   stale recording, not a determinism failure.
7. Poster: 720x720, 48,899 bytes, under the 150 KB target, decodes cleanly.
   Frame is the 10-element state, the densest legal frame, meter full red.
   Re-rendered from the refined build; the wall texture is part of that
   frame.

## Variants tried

V1 (shipped): sparse open state, base is sky, sun, wall, shadow, window,
street. The empty corner holds the question until the visitor pushes.

V2 (rejected): open state adds an empty red sign-board frame on the wall.
It pre-answers the sign, the first addition then reads as filling a hole
rather than adding a voice. Cut.

Density sweep: rendered 0, 4, 6, 8, and 10 elements at 720x720. 6 is pleasant
but thin, 8 is strong, 10 is the poster: every plane occupied, each element
still legible, meter full. The refusal frame (10 plus ghost slot) was not
used for the poster because the dashed outline is feedback chrome, not art.

Horizon moved 0.62 to 0.70 after the first renders: the street band was 38%
of the frame and the open state read as a dark void. At 0.70 the street is
25% and the wall carries the composition.

Cyclist reworked after the first renders: ink linework vanished against the
dark street, so the wheels, frame, and rider head are cream now. The shutter
arch was narrowed (radius 0.20w to 0.14w) after it read as a hooded blob.

## Refine round (gate, one round)

Gate verdict on v1: frame one is a flat untextured orange wall dominating
desktop and phone, one window, no siding or base corner content.

What changed, all inside drawBase, all permanent base scene, none of it in
the addable pool:

1. Siding courses on the wall: 15 horizontal boards from y 0.14 to 0.665,
   each course a darker bottom edge plus an alternating faint band, with one
   staggered vertical butt joint per course. Drawn right after the wall
   fill, before the hard shadow, so the shadow falls over them consistently.
2. Second window, left wall (x 0.09-0.17, y 0.325-0.43): closed teal
   shutters in a cream frame, dark mullion cross and slats. It sits in the
   gap between the sign slot above (ends y 0.31) and the laundry slot below
   (starts y 0.44), so no pool element ever covers it.
3. Doorway, right wall (x 0.85-0.97, y 0.51-0.70): teal door in a cream
   frame, sunlit four-pane transom, recessed panels, cream knob. It starts
   below the shutter slot (ends y 0.50), so the shutter reads as the
   shopfront above the door.
4. Potted plant, bottom-left corner (x 0.03-0.13, y 0.62-0.745):
   terracotta pot with an orange rim and five green fronds, standing on the
   sidewalk in full sunlight left of the shadow. It grounds the open state's
   foreground corner.

What did NOT change: the mechanism (13-element pool, 56 px drag step,
0.80 legibility floor, refusal behavior, reverse-order settle on release),
the poster concept (10-element state, meter full red), or any acceptance
number. The poster was re-rendered from the refined build at the same
10-element state: 720x720, 48,899 bytes (was 42,714), md5
5af76b145b23c33464291a8a65b07767.

Re-measured acceptance values after the fix (QA harness /tmp/qa928-measure.js
plus the house renderer, seed 928): open state 0 elements; pool 13;
pairwise slot overlap 0.00 (limit 0.05); addition order unchanged
(taxi, cyclist, poster, palm, vendor, sign, shutter, passerby1, birds,
laundry, then passerby2 refused at 0.89 over the 0.80 floor, score 0.80 at
10); single 300 px move adds exactly 1; 60 px steps add 1, 2, 3, 4, 5;
drag counts 1 through 10, then refusal of passerby2; release settles to 0
at t 0.9801 (9 x 0.07 stagger + 0.35 fade; the 0.98 s figure in criterion 5
is the same value to float precision), inside the 1.2 s limit; determinism
md5 cdfdd82c26b924b4acf95dbfc7d26dec, two runs identical. Open state
re-rendered and inspected at 1280x900, 390x844, and 720x720; the 6-element
and refusal frames were also re-rendered and inspected.

## Warts

- The palm fronds at the top-right corner still read as green strokes more
  than as a palm; they are a corner annotation, not a tree. Acceptable at
  poster scale, the weakest drawn element.
- Passerby figures are flat geometric walkers, legs in dark ink on the dark
  street, so the lower legs nearly disappear. The bright torso carries each
  figure, but the feet do not ground them.
- The dog, reflection, and passerby2 sit behind the refusal in seed order,
  so a visitor on the default seed never sees them in one drag. They appear
  under other seeds. The pool is 13, the legal frame is 10, so 3 elements
  are always held back by design.
- The open state was deliberately sparse and the street is a large dark field;
  on a tall phone the first screen is mostly wall and street until the
  visitor drags. The refine round addressed the wall (siding, second window,
  door, planter); the dark street field remains by design, and the question
  is still held until the visitor pushes.
- The taxi's front edge overlaps the planter pot's lower-left corner when
  the taxi is added: the taxi reads as passing in front of the pot, and its
  headlight dot lands on the pot rim. Plausible depth, slightly busy at the
  curb.
- The cyclist rides in front of the new door: the rider's cream head lands
  on the door panel and the bike frame crosses the door's lower left. It
  reads as a rider passing a doorway, but the door's left half is the
  busiest patch of the dense frame.
- The planter fronds are green strokes more than foliage, the same family
  as the palm wart. The pot grounds them, so they read as a potted plant,
  but the fronds alone would not.

## Interaction

Drag to add one element at a time; the frame refuses the one that would tip
it into chaos. Release to settle back to the open state. Watch-only between
pushes. No click-to-reload, no audio.

Gallery note: "Drag to add one element at a time; the frame refuses the one
that would tip it into chaos. Release to settle back."

Caption: "No.928, Short of Chaos", "2004 · 07 · 27",
"Drag to add, release to settle". The caption is kept in the poster; it sits
over the sky band and does not harm the composition.
