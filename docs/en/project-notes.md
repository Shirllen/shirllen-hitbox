# Project Notes

Chinese version: [../project-notes.md](../project-notes.md)

## Project Positioning

This is a DIY `Hitbox` controller project intended for fighting game use. The core idea is to combine low-cost `RP2040` hardware with `GP2040-CE` firmware to build a controller that is simple, easy to fabricate, and suitable for personal prototyping.

The main version uses:

- Full-size button layout
- Low-profile hot-swap switches
- Acrylic stacked structure
- Exposed Pico controller installation

The derived version adds a `USB` host port for host verification related use.

## Design Characteristics

### 1. Simple Structure

The project does not include a display, RGB lighting, or other complex peripherals. It focuses on input handling and case structure. This gives several practical advantages:

- Lower prototype cost
- Lower soldering difficulty
- Fewer points of failure
- Easier maintenance and modification

### 2. Suitable for Personal Builds

The main materials are common and easy to source:

- Pico controller board
- Low-profile switches
- Low-profile hot-swap sockets
- Acrylic sheets
- Standard screws

For a personal hardware project, this makes iteration easier than using more specialized controller hardware.

### 3. Mature Firmware Ecosystem

The project uses `GP2040-CE`.

Please refer to its upstream repository for detailed firmware information.

## Main Version

`shirllen-hitbox` is the initial version of the project.

Features:

- Approximate size: `20 x 13.5 cm`
- Uses a `Type-C` Pico
- Transparent acrylic stacked structure
- Round-cut top panel
- Multi-layer square-cut internal positioning structure

Reference images:

![Front view](../gallery/shirllen-hitbox-front-view.jpg)
![Bottom view](../gallery/shirllen-hitbox-bottom-view.jpg)

## Acrylic Structure

The main version uses multiple acrylic layers for support, positioning, and top panel structure.

Layer thicknesses:

1. `1 mm` bottom layer
2. `2 mm` square-cut layer
3. PCB
4. `2 mm` square-cut layer
5. `3 mm` square-cut layer
6. `5 mm` round-cut top panel layer

Reference images:

![Acrylic layers](../gallery/acrylic-layer-layout.png)
![22 mm opening](../gallery/top-panel-opening-22mm.png)
![27 mm opening](../gallery/top-panel-opening-27mm.png)

## Materials

Main materials:

- `Raspberry Pi Pico`, `Type-C` recommended
- Low-profile switches
- Compatible low-profile hot-swap sockets
- `24 mm` and `30 mm` Hitbox keycaps
- `M2` screw set
- Acrylic sheets

Reference images:

![Pico and switches](../gallery/parts-pico-and-switches.png)
![Hotswap sockets](../gallery/parts-low-profile-hotswap-sockets.png)
![M2 screws](../gallery/parts-m2-screws.png)

## Engineering Files

The repository includes `EasyEDA / LiChuang EDA` source project files, so the PCB can be modified directly instead of reverse-engineering from Gerber files.

Reference images:

![EasyEDA schematic](../gallery/easyeda-schematic-view.png)
![EasyEDA PCB layout](../gallery/easyeda-pcb-layout-view.png)

## Appearance and Thickness

The main version is relatively thin and is designed for portability and desktop use.

Reference images:

![Size comparison](../gallery/size-comparison-with-switch.jpg)
![Thickness side profile](../gallery/thickness-side-profile.jpg)
![L-shaped cable example](../gallery/l-shaped-usb-cable-example.jpg)
