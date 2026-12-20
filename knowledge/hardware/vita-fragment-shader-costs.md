# Vita fragment costs: a shader palette lookup, a per-pixel divide or a discard each costs 2.5-3.3x a plain texture

- **Category:** hardware
- **Summary:** Per full-screen 960x544 layer a plain RGBA8 or hardware-P8 texture costs about 0.30 ms, a shader palette lookup 0.91-0.94, a per-pixel st/q divide 0.83, discard 0.98-1.09 (with a divide 1.6); hidden opaque layers are almost free; use hardware P8, keep geometry opaque, and pick cheap shaders for big effect classes.
- **Applies to:** PS Vita fragment programs of a GS emulation (palette textures, STQ texturing, alpha test, scissor in the shader) or a native renderer
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app, repeated runs within 1-3 %); in-game A/Bs
- **Status:** confirmed

## Situation

Fire spells and particle-heavy moments dropped a port to about 40 % speed while batch counts and fill rate looked
moderate. A lean particle shader for that class alone took the spell window from 42 to 57 %.

## Cause

The Vita GPU charges per shader feature per pixel. A dependent texture read (palette lookup in the shader), a
per-pixel division and discard each cost several times a plain sample; discard also disables hidden-surface removal
for that layer. Opaque overdraw is removed by the tile hardware.

## Rule

- Use hardware paletted textures (P8 with sceGxmTextureSetPalette, 64-byte aligned palette) for every paletted
  texture the GPU samples; they cost the same as RGBA8.
- Replace discard with blending wherever the result is identical (alpha-0 texels blended away are cheaper).
- Divide S/T per vertex when Q is constant over the primitive; keep per-pixel divides only where Q varies.
- Give big effect classes (particles, fog sprites) their own lean shader variants; this is where shader cost is real.
- Keep opaque geometry opaque: hidden opaque layers cost about 0.03 ms.
- Anisotropic filtering is not reachable through the GXM filter fields (min filter 2/3 draw exactly bilinear/point);
  trilinear costs 2x bilinear; a minified floor without mipmaps costs 8x.
- A discard on a blended, depth-writing layer costs per layer and cannot be bounded away by depth pre-passes: see the
  alpha-test note. When a textured variant's cost is its post-texture arithmetic, only a whole-block fast path pays.
- A lean path can miss a whole class through one incidental eligibility condition: audit every condition of a lean path's eligibility test.
- These savings become speed only where the GPU is the wall: find which thread or unit limits the frame first.

## Evidence

Real PS Vita PCH-2000, port clocks, 960x544, ms per extra blended full-screen layer: constant colour 0.44-0.47,
RGBA8 0.30-0.33, CT16 0.29, hardware P8 0.29-0.32, shader palette 0.91-0.94, st/q per pixel 0.83 (tex2Dproj the
same), discard 0.98-1.09, discard + st/q 1.60, framebuffer fetch 0.91, opaque hidden layer 0.03. Oblique 512x512 floor:
bilinear no mips 2.30, nearest mip 0.29, trilinear 0.59. In game: hardware palettes about -3 ms per frame; lean
particle shaders 42 -> 57 % in a spell window; removing per-pixel divides and the scissor discard in GS-bound windows 0.

## Related

[Draw-call costs](vita-gxm-draw-costs.md),
[Alpha-test discard on blended layers](vita-alpha-test-discard-blended-depth-write.md),
[Whole-block shader bounds](vita-whole-block-shader-bounds.md)
