# No.948 - Where the Body Interrupts

Prompt HG6 / PP1332, study #271 harry-gruyaert (M6, the decisive
crop: Exposition canine 1981, a Yorkshire terrier with a red bow,
centered on a red-draped pedestal, and the humans in the frame are
reduced to shoes and legs at the edges. Manhattan 1985: a woman's
hand on a car door, a yellow taxi blurred past red neon and green
fluorescence, the whole figure is a hand. He does not remove people,
he crops them until only the interrupting fragment remains).
Gallery date 2004 · 08 · 16. Gallery note: "Tap to re-crop tighter;
the frame never gives the whole body back."

## Brief

Subject: a saturated color scene, a red pedestal against a teal
wall, with whole figures walking through it, but the frame edge
amputates them: a hand on a door, shoes and legs at the edges, a
head cut by the top bar. Nothing whole ever shows.

Visual principle: saturated flat color fields (pedestal red, teal
wall, black shadows, skin tone only in fragments) with the
negotiation at the boundary as the picture. The dog on the pedestal
is the one whole thing in the frame, as in the reference, while
every human is reduced to the part that breaks the color. Red neon
and a yellow taxi blur carry the Manhattan 1985 color into the
scene.

Computational mechanism: the scene lives in a world larger than
the frame (1600x1200); what the visitor sees is a crop window cut
out of that world and scaled to fill the stage. The crop drifts
slowly on its own (26 world units, 53 s and 71 s clocks). A tap
solves a new crop at a random offset, always tighter, through the
zoom ladder 1.00, 0.88, 0.78, 0.70, 0.63, 0.58, with a 0.9 s eased
transition. After five taps the frame holds the tightest crop for
20 s, then releases back to the full scene over 4 s and the count
starts over. Two walking silhouettes cross the world at natural
pace; each is taller than the world itself, so its head is always
above the frame and its feet below it at any crop. Three fragments
are anchored to the frame edges in stage space, a head cut by the
top bar, a hand on a door at the right edge, shoes and legs cut by
the bottom edge, so the boundary is always broken by a body part.

Artistic opportunity: the M6 mechanism is the crop as the author,
so the piece has to be worth looking at when nothing is tapped.
The first frame must already be a Gruyaert picture, red pedestal
and teal wall with the dog whole and a figure passing, and each
re-crop must re-cut the fragments differently rather than just
zooming in.

Driver: a body is only ever allowed into the picture as the part
that breaks the color, and the frame, not the figure, decides
which part that is.

## Interaction

Tap only, earned: a tap re-crops to a new random offset, always
tighter. Taps never undo, never reveal a whole body, and are
ignored during the 20 s hold at the tightest crop and during the
release. No zoom controls, no faces, no full-body reveal as a
reward, no click-to-reload. No audio, no microphone APIs. The hint
line reads "Tap to re-crop tighter". Default seed is 948
(?seed=N selects a variation).

## Variant comparison

Three variants rendered at 720x720 at t=0 and compared visually.

- V1 (shipped): pedestal center-left, 2 walkers, drift 26. The
  dog sits clear of both walkers, the striding figure at right
  balances the pedestal at left, neon and taxi streak read on the
  right, and the hand and shoes fragments anchor the edges.
  PNG 54,503 bytes with caption at 1280x900.
- V2: pedestal center, 3 walkers faster, drift 48. The third
  walker crowds the dog at frame one even after the avoidance
  shift, standing on the pedestal's right edge, and three black
  columns make the teal field feel fenced in. Rejected.
- V3: pedestal right, 1 walker slow, drift 14. The cleanest frame
  one, dog fully clear, but the single walker is off-frame at t=0,
  so the first frame has no walking figure at all, only fragments,
  and the wide teal field feels empty. Rejected.

Refine rounds after the variant pick: (1) the first frame hid
most of the dog behind a walker, so walkers are now shifted clear
of the pedestal by 260 world units at t=0; (2) the dog read as a
cat, tall pointy ears and a frontal eye, so the ears became floppy
and folded, the nose moved onto the muzzle low on the face, and no
eye is drawn; (3) the phone layout was a centered square with bare
page ground above and below, so the phone stage is now full-bleed
and the base crop centers on the dog on tall aspects; (4) the
walkers' legs read as stilts, so the leg stroke widened from 0.42
to 0.58 of half-width; (5) the hair fragment merged with a walker
column, so it moved to 13 percent of stage width and narrowed.

