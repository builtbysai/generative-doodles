# No.936, Slant Rhyme (RN2, PP1320, study #270 rebecca-norris-webb)

Date: 2004 · 08 · 04

## Brief

Subject: the Slant Rhymes wall from M8, two small prints facing each other
across a wide white gap, and the machine that holds one print still while
offering its slant rhyme beside it.

Visual principle: pairs only, on a white gallery wall, never captioned. The
gap between the two prints is part of the work: it is the silence the rhyme
has to cross, and tapping it is how you refuse. Accepted pairs bank as small
diptychs in three waiting frames below; when the third frame fills, the wall
becomes a sequence of three small diptychs, and the sequence is the piece.

Computational mechanism: a deck of 80 procedural photographs in 20 kinds,
each with place, geometry, weather, era, and accent. A rhyme score requires
shared accent (color-held) and favors divergent content on five axes:
subject, weather, era, place, geometry. The machine offers the nearest
rhyme first; each rejection climbs one rung of the divergence ladder, so the
next pairing is strictly stranger. Kinds are never repeated on a wall while
fresh kinds remain. After each acceptance a new image is held still, so the
sequence holds three distinct pairs.

Artistic opportunity: the sequence, not the single frame, is the unit, and
the least obvious rhyme is the one that stays. The wall is the edit: three
small decisions, made slowly, in public.

Driver, in one sentence: the machine holds one small print still on a white
wall and offers its slant rhyme across a wide gap; the visitor taps the
proposed print to accept it or taps the gap to reject it and wait for a
stranger pairing, and after three accepted pairs the wall becomes a sequence.

## Acceptance criteria, measured

1. First frame is the prompt's canonical pair: harness at seed 936 holds
   the shutter and proposes the rooster, same red accent, different kind,
   divergence 3 of 5, score total 0.7875, good.
2. Rejection earns a better leap: at seed 936 the proposal climbs from
   divergence 3 (rooster) to 4 (poppy) after one rejection, same accent,
   different kind; on the window wall it climbs 2 to 5. A second rejection
   never falls below the prior divergence (4 to 4 at the top rung).
3. Exact-match pairs are never good: a sweep of 320 sampled image pairs
   found 0 good pairs with the same kind or a different accent; the minimum
   divergence of any good pair is 2.
4. Three accepts make a sequence: harness accepted three times; the phase
   changed to sequence with 3 banked pairs, each with a distinct held image
   and a distinct rhyme kind; tapping the wall then started a new wall
   (wall 1, held window, fresh proposal, leap reset).
5. Tap zones work as drawn: tapping the right panel accepted (banked count
   1); tapping the gap rejected (banked count stayed 1, leap rose to 1,
   new proposal offered).
6. First frame deterministic: two 1280x900 renders with seed 936 are
   byte-identical (md5 7225b84a21aadc085dbdf0e63cf361a7). Seed 417 opens
   well-formed with a different held image (rooster) proposing the shutter,
   divergence 3.
7. Renders inspected at 1280x900, 390x844, and 720x720: caption legible at
   all three sizes, no overlap, no clipping, gap 192 px at 1280 (15 percent
   of width), panels inside the viewport at all sizes.
8. Poster 720x720, 13,956 bytes, under the 150 KB target; PNG signature
   verified and read back visually. Rendered with ?poster=1 (caption, gold
   frame, glyphs, and strip suppressed); it shows the accepted shutter and
   rooster pair settled side by side.

## Variants tried

V1: held image from a flat seed hash, first proposal the maximum-divergence
rhyme. Dropped: the first offer was already the strangest, so a rejection
could not earn a better leap, and the first frame paired two green rainy
scenes (hedge and fern) that read as one picture twice.
V2: divergence ladder (nearest rhyme first, one rung per rejection), seed
936 pinned to the shutter so the first frame is the prompt's own example
pair, three empty waiting frames below the pair. Chosen.
V3: fixed a layout bug where the panel origin was computed before the
phone width cap, which pushed the left panel off screen at 390x844;
tightened the rooster's tail into two curved feathers and moved the strip
closer under the glyph row.
V4: the third accepted pair repeated the poppy kind (only two red kinds
exist, so one held image cannot yield three distinct rhymes). Fixed by
advancing the held image after each acceptance: within a round the held
image never moves, but the sequence now holds three distinct pairs
(shutter and rooster, heron and dusk, lamp and window).

## Warts

- The scenes are flat and deliberately simple; at small sizes the rooster
  reads as a red bird rather than a rooster, and the heron's legs are thin
  lines that nearly vanish at strip scale.
- The window scene's figure is a plain dark silhouette; the rain streaks
  are the only thing that says weather.
- On tall phones the white wall between the strip and the caption is a
  wide empty band; it reads as gallery wall, but it is a lot of nothing.
- The gold frame on the proposed print is the only signal that a verdict
  is awaited; a visitor who misses the hint may not know the gap is
  tappable.

## Interaction

Tap the proposed print (or the filled check disc below it) to accept the
pairing. Tap the white gap between the prints (or the open cross disc in
it) to reject it and wait for a stranger pairing. After three accepted
pairs the wall becomes a sequence; tap anywhere on the sequence for a new
wall. Never click-to-reload; there is no reload control. No audio.

?seed=N selects the held image and the deck (default 936, which holds the
red shutter). ?poster=1 renders the first accepted pair settled, without
caption or controls.

Gallery note: Tap the proposed print to accept it, or tap the gap to reject
it and wait for a stranger rhyme; after three accepted pairs the wall
becomes a sequence.

Caption: No.936 · Slant Rhyme, 2004 · 08 · 04, "Tap to accept or reject the
pairing." (In the sequence state the hint reads "Three pairs, one sequence.
Tap for a new wall.")
