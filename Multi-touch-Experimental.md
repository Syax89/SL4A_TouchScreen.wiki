# Multi-touch (Experimental - `raw_mode=1`)

> Standard mode (`raw_mode=0`) is the supported configuration. Raw-mode failure
> can leave the controller silent; reboot is the supported recovery operation.

## Mode boundary

| Mode | Activation | Output |
|---|---|---|
| Standard HID | Default, no feature exchange | Report ID `0x40` touch and `0x01` pen |
| Raw DFT | GET_FEATURE then SET_FEATURE | `content_id=0x0C` frames, about 4302 bytes |

Standard mode uses coordinates computed by firmware. Raw mode transfers sensor
data and requires host-side multi-touch processing.

## Raw data processing

The payload is dual-frequency DFT antenna data, not a rectangular capacitance
map. The experimental Linux path estimates a baseline, candidate regions,
centroids, and orientation. It does not provide calibrated multi-touch
coordinates: gain adaptation, blob separation, and per-device calibration are
incomplete.

## Operational safety

Raw-mode feature exchange is not a stable user interface. Do not scan feature
selectors or change raw settings on a system requiring reliable touch input.
Install through DKMS and reboot to change modes. Never unload, reload, bind, or
unbind `spi-amd` on a live system. Return to `raw_mode=0` and reboot after each
raw-mode experiment.
