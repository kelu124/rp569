# Production (JLCPCB)

How to order the v1.2 board, fabricated and assembled by JLCPCB. Background: [bill of materials](bom.md),
[layout and routing](layout.md).

## Files

| File | Where it goes |
|---|---|
| [rp569-routed.zip](https://github.com/kelu124/rp569/raw/main/hardware/production/rp569-routed.zip) | PCB order → *Add gerber file* |
| [bom.csv](https://github.com/kelu124/rp569/blob/main/hardware/production/bom.csv) | PCB Assembly → BOM |
| [positions.csv](https://github.com/kelu124/rp569/blob/main/hardware/production/positions.csv) | PCB Assembly → CPL (pick and place) |

All three are exported by the user from the routed board `hardware/rp569-routed.kicad_pcb` in KiCad with the
Fabrication Toolkit plugin (options in `hardware/fabrication-toolkit-options.json`), which also writes
`designators.csv` and `netlist.ipc`. Run a DRC in KiCad before exporting. `hardware/jlcpcb/` (removed 2026-12-20, see the git history) held the v1.1 files (written by the
deprecated `hardware/gen/gen_fab.py`): do not order from it.

## PCB order settings

| Setting | Value |
|---|---|
| Layers | 4 |
| Dimensions | 50 × 70 mm |
| Thickness | 1.6 mm |
| Stackup | JLC04161H-7628 (the 90 Ω USB pair width/gap 0.24/0.13 mm was computed for it) |
| Min track / clearance used | 0.15 / 0.1 mm (JLCPCB standard) |
| Min via | 0.5 mm pad / 0.3 mm drill (no extra cost) |
| Impedance control | optional; confirm 90 Ω first with JLCPCB's impedance calculator |

## Assembly

- **Both sides** are populated (decoupling capacitors and many passives are on the bottom).
- **One part is not stocked by JLCPCB** and must be consigned (bought elsewhere and sent to JLCPCB) or soldered
  by hand: the **WCH CH569W** (QFN-68). The **Amphenol GSB343K33HR** USB3 Micro-B connector is C3197750
  since 2026-12-20, low stock (62): check it when ordering.
- The 2.54 mm headers are through-hole: JLCPCB fits them only with THT assembly, otherwise solder them by hand.
- **Check every part's rotation** in JLCPCB's placement preview: the CPL uses KiCad's rotation convention, which
  differs from JLCPCB's for some packages.
- Stock and prices in [bom.md](bom.md) are from a catalogue snapshot (2026-10-23): check stock when ordering.

## Before ordering v1.2

- Clear the DRC errors (QR code too close to vias) and check the silkscreen version text.
- Confirm the 90 Ω impedance with JLCPCB.
- Export the files from KiCad again after any board change, and regenerate the [images](images/) (`gen_renders.py`).
