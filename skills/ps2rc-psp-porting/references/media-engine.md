# Media Engine

Source: MEPORTBENCH, SNDBENCH. Starting it, sleep and exit: skill `psp-developer`.

- **A second CPU of the same speed without VFPU:** -0.5 to +4 % on six of seven jobs, a checksum +12 %. Its FPU is as fast. A VFPU transform takes 1.5
  times as long there, on the FPU.
- **One memory bus for all.** Slowdown against working alone, the GE drawing from textures in RAM (worst case):

| ME does | main CPU does | main CPU | ME | GE |
|---|---|---|---|---|
| sound | nothing | +0.3 % | +0.3 % | +0.3 % |
| meshes | VFPU transform | +21 % | +53 % | +59 % |
| meshes | meshes | +63 % | +61 % | +127 % |

  So give it work that computes much and moves little, sound first. Judge by the main CPU's **and** the GE's time.
- **Hand over address ranges,** from about 10 us of work; even one mesh of 12 us pays. Flushing whole caches needs jobs above 50 us, and
  is the cheaper way only for ranges above 16 KB. Input that never changes: 0.6 to 1.1 us.
- Write its output uncached (meshes -25 %, textures -15 %), but never if it reads the output back (LZ: 4.7 times slower).
- Split one loop from both ends, meeting in the middle: 1.94 times as fast when it computes, 1.67 when it moves memory.
- With the start sequence used here it saw only main RAM below 0x09000000; above it, a bus error. Other start code may differ: test one
  address at the start and allocate its buffers low.

Not measured: recompiled guest code on it, a real game's mix of loads.
