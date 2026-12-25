# Sound

Source: SNDBENCH, MEPORTBENCH, DISCPORTBENCH. ms = CPU time for 1/30 s of sound, voices at 22 kHz, chunks of 256 frames.

| voices | PS2RC's engine | integer, voice by voice | VFPU, voice by voice |
|---|---|---|---|
| 8 | 4.43 | 2.30 | 1.44 |
| 24 | 12.4 | 6.09 | 3.78 |
| 48 | 24.2 | 11.9 | 7.44 |

1. **Render on the Media Engine.** It takes the same time as the main CPU; the main CPU then pays 0.2 ms for the commands, plus up to
   0.9 if it follows 48 voices itself. Each command empties its data cache; refilling 8 KB takes 22 us more.
2. The integer renderer gives the same bits in half the time, but only for voices of constant volume and envelope; others need the
   general path. The VFPU one is up to 38 of 32768 off and runs only on the main CPU.
3. 256 frames a chunk. 64 cost 5 % in the engine, up to 32 % in fast code.
4. Mixing only the loudest 24 of 48: -40 %. The others are still decoded, so the game sees the same positions.
5. Load banks in 64 KB pieces in a thread of their own: 86.5 % of the CPU stays with the game, with 4 KB pieces 67 %.

In the one real port measured, sound switched off completely saved 5.3 ms a picture. That is the ceiling there, not what moving it to
the Media Engine gains. 8 voices for 16 without interpolation: none seen.

Not measured: a real game's mix of voices, the integer renderer on the Media Engine beside a game, reverb.
