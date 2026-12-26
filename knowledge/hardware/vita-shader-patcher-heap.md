# The GXM shader patcher heap fills over long play: size it for hours, make refusals loud

- **Category:** hardware
- **Summary:** Fragment programs made per variant or key and never freed fill the shader patcher's USSE heap after hours of play (about 0.46 KB each, 64 KB held about 140); then creation fails and draws vanish silently; size the heaps generously, log occupancy, and draw refusals in a loud colour.
- **Applies to:** PS Vita sceGxmShaderPatcher users that create programs on demand (GS emulation shader variants, native renderers); any per-key GPU object that is never freed
- **Evidence:** real PS Vita PCH-2000 and a tester's console after long play; benchmark replays
- **Status:** confirmed

## Situation

A tester saw textures and characters disappear after long play; a restart cleared it. No benchmark replay and no host
check had ever shown it.

## Cause

sceGxmShaderPatcherCreateFragmentProgram returned an out-of-memory error (805b0024) once the 64 KB fragment USSE heap
held about 140 programs, and the port silently dropped those draws. The replays are short and repetitive: they reached
only 85-103 programs.

## Rule

- Size the patcher heaps for long play (fragment USSE 512 KB was enough here) and print occupancy and peaks in every
  stats block.
- Make every refusal loud: a visible colour on screen and a log line with the frame, never a silent skip.
- For any GPU object made per variant or key and never freed, check occupancy against long play logs (hours, many
  areas), not against benchmark replays.
- Keep the previous run's log at launch, so a tester's evidence survives a relaunch.

## Evidence

Real PS Vita: 64 KB fragment USSE heap, about 0.46 KB per fragment program, full at about 140 programs; benchmark
replays 85-103 programs; after raising the heap and adding occupancy lines no refusals in multi-hour soaks.

## Related

[Main-memory budget](vita-main-memory-budget.md)
