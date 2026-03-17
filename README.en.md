# Hitbox RP2040 Hardware Project

Chinese version: [README.md](README.md)

A hardware project repository for a `Hitbox` controller based on `Raspberry Pi Pico / RP2040` and `GP2040-CE`.

This repository contains hardware design files, fabrication outputs, case drawings, and project documentation.

## Overview

This repository currently includes two hardware variants:

- `shirllen-hitbox`
  Main reference version
- `shirllen-hitbox-usb-host`
  Derived version with a `USB` host port

Project characteristics:

- Controller platform: `RP2040 / Raspberry Pi Pico`
- Firmware: `GP2040-CE`
- Low-profile hot-swap switch design
- Acrylic stacked case
- Designed for DIY Hitbox-style controllers

## Firmware

This project uses the open-source `GP2040-CE` firmware.

- Upstream repository: [GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)

This repository does not include `GP2040-CE` source code or release binaries. Please refer to the upstream repository for firmware downloads, flashing instructions, and version selection.

## Repository Contents

- `hardware/variants/*/pcb-source/`
  `EasyEDA / LiChuang EDA` source project files
- `hardware/variants/*/pcb-fabrication/`
  `Gerber` zip packages for PCB manufacturing
- `hardware/variants/*/case/`
  Acrylic case drawings
- `docs/bom.md`
  Bill of materials
- `docs/assembly-guide.md`
  Assembly guide
- `docs/gp2040-ce-config.md`
  `GP2040-CE` GPIO and configuration guide
- `docs/project-notes.md`
  Project notes
- `docs/gallery/`
  Reference images and engineering screenshots

## Directory Structure

```text
.
├── README.md
├── README.en.md
├── docs
│   ├── assembly-guide.md
│   ├── bom.md
│   ├── en
│   ├── gallery
│   ├── gp2040-ce-config.md
│   └── project-notes.md
└── hardware
    └── variants
        ├── shirllen-hitbox
        │   ├── case
        │   ├── pcb-fabrication
        │   └── pcb-source
        └── shirllen-hitbox-usb-host
            ├── case
            ├── pcb-fabrication
            └── pcb-source
```

## Variants

### `shirllen-hitbox`

The initial version of this project.

- PCB source:
  `hardware/variants/shirllen-hitbox/pcb-source/easyeda-pro-project-2026-03-18.epro2`
- PCB fabrication files:
  `hardware/variants/shirllen-hitbox/pcb-fabrication/pcb-gerber-2025-02-04.zip`
- Acrylic drawing:
  `hardware/variants/shirllen-hitbox/case/acrylic-case-panels.dwg`

Features:

- Full-size Hitbox layout
- Low-cost design
- Low-profile hot-swap switches
- No lighting and no display
- Uses a `Type-C` Pico board
- Approximate size: `20 x 13.5 cm`

### `shirllen-hitbox-usb-host`

The derived hardware version of this project.

- PCB source:
  `hardware/variants/shirllen-hitbox-usb-host/pcb-source/easyeda-pro-project-2026-03-18.epro2`
- PCB fabrication files:
  `hardware/variants/shirllen-hitbox-usb-host/pcb-fabrication/pcb-gerber-2025-12-24.zip`
- Acrylic drawing:
  `hardware/variants/shirllen-hitbox-usb-host/case/acrylic-case-panels.dwg`

Known information:

- Includes a `USB` host port
- Uses a different layout from the initial version, including both `W jump` and `Space jump`

## Build Flow

### 1. Order the PCB

Upload the matching `pcb-gerber-*.zip` package to your PCB manufacturer.

Check before ordering:

- Board outline recognition
- Drill file validity
- Board thickness, solder mask, and surface finish

### 2. Fabricate the Acrylic Case

Send the matching `DWG` file to an acrylic or laser-cutting vendor.

For the main version acrylic stack, see [docs/en/project-notes.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/project-notes.md).

### 3. Soldering and Assembly

Main materials:

- `Raspberry Pi Pico`
- Low-profile switches
- Low-profile hot-swap sockets
- `24 mm` / `30 mm` keycaps
- `M2` screws
- Acrylic case layers

For the full assembly process, see [docs/en/assembly-guide.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/assembly-guide.md).

### 4. Flash `GP2040-CE`

Flow:

1. Put the Pico into `BOOTSEL` mode
2. Flash a compatible `GP2040-CE` firmware build for `RP2040`
3. Save and export the final configuration backup

## Images

Project images are stored in `docs/gallery/`.

Examples:

![Front view](docs/gallery/shirllen-hitbox-front-view.jpg)
![Bottom view](docs/gallery/shirllen-hitbox-bottom-view.jpg)

## Additional Documents

- BOM: [docs/en/bom.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/bom.md)
- Assembly guide: [docs/en/assembly-guide.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/assembly-guide.md)
- GP2040-CE config: [docs/en/gp2040-ce-config.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/gp2040-ce-config.md)
- Project notes: [docs/en/project-notes.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/en/project-notes.md)

## License

Unless otherwise noted, the hardware design files in this repository are released under `CERN-OHL-S-2.0`. See [LICENSE](/Users/gongtianhao/Hub/MyProject/hitbox/LICENSE).
