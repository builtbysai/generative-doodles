# No.917 – Canon P / Nikon F5 – process notes

Study #267 nazir-wayman, prompt NW7 / PP1301. Date 2004 · 07 · 16.
Gallery note: "The same corner through three cameras: quiet Canon P, loud Nikon F5, sharp Contax G2. Drag to move, tap to fire the shutter."

## Driver (one sentence)

A subject-warily state machine driven by shutter loudness per camera over one fixed corner (Broad and Walnut): quiet taps accumulate candid frames, loud taps make figures turn and leave, and the Contax appears once per round for one sharp golden-hour frame.

## The piece

One fixed street corner, three render lanes that never share a grade. Canon P: quiet B&W, soft grain, everyone faces the camera. Nikon F5: hard contrast B&W with shutter-flash whites; each tap raises wariness, figures turn away and drift out of frame. Contax G2: golden-hour color, long shadows, lens flare, mullions and brick courses the B&W lanes are not allowed to keep. A film strip along the bottom accumulates every shot (gray for Canon, white for Nikon, gold for Contax). The camera is credited in the corner of each frame (#canonp / #nikonf5 / #contaxg2) with the street mood (calm / wary / leaving / gone); tapping the credit changes camera. Drag pans the corner with parallax. No audio: the loud shutter is a visual and behavioral consequence, not a sound.

## Acceptance criteria, measured (seed 917, node harness qa-917.js)

(a) Canon P taps accumulate frames with no wariness change: after 3 quiet taps, frames 0 to 3, all Canon, wariness 0, figures 9, turned 0. PASS.
(b) Each F5 tap raises wariness and reduces the crowd: before the loud taps, wariness 0, figures 9, turned 0; after 2 loud taps, wariness 2, figures 9 to 6, turned 0 to 5, plus a white shutter flash that decays. PASS.
(c) The Contax frame fires exactly once per round and is measurably sharper and the only color frame: first Contax tap fires, second tap in the same round is refused (contaxUsed true, frames stay 6); after the golden hold the round turns over (round 1, camera back to Canon P, wariness 0, Contax re-armed). Facade measurements: Contax mean RGB 130.1 / 89.5 / 48.0 (warm, R well above B) vs Canon 105.3 / 105.3 / 105.2 and Nikon 109.8 / 109.8 / 109.7 (both neutral gray), so Contax is the only color frame. Edge detail on the left facade: Contax 17 horizontal edges and 27 brick-course vertical edges vs Canon 8 and 14, Nikon 8 and 16, so Contax carries about twice the fine detail. Raw gradient acutance: Contax 7.20, Canon 5.37, Nikon 12.57; the Nikon number is its hard near-black/near-white contrast, not detail, and the detail counts above are the sharpness measure. PASS.
(d) Frame one is fully composed at a fixed phase and deterministic: pixel hash of frame one rendered twice is identical (3524811905 both runs). PASS.

Fixed first-frame phase: t = 0, Canon P selected, wariness 0, pan 0, no shots. The loop runs ambient motion (figure bob, pan easing) from t = 0 onward; reduced-motion visitors get the frozen t = 0 frame.

?seed= meaning: the seed (default 917) lays out the crowd, coats, and grain for the round; a different seed gives a different crowd on the same corner (seed 42 vs 917 differ at 585 of 5184 sampled pixels). The round number re-seeds the crowd after each Contax frame.

## Variants compared

- V1 (baseline): 9 figures on one standing line, heavy Canon grain (900), storefront glass a flat rectangle, hydrant floating, disc shadows. Visually flat: the crowd read as a lineup, the glass as a blank billboard.
- V2: depth-graded standing line (further figures stand higher and smaller), flat ellipse contact shadows, storefront interior (mullions, transom, shelves, hanging sign), per-figure drift factor, drift 0.16 to 0.20, Nikon grain 520 to 300. Fixed the lineup and the glass; the Contax cluster overlap was gone and the F5 leaving read (9 to 6). New warts: hydrant read as a white monolith in B&W, caption plate washed out over Nikon windows, credit illegible over crosswalk stripes on phones.
- V3 (shipped): hydrant smaller, mid-gray, grounded on the walk line; translucent scrims behind the caption plate and the camera credit. All three sizes re-rendered and inspected.

## QA renders inspected

- 1280x900 (qa-desktop.png): composition holds, plate and credit legible, hydrant small and grounded, storefront interior reads, figures a believable waiting crowd. PASS.
- 390x844 (qa-mobile.png): full-bleed vertical crop, all elements present, plate and credit legible with scrims, figures small but distinct. PASS.
- 720x720 (qa-thumb.png): clean square crop, legible at thumbnail size. PASS.
- Poster thumb.png: 720x720, 75,290 bytes (under the 150 KB target), decodes, rendered from the actual piece: the Contax golden frame after the full arc (3 Canon + 2 Nikon + 1 Contax taps), strip showing all six frames. No added text, badges, or UI chrome beyond what the piece renders.

Interaction smoke test (test-interaction.js, driven through the real pointer handlers): tap center fires a Canon frame; a 200 px drag pans without firing; tapping the credit cycles Canon to Nikon to Contax; Contax fires once; finishing the round resets to Canon P, wariness 0, fresh crowd.

## Deviations from the prompt

- Camera switching: the prompt credits the camera in the corner of each frame but does not say how the visitor changes camera. The credit itself is the switcher (tap the camera name), with the hint "tap name to change camera" under it. No extra button or menu.
- The Contax "one golden-hour frame" is shown as a 4-second golden hold of the whole corner, then the round turns over with a fresh crowd, rather than a single frozen still. The frame is still exactly one shot per round.

## Warts noticed

- Figures are stylized silhouettes (coat trapezoids, dot eyes); at desktop size the row still leans slightly uniform, though depth grading and varied coats help.
- In the Nikon lane the sky gradient runs dark at top to light at the horizon, which reads as dusk rather than a hard grade; kept, it suits the loud-camera mood.
- The kid cap is the only blue note in the Contax frame; it reads as a deliberate accent, kept.
- The film-strip mini frames are abstractions (tone plus tiny silhouettes), not thumbnails of the actual shots.
