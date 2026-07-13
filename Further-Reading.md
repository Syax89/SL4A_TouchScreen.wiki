# Further Reading

This wiki explains *how the driver works*. For the full reverse-engineering process behind
it — every experiment tried, every dead end, every register dump — see the docs in the main
repository:

## In the main repo (`docs/`)

- **[`DEBUGGING.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/DEBUGGING.md)**
  — trace collection for boot freezes and initialization failures.
- **[`TESTING.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/TESTING.md)**
  — portable protocol tests and kernel-test scope.
- **[`GROUND_TRUTH.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/GROUND_TRUTH.md)**
  — dated investigation journal. Later entries supersede earlier hypotheses.
- **[`NEXT_STEPS.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/NEXT_STEPS.md)**
  — current roadmap; starts with a short "what's still open" summary.
- **[`SPI_REGISTERS.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/SPI_REGISTERS.md)**
  — full AMD FCH SPI + PCI config register map.
- **[`HIDSPI_PROTOCOL.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/HIDSPI_PROTOCOL.md)**
  — the HID-over-SPI V0 protocol decoded in more depth than this wiki's
  [Wire Protocol](Wire-Protocol) page.
- **[`CSV_SEQUENCE.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/CSV_SEQUENCE.md)**
  — an annotated real Windows boot SPI trace.
- **[`AMDSPI_DECOMP.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/AMDSPI_DECOMP.md)**
  — historical index into `amdspi.sys` research.
- **[`docs/decomp/`](https://github.com/Syax89/SL4A_TouchScreen/tree/main/docs/decomp)** —
  decompiled Windows (`hidspi.sys`, `HidSpiCx.sys`, `amdspi.sys`) and UEFI
  (`SurfaceTouchHidDxe`, `AmdSpiHc`, `MsTouchUnlockDxe`) drivers, used throughout the
  investigation to cross-check this driver's behavior against the reference implementations.

## Tools used to produce that documentation

- **`tools/parse_spi.py`** — parses Windows ETW CSV captures (`traces/*.csv`) into structured
  SPI transactions with timing — the tool behind most of the protocol-level claims in this
  wiki and in `GROUND_TRUTH.md`.
- **`tools/ghidra/`** — a local headless Ghidra decompilation pipeline (no Windows machine
  needed) used to decompile the Windows/UEFI driver binaries referenced above.

## Why this wiki exists separately from `docs/`

`docs/GROUND_TRUTH.md` is deliberately chronological and exhaustive -- a journal,
not a reference manual. This wiki is the concise guide to the supported driver
workflow, architecture, and undocumented protocol research.
