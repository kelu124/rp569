# rp569 — RP2350B × CH569 board (KiCad)

## Objective

Design, in KiCad, a board pairing a **Raspberry Pi RP2350B** (QFN-80, 48 GPIO) with a
**WCH CH569W** (RISC-V, USB 3.0 SuperSpeed, HSPI, eMMC/SD controller):

- **CH569** → USB 3.0 connector (USB-B SS or USB-C SS, TBD) + SD card on its eMMC/SDIO pins.
- **RP2350B** → USB 2.0 on a USB-C connector (device, firmware/debug/test-control).
- **Inter-chip links**: shared I2C, one UART, and an **8-bit** parallel bus + clock (+ handshake
  lines; 8-bit because 16-bit HSPI collides with the SD pins, see D-003) — RP2350B (PIO) produces high-speed data, CH569 receives it (HSPI) and exports it over USB 3.
- **Logic analyser**: 8 RP2350B GPIOs are sampled (logic levels) by PIO and streamed over the
  parallel bus to the CH569 → USB 3.
- **User I/O**: one RGB LED on each chip (RP2350B and CH569).
- **Breakout I2C buses** (separate from the shared inter-chip I2C): one on RP2350B for extra
  devices, one on CH569 GPIOs (bit-banged if no HW I2C). Headers with pull-ups.
- **Power**: USB-C and USB3 VBUS ORed by ideal diodes (no back-feed) for the RP2350 side; the CH569 is fed
  from its own USB3 VBUS through a load switch controlled by the RP2350 (see `docs/power.md`).
- **Test automation**: RP2350B controls CH569 RESET# and boot-mode strap so CH569 can be
  (re)flashed and power-cycled without human intervention.

## Repo layout

| Path | Content |
|------|---------|
| `CLAUDE.md` | This file — project context and working rules |
| `.claude/handoff.md` | **Start here when resuming**: current state, next steps, tools, working agreements |
| `.claude/todo.md` | Open tasks + open design questions |
| `.claude/done.md` | Completed tasks, newest first, dated |
| `.claude/commits.md` | One entry per commit: hash, date, what & why |
| `specification.md` | Requirements (R-xx) and design decisions (D-xxx): choice, alternatives, rationale |
| `.claude/skills/` | Project skills (e.g. `project-logs`) |
| `hardware/` | KiCad project `rp569-routed.*` (source of truth since v1.2, D-036); `production/` fab files; `gen/` deprecated generators |
| `project/` | Reference projects (e.g. phantomdrive) — read-only, indexed in `project/README.md` |
| `datasheet/` | Datasheets: PDF + Markdown conversion (`markitdown`), indexed in `datasheet/README.md` |
| `firmware/` | `rp2350/` (Pico SDK 2.2, USB CLI) and `ch569/` (USB3 composite, RP2350 link echo), each with `build.sh`; see `firmware/README.md` and skill `firmware` |
| `python/` | Host library `rp569` (pyserial): port discovery by VID/PID/product/UID/interface, one `@command` method per firmware command; `python/README.md` |
| `tools/`, `.githooks/` | Pre-commit hook: command sync check + patch version bump (`tools/install_hooks.sh` once per clone) |
| `docs/` | GitHub Pages site (root `docs/`, `index.md` + `_config.yml`, Cayman theme): architecture, pin map, power, layout, BOM, production, images, Hackaday drafts. Links leaving `docs/` must be absolute GitHub URLs |

## Hardware workflow

- **Source of truth: the KiCad files** (D-036, since v1.2): `hardware/rp569-routed.kicad_sch`, `rp569-routed.kicad_pcb`,
  `rp569-routed.kicad_pro`, edited by the user in KiCad. Check with `.claude/skills/kicad-board/drc_check.py` and
  `board_metrics.py`; never write the board while KiCad has it open.
- **Production files are made by the user in KiCad** (Fabrication Toolkit) → `hardware/production/` (gerbers zip,
  BOM, positions, IPC netlist). The old `gerber_to_order/` and `jlcpcb/` (v1.1) sets were removed 2026-12-20 (git history).
- `hardware/gen/` is **deprecated** (see `hardware/gen/README.md`): `board.py` and the generators (`build.sh`,
  `gen_*.py`, `gen_fab.py`) described v1.1 and must not be run on the current design. Still usable on any board:
  `add_header_labels.py`, `round_corners.py`, `gen_renders.py`; routing chains (`route_krt.sh`, `route.py`) for history.

## Working rules

- After finishing a task: move it from `.claude/todo.md` to `.claude/done.md` (with date).
- Versions (D-025): `firmware/*/version.yaml`, `python/rp569/_version.py`, major.minor.patch. The pre-commit hook bumps
  the patch of every touched component; **never change major/minor** (the user does). A firmware command change
  needs the matching `@command` method in `python/rp569/` or the commit is refused.
- Every commit: append an entry to `.claude/commits.md` (see `project-logs` skill).
  Write the entry as `pending` in the commit itself, then fill in the real hash in the next commit.
- Any non-obvious hardware choice (part, pin assignment, topology) goes in `specification.md` (§2), and any new requirement in §1.
- Pin assignments must be checked against the datasheets (CH569DS1, RP2350 datasheet) —
  never from memory. Note the datasheet section/table used.
- KiCad version: KiCad 8+ (TBD — confirm installed version). Keep custom symbols/footprints
  in a project-local library under `hardware/lib/`.
