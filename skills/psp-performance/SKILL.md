---
name: psp-performance
description: "Make a recompiled PS2 game fit and run faster on the PSP with PS2RC (through this kit): memory budget of the 64 MB models, game heap and streaming budget, code size and layout (the I-cache), back-end levers, GE costs, Media Engine offload, frame-time spikes (hitches), clocks, and density / draw-distance levers that change the game (only with the user's consent). Use when the port runs on the user's PSP but is slow, stutters, runs out of memory, or when the user asks how to make it faster."
---

# Speed and memory on the PSP

**Which skill for what.** This one plans the work in a port: memory budget, consent, clock, and what one real port taught. The measured
rules (translator level, flags, code placement, scratchpad, VFPU, textures, lists, sound, Media Engine, pacing, disc) with their numbers
are in `skills/ps2rc-psp-porting`: load it before you choose or explain a lever. Both are for the PSP only; for the PS Vita see the
README's "PSP and PS Vita".

**When a note in `knowledge/` and that skill give different numbers:** the notes are from one real port, the skill mostly from synthetic
benches. For what to expect in a game trust the real port; for how a mechanism behaves trust the bench. Then measure in this port.

Measure on the user's PSP only (psp-build-test section 5). Profile before you optimise; one lever per A/B set.
**Performance numbers (fps, frame time, CPU or GE milliseconds, free memory) are trusted only from the real console.**
PPSSPP, PCSX2 and the PC host build answer yes-or-no questions, never a speed or memory figure.

## 1. Know where the frame goes

Find the limit first (`skills/ps2rc-psp-porting/references/measuring.md`). In the reference port the CPU was the limit and it was
**memory-bound**: CPI around 2.6-2.9, about half the cycles stalled, 12-13 instruction-cache misses per 1000 instructions against 6-7
data-cache misses; the GE needed about 1.4 ms for about 10,000 triangles (`knowledge/hardware/memory-bound-cpu-icache.md`).

- Back-end levers that remove code were worth 5-6 % of the frame each there; cold marking and call-chain ordering about 2 %; `-Os` was
  41 % slower (`knowledge/translation/backend-levers-measured.md`).
- Hand-optimised C of the hottest functions gained little: the profile was flat. Replacing work at an API level and moving work to the
  Media Engine gained much more.
- Never trust an estimate, nor a percentage from a synthetic bench: build it, run an A/B set.

## 2. Memory (64 MB models, large-memory mode)

About 51 MB are available to the program. The guest RAM window, the translated code, HLE buffers and the game's heap
share it.

- Code size is RAM: every lever that removes code frees memory.
- The guest's code region is never read as data by most games (verify statically and with PCSX2 memory breakpoints);
  the translated program does not need it, so it is reused for display lists, textures and vertex caches.
- **Game heap**: many games take "end of RAM minus end of BSS minus stack" with one allocation at start-up. Patch that
  one constant to the runtime's RAM end (pack text patch) and size the streaming budget with the game's own
  configuration (served as a same-size replacement file). Heap = resident data + streaming budget + 1.6 to 2 MB
  headroom. A budget below the working set makes the loader evict and reload the same data every frame (in the
  reference port: about 9 ms per frame, even standing still) - `knowledge/hardware/streaming-budget-thrash.md`.
- Log free memory after every boot step; PPSSPP's numbers are about 5 MB too optimistic.

## 3. Frame-time spikes are a separate problem

Keep a frame-time histogram and the top sources of the slowest frames. Usual sources: synchronous log writes (one in-frame write cost
107 ms), synchronous disc reads, the game's own streaming loads, first-use texture or mesh conversions. Who reads, who writes the log and
at which priority: `skills/ps2rc-psp-porting/references/disc.md`; converting while loading: its `graphics.md`. Answer the game's polls
the PS2 way when reads become asynchronous.

## 4. Media Engine

Offloading sample rendering saved about 6 ms per frame in the reference port. What to give it and how to hand over:
`skills/ps2rc-psp-porting/references/media-engine.md`. Safety rules (start through kubridge, no libc calls, sleep handler, movies first,
heartbeat - shadow mode - live): `knowledge/hardware/media-engine-rules.md`. Judge an offload by the main core's total frame time: moving
more work there once cost as much on the main core as it saved.

## 5. Levers that change the game - ask the user

Fewer people and vehicles, a shorter draw distance, lower detail, simulating far entities less often: the biggest single gains (tens of
ms), but they change the user's game. Present the trade-off, make each one a run option, default to the original behaviour unless the user
chooses otherwise. What each was worth in one port: `skills/ps2rc-psp-porting/references/engine-knobs.md`.

## 6. Clock

Ship at 333 MHz (the stock maximum) by default. An overclock is a player option, set only through the custom
firmware's own clock call at the first line of `main()`, with a crash-safe state file that steps down after a crash;
365 MHz gave -8.6 % frame time on one PSP-3000. Writing the PLL register yourself switched that console off every
time. The bus and the GE do not speed up with the CPU. Unknown on other consoles: do not promise it.
`knowledge/hardware/overclock-cfw-api-only.md`.

## 7. Before you optimise further

- Look for off-screen passes the port never shows (a mirror pass doubled one scene: -18.4 ms when skipped) -
  `knowledge/engines/offscreen-passes-double-work.md`.
- Measure GE time with a serial probe, not a busy sampler - `knowledge/hardware/ge-busy-sampler-pitfall.md`.
- Texture cost is fetch traffic: half resolution or generated mipmaps (-3.1 ms), not pre-converted files -
  `knowledge/hardware/texture-fetch-traffic.md`.
- Pacing that never forgives lag makes the game too fast or too slow - `knowledge/hle/virtual-time-pacing.md`.
- Decide with the one-run interleaved A/B where the option switches at run time -
  `knowledge/workflow/one-run-interleaved-ab.md`. Honest targets: `knowledge/workflow/reference-port-results.md`.

## References

`docs/PORTING_GUIDE.md` sections 13-14, `knowledge/hardware/`, `knowledge/translation/`.