## Acceptance criteria - measured (node harness /tmp/qa948.js, via window.__piece)

1. **Frame one is deterministic.** Two renders of the default
   frame at 720x720 are byte-identical, md5
   b6604ac4f8da71292f4d857f75618333. A different seed changes the
   frame: seed 949 gives md5
   c428b689596e3829c8d3447aeb5304b9. PASS.
2. **Tap re-crop tightens monotonically.** Five taps at t=1..5,
   settled states read one second later: zoom 0.88, 0.78, 0.70,
   0.63, 0.58; crop area fractions 0.581, 0.456, 0.368, 0.298,
   0.252, strictly decreasing. Level reaches 5, holding is true,
   holdUntil is 25. PASS.
3. **Hold then release.** A tap at t=10 during the hold is
   ignored (level stays 5, zoom 0.58). At t=25 the release begins;
   mid-release at t=27 the zoom is 0.79 and the area 0.501,
   growing back; at t=29.5 the level is 0, zoom 1.0, area 0.75,
   releasing false. A re-tap at t=31 starts a new cycle at level
   1. PASS.
4. **At least one body part is always out of frame.** 22
   walker samples (2 walkers at t=0, 3, 8, 20, 40, 90, 200 and
   after five taps at t=11, 13, 20, 24): every sample is cut and
   the head is out of frame in every sample. The three
   edge-anchored fragments (head at top, hand at right, shoes at
   bottom) all report cut against their stage edge at desktop
   and phone sizes. No faces are drawn: walkers are silhouettes
   with no head ever in frame, and the source contains no face
   drawing for them. PASS.
5. **The dog is whole at frame one.** Dog center x=553; desktop
   crop x=217 width 1200, dog clear; phone crop x=293 width 555,
   dog clear. Both walkers at t=0 are clear of the pedestal
   (x=-283 and x=1068 against pedestal 344..744). PASS.
6. **Motion is live and the frame is not wall-clocked.** Same-size
   renders at t=0 and t=30 differ (md5 changes); the source has
   no Date.now in the frame path, and the first frame is drawn
   synchronously at the fixed phase T0=0. PASS.
7. **Interaction is tap only.** Listeners registered:
   vv:resize, win:resize, canvas:pointerdown. No click, key, or
   mouse listeners; no audio, no microphone APIs. PASS.
8. **Layout holds at all sizes.** Desktop stage is a centered
   846x846 square at 1280x900; phone stage is full-bleed
   390x844; the phone caption plate (239x43) sits inside the
   canvas. Caption "No.948 - Where the Body Interrupts",
   "2004 · 08 · 16", "Tap to re-crop tighter" is legible at
   1280x900, 720x720, and 390x844. No em dash appears in the
   visible copy. PASS.
9. **Poster is the actual piece, under target, with no text.**
   Poster is the frame-one scene rendered with ?poster=1
   (caption suppressed), 720x720, 31,531 bytes, under the 150 KB
   target, md5 1df33da6a721f701f3c7504e9c514176, decodes cleanly
   as 720x720. PASS.

## Warts

- The hair fragment at the top bar still reads as a small dark
  blob at thumbnail size; at full size it reads as hair cut by
  the bar, but the shape is generic and could be mistaken for a
  lampshade.
- The walkers are flat black columns with long legs; the striding
  reads at full size, but at phone width the coat is a stark black
  slab against the teal, and the red rim on the trailing edge is
  nearly invisible.
- On a phone at frame one, both walkers are off-frame, so the
  first phone frame shows only fragments and the dog; the walking
  motion arrives when a walker crosses the tall crop, which can
  take up to half a minute.
- The green fluorescence strip and the doorway shadow live near
  the world edges and are outside the frame-one crop; they only
  appear on re-crops that drift or jump that way.
- The caption plate covers the shoe-tip fragment at the bottom
  left corner on desktop; the shoes at bottom right remain visible.
- The dog's nose dot, though placed on the muzzle, can still read
  as a single eye at a glance at thumbnail size.

## Caption

No.948 - Where the Body Interrupts
2004 · 08 · 16 · Tap to re-crop tighter
