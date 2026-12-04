# No.904 — The Lab Notebook (study #266 pj-agbay, PA2 / PP1288)

## Brief

**Subject.** Agbay's lab-notebook captions: every frame filed with its recipe
(stock, lab, camera, collaborator) in fixed syntax, the way his captions file
the exposure.

**Visual principle.** The filing system is the composition. One frame above,
one tag line pinned beneath it in a single fixed position, typeset like a
filing label. The viewer reads the recipe before the scene. No layout
experiments; the tag never moves, never decorates.

**Computational mechanism.** A queue of four frames. Each frame carries an
immutable recipe record (stock, lab, camera, collaborator) and its own grade.
Frames crossfade on a slow cadence; the tag line re-renders from the incoming
frame's record, fading in sync with the crossfade. The tag is never invented:
it is a pure function of the frame's record.

**Artistic opportunity.** Four distinct film grades under one filing syntax
make the same record-keeping describe four kinds of light: Portra warmth,
XP2 grey, Cinestill tungsten night, 400TX hard flash. The record-keeping
itself becomes the subject.

**Driver (one sentence).** A frame queue with immutable recipe records
crossfades slowly while the tag line, pinned beneath in one fixed position,
re-renders from each frame's own record.

**Acceptance criteria (checkable).**
1. The tag text always renders from the visible frame's own record; no recipe
   appears that its frame does not carry.
2. The tag position (x, y) is identical across all four frames at every size.
3. The crossfade is slow (hold >= 4 s, fade >= 1 s) and seamless: no flash,
   no jump, no blank frame.
4. Each frame's grade is visibly distinct and matches its stock: warm /
   low-contrast B&W / tungsten night / high-contrast B&W.
5. No decorative type: the tag is one fixed neutral ink in a monospace
   filing-label style; the caption is quiet.
6. Frame one is deterministic at a fixed phase; watch-only; reduced motion
   freezes on frame one.

## Build-time gate

(a) Mechanism in one sentence: yes, the driver above.
(b) Executable rules, not viewpoint and palette: the queue, the immutable
records, the tag-as-function-of-record, and the per-stock grade rules
(palette + grain + vignette per stock) are all executable. PASS.
(c) Interaction earned or bare reseed: watch-only per the prompt; editing the
tag would falsify the lab notebook, so no interaction at all. PASS.
(d) Deserves space beside the strongest work: judged after the renders; the
four-grade filing system with honest procedural scenes is the claim. See
Variants and QA below.

Gate verdict: PASS (a-c on the brief; d confirmed by QA renders below).

## Frames and records

| # | Scene | Stock | Lab | Camera | Collaborator |
|---|-------|-------|-----|--------|--------------|
| 0 | Warm street, facades and a walker | portra 800 | @indiephotolab | ricoh griii | @buildingbok |
| 1 | Market stall under a striped awning | ilford xp2 | @indiephotolab | yashica t2 | @buildingbok |
| 2 | Night street, neon over wet pavement | cinestill 800t | @indiephotolab | ricoh griii | @buildingbok |
| 3 | Studio still, coil on a plate, hard flash | kodak 400tx | @indiephotolab | yashica t2 | @buildingbok |

Tag syntax (fixed): `stock / lab / camera / collaborator`, lowercase,
monospace, fixed neutral ink. Only stocks, labs, and cameras named in the
prompt/study are used; nothing is invented.

## Variants compared

- V1 (shipped): HOLD 5 s / FADE 2 s, tag left-aligned with the frame edge,
  plain film border, thin rule above the tag. The left-aligned tag reads as
  a filing label; the 2 s fade is slow enough to be seamless and fast
  enough to register as a swap.
- V2: HOLD 3.5 s / FADE 3 s, tag centered, sprocket-hole film border. The
  centered tag drifted visually against the left-anchored frame and the
  sprockets turned the frame into a film-strip prop; the border competed
  with the tag for the filing-system role. Rejected.
- V3: HOLD 7 s / FADE 1.2 s, tag on a light label chip. The chip made the
  tag decorative (a badge, not a filing line) and the 1.2 s fade read as a
  blink rather than a swap. Rejected.

## QA notes

- Desktop 1280x900, mobile 390x844, thumb 720x720 rendered with
  node ~/workspace/tools/render-piece.js and inspected. All three read
  clean: frame centered (full-bleed on phone), tag pinned beneath in one
  position, caption bottom-left legible at every size.
- Frame-by-frame renders inspected at t=0 (Portra street), t=8 (XP2
  market), t=15 (Cinestill night), t=22 (400TX studio). Two fixes made
  after inspection: the night frame's windows were scattered randomly
  and read as confetti, re-laid as grids per building; a stray speck
  was removed from the studio plate. The sun disc was brightened.
- Mid-fade render (t = 6.0 s, f = 0.5) inspected: both frames and both
  tags present at half alpha, no flash, no jump; the tag swap reads as
  one line dissolving into the next in the same position.
- Gate (d) confirmed: the four grades are visibly distinct (warm /
  low-contrast B&W / tungsten night / high-contrast B&W) and the
  filing system holds across all four frames. Keep.
- Warts: the street walker's legs are a stick figure at close look;
  the night walker is nearly invisible (correct for the grade, but
  the frame leans on the sign); the tag on phones spans edge to edge
  with no margin to spare.

## Caption

In-canvas, 900/901 convention: `No.904 — The Lab Notebook   2004 · 07 · 03`
with hint `Watch the frames crossfade and the tag swap.` The dash in the
title line follows the 900/901 gallery convention and the task's caption
spec; no other em dashes appear in visible copy.

## Poster

thumb.png is the 720x720 render of the actual piece: 48,036 bytes, 720x720,
RGBA, verified to decode. Well under the 150 KB target. No text, badges, or
UI chrome in the poster beyond the piece's own tag line and caption, which
are part of the artwork.
