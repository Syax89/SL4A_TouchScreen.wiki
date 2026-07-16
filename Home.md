# SL4A_TouchScreen

Technical reference for the Linux HID-over-SPI driver for the Microsoft Surface
Laptop 4 (AMD) touchscreen: ACPI device `MSHW0231` on the AMD FCH `AMDI0060`
SPI controller.

## Supported operation

| Function | Status |
|---|---|
| V0 descriptor enumeration | Supported |
| Standard HID single-touch, Report ID `0x40` | Supported |
| Pen/stylus, Report ID `0x01` | Supported |
| Raw multi-touch, `raw_mode=1` | Experimental |

The supported configuration is standard HID mode: `options spi_hid raw_mode=N`.
Reboot after every install or update; the AMD SPI controller module must not be
replaced on a running system.

| Module | Responsibility |
|---|---|
| `spi-amd.ko` | AMD FCH V2 SPI controller, FIFO transactions, PIO segmentation |
| `spi-hid.ko` | V0 enumeration, IRQ-driven sequencer, HID integration |

## Reference pages

- [Architecture](Architecture): module boundary and sequencer states.
- [Wire Protocol](Wire-Protocol): V0 framing and AMD FCH registers.
- [Report Descriptor](Report-Descriptor): descriptor ownership and PIO invariant.
- [Standard Touch Mode](Standard-Touch-Mode): supported input path.
- [Multi-touch Experimental](Multi-touch-Experimental): raw-mode safety boundary.
- [Building, Usage and Troubleshooting](Building-Usage-and-Troubleshooting): DKMS workflow.
- [Further Reading](Further-Reading): repository technical references.

## Hardware reference

| Component | Value |
|---|---|
| Touchscreen ACPI HID | `MSHW0231` (fallback `PNP0C51`) |
| SPI controller | `AMDI0060`, AMD FCH Cezanne |
| Controller MMIO base | `0xFEC10000` |
| SPI mode | Mode 0, up to 33.33 MHz |
| Vendor/Product/Version ID | `0x045E` / `0x0C19` / `0x0100` |
| Report descriptor length | 936 bytes |
