# Time and pace

Source: PACEBENCH. L = one game step, R = one picture, ms of CPU. The GE's part was not measured.

**Virtual time.** Keep the next event cached: 31 cycles a charge instead of 1135 for a look at all alarms. A 32-bit countdown inline: 6.
Convert cycles to us by one multiplication (16 cycles), not by 64-bit division (420).

**Wait loops of the guest.** Counted turn by turn a wait lasts twice as long as on the PS2. List the loops known to do nothing but wait
and jump to the next event there. Whether a given loop is safe to skip was not measured: check each.

**Waiting.** `DelayThread` ends about 20 us late and leaves the CPU free; an alarm with a semaphore is later and dearer. Below 0.5 ms
do not sleep.

**Showing frames** (display 59.94 Hz):

| load a frame | 2 buffers | 3 buffers, by the clock | 3 buffers, at least 2 vblanks |
|---|---|---|---|
| 30 +- 8 ms | 26.4 a second, 38 ms delay | 29.97, 41 ms | 29.97 and even, 61 ms |
| 38 +- 4 ms | **20.0**, 50 ms | 26.2 uneven, 47 ms | 26.2 uneven, 46 ms |

Three buffers. By the clock where controls must feel quick, by two vblanks where evenness matters more. Put the clock's moment in the
middle between vblanks. The third buffer costs one more screen of VRAM.

Frames above 60 ms were not measured. To aim at 20 pictures a second means 50 ms a picture and three steps a picture for a 60 Hz game,
3L + R below 50 ms: arithmetic, not a measurement.

**A 60 Hz game:**

| L + R | a picture every step | 2 steps a picture | by the clock, 4 at most | one double step |
|---|---|---|---|---|
| 6 + 18 | 70 % speed | **100 %, 30.0 pictures** | 98 %, 30.0 | 100 %, 30.0 |
| 14 + 20 | 49 % | 70 %, 21.0 | 88 %, 13.2 | **98 %, 29.5** |

- **Two steps a picture while 2L + R stays below 33.4 ms.** It keeps the logic as it is.
- Beyond that: one step of double length, only if the game's logic allows another time step; otherwise steps by the clock save the
  speed and cost pictures.

**Loading.** Never pull virtual time **up** to the clock: it made the model's loading 1.6 times as long. Let it run free. The one
exception: loading screens with music, which would play too fast. There hold virtual time **back** while it is ahead of the clock (in the
model, with every idle wait held to the clock, 2304 ms for 1616). Set the clocks equal once
at the first game frame and after every film or pause, or the first frame lasts 433 ms after 400 ms of lead.
