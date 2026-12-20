# A Vita on a benchmark rig can power off from the charger or cable, not from the software: log the battery

- **Category:** hardware
- **Summary:** A test Vita running jobs back to back, plugged in, powered off by itself three times in a day (cold boot with the logo, battery 100 -> 35 % in about 6 h under constant load); a different cable fixed it; log battery percent, charging state, voltage, battery temperature and clocks in the periodic line, and suspect charger, cable and battery before software; the OS may return cached values.
- **Applies to:** unattended PS Vita test rigs (job queues, soaks, overnight runs)
- **Evidence:** real PS Vita PCH-2000 (three power-offs in a day, then none after a cable swap); logging added in the periodic status line
- **Status:** partly confirmed

## Situation

The rig's console went dark mid-run, with the PS logo on the next start (not standby), at unrelated times; one outage
lasted 6.5 hours until someone noticed. A build that added the battery log failed to start on the device that day;
the known-good build failed the same way until the console was reset, so the logging was not the cause.

## Cause

Probably the charger or cable could not supply the load: the battery drained while "charging" (100 -> 35 % in about
6 h). Not proven; after the cable swap the power-offs stopped. Whether the OS's battery reading is fresh each time is
unknown: readings may be cached.

## Rule

- Put battery percent, AC and charging flags, voltage, battery temperature and clocks into the periodic log line so a
  dead console has a trail; do not trust one flat reading as proof of anything.
- On a power-off: tell the person quickly, suspect the charger and cable first (swap), then the battery, then
  software; do not start a software investigation unless it returns after the swap.
- A watchdog alert (device unreachable) must reach a human, not sit in a log.
- After a failed start with a known-good build, reset the console before blaming the build.
- Use the original or a known-good high-current charger for rigs that run at full clocks for hours.

## Evidence

Real PS Vita PCH-2000: power-offs at 00:41 (6.5 h down) and 08:17 on one day and a third later; cold boot each time;
battery 100 -> 35 % in about 6 h while plugged in under constant load; none after the cable swap. The logging
(battery, AC, charging, voltage, temperature, clocks every 30 s) was restored once the launch failures were traced to
the console state.

## Related

[Power-offs around exit (PSP)](power-off-around-exit.md),
[Cores are saturated](vita-cores-saturated-placement.md)
