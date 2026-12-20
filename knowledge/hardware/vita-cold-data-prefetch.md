# Cold data on the Vita CPU: skip empty slots with a dense live map, prefetch only reads whose address is known early

- **Category:** hardware
- **Summary:** In a native item loop the time was cold memory, not arithmetic: a rotating check that walked a mostly empty 16,384-slot table at about 230 MB/s, and lookups whose sample lines were cold; a byte map of live slots and a prefetch of the lookup's lines at the item's start cut those stages 3-4x (exact), while prefetching output slots, inlining a query's filter or prefetching its triangles measured 0.
- **Applies to:** native loops over guest tables and records on the PS Vita (Cortex-A9, 256 KB L2); any in-order CPU that is memory-bound beyond its cache
- **Evidence:** real PS Vita PCH-2000 (stage markers per item loop, ABBA A/Bs); PC host (record-stream hashes for exactness)
- **Status:** confirmed

## Situation

A native environment loop cost 1.3-2.6 ms a drawn frame. Its stages were small and flat; doubling them confirmed the
time was real.

## Cause

- A whole-data check visited 2048 slots (48 bytes each) of a sparse table every 4th pass to find about 80 live
  entries: streaming cold memory beyond L2.
- Each lit item hashed 17 cold cache lines of its source to look up a cached result: about 8 us a lookup, memory not
  maths.
- Stores to output slots do not stall the A9 the way reads do, so prefetching them does nothing.

## Rule

- Keep a dense live-slot byte map next to sparse tables (updated at every state change) and skip empty slots several
  at a time, visiting the same entries in the same order.
- Prefetch reads whose addresses are known well before use (at the item's start for its sample lines); measure the
  stage, since the prefetch's own issue moves time into the stage before it.
- Do not expect gains from prefetching outputs, from prefetching data a loop reaches anyway within a few hundred
  nanoseconds, or from inlining a filter: measured 0.
- Before any of this, check the bytes: fewer bytes beats every trick on this CPU.

## Evidence

Real PS Vita PCH-2000, stage times per drawn frame: rotating check 0.27-0.29 -> 0.07-0.08 ms (live map); lit lookups
0.62-0.80 -> 0.20-0.26 ms (prefetch), the stage before it +0.13-0.16; loop total 2.31 / 2.73 -> 2.09 / 2.17 ms; output
prefetch 0 in every stage; plain replay +0.4 points in both pairs, a GS-paced boss +2.5 % drawn fps. A ground query's
filter inlined and its triangles prefetched: 0 in two scenes (2 interleaved rounds). Host: record-stream hashes
identical with the change on.

## Related

[CPU bandwidth and L2](vita-cpu-bandwidth-l2.md),
[Memos rarely pay](vita-memos-rarely-pay.md),
[CDRAM and uncached reads](vita-cdram-uncached-reads.md)
