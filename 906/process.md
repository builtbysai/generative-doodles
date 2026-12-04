# No.906 — Conversational Distance (PP1290, study #266 pj-agbay)

## Brief

**Subject.** A slow walk through vendors and storefronts on a Canal St kind of
street, everything at pocket-camera range: a food cart, a vendor's hands at
work, a storefront, a neighbor at talking distance. The small camera is the
social contract — the subject lets the pocket camera in where the big rig
would not go.

**Visual principle.** Wide, loose, unposed frames that feel walked into, not
set up. Subjects sit off-center, never posed like portraits. One named
soft black-and-white recipe (#softbw) over the whole walk: low contrast,
honest grain, no grade switch mid-walk. One warm accent per round, used
sparingly (a canopy stripe, one sign). Figures are loose tonal masses at
working distance: heads are plain ovals with no features, hands are the
sharpest thing in the frame.

**Computational mechanism.** A street-walk scene generator with a fixed
intimacy radius. Seeded vendors, carts, hands and storefronts are generated
only inside conversational distance, anchored off-center at every rest
frame of the walk; the walk drifts forward on a fixed cycle and pauses at
scenes of interest. One global #softbw grade (low contrast, honest grain)
plus at most one warm accent per round.

**Artistic opportunity.** The GRIII at conversational distance is what lets a
magazine photographer shoot like a neighbor: the small tool is the
permission, and the permission is the look. The generative version is the
intimacy radius itself — a rule that decides what may appear, and how close.

**Driver (one sentence).** A street-walk scene generator with a fixed
intimacy radius: seeded vendors, carts, hands and storefronts appear only
inside conversational distance, never centered, never telephoto, while the
walk drifts forward and pauses at scenes of interest under one global
#softbw grade plus one warm accent per round.

**Acceptance criteria (checkable).**
1. Every subject (vendor, cart, hands, customer) is generated inside the
   fixed intimacy radius: at every pause of the walk its screen offset from
   frame center is between 0.12W and 0.40W, never centered like a portrait.
2. No figure is rendered as an identifiable portrait: heads are plain ovals
   with no facial features, figures are loose and unposed.
3. One global grade: the #softbw palette is applied to every layer; the
   grade never switches mid-walk; at most one warm accent per round.
4. The walk visibly drifts forward and pauses at scenes of interest (a
   fixed cycle with drift phases and rest phases, deterministic).
5. Watch-only: no pointer interaction, no click-to-reload, no steering.
6. First frame is synchronous and deterministic at a fixed phase, never
   from a wall clock; ?seed= keeps its documented meaning.
7. Caption in-canvas: "No. 906 · Conversational Distance", "2004 · 07 · 05",
   hint "Watch the walk drift and pause." (middle dots, no em dashes.)

## Build-time gate

(a) Mechanism in one sentence: yes — the driver above.
(b) Executable rules, not viewpoint and palette: yes — the intimacy radius
    is a placement rule (off-center band at every rest frame), the walk
    cycle is a timing rule (drift/pause phases), the grade is a single
    global recipe; none of it is "draw a nice street".
(c) Interaction earned or bare reseed: watch-only per the prompt — the
    camera is a contract, steering it would turn the neighbor into a
    subject and break it. No interaction.
(d) Deserves space beside the strongest work: to be judged on the renders;
    the walk must read as a walked-into street, not a diorama.

Gate verdict: PASS on (a)-(c); (d) KEEP — see variants and QA below.

## Variants compared

Rendered at 720x720, seed 906, frame one (t=0).

- V1: cycle 26 s, density 1.0, accent amber #c98a4b. First render: big empty
  middle band between horizon and carts; foreground passers read as giant
  dark balloons (light heads, mid-frame); one distant figure floated on a
  window. Structure refined after V1: horizon 0.46H to 0.50H, walkers and
  street props added to the middle band, passers re-toned to one dark
  silhouette and edge-anchored, vendor/customer heads given caps, windows
  given mullions and shorter goods, cart ground lines staggered.
- V2: cycle 18 s, density 1.35, accent warm red #b05a3c. Denser and faster;
  the red accent is loud against the softbw grade and four vendor scenes
  crowd the frame. Rejected on density and accent.
- V3: cycle 34 s, density 0.7, accent ochre #c9a44b. Slowest walk, sparsest
  street, warmest accent. The street breathes; the ochre reads film-warm
  rather than loud. STRONGEST — shipped as the base.

Refine round on the V3 base: two vendor scenes piled onto one another at
frame one (adjacent canopies, customer overlapping a cart). Fix: all vendor
offsets share one seeded sign per round, so vendors anchored to different
rest stops stay ~0.55W apart on screen; customer gap widened to 0.06-0.09;
passers anchored at the frame edges at t=0 (shoulders entering the frame).
Also fixed a real bug found in review: cart goods were seeded from the
moving screen x and would shimmer while walking; now seeded from the
stable vendor seed. REST_T corrected from 6.5 to 9.2 (middle of the first
pause at cycle 34) after the pause check showed 6.5 is still mid-drift.

## QA notes

- 720x720 (frame one): one cart right of center with capped vendor, white
  hands on the counter, ochre canopy band and sign; customer at talking
  distance center; three walkers spaced across the middle band; passers as
  dark shoulder slivers at the bottom corners; caption legible bottom-left.
  PASS.
- 1280x900: composition holds wide; no overlap; caption legible. PASS.
- 390x844: full-bleed, cart and vendor read, caption legible. PASS.
- Motion verified numerically: within the first pause (t=9.2 vs t=10.5)
  only 1.9% of pixels differ beyond threshold (steam + 1 px sway); pause
  vs drift (t=9.2 vs t=6.5) differs 10.2%. The walk drifts and pauses.
  Rest frame at t=9.2 inspected: two carts, both vendors off-center
  (approx 0.20W and 0.70W), customer center-left. Acceptance criterion 1
  holds at the rest frame.
- ?seed=: seed 907 differs from seed 906 on 21.8% of pixels. Seed works.
- No em dashes in any visible copy (caption uses middle dots); no audio;
  no pointer handlers; no faces (plain ovals, caps, no features).
- Reduced motion: static frame at t=9.2 (middle of the first pause).

## Poster

thumb.png: the 720x720 render of the actual piece (frame one, seed 906),
43,351 bytes, decodes as 720x720 RGBA. Under the 150 KB target.

## REFINE (2026-12-04, fly refiner; gate verdict was REFINE)

All three targets met; mechanism, seed, caption, timings untouched. No
motion code changed (camX, PH, cycle 34, REST_T 9.2 all as V3).

1. Tonal floor lifted. Whole #softbw palette shifted up, same
   low-contrast character: ground #191917 to #32322e (no darker than
   ~#2e2e2e), facades #23/#26 to #3d/#43, windows #4a to #76, sidewalk
   #1e to #3f, cart #2c to #4e, mid masses #55 to #75, light masses #8f
   to #ac. Passers stay the darkest mass in the frame (#24 to #26).
   Page ground and near-ground band lifted to match; vignette eased
   0.16 to 0.10. Mean frame luminance (Rec. 709, 720x720): 39.9 before,
   70.5 after (median 31.8 to 62.6, p5 23.9 to 47.7). The Wall tile now
   reads as a street, not a black square.
2. Walkers grounded. New drawShadow helper: a soft flat ellipse
   (black, alpha 0.24) on the ground plane under every walker, cart,
   customer, lone cart, crate stack and A-frame sign. Sidewalk plane
   made visible: a light horizon rule (HI, alpha 0.5) along the facade
   base, slab seams strengthened (alpha 0.12 to 0.25), plus a horizontal
   seam at 0.68H marking the plane's depth.
3. Frame one strengthened (second option: more weight on the scene in
   frame, not pulling the second vendor in). The stop-0 vendor is now
   featured: cart 1.35x wider, vendor figure 190 to 215, 7 counter goods
   instead of 5, hands spread wider, and a crate of goods on display
   beside the cart on the side opposite the customer (so it never clips
   them). The second vendor stays anchored at its rest stop; the rest
   frame at t=9.2 still shows both carts off-center.

QA after refine (renders in renders/):
- 720x720: cart large right of center with capped vendor, white hands,
  7 goods, display crate; customer center-left; three walkers with
  shadows; horizon line and slab seams read; caption legible. PASS.
- 1280x900: composition holds wide; no overlap; caption legible. PASS.
- 390x844: full-bleed, cart and vendor read, caption legible. PASS.
- Pause re-verified numerically (motion code untouched): within the
  first pause (t=9.2 vs t=10.5) 2.9% of pixels differ beyond threshold
  (steam + sway; was 1.9% pre-refine, the rise is the lighter grade
  crossing the threshold, not new motion); pause vs drift (t=9.2 vs
  t=6.5) differs 13.5%. The walk still drifts and pauses.
- Rest frame t=9.2 inspected: two carts, both vendors off-center,
  customers present, shadows under all figures. Criterion 1 holds.
- ?seed=: seed 907 differs from seed 906 on 26.3% of pixels. Seed works.
- No em dashes anywhere in index.html (visible copy or comments); no
  audio; no pointer handlers; no faces (plain ovals, caps, no features).

Poster: thumb.png replaced with the new 720x720 frame-one render,
47,270 bytes, decodes as 720x720 RGB, re-render byte-identical to the
saved file. Under the 150 KB target.

Remaining warts: the middle band above the walkers is still open sky
and sidewalk by design (a sparse street, not a crowd); the ochre
canopy stripe appears on both carts since both use the one accent
color (pre-existing V3 behavior, one accent per round).

## Gallery note draft

"A slow walk past vendors and storefronts at pocket-camera range, one soft black-and-white recipe. Watch the walk drift and pause."
