# Initial Tune (Dec 17, 2026)

The first full filter and PID tune, following Jev FPV's *"Everything You Need to Know About Tuning FPV Drones in just 25 Minutes"*. This section is a fixed record: it shows what I did that day and isn't edited later. Changes from here on go in the [journal](../journal/README.md).

Order: **setup → noise analysis → filters → PIDs**. Filters come first because a PID tune depends on how much delay the filters add.

---

## 1. Setup

**Backup and presets.** Saved a CLI backup ([`config/pre-tune-backup.txt`](config/pre-tune-backup.txt)) first. Applied the `CRSF - ExpressLRS` RC link preset with the Racing style. Racing uses less RC smoothing, which means less stick-to-motor delay.

**Blackbox.** Onboard flash at 1/2 rate (2 kHz), debug mode NONE. The video's `GYRO_SCALED` debug mode is gone in current Betaflight; the standard **Unfiltered Gyro** field replaces it.

![Graph setup](images/01-blackbox-graph-setup.png)
*Graph 1: filtered gyro (what the PID loop sees). Graph 2: unfiltered gyro (raw sensor). Comparing the two shows what the filters remove.*

**Loop rates.** Gyro at 8 kHz, PID at 4 kHz (`pid_process_denom = 2`).

![Loop rates](images/04-loop-rates.png)

---

## 2. Noise analysis (throttle sweep)

Flew a slow 0→100→0 % throttle climb, then viewed **unfiltered gyro, frequency vs throttle**.

![First sweep](images/02-first-sweep-messy.png)
*First attempt: the throttle climb was jerky, so the noise smears everywhere. Unusable.*

![Clean sweep](images/03-clean-throttle-sweep.png)
*Redo: a steady 5–8 s climb with no other stick input.*
- **Diagonal line** = motor noise. Its frequency rises with RPM, about 350 Hz at 40 % throttle up to 650+ Hz at 90 %. There are two parallel lines because the motors run at slightly different speeds.
- **Bright spot near 460 Hz at ~0 % throttle** = throttle chop or descent. Watch it in case it's a frame resonance.
- Hover motor frequency ≈ 234–238 Hz (from PIDscope).
- My lines sit differently from Jev's because he's on 6S with an H743 board, and I'm on 4S with an F405.

---

## 3. Filters

![Filter tab](images/05-filter-tab.png)

| Filter | Setting | Why |
|---|---|---|
| Gyro LPF1 | Off | The RPM filter and notch handle the motor noise. |
| Gyro LPF2 | PT1, static 1000 Hz | Jev keeps a light low-pass as insurance instead of disabling it, and I did the same. At 1000 Hz it's well above the noise, so it adds very little delay. |
| Gyro filter multiplier | 2.00 | Less filtering overall (less delay). |
| RPM filter | 3 harmonics, Q 700, min 120 Hz, fade range 50 Hz | Notch filters that follow each motor's measured RPM through bidirectional DShot. |
| RPM weights | 90, 50, 90 | The 2nd harmonic is dimmer on 3-blade props, so it gets a weaker notch (less delay). |
| Dynamic notch | Count 1, Q 800, 180–250 Hz | A backup notch for non-motor noise (frame resonance). Count 2→1 because the RPM filter already covers the motors. Higher Q = narrower notch = less delay. |
| D-term LPF1 | Dynamic biquad, 82–165 Hz, expo 7 | D amplifies high-frequency noise, so it gets the heaviest filtering. |
| D-term LPF2 | Off (PT3 type selected, 0 Hz) | Following Chris Rosser's method from the video. |
| Yaw LPF | 100 Hz | Small effect; left on. |

![RPM weights](images/06-rpm-weights-cli.png)
*`rpm_filter_weights` in the CLI. The weight is notch depth per harmonic: 100 = full notch, 0 = harmonic off.*

![Fade range](images/07-rpm-fade-range-cli.png)
*`rpm_filter_fade_range_hz`: the notch fades in over this range above the minimum frequency instead of switching on all at once.*

![Dynamic notch](images/08-dynamic-notch.png)

![D-term LPF](images/09-dterm-lpf.png)

**Note:** PIDscope's advisor later suggested `rpm_filter_min_hz 160` and D-term 70–140 Hz (screenshot 20 shows them marked "Applied"). The saved diff still has **120 Hz** and **82–165 Hz**, so those changes never reached the flight controller. Check this before the next filter change.

---

## 4. PIDs

