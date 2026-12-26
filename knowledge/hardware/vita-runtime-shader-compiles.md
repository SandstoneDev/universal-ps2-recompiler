# Vita runtime shader compiles: ship programs by key, compile misses in the background, never rename files on ux0 mid-game

- **Category:** hardware
- **Summary:** A Cg program compiled on the device (vitaShaRK / libshacccg) takes about 2 s and freezes the game when it is
  done in place. A cache named by a hash of the source goes stale on every generator edit, so ship by state key and
  regenerate. Compile the misses on a low-priority thread with a fallback shader. Write that thread's cache file
  straight to its name, because a temp-file remove + rename on ux0 stalled the game's disc reads for 0.5-1 s.
- **Applies to:** PS Vita ports that generate shaders at run time (GS emulation variants, native renderers), any
  on-device program cache
- **Evidence:** real PS Vita PCH-2000 (soak and replay logs with a freeze detector; stress A/Bs where every variant compiled at run time)
- **Status:** confirmed

## Situation

Players saw 3-5 s freezes on the first visit to new content. A soak froze for 68 s on 39 first-time compiles in a row.
The shipped program cache held about 500 programs, harvested from replays, yet content seen before still compiled
again.

## Cause

- One program costs 1.85-2.6 s of CPU in the system compiler.
- The cache file name was a hash of the whole source text. Any edit to the shader generator (a switch that rewrites
  the source, a new feature bit) renamed every program, so the shipped files became stale. Every key of the 68 s stall
  was in the logs' key history, but only under old hashes.
- Loading a cached program by opening one file per program on app0:/ux0: took 114-229 ms in game (against 4 ms at boot).
- A background compile whose cache write used a temp file + remove + rename stalled the game's disc reads 0.5-1 s:
  17 freezes in a 43-compile stress run. A direct write (open, write, close) gave 0 freezes, the same as no write at all.

## Rule

- Keep a census of the state keys (log every variant you create) and ship by key. A warm-up tool run compiles the
  current build's sources for the key list on the device; then harvest the programs into the package.
- Ship the programs as one file with a sorted index, kept open, one positioned read per program. Not one file each.
- Compile a miss on a background thread at the lowest user priority (a relative priority past 0x1000011F is refused
  with 80028023). The draw uses the general (uber) shader until the program is ready. Keep a few one-time capability
  checks synchronous.
- In that thread, write the cache file directly to its final name. A torn file is caught by the program's own size
  and sceGxmProgramCheck and compiled again. Never do remove/rename on ux0 during play.
- Background compiling is not free: a stress run that compiled every variant at once ran at 56 % against 89 %. A
  handful of programs per new area is cheap, which is why the warm-up still matters.
- A host harness can run the device's shader back-end over a null GPU API to list program requests, and its sources
  hash identically. But replays drift on the host, so its coverage was smaller than the device's own key history.

## Evidence

Real PS Vita PCH-2000, a GS-emulating port (2026-12-11): a player's freeze at a logged first-time compile; soak with 39
compiles (68 s); stress A/B on one replay: in place 2 s freeze per program; background + rename 17 disc freezes;
background + direct write 0 freezes. Warm-up of 788 keys: 354 compiles in 796 s, shipped set 504 -> 1022 programs (~1 MB).

## Related

[Shader patcher heap](vita-shader-patcher-heap.md),
[Fragment shader costs](vita-fragment-shader-costs.md),
[Cores saturated](vita-cores-saturated-placement.md)
