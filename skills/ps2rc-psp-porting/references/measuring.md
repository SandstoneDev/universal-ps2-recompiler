# Measuring your own port

**Only the real console gives numbers.** An emulator answers "does it run", nothing else.

1. **Clock.** Custom firmware can override the game's setting while the getters still say 333. Time this loop at the start and the end
   and log it: about 30 250 us = 333 MHz; about 22 100 = an overclock by the custom firmware, results not comparable.

```c
uint32_t n = 2000000u, t0 = sceKernelGetSystemTimeLow();
__asm__ volatile(".set push\n\t.set noreorder\n\t.p2align 6\n1:\taddiu %0, %0, -1\n\tbnez %0, 1b\n\tnop\n\t.set pop" : "+r"(n));
uint32_t us = sceKernelGetSystemTimeLow() - t0;   /* best of three */
```

2. **One fixed scene,** no input, warmed up, then at least 120 s in windows of 10 s. Same build but one switch. Profiler off.
3. **A, B, A:** control, test, control, each a run as in 2, and the whole set a second time before you publish a number. Reference =
   mean of the controls around the test. Spread = the largest difference between control runs. If the change is below that spread,
   write "none seen" and repeat or lengthen the run.
4. Compare ms a picture, not pictures a second. With a frame limit on, a scene at the limit hides gains. Where the frame is noisy,
   compare the time of the zone that changed, and check that both runs did the same work.
5. **Where is the limit?** One run each: 1 x 1 clipping rectangle, nothing drawn, no sound, no characters.
6. **GE time:** replay a captured frame's list, or take the time from the start of the list to its finish interrupt. Do not poll a busy
   flag from a thread that competes with the game.
7. **Hardware counters:** open the user-mode window once with one kernel call, read 0x5C400000 to 0x5C40004C from user mode, close it
   before exit and before a suspend. A kernel call for every reading disturbs what it measures. Ready code: `common/psb_hw.c` in
   PS2RCBench. Many stalls and cache misses an instruction: memory is the limit. Few: arithmetic is.
8. **Log** build number, clock loop, scene, switches. Write it after the measurement or from another thread, never in the game thread.

Report: number, unit, console, clock, number of runs, spread, and what was not measured. A gain in a bench is not a gain in the frame:
half of a piece that takes 10 % of the frame is 5 %.

In doubt after one run a side: "unconfirmed, needs A, B, A", with no percentage in the headline.
