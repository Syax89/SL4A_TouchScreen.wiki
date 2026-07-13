# SL4A_TouchScreen — Driver Wiki

Linux HID-over-SPI driver for the touchscreen on the **Microsoft Surface Laptop 4 (AMD)**
— ACPI device `MSHW0231`, on the AMD FCH `AMDI0060` SPI controller.

This wiki explains **how the driver works**. For the full reverse-engineering journal (every
experiment, every dead end, every measurement) see
[`docs/GROUND_TRUTH.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/GROUND_TRUTH.md)
in the main repo — this wiki is the "here's the design" complement to that "here's how we got
here" journal.

## Status

Current release: **1.0.0**. This remains beta software: standard HID mode is
working, while raw multi-touch is experimental and unsupported for daily use.

| Feature | Status |
|---|---|
| Device init (reset → descriptor → report descriptor) | **Stable** |
| Single-touch (Report ID 0x40) | **Stable, working** |
| Pen/Stylus (Report ID 0x01) | **Stable, working** |
| Multi-touch (`raw_mode=1`) | Experimental — blob detection works, but the mode-switch handshake is unreliable |

Want to try it? See [Building, Usage and Troubleshooting](Building-Usage-and-Troubleshooting)
for the DKMS installer (`tools/install.sh`). Reboot after installing or updating.

The driver ships **two kernel modules**:

- `spi-amd.ko` (`driver/spi-amd.c`) — the AMD FCH SPI controller driver
- `spi-hid.ko` (`driver/spi-hid-core.c`) — the HID-over-SPI transport + protocol state machine

## Pages

- **[Architecture](Architecture)** — how the two modules fit together, the IRQ-driven state
  machine, and why this device needed a custom driver instead of the generic upstream one
- **[Wire Protocol](Wire-Protocol)** — the HID-over-SPI "V0" byte format this device actually
  speaks, and the AMD FCH SPI controller registers used to talk to it
- **[Report Descriptor](Report-Descriptor)** — the 936-byte HID report descriptor, why it's
  read live from the device instead of fully hardcoded, and the one hardware quirk that
  needs patching
- **[Standard Touch Mode](Standard-Touch-Mode)** — how single-touch and pen actually work
  today (the stable, default path)
- **[Multi-touch Experimental](Multi-touch-Experimental)** — `raw_mode=1`: raw heatmap
  streaming, blob detection, and the still-unsolved reliability problem
- **[Building, Usage and Troubleshooting](Building-Usage-and-Troubleshooting)** — supported
  install, update, debugging, and recovery guidance
- **[Further Reading](Further-Reading)** — pointers into the main repo for deeper technical
  detail (the full investigation journal, register maps, decompiled Windows/UEFI drivers)

## Hardware quick reference

| Component | Value |
|---|---|
| Touchscreen ACPI HID | `MSHW0231` (falls back to generic `PNP0C51`) |
| SPI controller | `AMDI0060` (AMD FCH Cezanne) |
| Controller MMIO base | `0xFEC10000` |
| SPI mode | Mode 0 (CPOL=0, CPHA=0), up to 33.33 MHz |
| Vendor/Product/Version ID | `0x045E` / `0x0C19` / `0x0100` |
| Report descriptor length | 936 bytes |
