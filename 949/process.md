# No.949 - Thirty Years of Morocco

Prompt HG7 / PP1333, study #271 harry-gruyaert (M7, magnetism over
concept: "It's a kind of magic, things attract me and I attract
things too... it goes both ways, like a magnetism." "I never liked
the concept of a photographic project. I prefer to let myself be
physically attracted by things." "Places attract me. I don't have a
concept." Morocco: thirty years of return, from the 1969 first trip
to the 1989 Ouarzazate frame and the 1993 Alexandria cousins. The
books are found in the archive, not proposed in advance).
Gallery date 2004 · 08 · 17. Gallery note: "Watch only: the color
pulls, the masses orbit, and sometimes they collide into a picture."

## Brief

Subject: an open field of color, seasides, market walls, truck
shapes, long shadows, drifting slowly over hours, the way Gruyaert
kept returning to Morocco for thirty years without ever deciding to.

Visual principle: color blocks are the load-bearing structure and
forms condense inside them, per M1. No center, no protagonist, no
faces: several gravity wells pull at the field and the orbits are
the picture. The palette migrates between ochre/blue periods and
red/teal periods on a multi-hour cycle, so the same field is a
different photograph at different hours.

Computational mechanism: n-body-lite, three fixed invisible
attractors plus one slow-wandering attractor, each mass bound to a
home well at full strength and the others at a quarter, so the
masses spread across the wells instead of collapsing into one.
Masses carry a color role and a silhouette type (color block,
truck, market wall, figure fragment, seaside bands, long shadow).
When two free masses come within 0.35 of their combined radii they
ease 10 percent toward each other over 5 s, hold the composition
for 60 s, then release at full orbital speed. New masses arrive
from the edges on a seeded Poisson clock (mean gap 300 s, first at
856 s), up to a cap of 16, the oldest fading out to make room.
Palette mix follows a 4-hour cosine cycle, ochre/blue at mix 0,
red/teal at mix 1.

Artistic opportunity: the M7 mechanism is attraction without a
goal, so the piece has to be worth watching when nothing is
happening. Frame one must already read as a finished Gruyaert
field, the drift must stay glacial for hours, and the rare held
collision must read as a picture the piece did not know it was
making.

Driver: invisible attractors pull color-masses and figure-fragments
into slow orbits for hours, and occasionally two of them collide
into a composition that holds for a minute and then drifts apart.

## Interaction

Watch only. No pointer, touch, click, or key handlers exist; the
only listeners are resize on visualViewport and window. No audio,
no microphone APIs, no reseed, no reload. The hint line reads
"Watch only". Default seed is 949 (?seed=N selects a variation).
?t=S sets the starting phase in seconds (QA and deep links only).
?poster=1 suppresses the caption plate for the poster.

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): 3 fixed + 1 wandering attractors, 12 masses, 4 h
  palette cycle. The field fills without crowding: blue block
  center, red block top-right, sea and trucks spread, two figures
  and two walls, no center, no pile. PNG 76,308 bytes with caption.
- V2: 4 fixed + 2 wandering attractors, 16 masses, 4 h cycle. The
  denser field crowds: a figure fragment sits half-hidden behind
  the caption plate at frame one, the cream block reads as a blank
  card, and the shadow mass dominates the top-left. PNG 90,435
  bytes. Rejected.
- V3: 2 fixed + 1 wandering attractors, 9 masses, 6 h cycle. Too
  sparse for an open field: the washes show through, big gaps
  top-right and center, nine masses cannot hold the frame. PNG
  70,256 bytes. Rejected.

Refine rounds after the variant pick: (1) the phone layout was a
centered square with empty bands above and below, so the field is
now full-bleed on phones; (2) the seaside mass carried a tiny
figure that read as a keyhole at two sizes, so the figure was
removed and the mass is bands only; (3) the field collapsed into
the wells over hours (mean pair distance 0.515 to 0.255 in the
first hour, an 8-mass heap at t=7200), root cause measured as
collision releases bleeding orbital energy at 0.6x speed, so
releases now restore full orbital speed, masses have home wells
and seeded speed factors, and the field holds 0.39 to 0.42 mean
pair distance through the first hour; (4) trucks flipped upside
down over hours under continuous rotation, so rotation is now a
slow sway of plus or minus 0.12 to 0.30 radians, never a full
turn; (5) masses drifted under the caption plate and were
occluded by it, so the plate rect is now a keep-out zone in the
simulation, expanded by 0.07 field units; (6) the cream block read
as a blank card because its band was cream on cream, so its band
is now blue; (7) the shadow mass read as a huge grey bar, so it
is thinner and lighter (alpha 0.18); (8) the truck's load crate
floated above the body, so it now sits on the bed.

## Acceptance criteria - measured (node harness /tmp/qa949.js, via window.__piece)

