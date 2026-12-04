# Crossed Lattices — process notes

Calibration candidate 1, built 2026-11-26. Local only: nothing pushed,
nothing published, pieces.json untouched.

## The mechanism, in my own words

Lay a hexagonal lattice of dots over the whole frame. Lay the exact same
lattice down again, but push every dot of the second copy radially away
from (or toward) a center point c by an amount that follows a sine wave of
the dot's distance from c: dots at the wave's crests move the full
amplitude A, dots at the zero crossings do not move at all. Where the wave
is flat the two copies coincide and the field reads as one calm lattice;
where the wave peaks the copies separate by up to A and the eye catches
the doubled, woven texture. Each displaced dot is inked by how far it
moved: radius and alpha grow with the local displacement magnitude, and
dots in the peak band (magnitude at or above 0.80 of the maximum) are
drawn in vermilion instead of charcoal. The rings are not drawn anywhere
in the code; they are what the two regular structures do to each other.

## The driver, in one sentence

Two identical hexagonal dot lattices are overlaid, the second displaced
point-by-point by a radial sine field centered at c, and the interference
between the two regular structures is the entire image.

## Fixed and computed

Fixed: the mark (a plain round dot), the palette (cream paper #f4efe4,
warm charcoal ink #26221c, vermilion #c33d21 for the peak band), the
lattice family (hexagonal), the interaction (drag moves c; tap does
nothing; reseed only via ?seed=). Computed from the seed: lattice spacing
s, wave amplitude A, wave number k, and the off-axis center c, all inside
the brief's ranges (s in [9, 15] px at the 720 reference, A in [0.4s,
1.6s], k in [2, 5] waves across the short side of the field). Spacing and
amplitude scale with min(viewport)/720 so the composition, not the pixel
size, is what a seed fixes. There is no idle animation: the composition
is static per seed and frame one is the finished picture, drawn
synchronously at load with no clock read anywhere in the script.

Implementation notes: the whole script is one IIFE (no top-level W or H);
the canvas is sized from visualViewport with a window fallback and
resize listeners on both; the canvas element is pinned in draw() via
style.width/height in px; phone detection uses window.screen (min
dimension < 700px) with the h > w*1.15 aspect fallback (the field is
full-bleed at every size, so the flag changes nothing structural here);
every dot is its own path (beginPath, moveTo, arc, fill), never a batched
ellipse; every alpha is rounded to 4 decimals before it is stringified;
?seed= is read from location.search (with a window.location fallback, in
that order, so the QA renderer, which sets a bare global location, drives
the same code path as a browser). A small QA hook,
window.__crossedLattices, exposes the seed, drawn dot count, parameters,
and current center after each draw so the harness in qa/ can measure
without scraping pixels.

## Variants tried

The seed selects the whole parameter set, so variants are seeds. I
screened seeds 1–8 by derived parameters, rendered four regimes at
720×720, and compared them against the acceptance criteria and the
brief's visual question (legible structure vs noise).

Seed screening (parameters at the 720 reference):

| seed | s (px) | A (px) | A/s | k | center (fx, fy) | dots at 720 |
|------|--------|--------|-----|------|------------------|-------------|
| 1 | 12.28 | 11.68 | 0.95 | 2.74 | (0.51, 0.66) | 9,900 |
| 2 | 14.13 | 14.91 | 1.05 | 4.26 | (0.51, 0.57) | 7,722 |
| 3 | 10.59 | 9.38 | 0.89 | 3.39 | (0.49, 0.37) | 12,900 |
| 4 | 13.65 | 17.89 | 1.31 | 4.99 | (0.38, 0.40) | 8,350 |
| 5 | 10.31 | 15.07 | 1.46 | 3.07 | (0.32, 0.35) | 13,884 |
| 6 | 10.12 | 9.07 | 0.90 | 3.88 | (0.35, 0.69) | 13,884 |
| 7 | 14.40 | 6.37 | 0.44 | 3.59 | (0.39, 0.64) | 7,168 |
| 8 | 13.30 | 7.97 | 0.60 | 4.33 | (0.50, 0.65) | 8,350 |

Rendered and compared:

- **Seed 1 (KEPT; it is also the default when no ?seed= is given).**
  Mid spacing, amplitude just under one spacing, k near the bottom of
  the range. Five broad vermilion bands, dots stay separate everywhere,
  the calm zones between bands keep real negative space, and the woven
  doubling is visible inside the bands rather than implied. It is the
  only regime tried where all three of band legibility, dot separation,
  and negative space survive at once.
- **Seed 4 (rejected, renders/rejected-seed4-720.png).** The over-driven
  regime: A = 1.31s with k at the top of the range (4.99). Peak bands
  saturate: displaced dots land on top of base dots and each other and
  the vermilion smears into blobs, and the outer field breaks into
  diagonal streaks that read as noise, not structure. More waves did not
  mean more legible bands.
- **Seed 5 (rejected, renders/rejected-seed5-720.png).** The strongest
  amplitude (1.46s) at fine spacing, but the seeded center sits at
  (0.32, 0.35), close enough to the corner that only two or three bands
  complete inside the frame; the rest is one huge band sweeping
  diagonally out of frame. Dramatic, but it reads as a cropped detail of
  a system rather than the system, and it fails the band criterion in
  spirit even where the raw count is arguable.
