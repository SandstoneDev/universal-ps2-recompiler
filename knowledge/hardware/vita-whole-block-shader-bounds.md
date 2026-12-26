# Fragment cost split: bound each operation, then the whole block; only dropping the whole passthrough form paid

- **Category:** hardware
- **Summary:** In a shading-bound stretch, a minimal fragment program gave +12 to +16 points, but no single operation of the textured path (palette lookup, 4 taps, alpha test, scissor, per-pixel divide, texel rounding, modulate floor, final clamp) gave more than noise; only replacing the whole post-texture block with a passthrough for exactly-identity cases paid, so build the whole-block fast path with a cheap exact eligibility test (all vertex colours equal to the neutral value).
- **Applies to:** Vita fragment programs generated per GS state (texture function, palette view, clamp), shading-bound stretches such as menus and fades
- **Evidence:** real PS Vita PCH-2000 (class-mask diagnostic bits, 20 bounds, interleaved rounds)
- **Status:** confirmed

## Situation

A menu/fade stretch was GPU-bound (a minimal-shader bound +16.4, equal to the null GPU). Class bounds (palette view,
sampler bilinear, atlas, two-view, small or big textures) each gave +8 to +14 because the classes overlap; the texture
read, the palette view, the discard and the division were not the cost. The post-texture arithmetic of the textured
variant (floor of the colour, texel rounding, modulate floor(t*c/128), clamp) was.

## Cause

On an in-order shader core the per-pixel arithmetic after the fetch is paid for every blended layer of a stack of
about 14 full-screen layers. Dropping one operation leaves the others and the dependent chain between them.

## Rule

- First a class-mask diagnostic (minimal program per class, wrong picture) to find which classes overlap; then split
  the suspect block into operations and bound each separately.
- If single operations give 0 and the whole block gives the bound, the lever is a fast variant that skips the whole
  block when the inputs make it an identity (for example, modulate by neutral colour 128: floor(t*128/128) = t).
- Make eligibility a per-batch test at record time (scan the batch's vertex colours), with fog, 4-tap and lean-effect
  draws excluded, so the fast path is exact by construction. Check the old path is itself exact first (a colour byte
  passed as float * 255 and floored in the shader can come out one level low; add 1/32 before the floor).
- A variant that "emulates" the old rounding (colour 127) pays nothing: the point is skipping the block.

## Evidence

Real PS Vita PCH-2000, stretch at 69.5 points: palette lookup 0, 4 taps 0, alpha test 0, no scissor test 0, no
per-pixel division 0 or negative; sampler-bilinear class +13.5; textures <= 128x128 +14.5; texel straight out on all
textured draws +13.5; split of that: no texel rounding +1.1, no modulate floor +0.8 / 0, no clamp +0.9 / -2, all three
+14. Fast path on flat-128 batches (20 K a run on the stretch): +5.0 (3 pairs), 0 on two other windows (0 to -0.3).

## Related

[Vita fragment costs](vita-fragment-shader-costs.md)
