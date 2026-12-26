# Run game-visible floats on VFP in round-toward-zero + flush-to-zero; NEON cannot match it

- **Category:** hardware
- **Summary:** Set the A9's VFP to round-toward-zero and flush-to-zero for the translated game thread (close to the R5900); NEON always rounds to nearest, so NEON results the game reads differ in the last bit and desync replays; use NEON only for data the game never reads back.
- **Applies to:** PS Vita (Cortex-A9 VFPv3 + NEON), translated EE FPU and VU0 macro code, hand natives of float code
- **Evidence:** real PS Vita PCH-2000 (bit-exact test vectors vs the host; replay desyncs; A/Bs)
- **Status:** confirmed

## Situation

A NEON form of bone and animation maths was 1-16 ulps off and desynced replays. A NEON form of a box test could not
be made bit-exact. Scalar restructures of float-heavy code gained nothing either.

## Cause

FPSCR RZ + FZ makes VFP arithmetic match the R5900's truncation and denormal flush closely enough for exact replays
(the first device test: 0 of 167,936 vectors mismatched the host). NEON ignores the FPSCR rounding mode and always
rounds to nearest. The in-order A9 also issues dependent NEON multiply-accumulate chains slowly (about 6 cycles per
instruction), so NEON rarely wins on small float kernels anyway.

## Rule

- Set RZ + FZ in FPSCR on every thread that runs translated float code; keep the R5900 clamp rules on top.
- No NEON for float values the game reads (game state, physics, anything replays compare). NEON for integer work and
  for render-only data (vertices sent to the GPU, effect maths where divergence is allowed) is fine.
- Where exactness is not needed (picture-only paths), measure NEON against scalar VFP before assuming a gain.
- Watch the compiler: auto-vectorisation can bring NEON into float code (GCC's SLP vectoriser did; -fno-tree-slp-vectorize stops it).

## Evidence

Real PS Vita PCH-2000: 41 tests, 0 of 167,936 vectors different from the host with RZ + FZ. NEON animation
1-16 ulps off (replay diverged). A box test: scalar VFP in the VU's order 5.1 us, NEON with float compares 10.0 us,
NEON with bit compares 5.6 us, NEON corner-sum 3.7 us but not exact; first native NEON animation form 56 % slower
until stack arrays were fixed.

## Related

[The R5900 FPU is not IEEE](../translation/r5900-fpu-not-ieee.md),
[Float compares stall the VFP](vita-float-compare-vmrs.md)
