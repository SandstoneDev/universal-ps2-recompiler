# Vita thread hand-offs: a wake costs about 20 us, a fork/join about 40 us, and DelayThread never sleeps under 365 us

- **Category:** hardware
- **Summary:** A semaphore or event-flag wake reaches another core in 19-22 us, a fork/join round trip takes about 40 us (p99 up to 70) plus 16 us of the waker's CPU, and sceKernelDelayThread sleeps at least about 365 us for any argument 1-100 us; a worker item must move far more than 50 us of work per hand-off, and polls must not use short delays.
- **Applies to:** PS Vita worker-thread designs, GPU-wait and poll loops, sound or status threads
- **Evidence:** real PS Vita PCH-2000 (synthetic micro-benchmark app, 400 wakes per case, port clocks)
- **Status:** confirmed

## Situation

A GPU busy monitor that polled with a 50 us delay actually polled every 0.37 ms. Worker-thread designs were proposed
without knowing what one hand-off costs.

## Cause

The kernel's minimum sleep is about one scheduler tick. A wake is a kernel call plus a context switch; a busy
lower-priority thread on the target core adds about 3 us to preempt. Waking a thread on the waker's own core costs
the waker about 32 us (the woken thread runs first).

## Rule

- Never wait with sceKernelDelayThread(short): use semaphores, event flags or sceGxmNotificationWait.
- Cap hand-offs at a few dozen a frame, never per draw or per packet; each item must move >> 50 us of work.
- Spin on a shared flag (about 1 us) only where a core is truly free.
- A cheap hand-off does not make a worker pay when the cores are saturated: see the cores note.

## Evidence

Real PS Vita PCH-2000, us, median / p99 / max: semaphore wake into idle core 1 19 / 25 / 28; into a core running
lower-priority work 22 / 24-34 / 45-81; floating cores 1-2 the same; round trip 38-42 / 41-67 / 59-104; shared-flag
spin 1 / 7 / 10. Signal call costs the waker 8 us cross-core. sceKernelDelayThread(0) 5 us; (1), (50), (100) 363-372
us; (1000) 1165 us.

## Related

[Cores are saturated](vita-cores-saturated-placement.md)
