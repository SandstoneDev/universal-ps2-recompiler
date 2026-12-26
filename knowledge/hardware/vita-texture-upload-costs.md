# Vita texture uploads are CPU memory traffic: copy linear, never swizzle on the CPU, copy-on-write instead of waiting

- **Category:** hardware
- **Summary:** An upload costs CPU bandwidth (about 1 ms per 256 KB RGBA8 into CDRAM, 0.27 ms per 64 KB P8) and no GPU time; CPU swizzling adds about 2.4 ms per 256x256 in any format; a texture the GPU still reads gets a new buffer, never a finish.
- **Applies to:** PS Vita sceGxm texture paths of a GS emulation or native renderer; schemes that "reuse texture identity" to save uploads
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app); in-game A/Bs of upload-saving schemes
- **Status:** confirmed

## Situation

A scheme that tracked textures by upload identity cut GS-side host instructions by 16-26 % and was a wash, then a
2-6 % loss, on the device. Several later "skip or batch the uploads" attempts also measured 0.

## Cause

A linear upload is plain memory bandwidth on the CPU (about 4 us per KB into CDRAM with a cold source, 1.4 us/KB hot).
It costs the GPU nothing, so a scheme that saves uploads but adds GPU sampling cost, scenes or checks loses. Morton
swizzling on the CPU is index-arithmetic bound. Waiting for the GPU before overwriting a texture costs whatever GPU
work is still queued.

## Rule

- Upload linear textures; linear samples as fast as swizzled at 1:1. Use swizzled or tiled layout only for textures
  sampled rotated or minified, and make it by 32x32 tiling (cheaper than a linear copy) or the transfer engine.
- Uploading into a texture the GPU still reads: take a new pool buffer and recycle buffers by fence (copy-on-write).
- Before building any upload-saving scheme, check the premise: data that looks re-uploaded is often really
  overwritten, and unchanged uploads may already be skipped cheaply by reference.
- Main uncached memory is about 25 % faster for the CPU to write than CDRAM.

## Evidence

Real PS Vita PCH-2000, port clocks, 256x256, us per upload: RGBA8 CDRAM linear 1050-1062, main uncached 284-800
(newlib memcpy into uncached memory is bimodal), CPU Morton swizzle 2410-2440, CPU 32x32 tiling 484-513; P8 267 /
201 / 2230-2250 / 195-199. Texture still in use with 4.0 ms of GPU work queued: wait + write 4254 us, copy-on-write
361 us. Sampling linear vs swizzled 1024x1024 rotated 90 degrees: 0.52 vs 0.27 ms per full-screen layer; equal at 1:1.

## Related

[CPU bandwidth and L2](vita-cpu-bandwidth-l2.md),
[Fragment shader costs](vita-fragment-shader-costs.md),
[Textures: fetch traffic (PSP)](texture-fetch-traffic.md)
