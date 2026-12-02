# rp569

An open hardware board (KiCad) that pairs a **Raspberry Pi RP2350B** with a **WCH CH569W**.
The RP2350B generates high-speed data and the CH569 streams it to a host over **USB 3.0**.

![rp569 v1.0, assembled board](docs/images/rp569_v1.0.jpg)

*Board #1 (v1.0) as received from assembly: CH569W with SD slot and USB 3.0 Micro-B on the left, RP2350B with USB-C on the right.*

Status: **v1.0** (tag `v1.0`). Schematic complete, PCB **fully routed** (4-layer, 50×70 mm, rounded corners,
parts on both sides; 0 unconnected, 0 DRC errors) and **JLCPCB production files generated**. Before ordering:
USB pairs as coupled pairs, silkscreen cleanup, impedance check (see [`docs/layout.md`](docs/layout.md)).
First firmware for both chips in [`firmware/`](firmware/) (builds, not run on hardware yet).
[Schematic PDF](hardware/rp569-schematic.pdf). Documentation site: https://kelu124.github.io/rp569/ (GitHub Pages from `docs/`).

## Production files (JLCPCB)

| File | Use |
|---|---|
| [`hardware/production/rp569-routed.zip`](hardware/production/rp569-routed.zip) | PCB order (gerbers + drill) |
| [`hardware/production/bom.csv`](hardware/production/bom.csv) | Assembly BOM with LCSC part numbers |
| [`hardware/production/positions.csv`](hardware/production/positions.csv) | Assembly placement (CPL) |

Board to fabricate: [`hardware/rp569-routed.kicad_pcb`](hardware/rp569-routed.kicad_pcb). The files are exported
from KiCad (Fabrication Toolkit plugin, board v1.2). Two parts are not stocked by JLCPCB and must be consigned: CH569W and the
Amphenol GSB343K33HR USB3 connector ([`docs/bom.md`](docs/bom.md)).

| Top | Bottom |
|---|---|
| ![top](docs/images/rp569-v1.0-top.png) | ![bottom](docs/images/rp569-v1.0-bottom.png) |

## Features

| Block | RP2350B | CH569W |
|-------|---------|--------|
| USB | USB 2.0 on USB-C (firmware, debug, test control) | USB 3.0 SuperSpeed, Micro-B connector |
| Storage | QSPI flash | SD card on the eMMC/SD controller |
| User I/O | RGB LED, 2 user buttons | RGB LED, 2 user buttons |
| Boot | BOOTSEL + RUN buttons | BOOT button + jumper (force the USB bootloader on a blank chip) |
| Breakout | I2C header for extra devices | I2C header (bit-banged GPIO) |

**Logic analyser**: 8 input pins on the RP2350B are sampled by PIO and streamed over the
parallel bus to the CH569, then to the host over USB 3.

**Power**: the RP2350B runs from either USB connector through a TI TPS2121 power mux, so neither back-feeds the
other. The CH569 is powered from its own USB3 VBUS through a load switch that the RP2350B controls, so
it can be power-cycled and forced into its bootloader during automated tests.

**Links between the two chips**
- 8-bit parallel bus with clock and handshake lines (8-bit because the CH569's 16-bit mode shares pins with the SD card; see [`specification.md`](specification.md) D-003): RP2350B PIO sends, CH569 HSPI receives.
- Shared I2C bus.
- UART.
- CH569 RESET# and boot-mode pins driven by the RP2350B, so the CH569 can be reflashed and
  power-cycled automatically during testing.

## Repository layout

| Path | Content |
|------|---------|
| `hardware/` | KiCad project `rp569-routed.*` (v1.2, edited in KiCad; `hardware/gen/` = deprecated generators of v1.0/v1.1) |
| `hardware/production/` | JLCPCB production files (v1.2): gerbers zip, BOM, positions; `hardware/jlcpcb/` = old v1.1 set |
| `python/` | Host library: finds the RP2350/CH569 ports by VID/PID/product/UID, one method per firmware command (`python/README.md`) |
| `firmware/` | `rp2350/` USB command line (LED, `dfu`, CH569 power/boot/link), `ch569/` USB3 serial + SD drive with RP2350 link echo; see `firmware/README.md` |
| `datasheet/` | Datasheets as PDF and Markdown (see `datasheet/README.md`) |
| `docs/` | GitHub Pages site root (`index.md`, `_config.yml`): `architecture.md`, `production.md`, `pinmap.md` (RP2350B ↔ CH569 pin map), `power.md`, `layout.md`, `bom.md` (JLCPCB BOM), `ch569-hardware-notes.md`, `hadposts/` (Hackaday log drafts) |
| `project/` | Reference projects: [HydraUSB3](https://github.com/hydrausb3), [phantomdrive](https://github.com/o7-machinehum/phantomdrive) (see `project/README.md`) |
| `specification.md` | Requirements (R-xx) and design decisions (D-xxx) |
| `CLAUDE.md`, `.claude/` | Project context, todo/done logs, commit log |

## References

- [HydraUSB3](https://github.com/hydrausb3): open-source CH569 dev kit, firmware and HSPI/USB3 drivers.
- [phantomdrive](https://github.com/o7-machinehum/phantomdrive): open-source CH569W encrypted USB3 drive with SD card, KiCad sources.
- [RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) and
  [hardware design guide](https://datasheets.raspberrypi.com/rp2350/hardware-design-with-rp2350.pdf).

## License

This work follows the licensing of the author's previous open-hardware projects
([rp417](https://github.com/kelu124/rp417), [pic0rick](https://github.com/kelu124/pic0rick),
[the echOmods project](https://github.com/kelu124/echomods/), the [un0rick project](https://doi.org/10.5281/zenodo.377054)
and the [lit3rick project](https://doi.org/10.5281/zenodo.5792245)).

Copyright Luc Jonveaux (<kelu124@gmail.com>) 2026

* The hardware is licensed under the TAPR Open Hardware License (<www.tapr.org/OHL>) — see [`LICENSE.txt`](LICENSE.txt).
* The software components (`firmware/`, `python/`, `hardware/gen/`, `tools/`) are free software: you can redistribute
  them and/or modify them under the terms of the GNU General Public License as published by the Free Software Foundation,
  either version 3 of the License, or (at your option) any later version — see [`LICENSE-GPL-3.0.txt`](LICENSE-GPL-3.0.txt).
* The docs are licensed under a [Creative Commons Attribution-ShareAlike 3.0 Unported License](http://creativecommons.org/licenses/by-sa/3.0/)
  — see [`LICENSE-CC-BY-SA-3.0.txt`](LICENSE-CC-BY-SA-3.0.txt).

Third-party material keeps its own license: datasheets in `datasheet/` and reference projects in `project/`.

## Disclaimer

This project is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
