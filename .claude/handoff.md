# Handoff — where the rp569 work stands (2026-11-02)

Read this first when resuming. Details live in `specification.md` (D-xxx), `docs/layout.md`, `.claude/todo.md`.

## State

- **2026-12-20: v1.2 with power sensing, ready to order** (D-037, D-038): CH569 current on ADC4 (2 V/A), 5V_CH on ADC3 and
  5V_SYS on ADC2 (both x 2), GND pour on In2; routed by the user, 0 unconnected, parity 0. `hardware/production/` exported
  17:53 and checked against the board (gerbers, drills, BOM, positions); the only fab set now. 5 DRC errors left = QR
  code silkscreen near vias (cosmetic). Next: order, then the D-037 readings in the firmware + python library.

- **2026-11-21: board v1.2** (D-035/D-036): user re-placed and re-routed the board in KiCad. The KiCad files
  `hardware/rp569-routed.*` are now the source of truth; `hardware/gen/` (board.py, build.sh, gen_fab.py) is
  deprecated; production files are exported by the user from KiCad into `hardware/production/` and
  `hardware/gerber_to_order/`. Open before ordering: 5 DRC errors (QR code vs vias), silkscreen says "v1.1".
  The v1.0 notes below are history.

- **v1.0 board done**: `hardware/rp569-routed.kicad_pcb` (+ `rp569-routed.kicad_pro`), tag `v1.0`. Fully routed:
  0 unconnected, 0 DRC errors (118 warnings: 116 silkscreen, 2 lib_footprint). 3 mm rounded corners; header pin
  labels on B.SilkS; SW1 printed `RPDFU`, SW5 `BOOT` (D-023).
- 2026-11-02 pass (user in pcbnew + checks here): all vias off passive pads (only the U7 exposed-pad thermal vias
  and CH569 pad 69 edge contact remain, both GND), no microvia left (424 × 0.3/0.5 mm), 115 cosmetic warnings,
  In1 GND zone restored after it vanished in commit 9b067cd. The plane is in 3 pieces at the bottom left (SD_D1,
  CH_PB11, CH_PB8, CH_PB3 run on In1), tied by GND vias + short F/B tracks: DRC-clean, but moving SD_D1/CH_PB11
  to In2 would make it one plane. Checks: `.claude/skills/kicad-board/via_check.py`, `drc_check.py`; the zone
  comes back with `restore_gnd_zone.py` (then *File > Revert* in pcbnew, or its next save drops it again).
- Board post-processing scripts, both idempotent, both edit the routed board in place (close it in KiCad first):
  `/usr/bin/python3 hardware/gen/add_header_labels.py` (silkscreen labels, group `header_labels`) and
  `/usr/bin/python3 hardware/gen/round_corners.py`. After any board change: `gen_fab.py`, then `gen_renders.py`.
- **Production files**: `hardware/jlcpcb/rp569-gerbers.zip`, `rp569-bom.csv`, `rp569-cpl.csv` from
  `python3 hardware/gen/gen_fab.py` (DRC-gated). 2 consigned parts: CH569W, GSB343K33HR.
- Images: `python3 hardware/gen/gen_renders.py` → `docs/images/` (re-run after board changes).
- Docs site: `docs/` is the GitHub Pages root (`index.md`, `_config.yml`); enable it in the repo settings
  (Pages → main → /docs) if not done. URL https://kelu124.github.io/rp569/.
- **Firmware** (D-024, skill `firmware`): `firmware/rp2350/build.sh` (USB CLI: `set R 1`, `dfu`, `ch boot|cycle|send`)
  and `firmware/ch569/build.sh` (USB3 serial bridged to the RP2350 link, echo, SD drive). Both build; untested on
  hardware; no CH569 flasher installed yet. Open firmware tasks in `.claude/todo.md` § Firmware.
- **Python library** `python/rp569` (D-025): finds the ports by VID/PID/product/UID/interface, one `@command` method
  per firmware command; tests `cd python && python3 -m unittest discover -s tests`.
- **Pre-commit hook** (`.githooks/`, enabled here; `tools/install_hooks.sh` in a new clone): refuses a commit whose
  firmware command tables and python library disagree, bumps the patch version of each touched component.
  Major/minor: user only.
