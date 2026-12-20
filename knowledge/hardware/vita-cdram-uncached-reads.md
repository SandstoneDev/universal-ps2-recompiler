# The Vita CPU reads CDRAM and uncached memory at 100-140 MB/s: keep GPU results on the GPU

- **Category:** hardware
- **Summary:** CPU reads of CDRAM run at about 100 MB/s and of uncached main memory at about 139 MB/s (a full-screen read-back is about 20 ms); sample render targets as textures, or let the GPU transfer engine (1.3 GB/s) copy them out.
- **Applies to:** PS Vita, any read-back of a render target, any CPU scan of a GPU-visible buffer
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app); in-game fixes that read uncached memory
- **Status:** confirmed

## Situation

PS2 games read the frame buffer back (screen effects, picking, a minimap check), and a GS emulation does it whenever
a draw samples its own target. Every such read-back on the Vita cost milliseconds, and an edge-fix design that
pre-scanned an uncached vertex buffer made the scene 4-6 % slower.

## Cause

CPU reads from CDRAM and from uncached main memory are not cached and not prefetched: about 100-108 MB/s and
131-139 MB/s. Writes are 4-6x faster (490-620 MB/s) because the write buffer absorbs them. The GPU side of a
read-back (finish) is small; the CPU copy is the cost.

## Rule

- Never read a render target or a GPU buffer on the CPU in a frame loop. Sample the target as a texture instead.
- If the CPU really must see GPU output, read only the rows it needs, or copy it with sceGxmTransferCopy into
  memory the CPU then reads (1.3 GB/s, CPU free meanwhile).
- Writing straight into uncached memory is fine (vertices, uniforms): it costs the same as a cached write.
- Do not scan data you already wrote into an uncached buffer; keep a cached shadow of what you need.

## Evidence

Real PS Vita PCH-2000, port clocks: read-back 256x256 RGBA8 from CDRAM 3.2 ms (finish 0.56 ms + CPU copy 2.57 ms);
960x544 from CDRAM 21.8 ms, from a main-uncached target 19.0 ms. Transfer engine, 512x512 RGBA8: main uncached to
CDRAM 1324 MB/s, CDRAM to main 1321 MB/s, CDRAM to CDRAM 1200 MB/s. In game: an edge-triangle fix that pre-scanned
uncached vertex memory cost about 4 points of speed (66.8 -> 62.5 %).

## Related

[CPU bandwidth and L2](vita-cpu-bandwidth-l2.md),
[Texture uploads](vita-texture-upload-costs.md)