**Unlocked PID authority:**
```
set pidsum_limit = 1000
set pidsum_limit_yaw = 1000
save
```
![pidsum limits](images/10-pidsum-limits-cli.png)
*The PID sum limit caps the total P+I+D+F output. Raising it lets the sliders' full effect reach the motors.*

**Isolated P and D:** set I (drift-wobble), feedforward (stick response), and D max (dynamic damping) to 0. The step response then shows only the P/D behavior.

![Sliders zeroed](images/11-sliders-zeroed.png)

**Test flights:** angle mode, a 5+ s hover at the start (PIDscope needs it), then 20–60 s of sharp roll/pitch stick snaps. Felt motor temperature after every flight.

### Step 1: Master multiplier

Raised it by 0.1 per flight starting from 1.1.

![1.6 log](images/12-master-1.6-log-ringing.png)
![1.6 step](images/13-master-1.6-step.png)
*At 1.6 the step response rings around 1.0 at about 50–60 Hz and the motors ran warm. Too much gain.*

![1.4 step](images/14-master-1.4-step.png)
*I chose **1.4**.*

### Step 2: Tracking (P and I)

Master 1.4, damping 1.05, with I, FF and D max still at 0.

| Tracking | Roll P/D | Roll peak | Pitch peak | Result |
|---|---|---|---|---|
| 0.9 | 56/44 | 0.99 @ 117 ms | 1.00 @ 103 ms | Overdamped: slow, no overshoot |
| 1.0 | 63/44 | 0.96 @ 56 ms | 0.99 @ 126 ms | Faster, slight ripple |
| 1.1 | 69/44 | 1.04 @ 54 ms | 0.99 @ 135 ms | Fast but underdamped: rings |

![Tracking 0.9](images/15-tracking-0.9.png)
![0.9 vs 1.0](images/16-tracking-0.9-vs-1.0.png)
![Tracking 1.1](images/17-tracking-1.1.png)

### Step 3: Damping (D)

![Damping 1.15](images/18-damping-1.15.png)
*Tracking 1.1 with damping raised to **1.15** (roll D 44→48): the ringing mostly goes away and the response is close to critically damped. D works like the shock absorber in a spring-mass system.*

### Step 4: Adding I, D max and feedforward back

| I / D max / FF | Roll peak | Pitch peak | Yaw peak | Result |
|---|---|---|---|---|
| 1.0 / 1.2 / 1.4 | 1.07 @ 61 ms | 1.03 @ 89 ms | n/a | More overshoot |
| 1.0 / 1.2 / 1.1 | 1.10 @ 52 ms | 1.03 @ 76 ms | 1.31 @ 13 ms | Worse (short 25 s log) |
| **0.8 / 1.3 / 1.2** | **1.06 @ 72 ms** | **1.05 @ 77 ms** | **1.76 @ 12 ms** | **Kept for roll/pitch** |

![Adding I/Dmax/FF](images/19-adding-i-dmax-ff.png)
![Final compare](images/20-final-compare-advisor.png)
*Final comparison against every earlier log. Roll and pitch are good. Yaw overshoots to 1.76, a planned fix is `f_yaw` around 100. The D-term bump at 52–54 Hz appears in every log, so it's likely mechanical (prop, frame, loose screw) rather than a tuning problem.*

---

## 5. Result: tune v1

| P / I / D / D max / F | Roll | Pitch | Yaw |
|---|---|---|---|
| | 69 / 104 / 48 / 69 / 210 | 86 / 131 / 65 / 95 / 262 | 69 / 104 / 0 / 0 / 210 |

Other settings from the diff: anti-gravity 120, I-term relax cutoff 20, dynamic idle 30 (× 100 RPM), thrust linear 40, TPA mode PD (rate 50, breakpoint 1250).

The full saved config is in [`config/tune-v1-diff.txt`](config/tune-v1-diff.txt). It's the source of truth if anything here disagrees with it.

---

## 6. Lessons from the first tune

- Follow the video's **process**, not his numbers. Logging device, filter ranges and PID values all depend on hardware.
- Old Betaflight 4.5 CLI dumps don't paste safely into 2025.12+ (the D / D max names swapped).
- **Download logs before erasing the flash.** I lost the first logs.
- **Change one thing per flight.** Changing three sliders at once made the results impossible to attribute.
- Longer logs (60 s+) give trustworthy step responses. Short logs are dominated by a few stick snaps.
- Tuning fixes control problems, not mechanical ones (the 52–54 Hz bump).
