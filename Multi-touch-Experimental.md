# Multi-touch (Experimental - `raw_mode=1`)

> **Not supported for daily use.** [Standard mode](Standard-Touch-Mode)
> (`raw_mode=0`) is the supported configuration. Raw-mode tests can leave the
> controller silent; reboot is the supported recovery path.

## Why raw mode exists

The MSHW0231 has two observable output paths:

| Mode | Trigger | Output |
|---|---|---|
| Standard HID | Default; no feature exchange | Report ID `0x40` single-touch and `0x01` pen coordinates computed by firmware |
| Raw DFT | `GET_FEATURE` followed by `SET_FEATURE` | `content_id=0x0C` frames, about 4302 bytes each |

Standard mode is sufficient for single-touch and pen. Raw mode exposes the data
needed for multi-touch, but moves all calibration and touch processing to the
host. Windows performs that processing in `TouchPenProcessor0C19.dll`.

## What the raw frame contains

The frame is not a rectangular capacitance map. The payload is approximately
4297 bytes and represents dual-frequency DFT antenna data. Static analysis of
the Windows pipeline identifies 16 short and 16 long antenna magnitude paths,
with byte values converted through a lookup table before blob processing.

The current Linux implementation is an experimental approximation:

1. It interprets the frame as 288 columns with rows inferred from payload size.
2. It converts bytes to a fixed-point signal, tracks a baseline, and identifies
   signal changes.
3. It groups candidate cells, tracks slots, and estimates centroid and
   orientation.
4. It reports Linux multi-touch events only when `raw_mode=1` is active.

This establishes a research path, not validated screen coordinates. Windows'
gain adaptation, blob splitting, and per-device calibration tables are still
incomplete in the Linux implementation.

## Feature selector and handshake

The captured Windows trace uses feature selector 4. The current Linux test
device has only been observed streaming with `probe_raw_id=5`. This difference
may depend on firmware, device state, timing, or the test method; neither value
is a universal protocol constant. Do not scan selectors on a machine that needs
reliable touch input.

The feature exchange can fail silently after `SET_FEATURE`: no further GPIO IRQ
arrives, including no reset notification. The driver has a bounded raw-handshake
retry based on the Windows timeout model, but it is mitigation rather than a
reliable fix. Direct ACPI GPIO recovery is intentionally unsupported because it
can leave the controller unusable until cold boot.

## Controlled experimentation

Set raw-mode parameters in `/etc/modprobe.d/`, install the working tree with
`sudo ./tools/install.sh`, and reboot. Do not unload or reload `spi_amd` to
change modes. Return to `raw_mode=0` and reboot after every raw-mode experiment.

For the full reverse-engineering evidence, protocol captures, and open
calibration work, see [NEXT_STEPS.md](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/NEXT_STEPS.md)
and the dated [GROUND_TRUTH.md](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/GROUND_TRUTH.md)
research journal.