- **Seed 7 (rejected, renders/rejected-seed7-720.png).** The weak
  regime: A = 0.44s, the bottom of the amplitude range. The rings are
  clean and round, but the twin dots never separate by more than half a
  spacing, so the interference is carried almost entirely by the
  vermilion threshold instead of by actual displacement. It answers a
  different, easier question than the brief asks.

Seeds 2, 3, 6, and 8 were screened out on parameters (near-duplicates of
the rendered regimes) without full renders.

## Measured acceptance results

All renders produced by the actual script via
node ~/workspace/tools/render-piece.js; measurements by qa/harness.js
and qa/measure.js in this folder.

1. **At least 3 legible concentric interference bands at 720×720,
   default seed: PASS.** A radial vermilion-density profile around the
   center (365.6, 472.1) finds 6 annuli above threshold: four
   full-strength bands (radii roughly 48–99, 159–213, 312–363,
   423–474 px; peak vermilion fraction 0.24–0.29 of annulus pixels) plus
   one further band at 573–591 px that the counter splits into two runs
   because only the frame corners reach that radius. Honest count: 5
   legible bands. Spacing between bands (~131 px) matches D/(2k) for
   k = 2.74, as it should. Visual read of kept-thumb-720x720.png agrees.
2. **Dot count at 720×720 between 3,000 and 30,000: PASS.** 9,900 dots
   drawn (4,950 lattice points × 2 lattices), read from the piece's own
   QA hook. For reference: 13,576 at 1280×900 and 20,328 at 390×844.
3. **Drag c to a corner measurably re-centers the pattern: PASS.**
   Simulated drag to (12, 12) via the piece's own pointer handlers
   (qa/harness.js): 41.35% of pixels differ from the default frame
   (channel delta > 12), against the required 15%. Re-centering
   evidence: a radial vermilion profile around the drag point in the
   dragged frame finds 8 evenly spaced bands (spacing ~131 px, peak
   fractions 0.25–0.33), and renders/drag-corner-720.png shows the bands
   as arcs centered on the corner. The same profile around (12, 12) in
   the default frame finds only irregular, weaker groupings (widths
   12–90 px, two peaks below 0.18). One honest caveat: the vermilion
   centroid barely moves (359.9, 353.1 → 360.2, 362.2), because
   corner-centered bands still span the whole frame; the centroid is
   the wrong instrument for this check and the radial profile is the
   right one.
4. **Frame one byte-identical across two renders of the same seed:
   PASS.** Two independent render-piece.js runs of the default frame at
   720×720 both give md5 a12696b58ae6323ada9172198b4829b3.
5. **At 390px wide the field is full-bleed and bands remain legible:
   PASS, with a wart.** Ink reaches all four edges of the 390×844
   render (dark/vermilion pixels in the outer 6px strips: top 130,
   bottom 278, left 704, right 815), and the rings around the center
   read clearly at thumbnail size. The wart: k is counted across the
   short side, so the tall frame stacks extra bands above the center
   that compress into near-horizontal stripes in the top third. The
   field still reads as one interference system, but the top of a tall
   phone frame is denser and less ring-like than the rest.

Forbidden-API check on the shipped index.html: no AudioContext, no
getUserMedia, no document.createElement, no OffscreenCanvas, no
ellipse, no Date.now / performance.now, no requestAnimationFrame call
at all (frame one and drag redraws are synchronous). Grep count: 0.

## Where the kept variant still falls short

- The bands read **hexagonal, not circular**. The radial field is round,
  but the hexagonal lattice's three axes bend the interference bands
  into rounded hexagons. I judge this a feature (it is the lattice
  family visibly colliding with the field, which is the brief's stated
  subject), but if round rings are wanted, this mechanism will not
  produce them without changing the lattice or pre-distorting the
  field.
- The vermilion does more work than the charcoal. Sub-threshold
  displacement weighting (radius and alpha ramps) is subtle at
  thumbnail size; the picture leans on the red bands. A stronger alpha
  ramp was not tried because seed 4 showed where more ink leads.
- Tall viewports compress extra bands into stripes at the far end from
  the center (criterion 5 wart, above). Counting k across the long side
  instead would fix phones and soften desktops; it was left as is
  because the brief fixes k as waves across the field, and the desktop
  and square reads are the stronger ones.

## Files

- index.html — the piece (default seed 1 = the kept variant).
- renders/kept-desktop-1280x900.png, kept-mobile-390x844.png,
  kept-thumb-720x720.png — the kept variant at the three QA sizes,
  rendered with no ?seed= argument (the default path).
- renders/rejected-seed4-720.png, rejected-seed5-720.png,
  rejected-seed7-720.png — the rejected regimes.
- renders/drag-corner-720.png — the kept variant after a simulated drag
  of c to (12, 12).
- qa/harness.js — renderer-mirror harness: reports seed, parameters,
  dot count; simulates a drag through the piece's own listeners.
- qa/measure.js — band counting (radial vermilion profile), pixel-diff,
  vermilion centroid, edge-strip ink check.
