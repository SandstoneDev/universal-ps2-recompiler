# On the Vita CPU, memos and reuse caches rarely pay: comparing the key costs about as much as recomputing

- **Category:** hardware
- **Summary:** An exact memo needs a compare and a copy of its key and result through cold memory; on the A9 that cost as much as the work it skipped even at 92 % hits; a memo pays only when the skipped work is much larger than a cache-line compare of its inputs.
- **Applies to:** PS Vita (and other memory-bound CPUs); memo, reuse and dirty-tracking schemes in natives, back-ends and upload paths
- **Evidence:** real PS Vita PCH-2000 (device A/Bs of several exact memo schemes with check modes)
- **Status:** confirmed

## Situation

Profiles showed the same inputs computed again and again (vertex compensation, visibility verdicts, a flush state that
was 93 % identical to a known one). Memos were built, checked exact, and measured 0 or slower.

## Cause

The A9 is memory-latency bound beyond L2. A memo touches its table (cold), compares the key, and copies the stored
result: that is the same memory traffic the original computation had, plus the misses for the table.

## Rule

- Before building a memo, estimate: skipped work must be >> the compare + copy of its inputs and outputs.
- Prefer removing the work outright (a dedicated path that does not need the generic state) over memoising the
  generic path.
- Keep each memo behind a switch with a check mode and measure it on the device with the memo cold.

## Evidence

Real PS Vita PCH-2000: an exact memo of a vertex-compensation stage, 92 % hits, stage time 1.57 -> 1.74 ms (slower);
an exact visibility-verdict reuse, 56-77 % reuse, stage 1.79 -> 2.13 ms (slower); a 64-entry flush-state reuse table
with exact re-checks cost 14-16 us per hit against a 100 us flush that still needed a 35-50 us fast flush (net 0).
Partial texture rewrites and block-level dirty tracking also cost more in checks than they saved.

## Related

[CPU bandwidth and L2](vita-cpu-bandwidth-l2.md)
