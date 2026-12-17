# PID Tuning Log: Aogiri (3.5" FPV Quad)

A journal of learning to filter- and PID-tune my 3.5" freestyle quad using Betaflight blackbox logs and PIDscope.

Build documentation for the quad itself lives in the main build repo, [3.5-inch-fpv-open-platform](https://github.com/KardalHaist/3.5-inch-fpv-open-platform).

## How this repo is organized

| Folder | What's in it |
|---|---|
| [`initial-tune/`](initial-tune/README.md) | **Fixed record.** The first full tune (Dec 17, 2026), following Jev FPV's tuning video and adapted to my hardware. Annotated screenshots plus the saved config. Not edited after the fact. |
| [`journal/`](journal/README.md) | **Ongoing.** One entry per flying session: what I saw in the blackbox, what I changed, what happened. |
| [`reference/`](reference/jev-video-notes.md) | Notes on the source video and where my process differs from it. |

## Hardware and firmware

| Item | Value |
|---|---|
| Frame | FlyFishRC Volador VX3.5 (160 mm wheelbase) |
| Flight controller | SpeedyBee F405 Mini (STM32F405, 8 MB onboard blackbox flash) |
| ESC | SpeedyBee BLS 35A Mini V2 4-in-1, layout J-H-40 |
| ESC firmware | Bluejay 0.21.0, 48 kHz PWM |
| Motors | T-Motor Pacer P1604 3800KV |
| Props | HQProp T3.5x2.5x3 |
| Battery | 4S LiPo |
| Receiver | ExpressLRS 2.4 GHz (CRSF) on UART2 |
| Betaflight | Firmware 2026.6.2, Configurator 2026.12.2 |
| Loop rates | 8 kHz gyro / 4 kHz PID (`pid_process_denom = 2`) |
| Motor protocol | DShot300, bidirectional DShot on (RPM telemetry) |

## Tools

- Betaflight Configurator and Blackbox Explorer
- PIDscope (Windows release, props set to 3.5")
- Blackbox: onboard flash, 1/2 sample rate (2 kHz)

## Current tune

**tune v1** (from the initial tune). The full CLI diff is in [`initial-tune/config/tune-v1-diff.txt`](initial-tune/config/tune-v1-diff.txt). Any later changes are logged in the journal.
