# Alpha-test discard on blended, depth-writing layers is a GPU wall on the Vita, and only removing the test fixes it

- **Category:** hardware
- **Summary:** Layers drawn blended with an alpha test that discards and with depth writes on (punch-through foliage, mist sheets) defeat the tile GPU's hidden-surface removal and cost per layer; dropping all colour work but keeping the discard pass costs the same, a depth pre-pass costs an extra draw, and the only exact-free forms are per-triangle proofs that rarely apply; removing the test pays (+15 to +21 points) but changes the picture.
- **Applies to:** PS Vita (SGX543) back-ends drawing GS alpha-tested, depth-writing environment layers
- **Evidence:** real PS Vita PCH-2000 (skip, null and test-off bounds; seven restructuring variants; host per-triangle census; shots)
- **Status:** confirmed

## Situation

Two environment-heavy areas ran at 71-79 % with the GPU at the wall; skipping the environment draws gave +18 to +26
points, the null GPU the same. Draw counts and host counts were the same in two areas that ran at 100 %. The tempting
reading was "opaque cut-outs with discard"; a device census of refusal counters showed 85 % of the alpha-tested draws
were blended two-pass batches (blend on, depth GEQUAL with writes, AFAIL "framebuffer only") and only 10-15 % were
opaque cut-outs.

## Cause

On the SGX the discard decides coverage after the fragment program runs, so early depth and hidden-surface removal
cannot reject the layer: every layer under the test is shaded, and blended layers have no HSR to begin with. The
cost is the discard itself, not the shader, the texture fetch, the mips or the draw count.

## Rule

- Census the real GS state of the wall class on the device (blend, depth mode, test mode, fail mode) before
  designing; a class named from the host or from a hypothesis can be the minority.
- Bounds that tell apart: pass one with no colour work but the discard kept (0 here: cost is the discard); test off
  (the ceiling); mips off; minimal shader. Do not build a depth pre-pass or hold-behind-opaque scheme if the
  discard-only bound is flat: its first pass is the discard.
- Splitting a blended pass into depth+test, colour EQUAL and a plain pass costs a third draw per run (-2 points).
- Exact test removal needs a proof that the test cannot fail for a triangle or batch (texel box of its UVs against
  the texture's alpha): census the free-pixel share first, with the device's own proof switches on (a host census
  must use the same switches as the device). Here it was 0 to 5.5 %.
- Check the inverse proof too: a pass whose alpha test can NEVER pass (texel alpha range x vertex alpha range below the
  reference, with a level to spare) draws nothing but still pays the full discard cost; skip it, exactly. For lit
  items, cache per-batch maxima of the alpha factors at mesh load and prove "cannot pass" per batch. An occlusion-query
  census on the host with the depth test off shows a perfect proof's reach per class in one run.
- Before building around draw order, census which fragments a discard pass shades (passing, failing, hidden): when
  the work is mostly alpha-failing fragments in front of the surface, no front-to-back order removes it (5-18 % here).
- Alpha-to-coverage does not exist on the Vita: GXM has no state for it, the Cg compiler refuses every coverage or
  sample-mask output and every sample-index input, and only one colour output is allowed. A depth-replace shader
  (failing pixels get an unreachable depth) is slower than the discard and not exact, because the depth output is
  clamped to [0, 1].
- Opaque cut-outs that can be reordered pay little when drawn front to back: the depth they write rejects the hidden
  layers before shading. Blended ones cannot be reordered.
- Dropping the test is an effects-tier change that needs a person to look at it: the alpha-0 texels
  start to write depth, which cuts away the later depth-tested mist layers.

## Evidence

Real PS Vita PCH-2000: environment skip +18.5 / +25.6 and +7.7 / +23.6 points in two areas; all tests off +14.9 /
+21.7 and +6.0 / +19.5; only the blended class's test off +14.2 / +20.9 and +5.2 / +15.5; discard-only pass 0; depth
pre-pass 0 and -1.9 / -1.4 to -2.3 for the three-draw split; holding opaque cut-outs behind opaque draws flat; mips
-0.2 to +0.5. Shots after test removal: 14-22 % of pixels more than 8 levels off, mist mostly gone in one area, hard
dark fringes on soft haze in the other.

Synthetic (micro-benchmark app, 960x544 4x, DF32 load/store), per full-screen layer: plain 0.25 / 0.50 ms (opaque / blended),
discard 1.21 / 1.38, discard with depth write off the same, depth-replace 1.48 / 1.68; discard front to back 0.12 / 0.17.

Never-passing first passes skipped (exact: host frames and device shots byte-identical): they held 51 % and 26 % of
the class's depth-passing first-pass fragments in the two areas; +4.0 / +5.7 and +1.8 / +3.3 points (3 pairs each);
the lit variant +0.8 in an effect window; characters' ceilings were <= 0.6 and not built.

## Related

[Vita fragment costs](vita-fragment-shader-costs.md)
