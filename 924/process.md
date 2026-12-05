# No.924 – One Individual, Not a Million

Prompt DS6 / PP1308, study #268 dante-sisofo (M6: Instagram deleted around
2024 and never rebuilt; YouTube comments AND likes disabled; publishing
reframed as "a medium of note-taking"; optimize for one individual who
understands, not a million who like). Gallery date 2004 · 07 · 23. Gallery
note: "A gallery with the counters removed. One visitor studies one spotlit
print at a time; the comment box is sealed shut. Watch only."

## Driver

A gallery scene that cycles spotlit B&W prints while a single visitor actor
studies each for a long beat, then leaves; the next print hangs. All metrics
and engagement UI are absent by design, not hidden: there is no counter, no
like button, no comment thread anywhere in the piece, and the only comment
box is drawn taped shut with a seal.

## Mechanism

One black-framed print hangs on a gallery-white wall under a soft spotlight
cone and a bright pool of light; a floor band and baseboard ground the room.
Five procedural B&W prints cycle in fixed order, each a pure function of
(SEED, print index): rings (concentric, one broken), field (diagonal lines
with a wedge gap), dots (halftone gradient), ridges (wavy horizon lines with
a sun), arcs (nested quarter arcs with one vertical rule). The visitor is a
single dark silhouette seen from behind, standing before the print with a
slow breathing sway. The cycle is 18.8 s: 12.0 s study, 2.5 s walk out to
the left, 1.8 s print crossfade (fade through white), 2.5 s walk in from the
right. A small wall label (blank plaque, grey rules only) hangs right of the
frame; the sealed comment box hangs left of the frame: a wall box whose lid
is closed by one horizontal band of black tape and a round seal, no slot, no
opening. No interaction, no audio, watch-only. Reduced motion freezes the
piece at frame one.

## Interaction

None. Watch only. The visitor studies, leaves, and returns on a fixed
clock; the prints change by themselves.

## Acceptance criteria - measured (node harness /tmp/qa924.js, via window.__qa)

1. **One print visible at a time.** Sampled every 0.5 s across the full
   18.8 s cycle: never more than one print at full alpha, never zero prints.
   Outside the 1.8 s swap window exactly one print is at alpha 1; inside it
   the old print fades out and the new fades in through white (at the exact
   midpoint both alphas are ~0, measured 2.4e-15, the mat is blank white for
   an instant). PASS.
2. **Visitor dwell is a long beat, and the cycle is as specified.** Dwell
   12.0 s of study per print, exit 2.5 s, swap 1.8 s, enter 2.5 s, cycle
   18.8 s. Measured phase boundaries: t=7.25 mid-exit visitor at x=0.19
   walking left with stride; t=9.4 mid-swap visitor gone, print fading;
   t=11.55 mid-enter visitor at x=0.81 walking in; t=12.8 next dwell, print
   1 up, visitor standing. PASS.
3. **Zero metric UI present.** The only text drawn anywhere in the piece is
   the three caption lines, read back from the draw log: "No.924 – One
   Individual, Not a Million", "2004 · 07 · 23", "Watch only. One visitor,
   one print at a time." No like, count, follower, comment, or share text,
   number, or button is drawn; the comment box is drawn sealed, with tape
   and a seal and no slot. PASS.
4. **Frame one is fully composed at a fixed phase, deterministic across
   loads.** t = 0 is mid-dwell of print 0 (rings), visitor standing absorbed,
   drawn synchronously at boot, never from a wall clock. Two independent
   720x720 renders of frame one: md5 17127e8607528b53e06d95c2375b146a both
   times; ?seed=42 gives a different frame
   (03daa197a9722fce9153dafce58ba016). PASS.
5. **?seed= changes the variation.** Ring count and broken ring, dot-field
   centre offset, arc count and rule position, field wedge gap, and ridge
   amplitudes/phases all come from the seed; frame one differs by seed (see
   4). The cycle timing, print order, caption, title, and date are fixed.
   PASS.

## Variants compared (720x720 renders, inspected)

