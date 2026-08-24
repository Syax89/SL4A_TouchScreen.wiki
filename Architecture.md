# Architecture

MSHW0231 uses the pre-release Microsoft **HidSpiDeviceV0** protocol
(`SPI_HID_SUPPORTED_VERSION 0x0100`). Its descriptor layout, response framing,
and enumeration sequence differ from published HID-over-SPI v1.0.

```
spi-hid.ko                         spi-amd.ko
V0 protocol and HID integration    AMD FCH V2 SPI controller
IRQ-driven descriptor sequencer    TX/RX FIFO transaction execution
runtime HID report forwarding      bulk PIO segmentation
          \                         /
           Linux SPI framework
                    |
          AMDI0060 MMIO controller
                    |
                  MSHW0231
```

`spi-amd.ko` owns V2 MMIO transactions, FIFO layout, and segmentation. `spi-hid.ko`
sends V0 requests, consumes IRQ-gated responses, parses descriptors, and registers
a normal HID device.

## IRQ-driven sequencer

| State | Name | Action |
|---:|---|---|
| 0 | `WAIT_RESET` | Consume `RESET_RSP`, send `DESCREQ` |
| 1 | `WAIT_DESC` | Consume `DEVICE_DESC`, send second descriptor request |
| 2 | `WAIT_RPT` | Consume and parse the report descriptor |
| 5 | `WAIT_FEAT_RESP` | Raw-mode-only feature handling |
| 3 | `VENDOR_INIT` | A `RESET_RSP` restarts descriptor discovery |
| 4 | `DONE` | Forward input reports through `hid_input_report()` |

Standard mode registers HID after state 2 and enters state 4. Runtime input is
IRQ-driven; a dormant poll fallback (`poll_work`) exists in the raw path but is
not armed on the current main (its IRQ-edge-loss arming is tracked in PR #7).

## Bulk response reads

The report descriptor uses 64-byte PIO continuations. Each continuation transmits
three address bytes (`TX_COUNT=3`), requests 65 RX bytes, and reads FIFO `0x84`.
This controller invariant is documented in [Report Descriptor](Report-Descriptor).
