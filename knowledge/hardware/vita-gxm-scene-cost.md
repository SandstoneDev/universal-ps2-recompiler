# Every GXM scene costs about 0.5 ms of GPU time whatever its size; EndScene blocks when scenes queue

- **Category:** hardware
- **Summary:** A sceGxm scene has a fixed GPU cost of 0.45-0.55 ms (64x64 as much as 960x544) and EndScene blocks the CPU for the GPU's time when scenes queue; count real scenes per frame and merge them before shaving draws.
- **Applies to:** PS Vita sceGxm renderers; GS emulations that open a scene per render-target switch; render-to-texture effect chains
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app, two versions agreeing within 1-3 %); in-game A/Bs
- **Status:** confirmed

## Situation

A PS2 frame switches render targets often (shadow masks, blur chains, small work buffers). Emulated naively, each
switch becomes a GXM scene. One shadow chain made about 35 scenes a presented frame, and the GS thread spent a lot
of its time inside sceGxmEndScene.

## Cause

The tiled GPU pays a fixed setup and resolve per scene. Switching targets adds nothing beyond its scene. EndScene
waits for the GPU when scenes queue back to back on one target, so the CPU cost of a chain of scenes is the GPU's
time.

## Rule

- Count real sceGxmBeginScene calls per presented frame before betting on any scene work.
- Merge scenes (one atlas for many small masks, one receiver pass for many casters, cached blurred backgrounds).
- Any "render it elsewhere at lower resolution and composite" idea must save more than about 1.4 ms per vblank of
  GPU: an extra scene pair (layer scene + composite load/store) costs that much.
- A depth buffer adds nothing to the scene cost by itself; its load/store is paid per tile touched.
- Raising the render target's scenesPerFrame reduces EndScene blocking a little, not the GPU cost.

## Evidence

Real PS Vita PCH-2000, port clocks (ARM 444, bus 222, GPU 222, crossbar 166 MHz). 64 scenes back to back, one tiny
draw each: 960x544 546 us GPU, 512x512 489, 256x256 470, 64x64 473; BeginScene 17 us CPU; EndScene 280-400 us CPU
back to back on one target, 110-120 us alternating targets, 65-77 us from an idle GPU. A scene with one full-screen
quad 0.97 ms = about 3 extra blended full-screen layers inside an existing scene (0.30 ms each). In game: rendering a
particle class at half resolution in its own scene and compositing it was 1.1-1.2 points slower than drawing it in
place, although it saved three quarters of its pixels.

## Related

[MSAA depth reopen cost](vita-msaa-depth-reopen.md),
[Draw-call costs](vita-gxm-draw-costs.md)
