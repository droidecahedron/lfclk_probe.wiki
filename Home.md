Welcome to the lfclk_probe wiki!

High level obj:

# What it does

Tells you whether the 32.768 kHz crystal is actually running, at boot and in the field. On nRF54H20, nothing in the stack will: clock_control reports 20 ppm because BICR says 20 ppm, and a dead crystal doesn't edit BICR. There's no LF equivalent of the HFXO quality events, and an event register can't catch a crystal that dies in steady state anyway, since that produces no transition to record.

# How

Count the suspect clock against a trusted one.

`rtc130` counts LFCLK. A `TIMER` counts the 16 MHz path, made trustworthy by requesting accuracy on `fll16m` so it's HFXO-locked. DPPI wires RTC compare to timer capture so both gate edges land on exact LF ticks with the CPU out of it. Ratio the result against 32768.

Three verdicts: right frequency means the crystal is alive; off by more than 2000 ppm means it's on the RC oscillator; gate never completes means LFCLK isn't running at all.

Two refinements. A calibrated RC can sit near nominal, so a second pass takes 64 short gates and looks at spread instead of average, since calibration fixes the mean and can't fix the jitter. And dead versus slow-starting is only visible in time, so it probes twice: once at the board's declared 600 ms budget, once past 5 s to clear the LFXO calibration window.

Then the same measurement hourly, latching a fault flag your product can surface.

# Cost

One `RTC`, one `TIMER`, one DPPI channel, no pins. HFXO on for the gate duration only.
