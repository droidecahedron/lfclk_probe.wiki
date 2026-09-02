>[!NOTE]
> Most of what follows cost a bench session to find. None of it is obvious from the
headers. These are just jostled into this readme as extra content, not core to the app.
>
>The following notes are overly verbose.

## the clock API tells you what was asked for

Resolved accuracy from `clock_control` is `BICR` read back. `fll16m` resolves to
30 ppm on this DK because that's `hfxo`'s `accuracy-ppm` in
`nrf54h20dk_nrf54h20-common.dtsi:12`, not because anything measured it.
`lf_ref_check()` uses that on purpose as a config oracle: it catches a wrong
`BICR` or a wrong board variant, and says nothing about a live crystal.

The `nrfs` clock service is the same. `nrfs_clock_lfclk_src_set()` with
`NRFS_CLOCK_SRC_LFCLK_LFRC` returned `NRFS_CLOCK_EVT_APPLIED` reporting
`src = 4`, and the clock kept measuring -6 ppm. An `LFRC` can't be 6 ppm; its own
devicetree node declares 500.

```
UNVERIFIED: whether SCFW rejected the downgrade internally, or applied it to a
per-domain view while arbitration held the physical source at LFXO. The event
carries no effective-source field to tell these apart. What is measured is that
EVT_APPLIED with src=LFRC does not imply an RC clock.
```

`LFCLK` is shared and SCFW serves the tightest requirement across the radio core,
the secure domain, and `cpuapp`'s own tick via GRTC, so an application asking for
a worse clock gets subsumed. That also means you can't inject a fault this way.

## nrf_clock_is_running() isn't available here

Coming from a 52, the first reach is `nrf_clock_is_running()` in
`<ncs>/modules/hal/nordic/nrfx/hal/nrf_clock.h:723`. It doesn't compile on this
part, and wouldn't answer the question if it did.

It wants an `NRF_CLOCK_Type *`. There is no `CLOCK` peripheral on nRF54H20 —
`NRF_CLOCK` gets zero hits in
`<ncs>/modules/hal/nordic/nrfx/bsp/stable/mdk/nrf54h20_global.h`, against 18 other
parts in that directory that define it (52-series, `nRF54L`, `nRF7120`). Zephyr
gates the include the same way, `#if defined(CONFIG_CLOCK_CONTROL_NRF)` at
`<ncs>/zephyr/include/zephyr/drivers/clock_control/nrf_clock_control.h:18`, which
is the 52/53 path and not set for this build. H20's `LFCLK` lives behind SCFW, so
you go through `nrfs_clock` and the `nordic,nrf-lfclk` driver.

On the parts where it does exist, its `p_clk_src` out-param reports which source
was selected and whether the domain started. It latches a request, same as the
two above. The `nRF54L15` PS spells that out for `LFCLK.STAT.SRC`: it holds
whatever `SRCCOPY` held when `LFCLKSTARTED` triggered.

