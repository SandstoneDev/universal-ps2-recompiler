# Translator

Source: TRANSBENCH, ICBENCH, VUBENCH. Ten small synthetic functions, not a game's instruction mix.

Cycles a guest instruction:

| level | PS2RC variant | hot | cold |
|---|---|---|---|
| exact, all state in memory | `v0` | 14.49 | 23.36 |
| registers in locals | `v4` | 8.88 | 16.46 |
| no needless saves, 128-bit locals | `v5s3` | 6.31 | 11.68 |
| shared base pointers | `v5s4` | 5.74 | 10.69 |
| folded unaligned pairs, constant mask, lean loop ends | `v5s4y3` with `y_hdr = "mb,be"` | **5.03** | **9.34** |
| the same work in plain C | | 2.42 | 3.75 |

The variant is `variant` under `[translate]` in the pack's `pack.toml`, `y_hdr` is under `[build]`. Start with `v0` until the game is
correct, then go up one level at a time with the host checks on. Names can change between PS2RC versions: check `translate.py`.

Single decisions against the best level, hot:

| decision | effect | rule |
|---|---|---|
| bounds check on every access | +5 to +153 % | never in a release; mask the address |
| base + address without a mask | -4.3 to +2.2 % | not worth the lost safety |
| returns through the dispatcher | +232 % | make guest calls real calls |
| indirect calls: binary search only | +113 % | put a cache in front; a flat table is 24 % faster still |
| arguments and result in host registers | -37 % on calls, -15 % on indirect calls | only where 32-bit arguments are certain |
| 128-bit copies through VFPU registers | -62 % | yes: a copy does no arithmetic, bits stay exact |
| 128-bit integer SIMD as four 32-bit locals | -88 % | yes |
| no check at loop ends | -9 to -22 %; cold -13 to -29 % | only loops that need neither virtual time nor interrupts |
| no float clamping | -61 % matrix, -22 % compares | only where the values are known to be safe |
| float clamping by a shared function | +28 to +62 % | keep it inline |
| `-Os` for `-O2` | +2 to +526 % | never for translated code |

- `-Os` lost at every code size too: +17 to +32 %, with 128-bit kernels +79 to +111 %. The smaller code does not save it.
- The 5-instruction clamp gained 4 to 33 % here and lost 3 to 21 % on four of five VU0 kernels. Test it on your code.
- A hot function rewritten by hand can win up to a factor of two, if it computes. One that waits for memory cannot.

Not measured: a whole game at each level; what each level adds to a frame.
