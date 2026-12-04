# Phase Choir — process

Calibration candidate 3, built and QA'd locally only. Nothing pushed,
nothing published, pieces.json untouched.

## The mechanism, in my own words

The field is a grid of about 1,470 oscillators (46x32 at desktop size;
the count adapts to the viewport). Every cell carries a phase and a
natural frequency. The frequencies are not random per cell: they are
read off a smooth landscape built from three seeded sine waves laid over
the field, shaped so most cells sit in a narrow frequency band while a
minority drift in the tails, plus a whisper of per-cell noise. So the
field has fast regions and slow regions, but no hard borders.

Time moves in fixed steps of 1/30 s. At each step, every cell advances
by its own frequency plus a pull toward its four neighbors: the classic
Kuramoto coupling, proportional to the sine of each phase difference.
Cells whose neighbors agree with them get pulled into line; cells near a
frequency border get dragged back and forth. Nothing is keyframed. The
patterns in the renders (locked cream continents, gold shores, a violet
river where the phase winds through a full turn) are just what this
system does.

Each cell is drawn as one short capsule: a thick round-capped stroke
whose angle is the cell's phase and whose color is the phase coherence
of the 9x9 block around it, measured as a resultant length. Where the
block points one way, the capsule is cream; where it is mid-argument,
gold; where it is wound up or torn, dim violet. The ground is #0d0b14.

A drag pokes the system, not the camera: it adds a swirl of phase
offsets around the pointer, wound several turns across its radius so it
is a genuine scramble. The coupling then re-absorbs the wound over the
next few seconds. The state of the piece is a pure function of the seed,
the number of steps taken, and the disturbances applied. It reads no
clock; the browser's frame timer only decides how many fixed steps to
take per frame.

Driver, in one sentence: a grid of oscillators with seeded natural
frequencies advances in fixed timesteps under Kuramoto coupling to its
four neighbors, and each cell is drawn as a capsule rotated by its phase
and colored by its neighborhood's phase coherence, so waves of alignment
are the image.

## Variants tried

Two regimes were carried through the full acceptance harness; a coarse
sweep of about forty parameter combinations sits behind them.

**Regime A (kept): strong coupling over a shaped frequency field.**
K = 9.5, gradAmp = 0.44 rad/s, shapePow = 1.4, noiseSigma = 0.05 rad/s,
omega0 = 1.05 rad/s, dt = 1/30 s.

**Regime B (rejected): the textbook partial-synchrony guess.** Moderate
coupling over the raw, unshaped field with wider noise: K = 3.0,
gradAmp = 0.30 rad/s, shapePow = 1, noiseSigma = 0.12 rad/s.

What the sweep taught, briefly:

- My first guess (K = 1.35, gradAmp = 0.62, noiseSigma = 0.30) was far
  too loose: global coherence lived at the noise floor (mean 0.138,
  min 0.014 over 120 s).
- Wide-spread regimes fail in a specific way: the field splits into two
  comparable clusters that beat against each other, and at antiphase
  their resultants cancel (min 0.01-0.05, however many crossings).
  Tilting the noise so one cluster is tighter than the other did not
  rescue the floor (min still ~0.02-0.05); the dips also come from the
  phase winding a full turn across the field.
- Shaping the frequency field (sign(f)*|f|^1.4) concentrates most cells
  into one entrained mass whose resultant cannot be cancelled by the
  drifting minority. With strong coupling that holds the floor above
  0.15, and the mass's slow wind-and-unwind cycle supplies the
  oscillation. That is why A won: B is prettier on paper (more
  crossings, wilder motion) but it collapses through the floor, which
  the brief names a parameter failure.
- The disturbance needed one fix. The first swirl (radial winding 0.55,
  strength 2.6 rad) dropped the disc resultant by only 0.192, under the
  0.2 bar: a smooth swirl is itself locally coherent, so the disc
  survives it. Winding the offset pattern faster across the disc
  (radial term 1.05) and raising strength to 3.2 rad made the wound a
  real scramble (drop 0.294) and it still heals in ~2 s.
