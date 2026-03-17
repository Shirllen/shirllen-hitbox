# Assembly Guide

Chinese version: [../assembly-guide.md](../assembly-guide.md)

## Notes

This guide covers the basic assembly flow for the `shirllen-hitbox` project, including PCB fabrication, acrylic case fabrication, soldering, and firmware flashing.

`shirllen-hitbox-usb-host` does not currently have a fully independent assembly guide. If you plan to build that version, verify the structure and components in the source project first.

## 1. Prepare the Files

Prepare the following files before starting:

- PCB source: `hardware/variants/.../pcb-source/*.epro2`
- Gerber: `hardware/variants/.../pcb-fabrication/*.zip`
- Acrylic drawings: `hardware/variants/.../case/*.dwg`

## 2. Manufacture the PCB

Upload the matching `Gerber` zip package to your PCB manufacturer.

Check:

- Board outline recognition
- Drill file validity
- Board thickness
- Surface finish and solder mask settings

## 3. Fabricate the Acrylic Case

Send the matching `DWG` file to an acrylic fabrication vendor.

For `shirllen-hitbox`, the stack from bottom to top is:

1. `1 mm` bottom layer
2. `2 mm` square-cut layer
3. PCB
4. `2 mm` square-cut layer
5. `3 mm` square-cut layer
6. `5 mm` round-cut top panel layer

## 4. Solder the Main Controller and Sockets

Suggested order:

1. Check the PCB for obvious manufacturing issues
2. Solder the Pico
3. Solder the hot-swap sockets
4. Check solder joints and shorts
5. Do not fully tighten the case yet; test the board first

## 5. Install Switches and Keycaps

- Insert the low-profile switches into the hot-swap sockets
- Install the matching keycaps
- Check that each switch is correctly limited by the acrylic layers

## 6. Flash GP2040-CE

Recommended flow:

1. Put the Pico into `BOOTSEL` mode
2. Flash a compatible `GP2040-CE` build for `RP2040`
3. Open Web Config
4. Configure GPIO and button mappings
5. Test all inputs
6. Save and export a configuration backup

## 7. Final Assembly

- Confirm all inputs work correctly
- Confirm USB connection stability
- Tighten the case screws
- Check key return, case flatness, and connector position

## Notes and Cautions

- Confirm the controller orientation before soldering
- Acrylic thickness may vary; screw length may need adjustment
- If you use an `L`-shaped Type-C cable, check the plug orientation against the case opening
- For `shirllen-hitbox-usb-host`, double-check the `USB` host port position and wiring
