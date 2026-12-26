# 4x MSAA on the Vita: shading is cheap, reopening a multisampled depth buffer is not

- **Category:** hardware
- **Summary:** 4x MSAA adds only 0.06-0.13 ms per full 512x512 layer of shading; the cost is the force-loaded and force-stored multisampled depth buffer, about 2.1 ms of GPU each time a full-coverage scene reopens it; count reopens per frame.
- **Applies to:** PS Vita sceGxm with 4x multisampling and a DF32 depth buffer kept across scenes; effect-heavy frames that copy and resample the frame
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app; in-game skip bounds and A/Bs)
- **Status:** confirmed

## Situation

Effect-heavy windows (spells, boss effects) were GPU-bound. Fragment shader variants, alpha test and store
variants all measured 0. Skipping only the depth load gained 8-10 points of speed.

## Cause

A 4x DF32 depth buffer at 512x512 is 4 MB of samples. Every scene that loads and stores it moves those samples over
the bus (about 3.7 GB/s), per tile touched. An effect frame that copies the frame to a texture and then resumes
drawing into the multisampled frame reopens the scene and pays the whole load and store again. Three reopens a
present (a shadow caster target, a frame copy sampled by about a hundred depth-tested effect draws, a self copy) were
the effect window's wall.

## Rule

- Count multisampled scenes per frame that reopen the same depth buffer; each pays the full load and store.
- Skip the force-load when the scene clears depth anyway; skip the force-store on the last scene that uses it.
- Sample a previous resolve or one shared copy instead of making a fresh copy that forces a reopen.
- Draw menus and other flat 2D screens at 1x: they gain nothing visible from MSAA.
- In windows where the CPU side is the wall the same depth skip is worth 0: bound it per window.

## Evidence

Real PS Vita PCH-2000, port clocks. First full-coverage layer over an empty 512x512 scene, RGBA8 opaque: 0.37 ms 1x
no depth, 0.38 ms 4x no depth, 0.91 ms 1x with DF32 load/store, 2.49 ms 4x with DF32 load/store; 960x544 4x with
DF32 4.45 ms. Blended extra layers 4x vs 1x: +0.06-0.13 ms. In game: menus at 1x +9 points of speed on a menu
screen (the MSAA bound there was 2.9 ms per vblank); effect windows GPU-bound (GPU-null bound +13 points), depth-load
skip alone +8.5 / +9.5 points; the same skip in a GS-thread-bound window 0.

## Related

[GXM scene cost](vita-gxm-scene-cost.md)
