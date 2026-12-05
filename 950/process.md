# No.950 - The Accident

Prompt HG8 / PP1334, study #271 harry-gruyaert (M8, the single image,
never the sequence). Gallery date 2004 · 08 · 18. Gallery note: "Tap
once per cycle to make the photograph; what you tap is what you get."

Study takeaway (M8): "When you make a film it's about sequencing but,
for me, photography is purely the single image. It's an accident, you
know? It's about a certain reality, your own reality." And: "I don't say
I'm an artist, I say I'm a photographer." The 18 inspected frames are 18
accidents, 1958 to 2003, each complete and each indifferent to the next.
For generative work this is a finality mechanic: the piece produces
single finished images, each one complete, each one closed, and there is
no gallery, no timeline, no undo. The accident is the unit of the work.

Dedupe: No.932 is a serendipity engine with an honest failure tally and
kept frames; No.925 is a contact sheet you commit to. This piece is
different: assembly-then-darkness, one tap per cycle, a 12-accident
strip that forgets its oldest, no tally, no sequence view.

## Driver

One frame assembles out of darkness over 30 to 60 seconds, holds still
and complete, and then is gone for good, leaving only the single
photograph the visitor chose to make of it, or the machine's own record
of it, in a strip of at most twelve accidents that forgets its oldest.

## Brief

Subject: a single 4:3 photograph in the spirit of Gruyaert's M8,
assembling out of a dark screen from color blocks, one optical layer,
and fragments of figures, then vanishing.

Visual principle: color first, as in M1. Two or three Kodachrome blocks
are the load-bearing structure and arrive first, edge to edge, with
hard wobbled edges. One optical layer (glass, blinds, or rain) re-crops
them second. Figure fragments arrive last, as dark silhouettes
amputated by the frame edge, never whole, never facing the viewer,
never the subject. The resolved frame is color edge to edge; the screen
around it stays dark.

Computational mechanism: a cycle engine with seeded per-cycle
parameters. Each cycle is a dark lead-in of 3 to 6 seconds, an assembly
of 30 to 60 seconds, an 8 second hold, and a 2 second fade to darkness.
Assembly progress is a pure function of piece time and cycle index, so
the same instant always renders the same frame. A tap snapshots the
frame at that instant into the strip, once per cycle; if the visitor
never taps, the machine archives the resolved frame itself at the start
of the fade. One accident per cycle, either way. The strip holds at
most 12; the 13th pushes the oldest out as a 2 second dissolving ghost,
then it is gone.

Artistic opportunity: the gamble is the picture. A tap in the dark
catches darkness, a tap mid-assembly catches a half-made frame, a tap
in the hold catches the complete image, and there are no retakes, so
the visitor must decide when the accident is theirs.

## Mechanism

Cycle parameters are seeded per cycle from the seed and the cycle index:
palette (one of five Kodachrome triples, at most 4 hues per accident),
block layout (one of four templates, jittered), optical layer type
(glass, blinds, or rain), two or three fragment types with seeded
positions, lead-in 3 to 6 seconds, assembly 30 to 60 seconds. The hold
is 8 seconds, the fade 2 seconds. Cycle 0 at seed 950: lead 5.97 s,
assembly 42.56 s, total 58.53 s. Cycles 1 to 4 assemble in 46.04, 42.04,
47.61, and 32.63 seconds.

Assembly choreography (V1, shipped): blocks stagger in at progress
0, 0.08, 0.16, each ramping over 0.25 with a small settling slide;
the optical layer ramps in at 0.38 over 0.22; fragments arrive at 0.58,
0.66, 0.74, each ramping over 0.18 and sliding in from their edge;
grain settles in the final tenth. During the hold nothing moves: two
hold frames 5 seconds apart are byte-identical. The frame is clipped
to its rect, so fragments are amputated by the frame edge and nothing
spills onto the dark ground outside the picture.

