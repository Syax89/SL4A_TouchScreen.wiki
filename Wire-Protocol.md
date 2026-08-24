# Wire Protocol

## HID-over-SPI V0 framing

MSHW0231 (SL4) and MSHW0162 (SL3 AMD) use HidSpiDeviceV0. The response
header is found at offset 5 of the response prefix:

```
[TYPE:4 | VERSION:4] [u16 LE report_length] [0x5A sync]
```

The body is:

```
[content_length:u16 LE] [content_id:u8] [payload...]
```

| Type | Name | Meaning |
|---:|---|---|
| 1 | `DATA` | Runtime input report |
| 3 | `RESET_RSP` | Device reset notification |
| 5 | `GET_FEAT_RESP` | Feature response |
| 7 | `DEVICE_DESC` | 28-byte V0 device descriptor |
| 8 | `RPT_DESC` | HID report descriptor |

## Request and response flow

1. Host sends a TX-only request such as `DESCREQ`.
2. Device asserts GPIO IRQ.
3. Host sends a 9-byte `0x0B` read approval with `0xFF` trailer.
4. Host validates and reads the V0 response.

Standard enumeration is `RESET_RSP`, `DESCREQ`, `DEVICE_DESC`, second descriptor
request, `RPT_DESC`, then HID registration. Standard mode does not send
GET_FEATURE or SET_FEATURE.

## AMD FCH V2 controller

| Offset | Register | Purpose |
|---:|---|---|
| `0x1D` | `ALT_CS` | Alternate chip select |
| `0x22` | `SPI100_SPEED_CONFIG` | SPI speed tiers |
| `0x45` | `OPCODE_REG` | V2 transaction opcode |
| `0x47` | `CMD_TRIGGER` | Bit 7 starts a transaction |
| `0x48` | `TX_COUNT` | Transmitted byte count |
| `0x4B` | `RX_COUNT` | Received byte count |
| `0x80` | FIFO | 70-byte controller FIFO |

For descriptor continuations use `TX_COUNT=3`, `RX_COUNT=65`, and RX FIFO offset
`0x84`; see [Report Descriptor](Report-Descriptor).
