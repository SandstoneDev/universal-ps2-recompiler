# The Vita's three app cores are saturated: moving work to another core is slower; place threads by measured slack

- **Category:** hardware
- **Summary:** A port with a game thread, a VIF1/VU1 thread and a GS/GPU thread fills cores 0-2; workers that use "idle" time slowed the pipeline threads (a back-end worker -9 to -13 %, an IOP worker -1 to -2.4 points); only placement and priority by measured slack paid; no kernel plugin for core 3.
- **Applies to:** PS Vita ports (cores 0-2 for the app; core 3 is the system's); worker-thread and affinity designs
- **Evidence:** real PS Vita PCH-2000 (device A/Bs of worker designs, affinity masks and priority layouts)
- **Status:** confirmed

## Situation

Each thread showed some idle time in the profiles, so moving work (back-end recording, the IOP step, the status log,
the sound mixer) to "the free core" looked like a win. Each move measured flat or slower.

## Cause

The idle time is fragmented and the threads feed each other; a worker steals cycles from a pipeline thread at the
wrong moment, adds hand-offs, and the threads also share L2 and memory bandwidth. A boosted sound mixer allowed onto
the game thread's core preempted it.

## Rule

- Assume no free core. A work move must make the work cheaper, not just move it.
- Place threads by measured slack: affinity and priority layouts are levers (game thread highest; VIF1 / GS one step
  below; a boosted mixer between them so it takes an idle core or the pipeline threads' time, never the game's).
- An adaptive affinity (switching a mixer's core mask by which thread has slack, at most once a second) paid in a
  menu-heavy screen.
- Do not require a kernel plugin or the system core: players should not need extra setup.
- Never pin a lower-priority thread to a single core that a higher-priority thread may spin on: the scheduler does not
  time-slice across priorities, so the pinned thread is starved forever (a sound mixer pinned to the game thread's core
  deadlocked the run while the game spun in an unpaced wait loop). Allow at least two cores.
- Bound a thread's whole ceiling before placement work: switching the sound mixer and output off entirely was worth
  only 2 % in a menu window, so no placement of it could pass the gate there.
- The saturation is a property of the mode: under real-clock frameskip play the game thread can be the wall next to
  idle cores (see the idle-core note).

## Evidence

Real PS Vita PCH-2000: GS back-end worker -9..-13 %; IOP step on core 1 -1..-2.4 points on every window (kept in step
and deterministic, still slower); status thread 0 in gameplay (it did remove a 25-78 ms once-a-second log hitch);
mixer affinity allowing core 0: a game-thread-bound town window +2.1 points but a VIF1-bound window -7.9; the priority layout
above: +1.5 points in the crowd window, others within noise; adaptive mixer mask +3.1 points on a menu screen. Mixer and sound output pinned to core 0: deadlock at frame 2621 (the
game thread 99 % on core 0 in a spin wait, the mixer ready and never run); sound off entirely: -2.0 % session time.

## Related

[Thread wake latency](vita-thread-wake-latency.md),
[Media Engine rules (PSP)](media-engine-rules.md),
[Idle core under frameskip](vita-idle-core-under-frameskip.md)