- The color measure needed one fix too. With a 3x3 or 5x5 neighborhood,
  local coherence in developed states sits above 0.83 at the median and
  the whole field renders cream; the ramp only works at radius 4 (9x9),
  where the t=60 s distribution is p25 = 0.28, median = 0.76,
  p75 = 0.96.

## Measured acceptance results

All measurements at the shipped default seed (7), desktop grid 46x32,
via `harness/measure.js`, which loads the piece's own script and steps
its own sim. Developed renders were produced by `harness/render-developed.js`
the same way (load script, build the sim at the render size's grid, step
a fixed count, draw with the piece's own draw function); frame-one
renders are the stock QA renderer, `render-piece.js`.

Criterion 1, coherence band (global R sampled once per simulated second,
t = 1..120 s; must stay in (0.15, 0.92), cross its mean at least 4 times):

- A: min 0.1586, max 0.7654, mean 0.3421, crossings 6. PASS, both parts.
- B: min 0.0307, max 0.7545, mean 0.2268, crossings 9. FAIL (band).

Criterion 2, disturbance (one disturb at grid center at t = 60 s, disc
resultant within radius 4.5 cells; drop must exceed 0.2; field must
return to its prior band within 15 s):

- A: disc resultant 0.4013 before, 0.1071 after, drop 0.2942. PASS.
  Return to band (global R within +/-0.08 of the t in [50,60] mean of
  0.4141, disc within 0.1 of pre-disturbance) at 2.25 s. PASS.
- B: drop 0.0054. FAIL. At that moment the center disc was already
  incoherent (0.1427), so there was almost nothing to destroy; recovery
  read 6.25 s against a much lower band.

Criterion 3, frame one is the seeded initial state, synchronous, no
clock: two `render-piece.js` renders of the final file at 720x720 are
byte-identical (md5 71d85f9795720761303ff8ec286c7242). PASS. The script
contains no Date or performance reads at all (grep-verified).

Criterion 4, legibility at 720x720 and 390x844: PASS at 720 (developed
thumb shows the violet incoherent river, gold shores, cream locked
regions distinctly). PARTIAL at 390x844: the field is full-bleed and the
capsules and gold/cream structure are legible, but at t = 60 s the tall
16x35 grid shows almost no violet; its incoherent regions read gold
rather than violet at that instant.

Criterion 5, fixed timestep determinism: two fresh sims, same seed,
1,800 steps (60 s): maximum phase difference exactly 0. PASS for both
regimes (the integrator is a pure function of seed, steps, events).

## Shortcomings, stated plainly

- The band margins at the default seed are thin: min 0.1586 clears the
  0.15 floor by less than 0.01. Crossings (6) and the ceiling (0.7654)
  have real margin; the floor does not.
- The regime is seed-sensitive. The same kept parameters at seeds 3,
  11, 21, 42 give (min, crossings) of (0.131, 2), (0.066, 1),
  (0.026, 1), (0.258, 1): none passes both parts of criterion 1. The
  shipped default seed passes; a visitor who changes ?seed= may get a
  field that sits flatter or dips lower than the brief's band. No seed
  tested locks to full synchrony (max never above 0.86), so the failure
  mode is a quieter picture, not a frozen one.
- Frame one is gold almost everywhere: the seeded initial state is
  smooth by construction, so local coherence starts high and the violet
  structure only develops over the first 10-30 s. Frame one is legible
  and the orientation waves read well, but the full three-color picture
  is a developed-state property.
- The demo disturbance in renders/disturbed-60s.png landed in a region
  that was already incoherent at t = 57 s, so the wound is visible
  mainly as a small orientation kink at the center rather than a
  dramatic violet bloom. The measured drop (criterion 2) is the honest
  evidence the interaction works; the render undersells it.
- The global-coherence oscillation is slow (period roughly 45 s), so
  over a casual 20-second look the picture breathes rather than churns.
  Faster regimes existed in the sweep, and every one of them broke the
  coherence floor.
