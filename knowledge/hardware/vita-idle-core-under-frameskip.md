# Under frameskip play the game thread walls battles next to an idle core: a worker can pay there

- **Category:** hardware
- **Summary:** With real-clock pacing and frame skipping (extra logic steps per drawn frame), heavy battle scenes are walled by the game thread alone while the VIF1 and GS threads run at 50-65 % and two app cores sit 20-30 % idle each; moving the IOP's vblank step to a worker paid +7-12 % drawn fps there, but lost 2-4 % where the GS or VIF1 thread was near full. Measure core idle in the play mode, not only in deterministic replays, and switch such workers by load; a native record build moved as in-order jobs also paid (+7-8 %), but data-parallel help with the game thread's own loops lost (-6.5 to -9.7 %).
- **Applies to:** PS Vita ports with a game thread, a VIF1/VU1 thread and a GS/GPU thread; frameskip / real-clock play modes; worker-thread designs
- **Evidence:** real PS Vita PCH-2000 (sampler profiles with per-thread run time and per-core idle; interleaved A/B runs)
- **Status:** confirmed

## Situation

Every earlier worker design (a GS back-end worker, the IOP step on another core) lost speed, measured in deterministic
replays where the GS thread was the wall or close to it, and the lesson became "the cores are saturated". In the play
mode (virtual time follows the real clock; the game runs 1.3-1.9 logic steps per drawn frame to keep full game speed),
the battles became the slow places, paid in drawn frames per second.

## Cause

Frame skipping moves work toward the game thread: each drawn frame now carries several logic steps but one frame of
GS and VIF1 work. In the battles the game thread ran 95-99 % busy while the VIF1 and GS threads ran 50-65 % and cores
1 and 2 were 20-30 % idle each (~25 ms of idle CPU per ~55 ms drawn frame). The idle exists only in that mode and those
scenes; GS-heavy scenes (a boss whose screen effects keep the GS at 80-95 %) have almost none.

## Rule

- Profile per-core idle and per-thread run time in the mode the player uses (real-clock / frameskip), separately from
  the deterministic benchmark replays; "no free core" may be true in one and false in the other.
- Where the game thread is the wall next to idle cores, move self-contained work with few hand-offs a frame (the
  IOP's per-vblank step: ~1 ms, 3-4 synchronous calls a vblank) to a worker; keep the result deterministic in game
  time (join at the next vblank or when the game touches the IOP) so replays stay valid.
- A worker above the VIF1 / GS threads takes their time where they are near full; a worker below them is preempted
  and the game thread waits at the joins. Neither placement wins in a GS-bound scene, so switch by load (for example
  once a second on max(VIF1, GS busy) with hysteresis) between "concurrent" and "run at the join".
- Data-parallel helpers for the game thread's own native loops (chunks claimed from an atomic counter by both the game
  thread and the helper, the game thread never waiting for work it would not have done) were exact and SLOWER: the
  helper shares L2 and memory with the game thread and preempts the VIF1 thread on its core. What paid is a separate
  unit of work with its own data and few hand-offs a frame: the IOP step, or a render producer's record build posted
  as ordered jobs.

## Evidence

Real PS Vita PCH-2000, play mode, two heavy battles and two lighter ones. Census: game thread 95-99 %, VIF1 50-62 %,
GS 54-65 %, core 1 / 2 idle 21-31 / 23-24 % (one GS-bound boss: GS 81 %, idle 6 / 10 %). IOP step on a worker vs the
same semantics in line (interleaved ABBA, 4+4 runs): +7.4 % and +11.7 % drawn fps in two windows of the heaviest
battle (logic steps per drawn frame 1.48 -> 1.38), +2-5 % in two others (2+2), -2 to -3 % in the GS-bound boss and in a
VIF1/GS-heavy effect window (2+2). Worker stats: job ~0.9 ms a vblank, the game waited ~120 us per job at ~17 % of
joins, ~3 synchronous calls a vblank at ~52 us each. A 12 MB worker stack cost 12 MB of main memory; the IOP's 25
coroutine stacks needed ~1.6 MB. Load-adaptive switch (concurrent below 72 %, at the join above 80 % VIF1 / GS busy):
heaviest battle +9.5 %, the GS-bound boss +0.9 / +1.9 % (instead of -2 to -3 %); a worker placed below VIF1 / GS was
much worse (preempted: the game waits at the joins). Data-parallel cull helpers on core 1: -6.5 / -9.7 % (4+4, every
on-run below every off-run) and -1.0 / -0.5 fps where 80 % of the chunks ran in parallel.

## Related

[The Vita's cores are saturated (plain replays)](vita-cores-saturated-placement.md),
[Vita thread wake latency](vita-thread-wake-latency.md)
