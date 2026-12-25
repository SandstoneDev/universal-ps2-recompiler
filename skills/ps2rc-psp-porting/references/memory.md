# Guest memory

Source: GMEMBENCH. Data cache: 16 KB, 2 ways, 64-byte lines. GE, Media Engine and DMAC were idle.

| access | cycles |
|---|---|
| random read, in the cache | 8.4 |
| random read, miss: RAM / VRAM | 72 / 43 |
| a word uncached, read / write | 40 / 6 |

**Scratchpad.** Copy 4 KB in, three passes, copy back; cycles a 64-byte record, by other data read between the passes:

| variant | 0 | 4 KB | 8 KB | 16 KB |
|---|---|---|---|---|
| alias in guest RAM (PS2RC's default) | 383 | 480 | 508 | 1268 |
| PSP scratchpad, address known while translating | 376 | 406 | 496 | 1057 |
| PSP scratchpad, test on every access | 472 | 508 | 608 | 1168 |
| trapping accessors | 2222 | 2347 | 2392 | 3173 |
| **no scratchpad: work in place** | **95** | **162** | **232** | **814** |

- Replace the function so that it works on the original data. First check that nothing else reads the scratchpad copy afterwards and
  that no one needs the old values while it runs.
- Decide while translating which functions need trapping accessors (hardware registers). They take 2.5 to 5.8 times as long.

**Layout.**

- Lines touched count, not bytes: used words of an object in four lines 289 cycles, in one line 110.
- Three or more arrays a multiple of 8 KB apart evict each other: 19 to 223 cycles an object. Shift them.
- Structure of arrays is no gain by itself: in order 110 against 115 cycles, in random order 543 against 114.

**Prefetch.** `CACHE 0x1E` does not block by itself, but the next load or store waits for it, even one that hits. In loops: -0.2 to
+0.5 %. `pref` was not tested (the assembler rejects it).

**Copy and fill.**

| | libc | VFPU | VFPU + `CACHE 0x18` |
|---|---|---|---|
| copy 1 KB, everything cached, cycles | 1115 | **591** | 657 |
| copy 4 KB, cold, MB/s | 102 | 117 | **178** |
| fill 4 KB, cold, MB/s | 174 | 198 | **528** |

`CACHE 0x18` only for complete lines on a 64-byte aligned target, otherwise it destroys the neighbours' data, and only if the target is
not in the cache. DMAC: time not measured here.
