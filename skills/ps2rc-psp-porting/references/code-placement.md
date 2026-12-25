# Amount and place of code

Source: ICBENCH. Instruction cache: 16 KB, 2 ways, 64-byte lines.

| code run in one pass | cycles an instruction |
|---|---|
| up to 16 KB | 1.20 |
| 18 / 20 / 24 KB | 2.38 / 3.31 / 4.70 |
| up to 4 MB | 4.70 to 4.73 |

- **A cliff, not a slope.** Beyond 24 KB more code costs nothing extra an instruction. Shrink the loops that can fit in 16 KB, not the
  whole program. (A smaller program still frees memory.)
- Move rare blocks out of hot functions: -35 % with 8 rare instructions a block, -52 % with 16, in 24 KB of hot code.
- Inline small functions only while everything still fits: -9 to -20 %. Grown out of the cache: +67 to +246 %.
- Batch: finish one function for all objects before the next. A body repeated 4 times a visit runs at 2.13 instead of 4.70.
- Three hot functions a multiple of 8 KB apart evict each other: 4.78 instead of 1.21. Two are fine.
- Link order by subsystem, then calls, on 64-byte lines: -14 % in a synthetic frame, 9 of them from the 64-byte alignment alone (cause
  not found). **Do not promise it for a port:** in a real port `-falign-*` had no effect. For a call trace of a real port, cache models on a PC found 8 to 10 % fewer misses in the mean, against an
  order already made from a profile. That is a model, not run on a PSP.
- Code in VRAM instead of RAM, 256 KB: -18 % with the GE idle. While the GE draws: not measured.
