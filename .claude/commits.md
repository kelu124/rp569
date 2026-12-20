# Commit log

<!-- Newest first. Format:
## <short-hash> — YYYY-MM-DD — <subject>
What: ...
Why: ...
-->

## pending — 2026-12-20 — Board v1.2: CH569 current and 5 V rail sensing, GND pour on In2 (D-037, D-038)
What: `hardware/rp569-routed.kicad_sch/.kicad_pcb` (R53, U13, R54-R58, C52-C55, net 5V_CH_RAW, zone GND_In2, J10 =
C3197750, silkscreen v1.2), `hardware/production/` re-exported, `hardware/gerber_to_order/` and `hardware/jlcpcb/`
removed, specification, pinmap, power, bom, production docs, logs.
Why: User asked to measure the CH569 current, 5V_CH and 5V_SYS on free ADCs and to add a ground plane on In2; old
fab sets removed so only the current one can be ordered.

## 421ca91 — 2026-12-02 — Shrink the board photo (1200 px JPEG)
What: `docs/images/rp569_v1.0.png` (2.6 MB, 1711 px) replaced by `docs/images/rp569_v1.0.jpg` (200 KB, 1200 px, q85); README link updated.
Why: User asked to shrink the README photo to keep the repo light.

## e150139 — 2026-12-02 — README: photo of the assembled v1.0 board
What: `docs/images/rp569_v1.0.png` (user's photo of board #1) shown at the top of `README.md` with a caption.
Why: User asked for a picture of the actual board in the main README.

## 1153b9a — 2026-11-21 — Board v1.2 (D-035); KiCad files become the source of truth (D-036)
What: `hardware/rp569-routed.kicad_pcb/.kicad_sch/.kicad_pro` (user's v1.2 layout: USB3 SS + USB2 pairs coupled and
matched, ESD in line, H5 GXN/GXP SerDes header, R52 1V2_CH -> GPIO45/ADC5, power pours, re-placement), generated
rp569.kicad_pcb/pro removed, `hardware/production/` + `hardware/gerber_to_order/` (JLCPCB via Fabrication Toolkit),
renders rp569-F/M.png, fp-lib-table (EasyEDA Windows path removed); `hardware/gen/README.md` deprecation note;
.gitignore (`hardware_v*.zip`, `*.bak`); drc_check.py / remove_dangling.py on rp569-routed.kicad_pro; spec D-035,
D-036; CLAUDE.md, README, docs (index, layout, production, bom, pinmap), handoff, skills kicad-board, jlcpcb-parts,
firmware; done, todo (v1.2 bring-up checks, QR-code DRC, schematic PDF).
Why: user updated the hardware to v1.2 and asked to log the changes vs v1.1 (board #1); fixes the D-032 USB3 routing
and adds the two board-v1.1 todo items (SerDes test path, 1V2_CH measurement). User decided the KiCad files are the
source of truth and production files come from KiCad, so the generators are deprecated.

## 35e2997 — 2026-11-20 — CH569 crystal check, watchdog/software reset, user-mode trap (D-034); v1.1 todos
What: CH569 console `xtal` (TMR0 capture on PA9), `lastreset`, `wdtest`; RP2350 `clkout` (XOSC / n on GPIO21);
python `xtal()`, `last_reset()`, `wdtest()`, `clkout()` + tests; D-034, D-028/D-030 corrected; hardware notes
(user mode / gintenr, resets work, watchdog details, TMR0 capture, UID lead, capability notes: SerDes peer, parallel
ADC options); firmware skill, READMEs; todo: v1.1 1V2_CH on an RP2350 ADC, v1.1 SerDes test path, HSPI CH569 ->
RP2350, low-power; done.
Why: user asked for CH569 tests 4 and 9 (results: +5.2 ppm crystal, watchdog and software resets restart the
firmware; the old "dead after software reset" was a __disable_irq() trap in user mode) and the hardware todos.

## ee79d80 — 2026-11-20 — Variant 1 stream: 44.7 MB/s practical maximum (D-033)
What: CH569 stream firmware at 120 MHz with a double-buffered EP2 bulk IN (toggle-tracked completions, INT_BUSY only
when fewer than 2 packets are armed, TX_CTRL written on state changes only), chunk cursor over the ring, loop_max_us
stat, baud overflow fix, Makefile header dependencies; RP2350 CRC mode 9 (linear CRC-16 tables) and a 12 us PIO
inter-packet gap; python reader 512 kB reads; D-033, hardware notes (TX_CTRL race, double buffering, RX toggle, UDF),
firmware skill/README, todo (async reader), done.
Why: user asked for the practical max streaming speed over USB2 building on the 16 MB/s stream: 44.7 MB/s at the host
(USB2 bulk ceiling), 16 MB/s still lossless.

## fde8ae8 — 2026-11-19 — Hardware todo: board v1.1 USB3 SuperSpeed pair re-route
What: `.claude/todo.md` hardware tasks: the USB3 SS item with the measured skew/vias, targets and the check on the
new board; USB2 pairs in the same pass.
Why: user asked to keep the USB3 lines as a hardware todo (D-032).

## 9e02d21 — 2026-11-19 — Document the CH569 behaviours not in the datasheet
What: `docs/ch569-hardware-notes.md` (boot section corrected, new § Undocumented behaviour found on board #1),
D-032 second-cable result, firmware skill pointer, done.
Why: user asked to keep the learnings and document the undocumented points.

## f695660 — 2026-11-19 — D-032: what CH569DS1 says about USB3 hardware
What: `specification.md` D-032 (datasheet facts on the SS pairs, PHY supplies, clock; no layout guidance),
`.claude/commits.md` hash for 7112452.
Why: user asked what the datasheet says; next step is their cable test.

## 7112452 — 2026-11-19 — USB3 link diagnostics, SuperSpeed failure analysed (D-032)
What: CH569 `usb3_diag` counters in LINK_IRQHandler/TMR0, console `usb3` (+ python `usb3_diag()`, test),
`USB3_LINK_CFG` experiment hook in `usb_start()`, Makefile `EXTRA_CFLAGS`; spec D-032, README, skill, todo/done.
Why: user's test plan step 3 (USB3 on board): training fails after LFPS on every PHY setting; the SS pairs are
skewed 6.5 / 5.3 mm on the routed board -> v1.1 routing fix.

## 1c7e6be — 2026-11-19 — Firmware variant 1 "stream": 8-bit HSPI bus at 16 MB/s to the host (D-031)
What: CH569 `src-stream/` (main, usb_stream), Makefile `VARIANT=stream`, `version-stream.yaml` 1.0.0; RP2350
`src/hspi_tx.pio`, `src/stream.c/.h`, CMake target `rp569_rp2350_stream`, `version-stream.yaml` 1.0.0, `stream`
commands; python `rp569/stream.py` (pyusb reader process + numpy check), `RP2350.stream_*`, `-m rp569 stream`;
hook bumps both variant files; spec R-21 + D-031, firmware README, skill, logs.
Why: user's test plan step 2 (CH569 reads the 8-bit bus, streams 16 MB/s to the host), as a new major variant.

## d20755f — 2026-11-19 — RST# and SD card detect (D-030)
What: CH569 `sd_det_poll()` (PA20, debounce, hot swap in drive mode, `\x01SDIN`/`\x01SDOUT`), `tick_10us`, console
`sd ... det`; RP2350 `ch reset` releases the card, card field in `ch status`, `CH569 card:` lines; python `card`,
`detect`, `ch569_card_events()`; `firmware/tools/wch-ch56x-isp-resetpin.patch`; docs, spec D-030, skill, logs.
Why: user's test plan step 1 (RST line and card detect behaviour), card swap fix.

## 5895b6e — 2026-11-19 — SD benchmark log vs firmware version and card CID
What: CH569 console `sd` (CID/size/clock), python `sd_info()` + `decode_cid()`, `firmware/tools/sd_bench.py`,
`firmware/ch569/sd_benchmarks.csv` (first rows: card MSSD0); `SD_PRE_ERASE` (ACMD23, off: slower on MSSD0);
streamed write (`MSC_WRITE_STREAM`, off: broken); versioning roles in spec/skill; todo/done.
Why: user asked to benchmark the new card and log speeds against firmware version and card ID, then improve them.

## 4ec7f4a — 2026-11-19 — Drive mode at full speed (D-029), mode flags for host software
What: `firmware/ch569/src/msc_fast.c/.h` (fast READ10/WRITE10 on USB2, hooked in `UDISK_onePack_Deal`), product
string per mode (`usb_product_string()`), `mode_announce()` (`\x01MDRV`/`\x01MSER`); RP2350 mode tracking (unsolicited
`CH569 mode:` line, `ch status ... mode`); python `ch569_usb_mode()`, `ch569_mode_events()`, `ch_status()['mode']`,
`-m rp569 ports` shows the USB mode; README, skill, spec D-029 + R-20 met, todo/done.
Why: user's design (drive at max speed) and request for a flag (USB enumeration / serial signal) for host software.

## 8e7eb52 — 2026-11-19 — CH569 drive / serial modes (D-028)
What: `firmware/ch569/src/mode.c/.h` (in-place switch, usb_start), per-mode descriptors in `CH56x_usb20.c` /
`CH56x_usb30.c`, SCSI eject trigger, link `SDMNT`/`SDON`/`SDERR`, console `mount`, card CMD0 + clock off on release,
descriptor checker per mode; RP2350 `ch mount`; python `ch_mount`, console `mount()`, `-m rp569 mount`, ports
if0/if2 (1/3 still accepted); README, skill, spec R-20 + D-028, logs.
Why: user's design: drive at full speed while mounted, serial ports when unmounted, a serial command switches back.

## 560993b — 2026-11-19 — Restore CRLF line endings in CH569 SD.c / SD.h
What: `firmware/ch569/src/SD.c`, `SD.h` back to CRLF (2ae30b8 converted them to LF while editing).
Why: keep the vendor files' line endings so diffs show only real changes.

## 2ae30b8 — 2026-11-19 — CH569 drive speed: multi-block SD, high-speed mode
What: `SD.c` (`SDCardReadMulSec`, `SDCardWriteMulSec`, `SD_SwitchHighSpeed`, ready wait, per-block guards, CMD12 on
failure, diagnostics), `SW_UDISK.c` (64-sector chunks, buffered write, CSW after OUT stall, 1024 B SS packets),
`sd_storage.c` (CMD6 then 48/24 MHz), console `status` + python `sd_clock_mhz`; README/skill/spec D-027/logs.
Why: user asked to accelerate the card (phantomdrive as reference): 0.25 → 3.8 MB/s write, 1.06 → 8.4 MB/s read.

## aadcfd6 — 2026-11-19 — Clean SD release before every CH569 power-off
What: RP2350 `ch_sd_release()` / `ch eject` (+ python `ch_eject`, longer `ch off/cycle/boot` timeouts), CH569 link
control lines in `cdc_uart.c` (`Link_Ctrl_Deal`), `ownership_poll` waits for an idle MSC engine, `sd_storage_unmount`
waits for DAT0; `python/rp569/drive.py` + `python -m rp569 eject`; README/skill/toolchain/logs.
Why: user request — the RP2350 must make the CH569 release the card before cutting its power (unclean cuts left the
FAT volume dirty).

## 23a6083 — 2026-11-19 — First firmware on board #1: RP2350 + CH569 bring-up, CH569 USB2 composite
What: RP2350 `ch pins` probe (+ python `ch_pins`, test), drop non-printable link bytes (0x00 at CH569 power-up);
CH569 `CH56x_usb20.c` rewritten as MSC + 2× CDC (D-026), speed-aware pumps in `cdc_uart.c`/`debug_cdc.c`, MSC
WRITE10 EP3 re-arm fix (`SW_UDISK.c`), unbuffered stdout, link UART rate fixed (`bridge_config.h`),
`tools/check_mem.py` (RAMX vs USER_MEM) and USB2 checks in `tools/check_descriptors.py`; `docs/toolchain.md`
(tools, udev rules, flashing, CH569 DEBUG_EN/boot-pin config, updates), README/skill/spec R-19 + D-026, logs.
Why: first hardware bring-up; R-19 (drive + serial at the speed board #1 reaches); user asked for toolchain docs
and a RAMX guard. Open: SuperSpeed, CH569 UID read, drive speed (todo).

## 03d2c0b — 2026-11-14 — Add licenses (TAPR OHL, GPLv3, CC BY-SA 3.0)
What: `LICENSE.txt` (copied verbatim from kelu124/rp417, identical to pic0rick), `LICENSE-GPL-3.0.txt` (gnu.org),
`LICENSE-CC-BY-SA-3.0.txt` (creativecommons.org legalcode), License + Disclaimer sections in `README.md`, License
section in `docs/index.md`.
Why: same licensing as the author's previous open-hardware projects (rp417, pic0rick).

## d93d27b — 2026-11-02 — Last vias off passive pads, silkscreen text, fab files and renders
What: `hardware/rp569-routed.kicad_pcb` (user's pcbnew edits: R9/C28/R48 vias moved off the pads, Y1 and CH569 pad 34
cleared, silkscreen text added), `hardware/jlcpcb/*`, `hardware/reports/drc-routed.json`, `docs/images/*` (renders),
logs.
Why: via-in-pad list now empty for passives; 0 unconnected / 0 DRC errors / 115 cosmetic warnings; production files
and renders match the board.

## 30cfcfb — 2026-11-02 — Via-in-pad cleanup, GND plane restored, JLCPCB files regenerated
What: `hardware/rp569-routed.kicad_pcb` (user's pcbnew edits: vias moved off passive pads 42 → 1 inside / 2 on the
edge, 0.1 mm microvia removed, In1 GND zone re-added and refilled, bottom-left plane pieces stitched; 0 unconnected,
0 DRC errors), `hardware/jlcpcb/*` + `hardware/reports/drc-routed.json` from `gen_fab.py`, new skill scripts
`.claude/skills/kicad-board/via_check.py` and `restore_gnd_zone.py`, SKILL.md gotchas, handoff/todo/done.
Why: the 2026-10-27 "autoupdate" commit had lost the In1 GND zone (52 unconnected) and still had vias in passive
pads; both block ordering. Scripts so the checks are one command next time.

## 9b067cd — 2026-10-27 — autoupdate
What: `hardware/rp569-routed.kicad_pcb` (user's pcbnew session: via-in-pad cleanup in progress), `rp569.kicad_pro`.
Why: user checkpoint; this version had lost the In1 GND zone (fixed 2026-11-02).

## cb150be — 2026-10-24 — Session wrap-up: handoff and logs
What: .claude/handoff.md next steps (hardware bring-up with the python library), commit log hash.
Why: user is closing the session and asked to save memory and skills.

## 21b60e4 — 2026-10-24 — Python host library, firmware versions and UIDs, pre-commit hooks
What: python/rp569 (ports.py discovery by VID/PID/product/UID/interface, RP2350 / CH569Console / CH569Link classes,
@command methods, python -m rp569, unittest suite), firmware/*/version.yaml compiled in (CMake configure_file,
Makefile generated header) and printed by `version` with git hash and chip UID; RP2350 CLI table-driven, USB product
"rp569 RP2350B"; CH569 console on the debug CDC (help/version/status), UID at 0x77FE4 as USB serial, product
"rp569 CH569", PRINT macro made one statement; tools/check_commands.py, tools/bump_versions.py, .githooks/pre-commit,
tools/install_hooks.sh; link_test.py on the library; D-025; Hackaday drafts 03/04; docs, skill, logs.
Why: user asked for the host library, version + UID in the CLI, and hooks to keep commands and versions in step.

## 0727cb0 — 2026-10-24 — First firmware for the RP2350B and the CH569
What: firmware/rp2350 (Pico SDK 2.2, boards/rp569.h, USB CDC CLI: set R|G|B 0|1, dfu, ch on|off|cycle|boot|reset|
status|send, adc, btn; build.sh), firmware/ch569 (fork of CH569_Composite: UART1 RP2350 link bridged to USB3 CDC
with echo, UART0 debug, no SD ownership line, RGB status LED, PRINT macro fix; build.sh), firmware/tools/link_test.py,
READMEs, D-024 (+ D-004 pin numbers updated to post-D-018), skill `firmware`, docs/README/CLAUDE.md links, logs.
Why: user asked to start the firmware with a CLI on the RP2350 and a USB serial + UART echo on the CH569.

## 0df2e46 — 2026-10-24 — README and docs show the current renders
What: README.md, docs/layout.md and the Hackaday drafts point at docs/images/rp569-v1.0-{top,bottom}.png (written by
gen_renders.py); stale docs/img/pcb-render-v1.0-* removed.
Why: user noticed the README images were not updated (they pointed at the old pre-D-023 renders in docs/img/).

## c1c4b42 — 2026-10-24 — Session wrap-up: handoff, skill gotchas
What: .claude/handoff.md (state after D-023, post-processing scripts, silkscreen next steps), kicad-board skill
gotchas (pcbnew Python quirks), commit log hash.
Why: user is closing the session and asked to save memory and skills.

## 2190ebf — 2026-10-24 — Rounded board corners, RPDFU/BOOT button labels
What: hardware/gen/round_corners.py (chamfer → tangent arc on Edge.Cuts), applied to rp569-routed.kicad_pcb;
gen_pcb.py draws arcs for new boards; add_header_labels.py also labels SW1 `RPDFU` and SW5 `BOOT` on F.SilkS
(references hidden, first free spot). JLCPCB gerbers/BOM/CPL and docs/images regenerated; D-023; docs, skill, logs.
Why: user asked for rounded instead of bevelled corners and for the DFU/boot button labels. DRC unchanged (0/0, 119 warnings).

## ac6a49c — 2026-10-24 — Header pin labels on the bottom silkscreen
What: hardware/gen/add_header_labels.py (43 mirrored B.SilkS labels in group 'header_labels', U4 reference
shrunk/moved to make room), applied to hardware/rp569-routed.kicad_pcb; JLCPCB gerbers and docs/images renders
regenerated; logs, skill, docs.
Why: user asked for pin labels on the bottom silkscreen next to the header pins. DRC unchanged (0/0, 119 warnings).

## bb8f900 — 2026-10-24 — GitHub Pages documentation site from docs/
What: docs/_config.yml (Cayman theme), docs/index.md (home), docs/architecture.md, docs/production.md (JLCPCB
ordering), docs/power.md brought up to v1.0 (GPIO29/30, TLV62569 +3V3, DNP 0 Ω warning, no HSPI series R),
README/CLAUDE.md/handoff links, logs.
Why: user asked for GitHub Pages docs with docs/ as root, an index page and missing documentation.

## 4e5573c — 2026-10-24 — Board renders in docs/images
What: hardware/gen/gen_renders.py (3D top/bottom/angled renders, per-layer and assembly SVG + PNG plots),
docs/images/ (v1.0 images + index), hadposts index, logs.
Why: user asked for renders in docs/images (for docs and the Hackaday posts).

## 087b5ce — 2026-10-24 — Session handoff: helper scripts, handoff note, Hackaday drafts
What: .claude/handoff.md (state, next steps, tools, agreements; linked from CLAUDE.md), kicad-board skill helper
scripts (drc_check.py, board_metrics.py, remove_dangling.py) + hand-editing loop, docs/hadposts/ (2 Hackaday log
drafts + index), README layout row, logs.
Why: user saves the session to resume later and asked for scripts/learnings kept, plus Hackaday drafts.

## ea0e4c9 — 2026-10-24 — v1.0 production files: routed board next to the schematic, JLCPCB gerbers/BOM/CPL
What: hardware/autoroute/rp569-krt.* → hardware/rp569-routed.kicad_pcb/.kicad_pro; gen/gen_fab.py (DRC gate,
gerbers, drill, zip, BOM/CPL); gen_bom.py takes the CPL from the routed board; hardware/jlcpcb/ (rp569-gerbers.zip,
gerbers/, BOM, CPL), reports/drc-routed.json; v1.0 renders; specification D-022 + R-18; README, CLAUDE.md,
docs/layout.md, docs/bom.md; skills kicad-board and jlcpcb-parts.
Why: user asked for the routed board next to the schematic, JLCPCB outputs, and the docs updated.

## ab8df3d — 2026-10-24 — v1.0: hand-finished board, fully connected
What: hardware/autoroute/rp569-krt.kicad_pcb (hand-routed last links incl. tracks on In1, D-021; dangling copper
removed; "rp569 v1.0" silkscreen), specification D-021, docs/layout.md status, .gitignore (*.lck), logs. Tag v1.0.
Why: user asked to commit as v1. DRC: 0 unconnected, 0 errors (warnings: silkscreen, 1 VREG_AVDD stub).
A KiCad "Cleanup Tracks & Vias" run with stale zone fills had deleted 22 GND fan-out vias; the board was rebuilt
from the 16:26 save minus the dangling items plus the new silkscreen text.

## 2d1be9a — 2026-10-24 — D-020 placement: corridor between the chips cleared; autorouted board at 16 links
What: gen_pcb.py (TPS2121 fixed at the USB-C, PMUX parts follow it, sense dividers at their rail, pull-ups at
their chip), route_krt.sh (second route pass built in), regenerated hardware + reports + BOM/CPL,
hardware/autoroute/rp569-krt.kicad_pcb, specification D-020, docs/layout.md, logs.
Why: user chose path 1 (fix the placement before hand finishing); 21 → 16 links left.

## 555a41c — 2026-10-24 — Autorouted board (KiCadRoutingTools, 21 links left)
What: hardware/autoroute/rp569-krt.kicad_pcb (+ project copy, fp-lib-table pointing at ../lib), docs/layout.md
trial table and status, logs.
Why: user asked to continue the KRT routing and commit; starting point for hand finishing (todo: routing).

## 250594e — 2026-10-24 — TPS2121 power mux, v0.3 placement, pin reassignment, autorouting setups
What: board.py (TPS2121 replaces the LM66100s; HSPI series arrays dropped; RP2350/CH569 pins reassigned by side),
mk_lib/mk_fp (TPS2121 symbol + RUX0012A footprint), gen_pcb (v0.3 layout, buttons/LEDs at the edges, passive
orientation, hole clearance 0.2), gen_pro (Rail class, HSPI/Power 0.1 mm clearance), gen/route.py (Freerouting with
GND fan-out vias, patched jar), gen/patch_freerouting_mp.py, gen/route_krt.sh (KiCadRoutingTools chain), regenerated
hardware files and reports, specification (D-015..D-019, R-06/08/10/11/15), docs (pinmap, layout, power, bom),
project skills kicad-board and jlcpcb-parts, datasheet/TPS2121.
Why: user asked for the TPS2121, routing and JLCPCB; routability fixes D-017..D-019. Board still unrouted in git
(routing is done on copies: 27 links left with KRT, 35 with Freerouting).

## 9b192cc — 2026-10-23 — JLCPCB BOM and placement files with LCSC part numbers
What: board.py LCSC table + LED/resistor/inductor changes, gen_sch/gen_pcb LCSC+MPN fields, gen/gen_bom.py,
hardware/jlcpcb/ (BOM, CPL), docs/bom.md, specification (R-18, D-014, D-005), todo/done.
Why: User plans to have the board made and assembled by JLCPCB.

## ad16ba7 — 2026-10-23 — USB3 Micro-B with through-hole shell legs (Amphenol GSB343K33HR)
What: gen/mk_fp.py + lib/rp569.pretty footprint, fp-lib-table, gen_pcb loads project footprints, board.py,
build.sh, specification (R-16 met, D-013), datasheet/GSB343K33HR (added by the user), renders.
Why: User wants a firm mechanical connection for the USB3 connector.

## a8a11e0 — 2026-10-23 — Add specification.md (requirements + decisions)
What: specification.md (R-01..R-17, D-001..D-013), removed .claude/decisions.md, updated CLAUDE.md, project-logs
skill, README, todo/done. D-004 rewritten with the checked RP2350 → CH569 bootloader sequence; D-013 opened
for a through-hole-leg USB3 Micro-B.
Why: User asked for one specification file with decisions and requirements, a sturdier USB3 connector, and
confirmation that the RP2350 can trigger the CH569 bootloader like the BOOT button.

## 4859eb2 — 2026-10-23 — PCB v0.2: 50x70 mm two-sided board, buttons, CH569 boot jumper
What: board.py (RP BTN1/2 on GPIO30/31, CH BTN1/2 on PB3/PB4, CH BOOT JP, RP UART → RP EXT, CH EXT 2x07);
gen_pcb.py (50×70 mm, 3 mm chamfers, fixed top-side layout, two-sided nearest-spot placer, net-prefix fix
in the placement targets); docs (layout, pinmap, README), D-011/D-012, renders v0.2.
Why: User asked for a smaller board with angled corners, parts on both sides, a boot jumper, user buttons
and LEDs next to their chips.

## 94ec323 — 2026-10-23 — KiCad v0.1: generated schematic + placed PCB
What: hardware/gen/ (board.py netlist, mk_lib, gen_sch, gen_pcb, gen_pro, build.sh), hardware/ KiCad project + lib + schematic PDF, reports, docs/layout.md, render image, decisions D-008..D-010.
Why: User asked to try schematics and layout in KiCad.

## e4f914b — 2026-10-23 — Power architecture (D-007)
What: docs/power.md, pinmap (power control/sense GPIOs), decisions D-006/D-007, README, CLAUDE.md, todo/done.
Why: User asked for an RP2350-controlled CH569 supply from its USB3 VBUS and for ideal diodes against back-feed.

## 4333bfd — 2026-10-23 — Pin map v0.1 and CH569 hardware notes
What: docs/pinmap.md, docs/ch569-hardware-notes.md, decisions D-004..D-006, todo/done.
Why: Verified pinout from the PDFs; captured phantomdrive's proven CH569 power/USB3/SD design.

## 993a985 — 2026-10-23 — Decide D-003: 8-bit HSPI + 4-bit SD
What: decisions D-002/D-003, CLAUDE.md, README, todo/done.
Why: User chose option (a) to resolve the HSPI/SD pin conflict.

## 1af2c7d — 2026-10-23 — Datasheets, phantomdrive reference, logic analyser requirement, D-003
What: datasheet/ (PDF+md), project/phantomdrive snapshot, README/CLAUDE.md requirements (logic analyser), decisions D-003, todo updates.
Why: Gather source docs; record the HSPI/SD pin conflict found in CH569DS1.

## 1bb4d65 — 2026-10-23 — Project scaffolding, README, logs, HydraUSB3 reference snapshots
What: README.md (project overview), CLAUDE.md, .claude/ (todo, done, commits, decisions, project-logs skill), project/ with HydraUSB3 hw/fw/lib/bsp/isp snapshots.
Why: Set up project context, logging workflow and CH569 reference material.

## 7a66ad8 — 2026-10-23 — Initial commit
What: README.md only.
Why: Repo creation.
