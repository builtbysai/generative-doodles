# No.907 — The Grab (PP1291, study #266 pj-agbay, PA5)

## Brief

**Subject:** A studio shoot in progress, softbox visible, the work happening. Mid-scene a
pocket camera fires one unposed flick, a gloved hand, a laugh, the model's off moment,
and the unexpected frame lands in the feed and stays, unretouched.

**Visual principle:** The studio scene runs large in warm tungsten and softbox white; the
grab frame arrives as a small print, slightly crooked, in honest point-and-shoot color
that is slightly off. The big scene is the polished shoot; the small print is the
second product, kept exactly as the pocket camera caught it. Figures are loose and
unposed, never identifiable portraits; the model is a tonal mass with no features.

**Computational mechanism:** A studio scene loop (softbox visible, pose and light cycle)
plus a grab system. A tap captures the current scene state from an offset pocket-camera
angle at a random frame of the motion cycle, grades it with a slight honest color
shift, grain and vignette, and lands it as a small crooked bordered print that persists.
No auto-fire on a timer; no retouching of the grab.

**Artistic opportunity:** Agbay's BTS doctrine is that the shoot's second product is the
grab itself ("every now and then, I catch something unexpected"). The generative version
gives the viewer the same one-handed chance the photographer takes mid-shoot, and the
kept prints accumulate as a small unedited roll beside the working scene.

**Driver (one sentence):** A working studio loop plus a tap-fired grab system that
captures the live scene from a pocket-camera angle and keeps the unedited print.

## Acceptance criteria (checkable)

- [ ] Tap fires exactly one grab from the live scene state (current pose phase plus a
      random motion-frame offset, pocket-camera angle offset).
- [ ] Each grab is a different angle than the main scene, slightly crooked (rotation
      3 to 6 degrees), bordered like a print, with a slight honest color shift, grain
      and vignette, and no retouching.
- [ ] Grabs persist and accumulate up to a cap of 4; the oldest is dropped past the cap.
- [ ] No grab ever fires on a timer; the scene keeps working between grabs.
- [ ] Studio scene keeps working between grabs (pose cycle and softbox breathing
      continue; reduced motion freezes to a fixed phase).
- [ ] First frame is one synchronous deterministic frame at a fixed phase, never from a
      wall clock; ?seed= keeps its documented meaning.
- [ ] Caption in canvas, 895-899 convention: title + date + hint, present from first build.

## Build-time gate

- (a) Mechanism in one sentence: a studio loop plus a tap-fired grab that captures the
      live scene from a pocket-camera angle and keeps the unedited print. PASS.
- (b) Executable rules, not viewpoint and palette: the grab is defined by a capture
      rule (offset angle, random motion frame, fixed grade recipe, crooked print,
      cap 4 FIFO) and the scene by a pose-cycle rule (three poses interpolated on a
      fixed period, softbox breathing on the same clock). PASS.
- (c) Interaction earned or bare reseed: tap is earned, the grab IS the mechanism;
      the viewer gets the same one-handed chance as the photographer. PASS.
- (d) Deserves space beside the strongest work: the grab system is a real mechanism
      with visible consequences (the roll of kept prints grows beside the scene),
      not a filter or a caption. PASS, subject to the visual check below.

Gate verdict: PASS, proceed to build as experiment.

## Variants compared

Rendered at 720x720 and inspected; strongest refined in place.

- V1 (softbox left, model 0.62W, mixed S/H figure units): REJECTED on a visual miss.
  A black crescent gap opened at the backdrop/floor seam (sweep curve sagged below
  the gradient rect while the floor rect started 0.02H lower), and the figure was
  a stiff mannequin: single-slab legs, no neck, straight-stick arms, floating head.
- V2 (V1 + floor drawn before the sweep, neck, two-segment arms with elbow bend,
  separate legs and shoes, stool with camera bag, model 0.56W, stronger glow):
  KEEP candidate. Seam gap gone, figure reads as a person, stool fills the middle
  void. On the 390x844 phone the figure stretched 17% tall (heights from H,
  widths from S) and the softbox read as a tall thin strip.
- V2b (V2 + figure drawn in its own unit u = mh/10, softbox height from S,
  stool and tripod heights from S): SHIP. Square and desktop renders unchanged
  (byte-identical to V2 at 720 and 1280x900); phone figure now proportionate,
  softbox keeps its 2:1 ratio at every aspect.
- V3 (mirrored: softbox right, model 0.40W, tripod right, reflector left):
  REJECTED. Composition works, but the figure's shaded side stays on the right
  while the light now comes from the right, the lighting logic is wrong for the
  mirror. V2's left light matches the figure's right-side shade.

## QA notes

- Frame one, deterministic: two independent 720x720 renders md5-identical
  (d8278e5e4304262a37c761f707520e86). ?seed=42 renders a different frame
  (a39b5e1a7644783f5827e8f1273b433), seed drives the RNG as documented.
- 1280x900 desktop: scene holds, figure well placed, caption plate and hint
  legible, no clipping. 390x844 mobile: figure proportionate, softbox 2:1,
  caption plate and hint adjacent but not overlapping.
- Tap verified by a real-handler test harness (/tmp/tap-test-907.js): it evals
  the shipped script, dispatches pointerdown/pointerup through the registered
  listeners, and redraws via the resize listener. 1 tap = exactly one crooked
  white-bordered print, offset angle, random motion frame (grab caught the
  laugh pose while the main scene sat neutral), warm/cool grade, grain,
  vignette, small gloved-hand intrusion at one edge. 3 taps = 3 prints at 3
  slots. 4 taps = 4 prints. 5 taps = still 4 (cap enforced, oldest dropped).
- Fixes from tap inspection: slot x values moved in so no print clips the right
  edge at square aspect (V1 tap clipped ~10 px); gloved hand slimmed (first
  version read as a black hole covering a quarter of the print); slots shifted
  right so the first print clears the model's head.
- No em dashes in any visible copy (caption uses the 899-convention en dash);
  no external dependencies; no audio; flicker-safe (14 s pose cycle, 7 s
  breathing, all smooth); reduced motion freezes to phase 0.18.
- Poster: renders/final-720.png copied to thumb.png, 72,155 bytes, 720x720,
  decodes, under the 150 KB target. Poster is the clean frame-one studio
  scene (no grab staged in).

## Curatorial gate

KEEP. Visual merit: the studio reads at a glance (softbox, tripod, model,
reflector, stool) at all three sizes, and the grab prints are visibly a
different, cheaper camera. Computational merit: the grab system is a real
mechanism, each tap re-renders the live scene from an offset angle at a
random motion frame with a fixed grade recipe, and the prints persist under a
cap. All acceptance criteria check out (see brief above).

## Publish notes

- Number: 907. Date: 2004 · 07 · 06 (2002-01-10 + 908 days).
- Gallery note draft: "A studio scene in progress, softbox in frame. Tap to grab the
  pocket camera and fire one unposed flick."
- Stage only; no push in this task.
