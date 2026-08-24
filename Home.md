# SL4A TouchScreen — Linux Kernel Driver

Linux kernel driver for the **Surface Laptop 3/4 (AMD)** touchscreen,
providing standard HID single-touch, pen, and raw multi-touch via a V0
HID-over-SPI transport on the AMD FCH SPI controller.

**Devices**: MSHW0231 (SL4, 045E:0C19, 72×48 grid) and MSHW0162 (SL3 AMD, 78×52 grid)  
**Transport**: HID-over-SPI V0 protocol (AMD Cezanne FCH SPI controller V2)  
**Latest release**: 1.5.0 — GET_REPORT timeout fix, recovery power-cycle  
**Upcoming**: 1.6.0 — Surface Laptop 3 (AMD) `MSHW0162` support  
**Alignment**: ~85% with Windows `TouchPenProcessor0C19.dll` pipeline

Device-specific tuning (grid geometry, CapImg sample count, baseline
frames) is selected by ACPI ID at probe time and logged in dmesg as
`device config:`. SL4 behavior is unchanged; SL3 uses its native 78×52
(4056-cell) panel.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  Userspace                                                     │
│  libinput / X11 / Wayland ← evdev ← hid-multitouch            │
├──────────────────────────────────────────────────────────────┤
│  Kernel                                                        │
│                                                                 │
│  ┌─────────────┐   ┌──────────────┐   ┌───────────────────┐  │
│  │ spi-hid-core │   │  Heatmap + MT │   │    spi-amd         │  │
│  │  HID LL      │ ← │  Pipeline     │ ← │  AMD FCH SPI V2   │  │
│  │  transport   │   │               │   │  PIO controller    │  │
│  └──────┬───────┘   └──────────────┘   └────────┬──────────┘  │
│         │                                         │             │
├─────────┼─────────────────────────────────────────┼─────────────┤
│ Hardware│                                         │             │
│         │            SPI bus (12 MHz)             │             │
│  MSHW0231 / MSHW0162 Touch MCU ◄──────────────────              │
│  (SL4 72×48 / SL3 78×52)                                        │
└─────────────────────────────────────────────────────────────────┘
```

## Feature Status

| Feature | Status |
|---------|--------|
| HID report descriptor (936 bytes, 100% wire-read) | Complete |
| Single-touch + pen (Report ID 0x40 and 0x01) | Stable |
| Surface Laptop 3 (MSHW0162) probing | Working (issue #6) |
| Connect-time GET_FEATURE timeout (1.5.0) | Fixed — non-fatal, `sync_timeout_ms` default 6000 |
| Recovery power-cycle `_PS3`→`_PS0` (1.5.0) | Working — never `_RST` |
| Multi-touch CCL pipeline (peak gate + flood-fill + Hungarian) | Functional |
| Touch ellipse (per-blob eigenvalues) | Working |
| Stationary lock (eliminates pinch-to-zoom jitter) | Working |
| Cold boot auto-retry handshake | Working |
| 2-finger tracking | Excellent |
| 3-finger tracking | Good |
| 4-finger tracking | Partial |

## Navigation

- [Protocol: HID over SPI V0](Protocol) — Wire format, DESCREQ, SET_FEATURE activation
- [Touch Pipeline](Pipeline) — Peak gate, CCL, centroid, Hungarian, EMA, emission
- [Standard Touch Mode](Standard-Touch-Mode) — Default stable mode
- [Multi-touch (Experimental)](Multi-touch-Experimental) — Raw `raw_mode=1` path
- [Config Table](Config-Table) — Values extracted from `TouchPenProcessor0C19.dll`
- [Hardware Reference](Hardware) — MSHW0231/MSHW0162, AMD FCH SPI controller, GPIO
- [Build & Install](Build-and-Install) — Unified installer, module parameters, troubleshooting
- [Usage & Troubleshooting](Building-Usage-and-Troubleshooting) — Day-to-day usage
- [Reverse Engineering](Reverse-Engineering) — Methodology, decompilation, known gaps

## Quick Install

```bash
git clone https://github.com/Syax89/SL4A_TouchScreen.git
cd SL4A_TouchScreen
sudo ./tools/sl4a-touch.sh install
# → Reboot; the driver auto-activates on every boot via sl4a-touch-activate.service
```
