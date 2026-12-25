# Vector units (VU0, VU1) and the VFPU

Source: VUBENCH. Reference for "right" is PS2RC's VU0 model, not a real PS2.

Cycles an item, hot:

| | PS2RC now | plain C | VFPU, instruction by instruction | the same, clamped | VFPU, whole sequence |
|---|---|---|---|---|---|
| vector x matrix | 183 | 138 | 49 | 59 | 36 |
| matrix x matrix | 697 | 562 | 125 | 177 | 73 |
| lighting a vertex | 199 | 124 | 50 | 66 | 42 |
| integrating a body | 170 | 115 | 49 | 69 | not made |
| one distance | 166 | **64** | 84 | 99 | **45** |

- Plain C here has no operand clamps, so it is not exact either: compare its results before using it for logic.
- Cold it still wins: -46 to -73 % by instruction, -61 to -78 % by sequence.
- **Never bit-exact.** On ordinary numbers about half the results are 1 ulp off; sums that cancel up to 128 ulp; sums that overflow can
  be completely different even with the clamp. No way of making it exact was tested.
- **Picture only** (bones, lighting, particles, vertices). Physics, collision, AI, timers and anything the game reads back into its
  logic stay on the exact path, unless a comparison of the game's state shows that it stands it. The speed-up of "integrating a body"
  is no permission. Bones that also place hit boxes or attachments are logic.
- Clamp the operands: without it every operand with exponent 255 gives infinity or NaN in `vadd` and `vmul`.
- Threads that use the VFPU need the VFPU attribute. The Media Engine has no VFPU.

**Micro programs.** Translate them: a call takes 600 cycles, the interpreter 3882, by hand on the VFPU 279. An empty call costs 88.

**VU1 vertex work,** cycles a vertex hot: FPU 218, VFPU 58, only copying positions for the GE 20. Let the GE transform. Its own time for
that was not measured.
