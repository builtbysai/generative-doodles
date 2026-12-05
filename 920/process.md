# No.920 – Flux Archive

Prompt DS2 / PP1304, study #268 dante-sisofo (M2, the endless stream: ~400,000
frames in four years, 36-picture laserjet zines on cheap copy paper, stapled,
stored in manila folders, viewed chronologically; the timestamp is the only
metadata). Gallery date 2004 · 07 · 19. Gallery note: "The stream never stops
and nothing is ever thrown away. Tap to stamp the next frame into the
archive."

## Driver

A procedural frame generator feeding a chronological archive: the stream runs
across the top, the archive shelf sits below, and each tap stamps the next
stream frame onto a stapled 36-frame page in a manila folder. Nothing is
curated out and nothing can be discarded.

## Mechanism

Twelve procedural B&W frame types (walker, tree, facade, car, lamppost,
hydrant, doorway, skyline, bench, bicycle, crosswalk, storefront) are drawn
as high-contrast laserjet motifs with grain, each a pure function of (seed,
frame index). Every frame carries a timestamp strip as its only metadata
(time advancing 11 minutes per frame from 06:12, date 07.19.04, one of eight
street names). The stream band shows the upcoming frames drifting slowly on
a sine (watch motion between taps), the leftmost marked NEXT. The open
folder holds a 36-frame contact-sheet page (6x6 desktop, 4x9 portrait on
phones) with a printed header (PAGE n / 36 FRAMES); stamped frames fill the
grid chronologically, the next slot is dashed, unfilled cells keep faint
outlines. A tap flies the NEXT frame from the stream into the next slot with
a stamp-ring flash. When the 36th frame lands, two staples appear at the
page corners and the page slides down and fades into the folder; a fresh
blank page slides in and the finished page joins the stapled zine stack on
the shelf. The caption counts kept frames and the current page. No delete
path exists anywhere in the piece (verified by grep, see acceptance
criteria). No audio.

## Interaction

Tap to stamp the next frame. Tap is the only interaction: one tap pulls
exactly one frame from the stream into the archive, never a discard, never
click-to-reload. Taps during an animation are ignored; the stamp takes
0.5 s, the staple 1.0 s, the new page 0.45 s.

## Acceptance criteria - measured (node harness /tmp/qa920.js, via window.__qa)

1. **Frames per page = 36, slots = 36.** framesPerPage() 36, slotCount() 36.
   The grid is 6x6 on desktop and 4x9 on phones, still 36 cells. PASS.
2. **One tap appends exactly one kept frame.** Initial state: kept 17,
   page 1, onPage 17, nextIndex 17. After one tap and a 0.6 s step: kept 18,
   onPage 18, anim null. The mid-stamp sample (0.25 s into the flight)
   shows anim "stamp" with kept still 18: the frame is committed only when
   it lands. PASS.
3. **A full page staples closed and a fresh page opens.** 19 taps total:
   kept 36, onPage 36, anim "staple". After the 1.0 s staple: page 2,
   onPage 0, anim "newpage"; after the 0.45 s slide-in: anim null. One tap
   on page 2: kept 37, onPage 1, page 2. The zine stack grows by one per
   closed page (3 on page 1, 4 on page 2, capped at 5). PASS.
