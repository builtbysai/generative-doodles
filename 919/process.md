# No.919 - The Same Street, Every Day - process notes

Study #268 dante-sisofo, prompt DS1 / PP1303. Date 2004 · 07 · 18.
Gallery note: "One locked street corner, years of crossings. The crowd hurries past at full speed while one slow walker crosses at a quarter of it, day after day. Watch only."

## Driver (one sentence)

A fixed locked street plate whose time parameter drives procedural pedestrians at quarter speed, seasonal light and wardrobe cycling, while one slow walker crosses at 75% slower than the crowd, so time, not the street, is the subject.

## The piece

One locked camera on one mundane corner: sky band, two facades meeting at a corner seam, storefront awning, sidewalk, asphalt, six white zebra bars that never change. The crowd crosses left and right at full pace, each figure motion-blurred with fading ghosts; the slow walker is the tallest figure on the plate, drawn sharp with a hat, a long coat, and a cane, always left to right, one crossing per day plus a short off-screen pause. Days run 20 seconds: dawn is cool and dim, noon bright, dusk warm; seasons change every two days (spring, summer, autumn, winter) and the wardrobe follows; weather is deterministic per day (clear, overcast, rain with streaks and umbrellas). The one sunlit highlight is a single warm shaft raking the facade corner; it tracks the sun and fades in cloud and rain. Watch-only, no tap, no drag, no audio. This is a locked plate, not a route: nothing pans, nothing is scheduled as a parade.

## Acceptance criteria, measured (seed 919, node harness /tmp/qa919.js)

(a) The slow walker moves at exactly one quarter of crowd speed: the speed-ratio hook returns 4.0; measured live over one second, a crowd pedestrian covers 248.43 px against the walker's 60.80 px, ratio 4.086, inside the crowd's own 0.88 to 1.12 speed-jitter band (expected 3.52 to 4.48). Crowd crossing 5.89 s, slow crossing 23.58 s, about one 20 s day. PASS.
(b) Frame one is fully composed at a fixed phase and deterministic: pixel hash of frame one rendered twice is identical (27918adb4ce4e6be both runs). At t = 0 the walker is at 20% of his crossing, 5 crowd figures are mid-crossing, dawn light. PASS.
(c) Seasons cycle: season at t = 0, 40, 80, 120, 160 s is 0, 1, 2, 3, 0, a full cycle in 160 s with a 40 s season (two 20 s days). PASS.
(d) Weather varies by day and the walker changes each crossing: days 0 to 7 read clear, clear, overcast, overcast, clear, clear, clear, rain. Crossing 0 vs crossing 1: shade 23 to 26, coat length 0.72 to 0.70, crossing number 0 to 1. PASS.
(e) Light changes across one day: sky pixel at dawn t = 0 is 83/84/84, at noon t = 10 is 134/134/134, at dusk t = 19 is 95/93/90 (dim, slightly warm). PASS.
(f) Crowd present at every sampled time: 5 figures at t = 0, 5 at t = 5, 6 at t = 10; the walker is visible mid-crossing at t = 10 (x = 818 of 1280). PASS.
(g) ?seed= keeps its documented meaning: seed 42 frame-one hash 8fe37ae94c3c522b differs from seed 919. PASS.

Fixed first-frame phase: t = 0, dawn, day 0, spring, walker 20% across, crowd mid-crossing. The loop runs ambient time from t = 0 onward; reduced-motion visitors keep the frozen t = 0 frame. An optional ?t= deep-link sets the starting clock (used for the poster render); it defaults to 0 and changes nothing about the piece.

?seed= meaning: the seed (default 919) lays out the facade windows, the crowd, the grain, the weather sequence, and the walker's wardrobe; a different seed gives a different crowd and different days on the same corner.

## Variants compared

- V1 (shipped, revised): crowd 0.190 widths/s, day 20 s, 3 ghosts, spawn interval 1.05 s, grade 1.00. Balanced density, blur reads as blur.
- V2: crowd 0.150, day 30 s, 5 ghosts, interval 1.0 s, grade 1.25. Denser crowd, but the 5 ghosts at full strength read as a queue of pale extra people, not motion blur; the longer day makes the light cycle feel sluggish.
- V3: crowd 0.240, day 16 s, 2 ghosts, interval 1.7 s, grade 0.80. Too sparse: 3 to 4 figures at a time, the street reads empty and the sameness has nothing to accumulate against.

Refinements after the first V1 render (all from visual inspection, not from the algorithm): the coat started at the waist, leaving a gap between head and body, so figures read as floating heads; the caption scrim covered only two of its three lines; the slow walker was crowd-sized and half-clipped at the left edge, so he got a taller scale (0.135u, clearly the tallest figure), a 20% start phase, an always-on hat, and a cane; ghost alphas now fade 0.09 / 0.05 / 0.025 so they read as blur; the sunlit highlight changed from a beige slab over the windows to a vertical warm shaft at the facade seam; window rows moved up so the awning no longer hides them.

## QA renders inspected

- 1280x900 (frame one, dawn): composition holds, plate legible with the scrim covering all three lines, walker with cane is the clear hero at left, crowd figures read as people with faint blur trails, sun shaft muted at dawn. PASS.
- 1280x900 (t = 10, noon): sky bright, sun shaft warm and clearly the one highlight, walker mid-crossing with cane, six crowd figures around him. PASS.
- 390x844 (frame one): full-bleed vertical crop, all elements present, plate legible, walker visible at left. PASS.
- 720x720 (t = 10): clean square crop, walker and crowd and sun shaft all read at thumbnail size. PASS.
- Poster thumb.png: 720x720, 48,175 bytes (under the 150 KB target), decodes, rendered from the actual piece at t = 10 (noon, walker mid-crossing). No added text, badges, or UI chrome beyond what the piece renders.

## Deviations from the prompt

- The walker carries a cane. The prompt does not name one, but the piece needs the slow walker to be unmistakable among the blurred crowd at a glance, and the cane does that without changing the mechanism.
- The sunlit highlight is a warm shaft on the facade corner rather than a patch on the street: the facade is where the light is visible in every season and weather, and the shaft tracks the sun across the day.
- ?t= is an extra deep-link parameter (default 0). It exists so the poster and QA can sample a developed frame; it does not change the piece's behavior for visitors.

## Warts noticed

- Figures are stylized silhouettes (round heads, trapezoid coats, stick legs); at desktop size the crowd still leans slightly uniform, though hats, coats, and lane depth vary them.
- The storefront glass is a flat grey slab; the awning stripes above it are the brightest white on the facade and can read as lit windows at first glance.
- The sky band is a flat grey with no clouds; the light grade does all the time-of-day work, so dawn and overcast days can look similar until the rain or the sun shaft gives them away.
- The walker's stride is a slow leg swing tied to crossing progress, so his feet do not strike the bars in a strictly natural cadence; at his speed it reads as deliberate rather than wrong.
