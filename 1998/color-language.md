# Ember Veil color language

Open `/1998/` for a fresh 96-bit seed on each load. New Colors draws another seed while the same WebGL renderer keeps its place in the motion. Copy Palette Link saves the exact result at `?seed=…` without changing the current address. The original color edition stays at `?palette=ember`.

## Continuous relationships

The seed initializes sfc32. It samples a tissue hue uniformly around the entire OKLCH circle, an angular direction in either sign, and a continuous distance. The distance density is nonzero everywhere from 0° to 180°. Broad, overlapping peaks loosely favor analogous, split and near-opposite relationships. A continuous restraint variable brings low-chroma palettes closer to monochrome. Water, optical shadow, membrane, scattering, rim, wake and filament colors are calculated from the relationship, independently perturbed within bounded arcs. The assigned colors are generated from those parameters on every seed.

## Value and material

- Water grades from center to midwater to ink with separate lightness and chroma. Bell body sits at least .343 OKLCH L above the center. Scattering sits at least .132 above the body.
- The body carries the sampled tissue hue. Thick, lit folds shift toward the scattering hue, while a dimmer wake carries its own blend through the distal folds. Clear membrane can recede toward optical shadow.
- Grazing edges and dense rim deposits catch the refracted hue. Only the brightest fine strands receive the filament accent. These are material masks on the existing model, so colored light occupies small pockets and edges.
- Requested chroma depends on role, restraint and lightness. Gamut mapping searches down in chroma at fixed hue and lightness for a valid sRGB color. The generator rerolls a candidate if the mapped roles collapse to identical colors or if a 56%-coverage bell composite has luminance contrast below 2.12 against the water center.

The palette changes material uniforms and the water gradient. Stroke timing, camera, wake deformation and geometry are independent of the seed. No new geometry or render pass is used.