Tap taxonomy, all verified by harness: tap in the dark archives a dark
frame ("Caught darkness. That was the photograph."); tap mid-assembly
archives the partial frame ("Caught, mid-assembly. That was the
photograph."); tap in the hold archives the complete frame ("Caught.
The frame, complete."); a second tap in the same cycle is refused
("Already made. One photograph per cycle."); a tap during the fade
after the machine already archived is refused ("Too late. The frame is
already archived."). No tally, no sequence view, no delete, no undo,
no retakes, no audio, never click-to-reload.

The composition lives in a square stage, centered on desktop,
full-bleed on phones, with the caption above the 4:3 image and the
strip of twelve 4:3 slots below it. The caption plate sits in the dark
ground above the image. First frame is t = 0, darkness, mean luminance
14.28 on a ground of [16, 14, 12].

## Interaction

Tap anywhere, once per cycle, to make the photograph. The machine
keeps assembling regardless. What you tap is what you get. No drag, no
reseed, no audio. The hint line follows the state: the default "Tap
once per cycle to make the photograph.", "Photograph made. One per
cycle." after a tap, "Archived. The screen goes dark again." after the
machine archives, and the tap verdicts above for 3 seconds after a tap.

## Variant comparison

Three assembly choreographies rendered at 720x720 at progress 0.5 of
cycle 0 (seed 950) and compared visually, with frame luminance and
saturation measured by /tmp/qa950.js.

- V1 (shipped): blocks staggered, optical at 0.38, fragments at 0.58
  and later. At p = 0.5 the frame is a complete color statement with
  the glass layer arriving and no fragments yet. Mean luminance 106.26,
  mean saturation 0.77. The stages read in order: color, then glass,
  then figures. KEEP.
- V2: blocks together, optical late at 0.55, fragments last. At p = 0.5
  the frame is flat color blocks only, the optical layer not yet
  present. Mean luminance 103.95, mean saturation 0.79. The
  mid-assembly is the least interesting of the three, and the optical
  layer pops in late. Rejected.
- V3: fragments early at 0.28, blocks staggered late. At p = 0.5 the
  dark fragments sit on dark ground where the color field has not
  finished arriving. Mean luminance 99.26, mean saturation 0.75.
  Figures before color violates the M1 color-first rule, and the render
  shows it. Rejected.

Refine rounds after the variant pick: (1) fragments were spilling
outside the frame rect onto the dark ground (the left head drew as a
smudge beside the picture, the top head floated above it), so the
frame is now clipped to its rect and every fragment is cut by the
edge it enters from; (2) the bottom-legs fragment read as two black
bars joined by a bridging shoe wedge, an H, so the legs are taller
with separate shoes and no bridging bar; (3) the default hint ran past
the right edge at 390 wide, so it is now the short form "Tap once per
cycle to make the photograph." (the full sentence stays as the gallery
note).

## Acceptance criteria - measured (node harness /tmp/qa950.js, via window.__qa; 39 checks, all PASS)

1. **Assembly lasts 30 to 60 seconds per cycle.** Cycle 0: 42.56 s.
   Cycles 1 to 4: 46.04, 42.04, 47.61, 32.63 s. Lead-ins 4.10 to
   5.97 s, hold 8 s, fade 2 s. PASS.
2. **The frame assembles, then is still.** Frame mean luminance:
   dark 14.28, p 0.25 89.12, p 0.50 106.26, p 0.75 106.07, resolved
   104.37, hold plus 2 s 104.37, hold plus 7 s 104.37 (delta 0),
   fade midpoint 61.61. Hold frames at hold plus 2 s and hold plus 7 s
   are byte-identical, md5 16d1a668847c0d734c25972244b2c3e2. The 1.78
   percent dip from p 0.50 to resolved is the dark fragments arriving.
   PASS.
3. **The resolved frame is Kodachrome-saturated.** Mean saturation
   0.71 at seed 950, 0.76 at poster seed 1, 0.79 at seed 951. Three
   hues per accident plus the near-black ground. PASS.
4. **First frame is dark and deterministic.** Phase lead, frame alpha
   0, mean luminance 14.28. Two live first frames byte-identical,
   md5 c27e77c2d22f8e8ee6f8c1c340b52cac. First frames are identical
   across seeds by design (darkness); seed sensitivity lives in the
   resolved frame, where seed 951 differs from seed 950. PASS.
5. **Tap taxonomy is exact.** Tap at t = 1 (dark): caught, kind dark,
   accidents 1, thumb interior mean luminance 14.28. Tap at p = 0.5:
   caught, kind partial. Second tap in the same cycle: refused,
   kind already, accidents still 1. Tap in the hold: caught, kind
   resolved, thumb mean saturation 0.68. Tap during the fade after the
   archive: refused, kind late, accidents still 1. PASS.
6. **An untapped cycle archives exactly one resolved accident.** After
   stepping a full cycle in 0.5 s increments with no tap: accidents 1,
   cycle 1, archived instant u = 48.53, the resolve instant, within
   0.6 s. PASS.
7. **The strip holds at most 12 and forgets its oldest.** After 13
   untapped cycles: accidents 12, ghosts 1, oldest accident cycle 1,
   newest cycle 12. Three seconds later: ghosts 0, accidents 12.
   PASS.
8. **Caption legible at desktop and phone widths.** "No.950 - The
   Accident", "2004 · 08 · 18", and the hint, at 14 px on 720x720 and
   11 px on 390x844. Longest in-piece line is 46 characters, measured
   to fit 390 px at 11 px monospace. Verified in renders at 1280x900,
   720x720, and 390x844. PASS.
9. **Phone layout holds the composition.** At 390x844, isPhone true,
   full-bleed stage, column centered, no fragment cut by the viewport,
   twelve strip slots fit. PASS.
10. **Poster is the actual piece, under target, with no text.** Poster
    is the resolved hold of cycle 0 at seed 1, rendered with the stock
    render-piece.js (?seed=1&poster=1), 720x720, 36,924 bytes, under
    the 150 KB target, decodes cleanly (PIL: 720x720 RGBA), md5
    be476faa11b2057e40b1906f7c14914a, byte-identical to the harness
    render of the same state. Caption suppressed in poster mode; the
    strip holds four real resolved accidents from cycles -4 to -1.
    PASS.
11. **No wall clock, no randomness outside the seed.** No Date.now and
    no Math.random in index.html (grep). All variation comes from
    mulberry32 over the seed and cycle index. PASS.

## Warts

- The two shoes merge into one dark plinth under the legs, since the
  shoe rects overlap. It reads as the legs standing on a dark base,
  which is acceptable, but it is one bar, not two shoes.
- The top-head fragment, once clipped, shows mostly skin: the hair
  cap is largely cut away by the top edge. It reads as a pale cap at
  the frame edge, which is the amputation the prompt asks for, but a
  stranger could read it as a lamp.
- The left head and shoulder are one undifferentiated dark mass where
  they overlap, both drawn in the same silhouette color. The circular
  top of the head is the only thing separating them.
- The strip is an empty row of outlines on frame one, before any
  cycle completes. It fills one accident per cycle, and the empty
  slots are the honest record of accidents not yet made.
- A tap in the first seconds of a cycle photographs darkness. That is
  the piece working as specced, but a first-time visitor may read the
  dark thumbnail as a broken image.
