# A full texture heap must overflow loudly: a silent dummy texture shows up as missing faces after an hour

- **Category:** hardware
- **Summary:** When the GPU texture heap (about 40 MB of CDRAM) was full after about 65 minutes in one area, the path that makes mip chains returned a small zero dummy texture without a message, and character faces vanished in cutscenes; give every allocation path an overflow block, a loud counter and a test switch that shrinks the heap so a short benchmark replay hits it.
- **Applies to:** Vita ports with a GPU texture cache of fixed size, mip-chained textures, long sessions
- **Evidence:** real PS Vita PCH-2000 (a long play session's log and screenshots, then benchmark replays with a 20 MB test heap)
- **Status:** confirmed

## Situation

After about 65 minutes in one area two characters' faces and a head were missing in cutscenes (hair drawn). The log had
"the textures heap is full (40375 KB used of 40960 KB)" about 200 frames earlier and no allocation-failure line.

## Cause

Textures with mip chains (about +33 % memory) filled the heap together with 17 MB of pool textures that cannot be
evicted. The mip path had no overflow handling: on a failed allocation it returned the zero dummy, and a texture
created while full stays a dummy until the area resets (no retry). The plain path had overflow since an earlier fix.

## Rule

- Every allocation path needs the same overflow ladder: heap, then an overflow block of its own (main memory, capped,
  only while free main memory stays above a floor), then the base level alone; each step with a loud counter.
- Add a test-only heap-size switch so ordinary benchmark replays exercise the full branch.
- Track heap peaks in long-play logs: peaks of 28-34 MB were normal, 40.5 (full) was the bug.
- Check long-play logs for caches that never free (they hold memory until an area change, if ever), not only
  benchmark replays.

## Evidence

Real PS Vita PCH-2000: heap full for about 12,700 frames until an area change freed 21.6 MB; fix with overflow: replay with a
20 MB heap exits 0, heap full from about frame 6,800, 29 own blocks (5 MB, including mip chains), shots byte-identical to the
40 MB run; speed single runs 74.6 / 76.2 and 89.7 / 86.3 in stress mode; guard windows unchanged.

## Related

[Main-memory budget](vita-main-memory-budget.md),
[Shader patcher heap](vita-shader-patcher-heap.md)
