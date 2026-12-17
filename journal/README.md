# Tuning Journal

One entry per flying session, newest at the bottom. The rule is **one change per session**, so every result can be traced to a single cause.

| Date | Entry | Change | Outcome |
|---|---|---|---|
| 2026-12-17 | [First test flight on tune v1](2026-12-17-first-test-flight.md) | None (baseline) | Large overshoot on all axes |
| 2026-12-17 | [FF slider 1.25 → 1.10](2026-12-17-ff-1.10.md) | Stick response (FF) 1.25 → 1.10 | Pending flight |

## Entry template

Copy this into a new file named `YYYY-MM-DD-short-title.md`:

```markdown
# YYYY-MM-DD: Short title

**Tune going in:** v1 (or the entry it builds on)
**Conditions:** wind, battery, props, flying style (freestyle / angle-mode snaps / sweep)
**Log file:** btfl_XXX.bbl

## What I saw
- Step response (peak, settle, latency per axis):
- Noise / spectrum:
- How it felt:

## What I changed (one thing)
- `set ... = ...`

## Result
-

## What I looked up / learned
-

## Next
-
```
