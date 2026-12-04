# Second Exposure — process

No.896, prompt CL2 / PP1280, study #265 calvin-leon. Gallery date
2004 · 06 · 25. Built and QA'd locally, staged only; nothing pushed.

## Driver

One seeded abstract room field is printed four times as translucent
film-negative layers, each slightly misregistered and cooling in hue,
and the layers breathe in and out of registration while a drag lets the
viewer re-register the stack by hand, so the edit itself is a second
exposure.

## Mechanism

The field is built once from a mulberry32 PRNG (default seed 896,
`?seed=` overrides) in normalized coordinates: 62 shapes comprising a
tall bright light panel, a wide low table-like block, six to eight
blocky shapes, five to seven figure-like silhouettes (a rounded vertical
body and a head, stored as one compound shape sized in short-side units
so proportions survive any aspect ratio, with a minimum horizontal
separation so figures never merge), an anchor cluster of twenty small
ellipses piled low in the frame plus three strays, and twenty-six dust
specks. The ground is a warm tungsten brown (#1f130c) with three glow
pools drawn as nested ellipses in small alpha steps so their edges fall
off softly.

The field is then drawn four times with `screen` compositing. Layer
alphas are 0.50 / 0.44 / 0.36 / 0.29 and each layer's palette cools from
tungsten orange through rose and mauve to a grey-mauve. A layer's total
offset is the sum of three closed-form terms: a base misregistration
(measured magnitudes 9.04, 10.49, 6.23, 9.44 px at the 720 px reference
scale, inside the brief's 4–14 px band), a breathing term (sine in both
axes, amplitudes 5.00 / 4.31 / 4.75 / 4.23 px), and the viewer's drag
offset weighted per layer (0.15 / 0.45 / 0.75 / 1.0), so a pull moves
the top layers most and genuinely changes the registration rather than
panning the picture. Layers 1 and 2 are an enforced pair: if either's
total offset magnitude falls below 2 px it is rescaled to exactly 2 px
along its current direction, so the stack can never perfectly register.

The breathing period is 20 s in both axes rather than the brief's
~24 s, chosen because 20 divides 60 exactly and the loop seam closes
bit-for-bit; the drift reads the same at either period.

## Interaction

Drag, earned: the drag is the piece's subject (re-registering the
stack), not a camera move. Pointer position is recorded as timestamped
events; the drag offset at any time is a closed-form function of the
event list, so renders stay reproducible. While held, the offset is the
pointer's displacement from the press point (plus any eased remainder
the press interrupted). On release it eases back to the breathing
baseline over 2 s with a quadratic ease-out: measured on a 60 px pull,
the offset is 60.00 px at release, 15.00 px at +1 s, 0.00 at +2 s.
Hint text "drag to re-register" sits small at bottom right; the caption
plate at bottom left reads "No.896 – Second Exposure" / "2004 · 06 · 25".

## Measured acceptance results

All measurements on the final file, via a Node harness that loads the
piece's own script and calls its own draw and offset functions, plus
the stock QA renderer `render-piece.js`.

1. Frame one byte-identical: two `render-piece.js` renders at 720x720
   are byte-identical (md5 07b8893d805e0dee2eecceac22ff4715), and the
   staged thumb.png matches that md5. Frame one is drawn synchronously
   at draw(0) before any animation starts. PASS.
2. Simulated drag: a held 60 px drag at t = 0 changes 235,328 of
   518,400 pixels (45.40%, channel delta > 2) against the undragged
   frame; the bar is 15%. PASS. The held-drag still was inspected
   visually: layers separate differentially, the cool layer trailing
   furthest, exactly the de-registration the brief asks for.
3. Minimum offset: sampled every 0.05 s over t = 0..60 (1,201 samples),
   the four layer-offset magnitudes never all fall near zero (count of
   all-below-0.5 px samples: 0); at every sample all four layers are in
   fact at or above 2 px (minimum count of layers ≥ 2 px: 4; minimum
   enforced-layer magnitude 3.34 px; minimum second-largest magnitude
   7.88 px). The 2 px enforcement never even has to fire at the default
   seed; it is a guarantee, not a crutch. PASS.
4. Loop seam: the frame rendered at t = 60 is byte-identical to the
   frame at t = 0 (PNG buffers compare equal), because the 20 s
   breathing period completes whole cycles and the drag state is empty.
   PASS.

Legibility: frame one rendered and inspected at 1440x900, 390x844 and
720x720. At all three sizes the stack reads as ghosted multiples of one
field — the same figures, blocks, panel and can pile repeated with warm
fringes on one side and cool fringes on the other — not as unrelated
shapes. On the tall phone frame the field stays full-bleed and the
figure proportions hold (short-side sizing); the composition's center
of weight sits mid-frame with open ground above and below.

## Deviation note

The prompt's photographic basement-party scene (a real room, real
people, a real pile of cans) is realized as an abstract layered field
per the creative-direction reset: rounded vertical forms stand in for
the figures, one bright panel for the room's light, and a low cluster
of small bright ellipses for the pile of cans. Nothing in the piece is
a literal illustration of the scene; what carries over is the source
photograph's structure — warm tungsten light, bodies in a room, one
bright low anchor — and the prompt's own mechanism, the double
exposure, which is the piece's actual subject.

## Shortcomings, stated plainly

- The figures read as a fairly even row of bottle-like forms; the
  shared floor band and the separation rule make the lineup more
  regular than a real room's scatter. The ghosting carries the piece,
  but the field itself is tidier than the brief's messy room.
- The breathing is subtle: amplitudes around 4–5 px on a slow 20 s
  cycle register as a drift you notice over ten seconds, not a pulse.
  That is the brief's register, but a quick glance may read the piece
  as static until the drag is tried.
