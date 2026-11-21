# hardware/gen — DEPRECATED (D-036, 2026-11-21)

These scripts generated the KiCad project from `board.py` up to board v1.1. Since v1.2 the **KiCad files are the
source of truth**: `hardware/rp569-routed.kicad_sch`, `rp569-routed.kicad_pcb`, `rp569-routed.kicad_pro`, edited in
KiCad. `board.py` no longer matches them (no H5, R52, GXN/GXP, `*_DN` net names): do not run `build.sh`,
`gen_sch.py`, `gen_pcb.py`, `gen_pro.py`, `gen_bom.py` or `gen_fab.py` against the current design.

Production files are now made by the user in KiCad (Fabrication Toolkit plugin, options in
`hardware/fabrication-toolkit-options.json`) into `hardware/production/` and `hardware/gerber_to_order/`.
`hardware/jlcpcb/` holds the v1.1 files written by `gen_fab.py`: do not order from it.

Kept for history and reuse: `board.py` (LCSC table, v1.1 pin map), the routing chains (`route_krt.sh`, `route.py`),
and the board post-processing scripts, which still work on any board file: `add_header_labels.py`,
`round_corners.py`, `gen_renders.py` (images in `docs/images/`).
