# BOM

Chinese version: [../bom.md](../bom.md)

## Notes

This is a bill of materials reference for the `shirllen-hitbox` project family.

It should be treated as a purchasing reference rather than a final locked BOM.

## Core Parts

| Category | Part | Qty | Notes |
| --- | --- | --- | --- |
| Controller | `Raspberry Pi Pico` or compatible `RP2040` board | 1 | `Type-C` version recommended |
| Switches | Low-profile mechanical switches | 16-20 | Depends on the layout |
| Sockets | Low-profile hot-swap sockets | 16-20 | Must match the selected switches |
| Keycaps | `24 mm` Hitbox keycaps | About 12 | Depends on the layout |
| Keycaps | `30 mm` Hitbox keycaps | 1-4 | Depends on the jump button layout |
| PCB | Project PCB | 1 | Order using the Gerber files in this repository |
| Case | Acrylic sheets | 1 set | Fabricate using the DWG files in this repository |
| Fasteners | `M2` screw set | 1 set | `10/12/14 mm` can be tested |
| Cable | `USB Type-C` cable | 1 | `L`-shaped head recommended |

## Main Version Notes

For `shirllen-hitbox`:

- Full-size Hitbox layout
- `Type-C` Pico board
- Top panel includes both `24 mm` and `30 mm` button openings

## USB Host Version Notes

For `shirllen-hitbox-usb-host`:

- In addition to the main version parts, pay special attention to the `USB` host port related components
- The repository does not yet include a fully separated part list for this version, so verify the source project before ordering

## Purchasing Suggestions

- Switches, sockets, and keycaps must be compatible with each other
- A `Type-C` Pico is recommended for better compatibility with the case structure
- Screw length should be confirmed with a physical test fit