4. **No delete function exists anywhere in the piece.** grep for
   delete / splice / remove / shift / unshift / .pop( over index.html
   returns no matches. There is no UI, key, or code path that removes a
   frame. PASS.
5. **Frame one is fully composed at a fixed phase, deterministic across
   loads.** Two independent 720x720 renders of frame one: md5
   36dcd808e5a798dc0f6718cd33a76d41 both times; same with the shipped
   thumb.png. ?seed=42 gives a different frame
   (dbc4d5461de1262c4b7d553b5cbba9b6). Frame one is page 1 with 17 frames
   stamped, the dashed next slot, and the NEXT frame (09:19 ORCHARD ST)
   marked in the stream. PASS.
6. **The stream moves between taps but frame one repeats.** drawAt(0)
   twice: md5 b7c85ee77df0eb682caf8d40b6d7bad4 both times; drawAt(30)
   differs (f824900a0dd431527611c01a82c7f599): the stream drifts on its
   sine while the archive stays put. PASS.
7. **Caption legible at desktop and phone widths.** Desktop 1280x900 and
   phone 390x844 renders inspected: "No.920 - Flux Archive", "2004 · 07 ·
   19", "Tap to stamp the next frame", "Kept 17 frames - page 1", all
   legible, no overlap with the folder, closed folders, or zine stack.
   PASS.
8. **No em dashes in visible copy.** grep for en/em dash over index.html
   clean after the title was changed to a hyphen. PASS.

Layout numbers at 720x720 (harness): field 677x677 at (22, 22); stream
band 135 tall, stream frames 140x105; folder 515x406 at (103, 198);
page 475x366 at (123, 218); cells 64.67x48.5; shelf at y 604.

## Variants compared (720x720 renders, inspected)

- **V1** (stream 0.18fh, folder 0.74fw, grain 1/30 px, 2 closed folders,
  3 zines): first working version. The page's unfilled rows were blank
  paper, so half the page read as empty white; the STREAM label collided
  with the NEXT tag; the caption overlapped the closed folders at bottom
  left; on phones the folder ended at 0.58fh and left a large dead desk
  below it. Rejected as a static composition.
- **V2** (stream 0.20fh, folder 0.76fw, grain 1/20 px, 2 closed folders,
  3 zines): unfilled cells keep faint outlines so the full 6x6 contact
  sheet reads; STREAM label moved top-right; caption aligned to the page
  edge on desktop and flows below the folder on phones; phones use a 4x9
  portrait page that fills the viewport; closed folders and zine stack sit
  ON the shelf instead of hanging below it; only the front closed folder
  is labeled. KEPT.
- **V3** (stream 0.17fh, folder 0.72fw, grain 1/14 px, 2 closed folders,
  2 zines): smaller folder leaves more dark desk at the top and the
  heavier grain is barely distinguishable at this scale; the stream frames
  are smaller and less legible. Rejected; V2 fills the frame better.

Fixes made after the V1 inspection and re-gated: faint outlines for
unfilled cells; STREAM label moved top-right; caption re-anchored;
phone grid changed to 4x9 portrait with a shorter stream band (0.13fh)
and caption flowing below the folder; shelf items re-based so their
bottoms sit on the shelf line; front-folder-only labels. One more fix
from the QA harness: the stamp state machine now lands and clears in the
same draw call, so a tap immediately after a stamp is never swallowed
(the first harness run dropped every other tap).

## Fixed first-frame phase

t = 0, stream offset sin(0) = 0, archive state fixed (page 1, 17 frames
stamped). Drawn synchronously at boot, never from a wall clock. The live
loop advances a clock that only drifts the stream; the archive changes
only on tap. draw(t) is a pure function of (clock, archive state,
animation state).

## ?seed= meaning

`?seed=N` re-seeds the frame-type shuffle, motif interiors, street names,
and grain for every frame index. Default seed 920. The 36-frame page, the
17 pre-stamped frames, the stream layout, the caption, title, and date
are unchanged by seed.

## Deviation note

None from the prompt's method. The prompt's photographic street scenes
are realized as generated B&W silhouette motifs, not literal photography
and not depicted scenes, per the creative-direction reset. No photographic
assets exist in the piece; every pixel is computed. Dedupe: No.907 "The
Grab" is a 4-frame FIFO tap shooter; this piece is an unbounded
chronological archive with pages and folders, a different mechanism.

## Warts

- The walker and crosswalk figures read as small dark dots at page-thumb
  scale; the motif is legible in the stream but minimal on the page.
- The two closed folders on desktop read as one manila block with two
  tabs; only the front folder is labeled, by design.
- The staple animation files the page by sliding it down 34 px and
  fading it; the page passes through the pocket strip rather than
  visibly tucking behind it.
- The stream's drift is a slow sine that reverses direction rather than
  flowing one way; the endless feel comes from the frame sequence, not
  the motion.
- The bicycle's frame lines are thin and the wheels dominate at thumb
  scale.

## Files

- `index.html` - single self-contained piece, canvas 2D, no external assets,
  no audio.
- `thumb.png` - 720x720 render of frame one, 98,149 bytes, md5
  36dcd808e5a798dc0f6718cd33a76d41 (identical to the determinism check
  renders).
- QA renders (kept in /tmp, not deliverables): /tmp/qa920-final-desktop.png
  (1280x900, inspected: stream across the top with NEXT marked, 6x6 page
  in the folder, caption legible, shelf items standing on the shelf line.
  PASS), /tmp/qa920-final-mobile.png (390x844, inspected: 4x9 portrait
  page fills the phone, stream compact, caption fully legible below the
  folder, zine stack bottom right. PASS), /tmp/qa920-det1.png (720x720,
  inspected: same as poster. PASS). Animation frames: /tmp/qa920-midstamp.png
  (flying frame mid-flight), /tmp/qa920-fullpage.png (36 frames stamped,
  staples visible), /tmp/qa920-stapling.png and /tmp/qa920-page2.png
  (page filed, fresh blank page 2).
