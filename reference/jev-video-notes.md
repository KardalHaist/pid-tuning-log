# Source Video Notes

**Video:** Jev FPV, *"Everything You Need to Know About Tuning FPV Drones in just 25 Minutes"* (about 2 years old). He credits Chris Rosser and Brian White (PIDtoolbox) for the method.

## His process, in order
1. **ESC (BLHeli_32):** latest firmware, motor timing auto, PWM frequency 24/24 kHz (48/48 for casual flying).
2. **Betaflight:** RC link preset (ELRS 500 Hz, freestyle), blackbox at 2 kHz with `GYRO_SCALED` debug.
3. **Throttle sweep:** slowly 0→100→0 % in about 30 s, with full flying weight.
4. **Filters** from the frequency-vs-throttle plot: gyro LPF mostly off, RPM filter weights to suppress the dimmer harmonic, RPM min Hz just below where the noise starts plus a fade range, a dynamic notch for the frame resonance (Q ≤ 1000), and D-term LPF from Rosser's method (LPF2 off, 80–110 Hz, expo 7, biquad).
5. **PIDs:** `pidsum_limit` 1000. Zero FF, D max and I. Raise the master multiplier until motors warm up or whistle. Then P&I (0.8→1.2), then I-term by feel, I-term relax 20, anti-gravity, FF from setpoint-vs-gyro, and dynamic damping.

## Where I differ, and why

| Jev | Me | Reason |
|---|---|---|
| BLHeli_32 ESC, 24 kHz | Bluejay (BLHeli_S), 48 kHz | Different ESC. 48 kHz is smoother and quieter, and I picked it before filter tuning. |
| Blackbox to serial port | Onboard flash | Serial port is for an external logger such as OpenLager. |
| `GYRO_SCALED` debug | Unfiltered Gyro field | Removed in current Betaflight. |
| ELRS 500 Hz preset, freestyle | Auto CRSF preset, racing | The new preset detects the link automatically. Racing means less RC smoothing. |
| PIDtoolbox | PIDscope | A current tool that does the same job. |
| 6S, H743 | 4S, F405 | Different noise frequencies, so his filter numbers don't transfer. |
| D-term LPF 80–110 Hz | 82–165 Hz | Set from my own noise plot. |
