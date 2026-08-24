# Config Table — Windows DLL Values and Linux Mapping

Configuration values extracted from the `TouchPenProcessor0C19.dll` data
segment at virtual address `0x1808E0460` (file offset `0x8DF060`). These
control the Windows touch pipeline; the Linux driver ports them with
adaptation where noted. Cross-reference: [Touch Pipeline](Pipeline).

## Association radii (+0x8DC … +0x8EC)

Maximum distance a blob may move between frames, scaled by the number of
tracked fingers. Linux: `effective_radius = blob_max_distance × multiplier`.

| Offset | DLL value | Meaning |
|---|---:|---|
| +0x8DC | 0.545009 | 2-finger radius multiplier |
| +0x8E0 | 1.218098 | Single-track continuity radius |
| +0x8E4 | 1.549246 | 3-finger radius multiplier |
| +0x8E8 | 1.845492 | 4-finger radius multiplier |
| +0x8EC | 2.161228 | 5+-finger radius multiplier |

## Edge contact weights (+0x8D0, +0x8D4)

Finger weight is reduced at panel edges (partial TX/RX coverage). Linux
multiplies first/last row/column cells before centroid computation:
`HEATMAP_EDGE_PENALTY_TOP = 97` (0.966512 × 100), `BOTTOM = 23` (0.228140 × 100).

| Offset | DLL value | Linux |
|---|---:|---|
| +0x8D0 | 0.966512 | top/side penalty ×0.97 |
| +0x8D4 | 0.228140 | bottom penalty ×0.23 |

## Coalescing threshold (+0xC98)

| Offset | DLL value | Linux |
|---|---:|---|
| +0xC98 | 36.0 | `ghost_dist = sqrt(36.0) = 6` cells |

## Pre-association filter (+0x8C0, +0x8C4)

Rejects blobs below a fraction of the strongest blob's weight.

| Offset | DLL value | Meaning |
|---|---:|---|
| +0x8C0 | 0.611209 | Primary ratio threshold |
| +0x8C4 | 0.754732 | Secondary ratio threshold |

**Disabled in Linux** (`pre_assoc_ratio=0`): testing showed it is too
aggressive for multi-finger scenarios without the Mahalanobis classifier.

## Noise floor (+0xECC)

| Offset | DLL value | Linux |
|---|---:|---|
| +0xECC | 0.04 | cells with c590 < 400 (0.04 × 10000) suppressed |

Applied during baseline processing, not after.

## Hold policy (+0x8D8)

| Offset | DLL value | Linux |
|---|---:|---|
| +0x8D8 | 0xB3 (enabled) | `hold_frames=0` — **disabled** |

Windows enables hold only for tracks passing strict quality checks (duration
≤ 2 frames, pixel count in bounds, eigenratio < 4.0, signal > 0.095). The
initial Linux placeholder lacked these checks and caused scroll-brake
behavior, so hold is off by default.

## Touch detection threshold (+0x958)

| Offset | DLL value | Meaning |
|---|---:|---|
| +0x958 | 0.17 | Touch detection as a fraction of peak signal |

**Not standalone** — requires the per-cycle gain adaptation pipeline
(FUN_180600820), which is runtime-populated from device firmware. Cannot be
used directly in Linux.

## Runtime-populated values (unavailable)

Zeros in the static DLL binary, populated at runtime after gain calibration;
not portable without equivalent device communication:

| Range | Purpose |
|---|---|
| +0xE60–0xE98 | Per-cycle gain calibration data |
| +0xD40–0xD78 | Mahalanobis classification matrix (10×11 floats) |
| +0xEA0–0xEC0 | Background noise tracking |

## Linux parameter mapping

| Config value | Linux parameter | Default | Notes |
|---|---|---|---|
| +0xC98 | `ghost_dist` | 6 | sqrt(36.0) |
| +0x8DC–0x8EC | `blob_max_distance` | 3 | base radius (cells) |
| +0x8D8 | `hold_frames` | 0 | disabled |
| +0x8C0 | `pre_assoc_ratio` | 0 | disabled |
| +0x8D0/+0x8D4 | (built-in) | 97/23 | edge penalties |

## Per-device geometry

The DLL values were extracted from the SL4 (`MSHW0231`) pipeline. The SL3
AMD controller (`MSHW0162`) runs the same pipeline with a different sensor
grid selected by ACPI ID at probe: 78×52 (4056 CapImg samples) instead of
72×48 (3456), and a 33-frame resting baseline instead of 30. See
[Hardware](Hardware) and [Multi-touch (Experimental)](Multi-touch-Experimental).
