# HID Report Descriptor

MSHW0231 returns a 936-byte HID report descriptor in the `RPT_DESC` (type `8`)
response. It includes Pen (`0x01`), TouchScreen (`0x40`), and vendor/raw
collections.

## Standard driver contract

The driver reads the descriptor during enumeration, stores it in
`shid->wire_report_descriptor`, and passes those exact bytes to
`hid_parse_report()`. `hid_add_device()` then binds the normal HID stack.

There is no embedded descriptor, byte repair, VID/PID-specific substitution, or
fabricated device descriptor in the standard path. A descriptor that cannot be
read or parsed is an initialization failure; a guessed HID device is not
registered.

## PIO continuation invariant

The AMD controller has a 70-byte FIFO. Descriptor reads use 64-byte PIO
continuations:

| Field | Value |
|---|---:|
| Address bytes transmitted | 3 |
| `TX_COUNT` | 3 |
| `RX_COUNT` | 65 |
| First RX FIFO byte | `0x84` |

The three read address bytes are resent for each continuation. No trailing dummy
byte is transmitted. A dummy changes controller framing to `TX_COUNT=4` and FIFO
`0x85`, selecting an unwritten slot that yields stale `0xff` data.