- **V1** (print 0.44w, visitor 0.31h, spotlight 0.62, dwell 12 s): the
  print commands the wall without crowding it; the visitor stands clear of
  the frame with a visible gap; the 12 s dwell is a genuinely long beat.
  KEPT.
- **V2** (print 0.50w, visitor 0.30h, spotlight 0.70, dwell 12 s): the
  bigger print is more commanding, but the visitor's head touches the
  frame's bottom rail, reading as the figure wearing the frame. Rejected
  on the static composition.
- **V3** (print 0.40w, visitor 0.33h, spotlight 0.55, dwell 9 s): the small
  print leaves the figure floating in empty wall, disconnected from the
  work it is meant to be studying; the 9 s dwell feels hurried. Rejected.

Fixes made after the first inspection and re-gated: caption moved fully
inside the floor band (the baseboard line had struck through the title);
print raised and visitor lowered so the head clears the frame rail; sealed
box reworked from a tape X (read as a "no" sign) to a horizontal tape band
across the lid seam with a round seal; arcs/ridges/rings moveTo chord
artifacts fixed (a diagonal slash through the arcs, vertical ticks at the
left ends of the ridges, a small chord on the broken ring); the stray black
bar removed from the field motif; seed-variance added to rings, dots, and
arcs after ?seed=42 rendered identically to the default (print 0 had been
seed-invariant); phone layout changed from full-bleed to the centered
square after the tall viewport left a 266 px empty gap between print and
visitor; caption type reduced to 0.017u so the title line clears the
visitor at poster size.

## Fixed first-frame phase

t = 0, phase = dwell * 0.5 into the study of print 0, so frame one is the
visitor mid-study before the rings print. Drawn synchronously at boot,
never from a wall clock. The live loop advances a clock in real seconds;
draw(t) is a pure function of that clock.

## ?seed= meaning

`?seed=N` re-seeds the print interiors (ring count and broken ring, dot
centre, field wedge gap, ridge waves, arc count and rule position).
Default seed 924. Print order, cycle timing, caption, title, and date are
unchanged by seed.

## Deviation note

None from the prompt's method. The prompt's gallery scene is realized as a
generated B&W room, not a literal photograph and not a depicted scene, per
the creative-direction reset. No photographic assets exist in the piece;
every pixel is computed. The "one spotlit B&W print per wall" is honored
by the single framed print; the wall label and sealed box are the only
other wall furniture, both wordless.

## Warts

- The visitor is a stylized silhouette: round head, trapezoid coat, thin
  legs. At small sizes the arms read as separate vertical bars beside the
  torso rather than part of it.
- During the 2.5 s exit and 2.5 s enter, the walking visitor crosses the
  caption plate at the bottom of the floor band. The caption is drawn last
  so the text stays legible on top of the figure, but at phone width the
  figure's legs strike through the middle of the title line for about two
  seconds per cycle. At poster and desktop sizes the title line clears the
  figure entirely.
- The spotlight cone is subtle: the wall vignette carries most of the
  "spotlit" reading, and the cone itself is barely visible against the
  near-white wall.
- At the exact midpoint of the 1.8 s print swap the mat is blank white
  for an instant (fade through white). It reads as the print being
  changed, but the frame is briefly empty.

## Files

- `index.html` - single self-contained piece, canvas 2D, no external
  assets, no audio, no interaction.
- `thumb.png` - 720x720 render of frame one, 115,152 bytes, md5
  17127e8607528b53e06d95c2375b146a (identical to an independent re-render).
  The poster is the frame-one render itself, so it carries the piece's own
  in-canvas caption plate, as in No.918; no badge or title was added.
- QA renders (kept in /tmp, not shipped): `/tmp/qa924-desktop2.png` -
  1280x900, inspected: square wall centered on gallery-white ground,
  caption legible and clear of the visitor, head clear of the frame rail,
  sealed box and label read. PASS. `/tmp/qa924-mobile3.png` - 390x844,
  inspected: square holds its shape, caption legible at phone width (see
  warts for the title/figure overlap during the walk). PASS.
  `/tmp/qa924-det5.png` - 720x720, md5-identical to the poster. PASS.
