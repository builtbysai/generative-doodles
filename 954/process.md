# The Line Is a Budget, calibration study

Ticket: calibration:line-budget, Bug DIR bug:000058. Study only, no gallery number, no publishing.

## Question

A fixed total length of ink, spent as straight segments: does the order of spending change what the picture is? Code decides ALLOCATION ORDER only.

## Mechanism

Seeded field of candidate segments on a jittered grid covering the full viewport. Pitch is min(W,H)/48. Each site is jittered up to 0.25 pitch in x and y from a seeded RNG (mulberry32, default seed 20261206, fixed call order: jx, jy, length per site, row-major). Segment length is pitch times (0.6 + 1.8 * rng()), so lengths run 0.6 to 2.4 pitch. Orientation comes from one smooth angle field, a pure function of grid position, two low-frequency sinusoids at about one to two cycles across the frame, so neighbouring segments nearly agree and the field reads as flow, not noise. One ink: deep pine green #1f4534 on warm bone paper #f1ecdd. No dots, no size or color variation beyond the priced length variation, no scene.

One ink, one paper tone. The pine green is a deliberate break from CAL2 near-black and CAL3 indigo on cream: it still reads as ink on paper, keeps the piece about the line rather than the color, and keeps the three studies distinguishable at a glance.

A fixed ink budget is a fraction of the total candidate length. The budget is spent in one of three orders: longest-first (candidates sorted by length descending), shortest-first (ascending), or field order (row-major generation order). A segment is drawn whole or not at all; spending stops at the first segment the remaining budget cannot afford. Query params: ?order=longest|shortest|field pins the order, ?budget= pins the budget fraction, ?seed= pins the RNG seed. Default order is shortest-first, default budget 0.35 (the best pick below). Watch-only still: no interaction, no motion. A deterministic still carries the question; motion would only distract from the order-versus-picture read.

Principle: allocation order authors survival, following study #992. Re-anchored in ig-inspiration/BRIEF.md: rule-based mark-making, one function, one ink, full image. No borrowed palette.

## Parameter variants compared

Budget fractions 0.25, 0.35, 0.45, and 0.65, each rendered in all three orders at 720x720 and inspected. The angle field was not re-smoothed: the first field already read as smooth flow at every budget, so no second smoothness was needed.

Budget 0.25: longest-first is sparse long strokes scattered across the frame, 401 drawn, the flow barely holding. Shortest-first is a dense fine flow field, 939 drawn, the strongest single image at this budget. Field order fills only the top quarter and leaves three quarters blank paper, 606 drawn. The three are maximally different, but the longest sibling is thin and the field sibling is mostly blank, so it reads as unfinished rather than as a picture.

Budget 0.35: longest-first is 579 loose long strokes, the flow clear and the frame fully a picture. Shortest-first is 1,195 fine strokes, the flow fully legible with two clear swirls. Field order is 840 strokes filling the top two fifths, the bottom three fifths blank. All three are unmistakably different pictures, and the two full-frame siblings both stand alone. This is the balance point.

Budget 0.45: longest-first 770 strokes and shortest-first 1,423 strokes are both strong full-frame flow fields, but at thumbnail size they converge toward the same picture and differ mainly in grain. Field order fills the top half, 1,087 strokes, still half blank.

Budget 0.65: longest-first 1,205 strokes and shortest-first 1,821 strokes are nearly the same picture at thumbnail size, a full-frame flow field in two grains. Field order fills the top three quarters, 1,556 strokes, with a blank band at the bottom. The order question stops being visible between the two sorted orders.

Winner: budget 0.35. It is where the three orders read most differently while every sibling still reads as a picture. Below it the longest sibling goes thin and the field sibling goes mostly blank; above it the two sorted orders converge into one picture.

## Best-frame pick

Best is shortest-first at budget 0.35. At thumbnail size it reads unmistakably as one complete flow field: the two swirls of the angle field are legible, the density is even across the frame, and the fine grain makes the rule visible, since every short stroke had to earn its place by being cheap. Longest-first at 0.35 is the runner-up: bolder and airier, but the strokes are isolated enough that the flow is harder to follow at thumbnail size. Field order at 0.35 is the honest third picture, a spent-out band, but it does not stand alone as a picture the way the two sorted orders do.

## How each sibling reads

Longest-first (579 drawn): loose long strokes spread over the whole frame. The picture is the skeleton of the field, long marks only, with air between them. It reads as the same flow seen from far away.

Shortest-first (1,195 drawn, best): dense fine strokes over the whole frame. The picture is the field itself, fully resolved. The two swirls read clearly at thumbnail size.

Field order (840 drawn): a dense flow band across the top two fifths, blank bone paper below. The picture is the budget running out in reading order. It is the most different of the three and the weakest as a standalone image.

The siblings visibly change what the picture is from identical material: skeleton, field, or spent band, from the same candidates and the same budget.

## QA measurements

Rendered from the actual piece with node ~/workspace/tools/render-piece.js at 1280x900, 390x844, and 720x720 for each order at the winning budget, and every render inspected visually.

Acceptance numbers at 720x720, seed 20261206, budget 0.35 of total candidate length:

| order | drawn | ink spent (px) | share of total candidate length |
|---|---|---|---|
| longest-first | 579 of 2,401 | 19,010 | 34.97 percent |
| shortest-first | 1,195 of 2,401 | 19,019 | 34.99 percent |
| field order | 840 of 2,401 | 19,017 | 34.98 percent |

Candidates at 720x720: 2,401 (49 by 49 grid). Total candidate length: 54,362 px. Budget: 19,027 px. The unspent remainder is 8 to 17 px per order, since spending stops at the first segment the remaining budget cannot afford. Same budget, same candidates, same size in every sibling.

Desktop 1280x900: best frame reads as a full-bleed flow field, swirls legible, nothing clipped. Phone 390x844: full-bleed field, flow reads in portrait, nothing clipped or detached. No rendering artifacts in any frame.

Determinism: best frame (shortest-first, budget 0.35, seed 20261206) rendered twice at 720x720, md5 7018bce876391d8369dc11c30d2dcd4d both times. The default render with no ?order= or ?budget= pin gives the same md5, so the default is the best pick. The stills longest.png, shortest.png, field.png, best.png are the 720x720 renders from the actual piece.

## Warts

The field-order sibling is mostly empty paper at every budget tried, and at 0.35 the bottom three fifths are blank. That is what row-major spending honestly does, but it reads as an unfinished image rather than a picture, and Bug may judge it a failed sibling rather than a third picture. Longest-first and shortest-first converge as the budget rises, so the order question is only visible at modest budgets. A few chance near-parallel pairs read as doubled strokes. The angle field's two swirls are fixed by the sinusoid frequencies, so a different seed changes the texture but not the large-scale composition. In portrait phone aspect the swirls elongate vertically; the flow still reads.

## Judge bar

Met, in my judgment. The best frame stands alone at thumbnail size as a complete flow field, and the three orders visibly produce three different pictures from identical material: skeleton, field, and spent band. Bug judges the images; this stays a study until he passes it.
