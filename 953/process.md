# Survival Is a Ranking, calibration study

Ticket: calibration:survival-ranking, Bug DIR bug:000054. Study only, no gallery number, no publishing.

## Question

Equal marks, fixed size, fixed ink: when only the top-ranked marks inside a moving relevance window may exist, does the figure read as the window's shape or as the ranking's memory? Code decides ranking only.

## Mechanism

Jittered square grid of sites covering the full viewport. Pitch is min(W,H)/56. Each site is jittered up to 0.35 pitch in x and y from a seeded RNG (mulberry32, default seed 20261206, fixed call order: jx, jy, rank per site, row-major). One dot radius everywhere: 0.42 times pitch. One ink: indigo #2c3a87 on cream paper #f6f2e7. No size variation, no color variation, no scene.

Each dot carries a fixed seeded rank in [0, 1). Relevance is one gaussian window centred at (0.56W, 0.42H), so the figure sits slightly right of centre and above middle:

g(x) = exp(-r^2 / (2 * s^2)), with s = sigma * min(W,H)

The admission line is t(x) = 1 - g(x). A dot is drawn if and only if rank >= t(x). Near the window centre g is close to 1, the line is close to 0, and nearly all dots survive, so the dense figure is the window's shape. Far away g is close to 0, the line is close to 1, and only the very top-ranked dots survive, so a sparse persistent ghost is the ranking's memory. The same high-rank dots are the survivors in every sibling, because rank and position are fixed per site and only sigma moves.

The one variable is window width sigma, in units of min(W,H). Query param ?sigma= pins sigma; ?seed= pins the RNG seed. Default sigma is 0.20 (the best pick below). Watch-only still: no interaction, no motion, no breathing. A deterministic still carries the question; the orbit is fixed at one phase, and motion would only distract from the window-versus-memory read.

Principle: survival by relevance ranking, not by size or count, following study #988. Re-anchored in ig-inspiration/BRIEF.md: rule-based mark-making, one function, one ink, full image. No borrowed palette: the indigo on cream is a neutral single ink, not a reference palette.

## Best-frame pick

Best sigma is 0.20. At thumbnail size it reads unmistakably as one dense figure held together by survival: a firm core, a graded edge that dissolves into the field, and a sparse ghost of top-ranked dots spread across the whole frame, so both halves of the question are visible at once. The core is plainly dot-built, not a solid mass, and the ghost dots are the same survivors that persist in the narrow sibling. That is the question answered in one frame: the window shapes the figure, the ranking remembers it.

In-between sigmas 0.14, 0.17, and 0.24 were also rendered and compared. At 0.14 the figure is tighter and the ghost too thin to read as memory; at 0.24 the figure is already loosening toward noise. At 0.28 the figure is barely holding. So 0.20 is the balance point, and it is one of the three priced siblings.

## How each sibling reads

sigma 0.10 (narrow): a compact dense core with a thin sparse halo. The figure follows the window closely; the ghost is faint, only the very top ranks showing outside the core. Correct floor for the range: it shows the window dominating and memory barely visible.

sigma 0.20 (medium, best): the core holds firmly, the edge grades into the field, and the ghost is visible across the whole frame. Window and memory are both legible, and the tension between them is the image.

sigma 0.38 (wide): nearly the whole field survives, so the figure dissolves into near-uniform noise. The ranking's memory is everywhere and the window's shape is nowhere. Correct ceiling for the range: it shows what happens when the window admits almost everything, the figure stops being a figure.

The siblings visibly change whether the figure follows the window or remembers the ranking, from window-dominated at 0.10 to memory-everywhere at 0.38.

## QA measurements

Rendered from the actual piece with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, and 720x720 for each sigma (0.10, 0.20, 0.38), and every render inspected visually.

Dark pixel share at 720x720 (pixels darker than mid grey): sigma 0.10: 3.6 percent; sigma 0.20: 13.3 percent; sigma 0.38: 30.4 percent. Approximate dots drawn at 720x720 (from ink area, allowing for overlap): sigma 0.10 about 200 of 3,249 sites; sigma 0.20 about 750; sigma 0.38 about 1,720. Total ink rises steeply with sigma because a wider window admits far more dots; that is inherent to the admission rule, not a bug. At 720x720 the grid is 57 by 57 sites (3,249 sites).

Phone 390x844: full-bleed field at every sigma, figure slightly right of centre and above middle, nothing clipped or detached. Desktop 1280x900: figure reads clearly at 0.10 and 0.20; at 0.38 it correctly reads as near-uniform field. No rendering artifacts in any frame.

Determinism: best frame (sigma 0.20, seed 20261206) rendered twice at 720x720, md5 4aebd912db884a7dae67b72082f92627 both times. The default render with no ?sigma= pin gives the same md5, so the default is the best pick.

## Warts

The figure is a plain gaussian blob, the most obvious shape the window could make. A less literal window shape (an off-axis band, a ring) would test the question harder, but the brief prices one moving gaussian window, and the round figure keeps the read about ranking alone. At sigma 0.38 the image is close to uniform noise and, seen alone, would not read as a figure at all; that is the priced ceiling doing its job, not a defect. A few chance pairs of ghost dots read as small accidents in the far field at every sigma; at 0.10 the halo is sparse enough that one such pair near the top edge draws the eye. The indigo is darker and cooler than CAL2's near-black, which was the intent, but at thumbnail size the two studies could still be mistaken for each other at a glance.

## Judge bar

Met, in my judgment. The best frame reads as a figure held together by survival at thumbnail size, and the siblings visibly change whether the figure follows the window or remembers the ranking. Bug judges the images; this stays a study until he passes it.
