# Thread and coroutine stacks are often reserved but untouched: measure the high-water mark, then shrink

- **Category:** hardware
- **Summary:** A Vita build reserved a 24 MB app stack and carved 7.9 MB of guest coroutine stacks from it, of which only 45-52 KB was ever touched; measuring high-water marks and shrinking the reservation freed 12-16 MB of main memory at no speed cost.
- **Applies to:** PS Vita (and any target) where guest EE/IOP threads run as coroutines carved from one host thread stack
- **Evidence:** real PS Vita PCH-2000 (stack fill pattern high-water marks, in-step replays)
- **Status:** confirmed

## Situation

The build ran out of main memory at the movie peak. The largest blocks were the heap, the code and, surprisingly, the
app thread stack.

## Cause

The stack sizes were set generously once and never measured: 1 MB for the main EE coroutine, 256 KB for every other
EE and IOP coroutine, 28 stacks in all. Guest threads use little host stack; the IOP coroutines used at most 8 % of
64 KB.

## Rule

- Fill stacks with a pattern at creation and log the high-water mark of each at exit (or on a switch).
- Size the reservation from the measured peak plus a margin; make the size a run option so a crash can be answered by
  a bigger stack without a rebuild.
- Coroutine stacks must still be carved from the host thread's own stack (see the PSP note): shrink the parent, do
  not move the children elsewhere.

## Evidence

Real PS Vita PCH-2000: app stack 24 MB, carved 7.9 MB (EE 1 MB + 256 KB each, IOP 256 KB each), touched 45-52 KB in
all; app stack 12 MB: free main memory at the movie peak -2.0 -> +10.2 MB, steady state 14.3 -> 26.6 MB, replay in
step, exit 0; IOP coroutine stacks at 64 KB allowed an 8 MB app stack (+4 MB more).

## Related

[Coroutine stacks in the thread stack (PSP)](coroutine-stacks-in-thread-stack.md),
[Main-memory budget](vita-main-memory-budget.md)
