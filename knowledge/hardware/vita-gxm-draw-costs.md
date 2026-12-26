# Vita draw calls: GXM's CPU cost is small and fixed, your own per-draw code is the cost; a fragment program switch costs GPU

- **Category:** hardware
- **Summary:** sceGxmDraw costs 0.33-0.41 us of CPU (about 2.2 us with every state changed) at any count; a GS back-end measured 8-9 us per draw, 75-95 % its own code; on the GPU a tiny draw costs 2.1-2.6 us and a fragment program switch adds 2.3 us, so sort by fragment program, not texture.
- **Applies to:** PS Vita sceGxm back-ends, batch design, state sorting
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app at the game's draw counts, 1x and 4x targets)
- **Status:** confirmed

## Situation

A back-end spent about 8-9 us per draw on its GS thread. Merging batches and cutting flushes was proposed as the cure;
saved flushes measured about 0.06 ms each, inside noise.

## Cause

The driver itself is cheap per call and its cost does not grow with the count or depend on the target. What costs is
the code around the call: state diffing, uniform packing, vertex conversion, key and flush checks. On the GPU each
draw has a small fixed cost, and a fragment program change is the expensive state change.

## Rule

- Optimise your own per-draw path first (state diffing, uniform writes, vertex emit), not the number of GXM calls.
- Use your own prewritten uniform buffers (sceGxmSetVertexDefaultUniformBuffer) or reserve + direct write; avoid
  sceGxmSetUniformDataF in hot paths.
- Sort batches by fragment program where draw order allows; sorting by texture saves much less.
- Write vertices once, straight into the GPU arena; staging + copy never pays (+20-100 ns per vertex). Prefetch the
  input rather than shrinking the output format.
- Deferred contexts work but record at the same cost; worth it only with a free core.

## Evidence

Real PS Vita PCH-2000, port clocks, CPU us per draw incl. the draw: bare 0.36-0.41, + vertex stream 0.66-0.69,
+ uniform reserve/set 0.90-0.95, texture or program alternated 1.00-1.26, everything 2.17-2.40. GPU us per draw at
1,000-3,000 draws: 2.1-2.6 bare, +2.3 fragment program switch, +1.0 vertex program, +0.5 texture or blend, +0.3
uniform. EndScene from idle 65-77 us. Vertex emit floor: 178 ns per 32-byte vertex from hot input, 418 ns cold; the
game's emit path measured about 1.0 us per vertex.

## Related

[GXM scene cost](vita-gxm-scene-cost.md),
[GE 3D back-end costs (PSP)](ge-3d-backend-costs.md)
