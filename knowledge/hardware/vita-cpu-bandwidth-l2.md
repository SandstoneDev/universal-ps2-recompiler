# Vita CPU bandwidth: fast inside the 256 KB L2, about 230 MB/s beyond it; memcpy is already the ceiling

- **Category:** hardware
- **Summary:** The Vita A9 streams 0.6-1.5 GB/s while data stays inside L2 and only 140-240 MB/s beyond it; memcpy already runs at that ceiling, so only fewer bytes help, never a cleverer copy.
- **Applies to:** PS Vita (Cortex-A9 at 444 MHz, bus 222 MHz), any port that copies guest data (DMA rings, uploads, bone copies)
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app; in-game copy benchmark)
- **Status:** confirmed

## Situation

A port's game thread spent about 2 ms per presented frame in one ring copy of about 0.43 MB. A NEON copy loop with
prefetch was tried as the fix and came out slower than the library memcpy.

## Cause

Main memory beyond the L2 is slow for the CPU. A NEON read loop without prefetch streams 143 MB/s from cached main
memory beyond L2; memcpy reaches 230-240 MB/s; inside L2 (blocks of 256 KB or less) the same loops run at 0.6-1.5
GB/s. Physically contiguous memory behaves exactly like main memory of the same cache type. Block size and GPU mapping
do not change CPU speed.

## Rule

- Treat every copy of more than a few hundred KB per frame as bandwidth: 1 MB beyond L2 is about 4-5 ms.
- Do not write a "faster memcpy": newlib memcpy and sceClibMemcpy are equal and already at the ceiling.
- The lever is fewer bytes: pass data by reference, convert in place, keep hot working sets under 256 KB.
- Prefetching scattered guest reads one item ahead pays a little (it halved one chunk-check stage) but rarely moves
  the wall.

## Evidence

Real PS Vita PCH-2000, port clocks. MB/s for 256 KB blocks (in L2) / 4 MB blocks (beyond L2):

| memory | NEON write | NEON read | memcpy in | memcpy out |
|---|---|---|---|---|
| main cached | 1277 / 620 | 587 / 143 | 1082 / 238 | 1086 / 223 |
| main uncached | 620 / 560 | 139 / 139 | 925 / 344 | 131 / 118 |
| CDRAM | 492 / 490 | 108 / 108 | 376 / 387 | 102 / 101 |

In game: newlib memcpy 180-220 MB/s, sceClibMemcpy the same, NEON vld1/vst1 with pld 143-165 MB/s (slower).
Boot bench, 24 MB guest RAM to a cached buffer: memcpy 235-238 MB/s, NEON 176-178 MB/s.

## Related

[CDRAM and uncached reads](vita-cdram-uncached-reads.md),
[Texture uploads](vita-texture-upload-costs.md),
[Memos rarely pay on the A9](vita-memos-rarely-pay.md)