That reads `SRC = XTAL` while the crystal sits at 61% of nominal, which is the
fault at
[a crystal dragged off frequency while running](#a-crystal-dragged-off-frequency-while-running).
Every register answer shares the flaw: it reports a decision software made, and a
dying crystal doesn't participate in decisions. Counting `LFCLK` against `HFXO`
asks nobody. Two oscillators, and the ratio can't agree with itself unless both
are right.

## RTC compare events need EVTEN

> An nRF RTC won't set `EVENTS_COMPARE[n]` on match unless the matching `EVTEN`
> bit is set. TIMER does. The Zephyr counter driver sets `EVTEN` only when it
> hands out an alarm, and this sets none, so without `nrf_rtc_event_enable()` the
> compare matches, nothing publishes, and the captured gate reports `-ETIMEDOUT`
> looking exactly like a dead clock.

That one cost a flash cycle, and it's why `LF_ABSENT` requires both gates to
fail.

## don't give the ppib nodes a status

> PPIBs are secure domain owned. Setting `status` on them emits
> `SPU_PERIPH_PERM` writes that `periphconf-check` rejects as
> `UNRECOGNIZED_REGISTER`, which stops the device booting. Declare
> `sink-channels` on the leaf `DPPIC` and the periphconf generator emits both
> halves of the bridge for you.

The build catches this before you can flash, which is the only reason it was
cheap to find. Check `build/lfclk_probe/zephyr/periphconf_entries_generated.c` to
see what came out.

## picking the timer and the channels

`cpuapp` owns no core-local `TIMER`, `RTC`, or `DPPIC`. `nrf54h20_cpuapp.dtsi`
deletes `cpurad_peripherals`, and `cpuapp_peripherals` holds only the local
HSFLL, IPCT, two watchdogs, resetinfo, and the 802.15.4 node.

| candidate | why not |
| --- | --- |
| `timer020` to `timer022` | `cpurad` local, deleted from this build |
| `timer120`, `timer121` | clocked from DVFS-scaled `hsfll120`, IRQs go to FLPR by default |
| `timer130` to `timer137` | fine. `fll16m` at 16 MHz, `prescaler = 0` |

MPSL reserves `DPPIC130` channel 0 (`MPSL_RESERVED_DPPI_SINK_CHANNELS` in
`nrf/subsys/mpsl/init/mpsl_init.c`), so this uses 2 and 3 to stay out of a radio
application's way. The channel index is the same on both sides of the bridge and
the application enables both, for the reason given at `mpsl_init.c:441`:

> Secure domain no longer enables DPPI channels for local domains, MPSL now has
> to enable the ones it uses.

The RTC and TIMER CC channels sit behind the Zephyr counter drivers, which hand
those same channels out for alarms. This sets no alarms, and `rtc130` has
`cc-num = 4` against `timer130`'s `cc-num = 6`, so nothing gets squeezed out.

No `nordic,nrf-timer` node carries `clock-frequency`. The rate comes from the
clock parent as `NRF_PERIPH_GET_FREQUENCY(node) / BIT(prescaler)`, which is what
`counter_nrfx_timer.c:447` does and what `counter_get_frequency()` returns.

## injecting a non-crystal LFCLK

Needed to calibrate the spread threshold, and a `BICR` edit is the only way. A
runtime request gets subsumed by arbitration, as above.

Declare `lfosc.source: LFRC` with autocalibration on. A board built without a
32 kHz crystal is configured that way, so the path is supported and it gives you
the hard case: a calibrated RC sitting near nominal. `EXT_SQUARE` rests on an
assumption about the crystal amplifier that the nRF54H20 PS was not available to
confirm.

> Do not generate the image straight from `bicr.json`. `LFOSC.LFXOCAL` at offset
> `0x1C` holds `0x00000000` on this DK and no generated image reproduces it,
> because it is calibration state rather than board config. Generating would
> rewrite it as a side effect of a change to `lfosc.source`. Patch the bytes you
> read off the device instead, and recompute the CRC with
> `bicrgen.crc32_bzip2_input_reversed()`.

Changing `source` from `LFXO` to `LFRC` moves exactly two registers plus the CRC:

| offset | register | LFXO | LFRC |
| --- | --- | --- | --- |
| `0x18` | `LFOSC.LFXOCONFIG` | `870F58F2` | `EFFFFFFF` |
| `0x20` | `LFOSC.LFRCAUTOCALCONFIG` | `FFFFFFFF` | `90C2E27F` |
| `0x4C` | CRC | unprogrammed on this DK | recomputed |

Validate before programming by feeding the patched hex back through
`bicrgen.py -i patched.hex -o decoded.json`. It verifies the CRC and shows you
that `power`, `ioPortPower`, `ioPortImpedance`, and `hfxo` came through
unchanged. If the CRC were wrong it refuses.

Program with `chip_erase_mode=ERASE_NONE`, pin reset, then read back `0x50`
bytes and diff against what you wrote. MRAM runs in Direct Write mode by default
under IronSide SE, so rewriting in place needs no erase and bit direction does
not matter.

> `BICR` is not erased by `ERASEALL`. A saved hex is the only way back, so take
> it first. `../bicr_backup/IFYOUBRICKEDUSETHISBICR.txt` has the recovery path.

Restore was verified byte-identical to the backup, and the crystal read -6 ppm
with 20-30 ppm of spread afterwards across six boots.

## EXT_SQUARE does not stop a fitted crystal

The handoff uses `BICR` `lfosc.lfxo.mode: EXT_SQUARE` with nothing driving XL1 as
its fault injection, on the reasoning that the amplifier gets bypassed. Measured
on nRF54H20 with the crystal still fitted:

| config | mean | spread MAD |
| --- | --- | --- |
| stock `CRYSTAL` | -2 to -9 ppm | 14-35 ppm |
| `EXT_SQUARE`, load caps off | +7 to +8 ppm | 50-59 ppm |

The oscillator kept running and five runtime probes returned `LF_OK`. Dropping
`builtInLoadCapacitors` removes the internal load capacitance, which pulls the
crystal about 12 ppm and doubles its spread.

For a non-crystal `LFCLK` use `lfosc.source: LFRC`. `LF_PPM_SPREAD_REJECT` is
calibrated against that.

> `bicrgen.py` reads `builtInLoadCapacitors` whatever the mode, while the schema
> only requires it under `CRYSTAL`. An `EXT_SQUARE` config without it dies on a
> KeyError.

## reading the log

> `mad 0 HF (30 ppm)` looks self-contradictory and isn't. One HF tick in a 32
> tick gate is already 64 ppm, so per-sample deviation truncates to 0 or 1 ticks
> on a healthy board. The ppm figure comes from the summed deviation before
> dividing, which keeps sub-tick resolution.

> On a crystal that figure is the instrument, not the clock. `mad_ppm` happens to
> equal the summed deviation in ticks exactly, because 15625 x 64 = 1e6, so a
> reading of 30 means 30 of 64 samples landed one tick off the mean. That counts
> how often the capture straddles a tick boundary: LF-to-HF phase, PPIB latency,
> quantization. The threshold works because an RC source deviates by 4 to 10
> ticks per sample, well clear of that floor, but do not read 30 ppm as the
> crystal's jitter.

> `lf_hz` only ever prints 32767 to 32770, because 1 Hz at 32768 Hz is 30 ppm.
> Read the ppm column.

## timing traps

The two boot deadlines are absolute (`K_TIMEOUT_ABS_MS`). A relative sleep runs
from the end of the previous probe, which put the late probe at 6 s instead of 5
and missed the window it was sized for.

The spread cannot be judged early. The mean settles fast and the spread does
not, which is why the 600 ms probe checks the mean alone.

Measured with a standalone spread run that acquired the reference itself, so
these figures carry an HFXO ramp the in-probe version does not:

| measured at | mad | range |
| --- | --- | --- |
| 20 ms | 3-7 HF ticks | 41 and 220 HF ticks |
| 5 s | 1 HF tick, 76-110 ppm | 9-19 HF ticks |
| 12 s | 0 HF ticks, 17-20 ppm | 2-3 HF ticks |

Taken inside the probe on this build, straight after the 1 s gate, the same
crystal reads 19-58 ppm and 2 to 5 ticks at the 5 s probe. The 220 tick range
at 20 ms is what the early probe would be judging.

```
UNVERIFIED: why the spread keeps tightening after the 5 s calibration window.
LFXO amplitude still stabilising is the obvious candidate but the nRF54H20 PS was
not available to confirm. Settle it by calling lf_spread_report() on the periodic
loop for several minutes and finding where it asymptotes.
```

`CONFIG_LOG_MODE_DEFERRED=y` is required. The software gate has log calls near it
and immediate mode puts UART driver time straight into the ppm figure. It isn't
sufficient either: the first long software gate of every boot was consistently
the worst of five, because the log backend is still draining.

## don't

- Use GRTC as the LF side. Its SYSCOUNTER runs from the 16 MHz clock while active
  and only falls back to `LFCLK` in sleep, so the reading is contaminated by the
  reference.
- Rely on the watchdog as a backstop. Every `wdt` node is `clocks = <&lfclk>`.
- Declare better than 20 ppm to MPSL. Known issue DRGN-23693: the sleep clock
  accuracy sent to the peer is wrong below 20 ppm.
- Enable `fll16m` closed loop. `FLL16M_MODE_CLOSED_LOOP` is annotated at
  `clock_control_nrf_fll16m.c:24` as "DO NOT IMPLEMENT, CAN CAUSE HARDWARE BUG".
- Pass a nonzero `precision`. `fll16m_resolve_spec_to_idx()` returns `-EINVAL`
  before it looks at accuracy.
- Reach for `onoff_client` and `sys_notify`. `nrf_clock_control_request_sync()`
  exists, declared at `nrf_clock_control.h:296`.

## what this can't detect

A crystal that degrades while running does **not** trigger a fallback to `LFRC`
on this part. Measured at 61% of nominal with the system still running on it, no
handover, no complaint from anything but this probe. The handoff left that
open.

What is still open is a crystal that stops completely. Probe loading was not
enough to kill oscillation, only to drag it, so that branch is untested. If it
does stop, the monitor thread cannot report it: `k_sleep()` parks on the system
timer and GRTC SYSCOUNTER falls back to `LFCLK` while asleep, so the CPU never
wakes. Silence on the console is the signature.

The spread check catches a calibrated `LFRC`. It is measured from both sides, on
one DK at room temperature. The crystal side threw one 58 ppm
boot against a 19 to 29 ppm cluster, so re-check the margins over temperature and
on a second board before trusting them.

The software gate cannot measure spread, so a probe that has to fall back to it
returns `-EIO` rather than a verdict. There is no path where a mean-only reading
is reported as `LF_OK`. That `-EIO` branch has not been observed on hardware.

Anything better than about 30 ppm is beyond this rig, since `fll16m` resolves at
`hfxo`'s `accuracy-ppm`.