- `hardware/rp569.kicad_pcb` is the **generated, unrouted** board (`build.sh`); it is not the one to fabricate.
- How v1.0 was made: generator (`board.py` → `build.sh`) → KiCadRoutingTools chain (`hardware/gen/route_krt.sh`,
  16 links left) → hand finishing in pcbnew by the user, checked with `.claude/skills/kicad-board/drc_check.py`.

## Bring-up (2026-11-19, board #1)

Both firmwares run. CH569 flashing: wch-ch56x-isp (scratchpad build, not installed yet), after `-d=off` and `-b=off`
(see `docs/toolchain.md`). Link echo 20/20. The CH569 only links at USB2, where it is now the full composite (drive + 2 serial ports,
same identity as USB3). Open: SuperSpeed (cable/port, then SS lanes), wrong UID serial (`chip_uid.c`), slow drive.

## Next steps

Firmware/host (before board #1): see `.claude/todo.md` § Firmware. On the first board: flash the RP2350 (RPDFU + RUN,
uf2), `python3 -m rp569 ports` / `versions` (PYTHONPATH=python), `ch boot` + flash the CH569 (install
`wch-ch56x-isp` or `wchisp` first), `firmware/tools/link_test.py`. Skill `firmware` has the details.

## Next steps (board, before ordering)

1. USB pairs as coupled pairs (skew 5–9 mm today on USB3_SSTX/SSRX, USB3_D, USBC_D, RP_USB_D; CH_SSTX is fine):
   delete both lines, pcbnew router **6** on F.Cu, then *Tune skew*. Check with `board_metrics.py`.
2. Silkscreen: ~68 reference labels over copper; connector names and the other buttons (SW2–4, SW6–7) still show
   references only. Header pin labels and RPDFU/BOOT are done (`add_header_labels.py`, re-run after moving a
   header; add names to its `BUTTON_LABELS`).
3. Confirm 0.24/0.13 mm = 90 Ω with JLCPCB's impedance calculator (JLC04161H-7628).
4. Optionally SD_D1/CH_PB11 off In1 (one GND plane); `gen_fab.py` and `gen_renders.py` are current as of
   2026-11-02 15:15; review gerbers and the JLCPCB placement preview (rotations).
5. Later: HSPI lengths 19.9–32.6 mm vs RCLK 20.6 (fine below ~100 MHz); open firmware questions in todo.

## Tools on this machine

| Tool | Where | Notes |
|---|---|---|
| KiCad 10.0.6 | `kicad-cli`, `/usr/bin/python3` has `pcbnew` | local help: `/usr/share/doc/kicad/help/en/pcbnew.html` |
| KiCadRoutingTools v0.23.7 | `~/tools/KiCadRoutingTools` (`.venv`, prebuilt Rust router) | always `--escalation off --fab-tier standard --no-fix-drc-settings`, `--layers F.Cu In2.Cu B.Cu`; no `--clearance` on the decap step |
| Freerouting 2.1.0 patched | `~/.local/share/freerouting/freerouting-2.1.0-mp.jar` (Java 21) | option only; `hardware/gen/patch_freerouting_mp.py` rebuilds it |
| Pico SDK 2.2.0 | `~/.pico-sdk/sdk/2.2.0` (+ arm-none-eabi-gcc 10.3, picotool 2.3) | env `PICO_SDK_PATH` is 2.1; build.sh pins 2.2 |
| riscv-none-elf-gcc 15.2 | `~/.local/xPacks/@xpack-dev-tools/riscv-none-elf-gcc/` | CH569 build; base project `~/projets/CH569_Composite` |
| jlcparts lookup | `.claude/skills/jlcpcb-parts/jlc.py` | LCSC API is blocked; cache `~/.cache/jlcparts` |

## Working agreements with the user

- Commit and push to `main` when asked (usually after each step); log in `.claude/commits.md` (pending → hash).
- Watch every autorouter run with a 3-minute Monitor report (skill `kicad-board`).
- Record decisions in `specification.md`, learnings in skills and memory.
- Never write `rp569-routed.kicad_pcb` while KiCad has it open; refill zones (B) before pcbnew's Cleanup.
