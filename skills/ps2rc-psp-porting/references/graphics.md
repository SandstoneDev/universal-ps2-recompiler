# Graphics: GS to GE

Source: GSGEBENCH. Small synthetic meshes; CPU and GE timed apart.

A frame of 128 meshes of 64 vertices, CPU time:

| method | us a frame |
|---|---|
| convert every frame | 1991 |
| cached vertices, commands every frame | 508 |
| **cached list, one CALL a mesh** | **55** |
| table lookup + CALL | 76 |
| lookup + checksum of the source + CALL | 871 |

- Cache converted lists by source address; invalidate when the game writes or uploads the data. No checksums: 44 % of converting.
  The GE pays 0.28 us a CALL. How often a real game changes its data (the hit rate) was not measured: count it in your port.
- **Convert textures while loading.** 256 x 256, 8 bits, GS order: 1.1 ms in one direct pass, 5.1 ms with unscramble + swizzle.
  A 256-colour palette: 16 to 18 us.
- **Keep the game's strips.** One triangle list costs twice on the CPU and 1.4 to 2.5 times on the GE.
- **Never copy the screen with one sprite.** Columns of 32 pixels (32 bits) or 64 (16 bits): 1.07 ms for 6.45 in 32 bits, 0.66 for
  3.28 in 16.
- Glow through a half-size buffer (down + add): 1.4 ms in 32 bits, 1.1 in 16. Long chains of 16-bit blends lose dark tones.

Not measured: GS effects without a GE counterpart (destination alpha, channel shuffles), CPU and GE of a frame at once.
