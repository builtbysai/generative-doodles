# Density Figure, calibration study

Ticket: calibration:density-figure, Bug DIR bug:000046. Study only, no gallery number, no publishing.

## Question

Equal marks, fixed size, fixed ink: when does a field of them stop reading as uniform noise and start reading as one figure? Code decides density only.

## Mechanism

Jittered square grid of sites covering the full viewport. Pitch is min(W,H)/56. Each site is jittered up to 0.35 pitch in x and y from a seeded RNG (mulberry32, default seed 20261205, fixed call order: jx, jy, presence roll per site, row-major). One dot radius everywhere: 0.42 times pitch. One ink: near-black #1a1a1a on warm paper #f4f1ea. No size variation, no color variation, no scene.

Presence probability at a site, with r the distance from the jittered dot to the field center:

p(r) = p_bg + (p_max - p_bg) * exp(-(r/R)^k)

with p_bg = 0.06, p_max = 0.92, R = 0.30 * min(W,H), field center at (0.5W, 0.44H), so the figure sits slightly above middle. The one variable is falloff steepness k. Query param ?k= pins k; ?seed= pins the RNG seed. Default k is 1.8 (the best pick below). Watch-only still: no interaction, no motion, no breathing. A deterministic still carries the question; motion would only distract from the density read.

Principle: tone from count, not size, following studies #985/#987. Re-anchored in ig-inspiration/BRIEF.md: rule-based mark-making, one function, one ink, full image. No borrowed palette: the near-black on warm paper is neutral ground, not a reference palette.

## Best-frame pick

Best k is 1.8. At thumbnail size it reads unmistakably as one dense disc emerging from sparse noise, and the edge still dissolves into the surrounding field rather than cutting off. The center stays visibly dot-built, not a solid mass, so the figure is plainly made of the same marks as the noise around it. That is the question answered in one frame: the same marks, denser, become a figure.

## How each sibling reads

k 0.6 (gentle): near-uniform noise with only a faint central thickening. The figure barely holds; at a glance the field reads as noise. Correct floor for the range: it shows the question has not yet tipped.

k 1.2: a soft disc emerges, edge dissolving into noise. The figure reads at thumbnail size but stays tentative; this is the emergence itself, and the runner-up for best.

k 1.8 (best): the disc holds firmly, edge still graded, center dense but dot-built. The strongest figure that still reads as emerging from noise.

k 2.4 (steep): a crisp disc with a hard edge and a near-solid core. The figure is unambiguous, but it stops emerging and starts sitting on the noise like a pasted blob. The steep end of the range, useful as contrast, not as the pick.

The siblings visibly change how strongly the figure holds, from barely-there at 0.6 to pasted-on at 2.4.

## QA measurements

Rendered from the actual piece with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, and 720x720 for each k (0.6, 1.2, 1.8, 2.4), and every render inspected visually.

Dark pixel share at 720x720 (pixels darker than mid grey): k 0.6: 18.3 percent; k 1.2: 16.8 percent; k 1.8: 15.9 percent; k 2.4: 14.8 percent. Total ink falls as k rises because steeper falloff thins the field faster than it densifies the center; that is inherent to the formula, not a bug. At 720x720 the grid is 57 by 57 sites (3,249 sites).

Phone 390x844: full-bleed field at every k, figure slightly above middle, nothing clipped or detached. Desktop 1280x900: figure reads clearly at every k except 0.6, where it is correctly faint. No rendering artifacts in any frame.

Determinism: best frame (k 1.8, seed 20261205) rendered twice at 720x720, md5 d6a1397d5d7563535839bd1c5213b86c both times. The default render with no ?k= pin gives the same md5, so the default is the best pick.

## Warts

The disc is a plain circle, the most obvious figure the field could make. A less literal figure shape (an off-center mass, a band) would test the question harder, but the brief prices a radial falloff field, and the circle keeps the read about density alone. The k 2.4 core is close to solid black at thumbnail size; if Bug finds it reads as a blob rather than a dense field, that sibling has done its job as the steep end and needs no fix. Background dots at p_bg 0.06 are sparse enough that a few random clumps read as small accidents; at k 0.6 the whole field is clumpy enough that the figure competes with chance clusters.

## Judge bar

Met, in my judgment. The best frame reads as a figure emerging from noise at thumbnail size, and the siblings visibly change how strongly the figure holds. Bug judges the images; this stays a study until he passes it.