1. **Frame one is a finished field.** 12 masses spread across the
   field at t=0, no event in progress, no mass under the caption
   plate, mean pair distance 0.526 field units, zero overlapping
   pairs. The desktop and phone renders read as a Gruyaert field:
   blue block center, red block, sea bands, two trucks, two
   figures, two walls, one long shadow. PASS.
2. **Drift is glacial and sustained.** Mean speed 0.56 to 0.88
   px/s at 720x720 over the first hour, max speed 1.51 px/s;
   mean displacement over 60 s windows 0.52 to 0.89 px/s, so a
   mass crosses about one of its own widths in two minutes. Speeds
   hold through t=3600 (0.70 px/s mean, 1.40 max). PASS.
3. **Collisions are occasional and hold 60 s.** 34 collision
   events in the first two hours, 17 in the first hour, first at
   t=125.8 s (blue block + red block). Every hold is 65.0 s (5 s
   ease + 60 s hold). During the first hold, displacement from
   t+10 to t+58 is 0.00 px at 720x720, and the pair moves 4.63 px
   in the 12 s after release; the held flag is true at t+30 and
   false at t+70. PASS.
4. **Releases and arrivals keep orbital energy.** Release velocity
   is the full circular pace at the release point plus a 0.1 echo
   of the stored motion; mean distance to the home well stays
   0.35 to 0.47 field units over two hours instead of decaying.
   First arrival at t=856.5 s, 14 arrivals in the first hour,
   mass count 12 to 16 (cap), field bounds x 0.116 to 0.888 and y
   0.096 to 0.905 over two hours. PASS.
5. **Palette migrates over hours.** Mix 0.000 at t=0, 0.500 at
   3600, 1.000 at 7200, 0.500 at 10800, 0.000 at 14400. Sand
   (216,188,140) to (198,152,112), blue (54,98,144) to
   (46,112,130), red (180,60,46) to (198,54,40). The t=7200
   render is visibly the red/teal period, deeper sand, reds
   dominant. PASS.
6. **The field does not collapse or pile.** Mean pair distance
   0.526 at t=0, 0.404 at 1800, 0.394 at 3600, 0.364 at 7200;
   overlapping non-held pairs 0, 1, 5, 2 at those times. Renders
   at t=1800, t=3600, and t=7200 read as fields with gatherings,
   not heaps, and every truck stays upright. PASS.
7. **No mass hides under the caption.** Zero mass centers inside
   the plate keep-out zone at five samples (t=0, 600, 1800, 3600,
   7200). The caption plate is clear of every mass in the
   desktop, phone, and thumb renders. PASS.
8. **Frame one is deterministic.** Two renders of the default
   frame at 720x720 are byte-identical, md5
   f3a22abfaed89e037671e152bc0ba53c. A different seed changes the
   frame: seed 950 gives md5 9f4390e174b56b5506cb3d8c3a6e8017.
   PASS.
9. **Watch only.** Listeners registered: vv:resize and win:resize
   only; no pointer, touch, click, mouse, or key listeners. No
   Date.now anywhere in the piece; the animation clock is elapsed
   time since load and frame one is drawn synchronously at the
   fixed phase T0. PASS.
10. **Caption legible at desktop and phone widths.** "No.949 ·
    Thirty Years of Morocco", "2004 · 08 · 17", and "Watch only",
    at 15 px on 720x720 and 13 px on 390x844, clear of every mass
    in renders at 1280x900, 720x720, and 390x844. The caption uses
    middle dots, per the no-em-dash rule; zero em dashes in the
    piece. PASS.
11. **Poster is the actual piece, under target, with no text.**
    Poster is the mid-hold frame of the first collision (t=161,
    blue block + red block held, red truck passing), rendered
    with ?poster=1 (caption suppressed), 720x720, 77,339 bytes,
    under the 150 KB target, decodes cleanly as RGBA. PASS.

## Warts

- The figure fragments are pictogram-like, head plus shoulders
  plus a colored band; at thumbnail size they read as person
  icons, though the diagonal cut keeps them fragments, not
  portraits.
- The field compacts over hours: mean pair distance 0.526 at t=0
  to 0.364 at t=7200, and at two hours the middle band is dense
  while the corners empty out. A visitor arriving at hour two sees
  a crowd, not the open field of frame one.
- Collisions run about 17 per hour, more often than "occasionally"
  reads at first glance; on average less than one mass is held at
  any moment, so the field still mostly drifts.
- On tall phones the top-left figure fragment is clipped by the
  frame edge, because its sway extends it past the clamp margin.
  It reads as a fragment, per M6, but it is accidental, not
  placed.
- The background washes read as faint clouds at phone width,
  especially the grey-green one at center.
- In the poster the red truck overlaps the held pair, and its
  white crate touches the red block's edge. The poster is a caught
  moment, not a composed one, which is the point, but the touch
  reads as a near-collision that did not happen.

## Caption

No.949 · Thirty Years of Morocco
2004 · 08 · 17 · Watch only
