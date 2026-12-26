# Vita main-memory budget: render-target creation fails first, and the movie player's frame block is the peak

- **Category:** hardware
- **Summary:** The app's main-memory budget (about 243 MB on a PCH-2000 here) is shared by the heap, code, stacks, uncached GPU blocks and driver memory; when it runs out, sceGxmCreateRenderTarget fails first, and the peak is a movie (the player asked for a 12 MB frame block in main memory), not gameplay; no large static buffers.
- **Applies to:** PS Vita ports with a large translated program; movie playback with sceAvPlayer; measurement builds that grow code
- **Evidence:** real PS Vita PCH-2000 (address-space walk of every block of the process, free-size logs)
- **Status:** confirmed

## Situation

Builds died at boot with "out of memory in sceGxmCreateRenderTarget". A 528 KB static scratch array, behind a switch
that was off, was enough to cause it. Measurement builds that grew the code by 0.5-1 MB died the same way.

## Cause

sceKernelGetFreeMemorySize's user main size is the budget left outside every block taken; it can go negative (print
it signed). Render targets take driver memory from the same budget, so they fail first. The worst moment was the
intro movie: CDRAM had 6-9 MB free, physically contiguous memory refused the request, so the player's 12 MB frame
block went to main memory and the free size went from 15.4 MB to -2 MB. Every movie does the same (7-12 MB).

## Rule

- Log the free sizes of main, CDRAM and physically contiguous memory with lows, and walk the address space once to
  name every block; know your headroom at the worst movie, not in steady gameplay.
- Leave room in CDRAM or contiguous memory for the movie player, or accept it in main and budget for it.
- Never add large static arrays to the Vita build; allocate big buffers on the heap, only when their switch is on.
- Reserve what you measured: heap, stacks, rings sized from high-water marks (see the stacks note).
- Measurement builds that grow code (doubling bounds) must be restricted to hot code to fit.

## Evidence

Real PS Vita PCH-2000, steady state: heap 108 MB reserved (84-93 MB used), ELF text 32 MB, data+bss 25 MB, app thread
stack 24 MB, vertex arena 16 MB uncached, GXM rings and patcher 3.7 MB, shader compiler module 3.2 MB, about 1 MB
per multisampled render target; free 13-14 MB. Movie peak: 12 MB frame block + 3.6-4.1 MB player blocks, free -2 MB.
A doubling build with +0.88 MB of text died at boot; one with +38.7 KB (95 % of hot sites) ran.

## Related

[Stacks reserved but untouched](vita-stacks-reserved-untouched.md),
[Shader patcher heap](vita-shader-patcher-heap.md),
[Free memory on the PSP](free-memory-64mb-models.md)
