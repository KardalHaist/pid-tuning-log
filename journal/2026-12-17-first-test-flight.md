# 2026-12-17: First test flight on tune v1

**Tune going in:** v1 ([initial tune](../initial-tune/README.md))
**Log file:** `1.4_ACTUAL/1st Test Fly/BTFL_BLACKBOX_LOG_AOGIRI_20261217_162612_SPEEDYBEEF405MINI.BBL`

## What I saw

![Step response](images/2026-12-17-first-flight-step.png)

| Axis | Latency | Peak | Peak at | Settles to |
|---|---|---|---|---|
| Roll | 8.1 ms | 1.61 | 17 ms | 0.93–1.03 |
| Pitch | 8.6 ms | 1.51 | 17 ms | 0.91–1.05 |
| Yaw | 5.6 ms | 1.68 | 13 ms | 0.89–1.02 |

- It levels out reasonably, but the initial response overshoots far past 1.0 on every axis.
- PIDscope notes: D-term line at 313 Hz, a narrow line at 37 Hz in hover (mount or frame?), and the D-term bump at 55 Hz again.

## What I changed
- Nothing yet. This is the baseline.

## Next
- Work out where the overshoot comes from, and fix it one change at a time.
