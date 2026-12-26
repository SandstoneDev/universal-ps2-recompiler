# On the A9 every float compare drains the VFP pipeline: compare non-negative floats on their bits

- **Category:** hardware
- **Summary:** Under -frounding-math a scalar float compare becomes vcmpe + vmrs, which waits for the VFP pipeline, and GCC lowers NEON float compare intrinsics to the same per lane; compare non-negative floats as integers and test signs on bits, and check the object with objdump for vmrs.
- **Applies to:** PS Vita (Cortex-A9) translated code and natives built with -fno-fast-math -frounding-math; VU FTOI and clip-test translations
- **Evidence:** real PS Vita PCH-2000 (in-game micro-benchmarks on the game thread); static object counts
- **Status:** confirmed

## Situation

A box-test native written with NEON compares was twice as slow as the scalar C it replaced. A VU microcode
translation contained about 152,000 vmrs instructions.

## Cause

vmrs APSR_nzcv, fpscr moves the compare flags to the integer core and stalls until every earlier VFP operation has
finished. Under -fno-fast-math -frounding-math GCC also turns vcgtq_f32 / vcltq_f32 / vcleq_f32 / vabdq_f32 into
scalar vcmpe + vmrs per lane. The translated FTOI had two float compares per lane: about 60 % of those vmrs.

## Rule

- Compare non-negative floats on their bit patterns (as unsigned integers; vcgtq_u32 on reinterpreted lanes), test
  signs with integer bit tests.
- FTOI: VCVT.S32.F32 already truncates and saturates like the VU model; one instruction, no compares.
- After writing any float-heavy native, objdump it and count vmrs.

## Evidence

Real PS Vita PCH-2000, game thread at 444 MHz, 1000-iteration bench on real inputs: box test scalar 5.1 us, NEON with
float compares 10.0 us, NEON with bit compares 5.6 us. FTOI rewritten as a bit test in the microcode translator
removed about 60 % of 152,000 static vmrs.

## Related

[VFP RZ + FTZ, no NEON for game floats](vita-vfp-rz-ftz-no-neon.md)
