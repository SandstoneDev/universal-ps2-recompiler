---
name: ps2rc-psp-porting
description: "Use when a PS2 game recompiled with PS2RC (or another static recompiler with high-level emulation) runs on a real PSP and is slow, stutters, loads slowly or drops to 20 fps, or when choosing translator options, compiler flags, scratchpad, VFPU, texture, display-list, sound, Media Engine, frame-pacing, disc-streaming or quality settings for such a port. Triggers: port PS2 game to PSP, PS2RC, recompiled game slow, low FPS, -Os, I-cache misses, did this change help. PSP only: not for PS Vita."
---

# Porting a recompiled PS2 game to the PSP: measured rules

Every number comes from [PS2RCBench](https://github.com/SandstoneDev/PS2RCBench) on a PSP-3008 at 333 MHz. The benches are synthetic
(only what is marked "real port" is from a game): a percentage is the gain **in that piece of work**, never a forecast for the frame. Say "not measured" where a file here says so; do not fill the gap
with an estimate.

**Valid for the PSP only.** On a Vita or another host use the way of measuring and the order "find the limit first". Every number and
every rule below is unproven there (other caches, CPU, GPU, storage) until measured again.

General PSP work (GE, build, crashes): skill `psp-developer`. Boot, HLE, game packs: PS2RC's porting guide.

## Order of work

1. Correct first: exact clamping, checks on. Fix clock, scene and log.
2. **Find the limit before changing anything:** four runs in one fixed scene: 1 x 1 clipping rectangle (pixels), nothing drawn, no
   sound, no characters. Then the hardware counters. -> [measuring.md](references/measuring.md)
3. Translator level and flags. -> [translator.md](references/translator.md)
4. Pace and disc. -> [pace.md](references/pace.md), [disc.md](references/disc.md)
5. Textures and lists. -> [graphics.md](references/graphics.md)
6. Sound to the Media Engine. -> [sound.md](references/sound.md), [media-engine.md](references/media-engine.md)
7. The few hot functions left. -> [vector-units.md](references/vector-units.md), [memory.md](references/memory.md),
   [code-placement.md](references/code-placement.md)
8. Only then cut the game. -> [engine-knobs.md](references/engine-knobs.md)

Read the file of the topic before you answer or edit: the rules below have conditions.

## Rules that contradict intuition

| tempting | measured | do |
|---|---|---|
| `-Os`, because the I-cache is 16 KB | slower at every size: +17 to +32 %, more with 128-bit code | `-O2` for all translated code, also for cold units |
| keep the scratchpad copies, use the PSP's scratchpad | copies cost more than they save: -36 to -75 % without them | work in place |
| prefetch with `CACHE 0x1E` | no gain in loops: the next access waits | touch fewer lines. (`CACHE 0x18` before overwriting whole lines does pay: memory.md) |
| VFPU for everything | not bit-exact, half the results 1 ulp off, more after cancellation | picture only: lighting, particles, bones that place no hit box or attachment. Physics and logic stay on the exact path |
| lower resolution, smaller textures, effects off | in the one port measured, mipmaps already on, all pixels cost less than the noise | large textures without mipmaps: give them mipmaps first. Then test with the 1 x 1 clip |
| disc thread below the game, or plain `sceIoReadAsync` | data after 100 ms, up to 189 | reader **above** the game (0x18 for a game at 0x20), or `sceIoChangeAsyncPriority` |
| two frame buffers | 20 pictures a second when frames take 38 ms, where three give 26 | three |
| many open files | the 11th open fails, log and saves included | one image or joined files |
| the emulator says +20 % | it does not model caches, bus, GE or card | real PSP only |

## Is it faster?

A, B, A on the console, same scene, same clock, clock loop in the log (30 250 us for 2 M turns = 333 MHz). A difference below the
spread of the controls is "none seen", not a gain. One run each on two days proves nothing. -> [measuring.md](references/measuring.md)

If the CPU waits for memory, faster arithmetic gains little: touch fewer lines, move fewer bytes. If it computes, VFPU and better
translation pay.
