# What to cut in the game

Source: ENGINEKNOBS in PS2RCBench. **One real port, one city scene by day.** The method and order carry over, the milliseconds do not.
Controls spread by 0.7 to 5 ms.

| change | ms a picture |
|---|---|
| density of people and cars, 25 to 10 % | **-18** |
| level-of-detail distance, 100 to 60 % | -2.5 |
| draw distance, 180 to 112 m | -1.5 |
| filter, glow, sky effects, shadows, trails off, all together | none seen |
| textures at half size, mipmaps already on | none seen |
| only to measure: all pixels (1 x 1 clip) | -1.6, inside the noise |
| only to measure: buildings not drawn / no sound | -11.9 / -5.3 |

- Five people and three cars cost 30 ms; leaving them undrawn saved 8. Most of it is thinking, not drawing.
- So: find out with the 1 x 1 clipping rectangle whether pixels cost anything. If not, leave resolution, textures and effects alone. If
  they do, the GE is the limit and this order is turned round: pixels, textures and effects first.
- These knobs change the player's game: ask the owner, make each an option.
- Gains do not add up: measure the preset as a whole, twice, with controls around it.
- Check in the log what a switch really did. One "off" here turned on a slower path.
