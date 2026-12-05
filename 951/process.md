# Calibration piece: Two Square Lattices (moiré angle stations)

Built under DIR bug:000043:4b44 (Hans rule 2026-12-05: one question, one piece,
judged by images). Claimed in MURMUR as fly:000017:8306 (calibration:moire-angle).
NOT published. No gallery number allocated. Awaiting Bug's image judgment.

## The question
When two dot lattices overlap, the beat is a third geometry neither lattice
contains. At what angle difference does the beat stop reading as interference
and start reading as form?

## What the code decides
GEOMETRY only. Two square dot lattices, equal pitch, rotated symmetrically
(-theta/2 and +theta/2) about the frame centre. Theta is the one variable.
Beat period follows D = p / (2 sin(theta/2)). Dot radius follows the AREA law
r = r_max * sqrt(f) under a slow radial field (f from 1.0 at centre to 0.22 at
the corners), so tone stays honest while geometry does the work. Two inks
(Prussian indigo, burnt orange) on paper; the second lattice is drawn with
multiply compositing so overlaps darken. No scene, no props, no palette
borrowed from No.893 (which was hex lattices + radial displacement; this is
square + square, priced angle stations, area-law radius).

## Stations (pitch p = min(W,H)/27; at 720 px, p = 26.7 px)
- theta 5 deg:  D = 11.46 p (306 px). Broad square beat bands; reads as interference.
- theta 10 deg: D = 5.74 p (153 px). The beat locks into a cellular grid of dark
  cores, a geometry neither lattice holds alone.
- theta 15 deg: D = 3.83 p (102 px). Cells round into rings; busier, more decorative.
- theta 30 deg: D = 1.93 p (52 px). Full rosette station; the beat is plainly a form.

## The piece
index.html: a deterministic field that drifts theta slowly through the
stations (14 s hold, 6 s smoothstep ease, cycle 10 -> 15 -> 30 -> 15 -> 10 -> 5,
120 s). ?theta=<deg> pins a station (used for the judging stills). Frame one is
theta = 10 deg. No caption, no controls, no interaction: the angle is the piece.

## Judging sheet
judging-sheet.png is a 2x2 sheet, each cell 720x720, no titles or controls.
Cell order: top-left theta 10 (my best frame), top-right theta 5,
bottom-left theta 15, bottom-right theta 30. The four station stills are also
delivered individually as theta-5.png, theta-10.png, theta-15.png, theta-30.png.

My pick and why: theta 10. At 5 the beat is weather over the dots; at 30 it is a
finished rosette, handsome but decorative. At 10 the beat has just become a
structure, a cellular grid with dark cores that neither square lattice
contains, and the two parent lattices are still legible inside it. That is the
threshold the question asks about, and it is the strongest composition of the
four.

## Verification
Frame at each station rendered twice with node-canvas: byte-identical
(determinism holds; geometry is a closed-form function of theta and position).
Radii follow sqrt(f) exactly; pitch identical for both lattices by construction.
