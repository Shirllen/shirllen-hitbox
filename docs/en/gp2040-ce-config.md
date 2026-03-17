# GP2040-CE GPIO Config

Chinese version: [../gp2040-ce-config.md](../gp2040-ce-config.md)

## Notes

This document summarizes the `GP2040-CE` GPIO configuration reference for both `shirllen-hitbox` and `shirllen-hitbox-usb-host`.

This project uses the open-source `GP2040-CE` firmware:

- Upstream repository: [GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)

This repository does not include an importable configuration backup file. This document currently provides:

- GPIO mapping tables
- `GP2040-CE` Web Config suggestions
- areas that still require manual verification

## Main Version: `shirllen-hitbox`

The following table is based on the schematic data available in this repository and is currently the most reliable configuration reference.

### GPIO Mapping

| GPIO | Schematic Signal | Notes |
| --- | --- | --- |
| `GP2` | `UP` | Direction up |
| `GP3` | `DOWN` | Direction down |
| `GP4` | `RIGHT` | Direction right |
| `GP5` | `LEFT` | Direction left |
| `GP6` | `Y` | Action button |
| `GP7` | `X` | Action button |
| `GP8` | `RT` | Action button |
| `GP9` | `LT` | Action button |
| `GP10` | `A` | Action button |
| `GP11` | `B` | Action button |
| `GP12` | `RB` | Action button |
| `GP13` | `LB` | Action button |
| `GP18` | `LS` | Auxiliary button |
| `GP19` | `RS` | Auxiliary button |
| `GP16` | `SELECT` | Menu button |
| `GP17` | `START` | Menu button |

### Reserved / Unused Pins

| GPIO | Usage |
| --- | --- |
| `GP0` | `SDA`, reserved |
| `GP1` | `SCL`, reserved |
| `GP14` | Unused |
| `GP15` | Unused |
| `GP20` | Unused |
| `GP21` | Unused |
| `GP22` | Unused |
| `GP26` | Unused |
| `GP27` | Unused |
| `GP28` | Unused |

### GP2040-CE Suggestions

- Map the direction inputs directly to `UP / DOWN / LEFT / RIGHT`
- Map `START` and `SELECT` to the corresponding menu buttons
- Use `LS` and `RS` as auxiliary buttons
- Arrange `A / B / X / Y / LB / RB / LT / RT` according to your preferred logical order in Web Config

## USB Host Version: `shirllen-hitbox-usb-host`

The following table is based on the `usb-host` schematic currently available in the repository.

### GPIO Mapping

| GPIO | Schematic Signal | Notes |
| --- | --- | --- |
| `GP2` | `UP` | Direction up |
| `GP3` | `DOWN` | Direction down |
| `GP4` | `RIGHT` | Direction right |
| `GP5` | `LEFT` | Direction left |
| `GP6` | `A` | Action button |
| `GP7` | `B` | Action button |
| `GP8` | `RT` | Action button |
| `GP9` | `LT` | Action button |
| `GP10` | `X` | Action button |
| `GP11` | `Y` | Action button |
| `GP12` | `RB` | Action button |
| `GP13` | `LB` | Action button |
| `GP19` | `LS` | Auxiliary button |
| `GP20` | `RS` | Auxiliary button |
| `GP16` | `BACK` | Menu button |
| `GP17` | `START` | Menu button |
| `GP26` | `HOSTD+` | USB host related signal |
| `GP27` | `HOSTD-` | USB host related signal |

### Reserved / Unused Pins

| GPIO | Usage |
| --- | --- |
| `GP0` | `SDA`, reserved |
| `GP1` | `SCL`, reserved |
| `GP14` | Unused |
| `GP15` | Unused |
| `GP21` | Unused |
| `GP22` | Unused |
| `GP28` | Unused |

### Additional Verification Needed

- This version includes a dual jump layout described in the repository as `W jump` and `Space jump`
- The currently visible schematic confirms one `UP` input, but not the complete dual-jump wiring behavior
- Before creating a final importable configuration, re-check the source project in `EasyEDA / LiChuang EDA`

## Suggested Configuration Flow

1. Fill in the GPIO mapping according to this document
2. Save a temporary setup in `GP2040-CE` Web Config
3. Test every input on hardware
4. Adjust the logical button order if needed
5. Export the final configuration backup
