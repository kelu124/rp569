# rp569 — specification

Requirements (what the board must do) and design decisions (how, and why). Open questions and tasks are in
`.claude/todo.md`. Pin-level detail: `docs/pinmap.md`, power: `docs/power.md`, layout: `docs/layout.md`.

Status keys: **met** (in the schematic/PCB), **partial**, **open**.

## 1. Requirements

All requested by the user, 2026-10-23.

| ID | Requirement | Status | How / decision |
|---|---|---|---|
| R-01 | KiCad design pairing an RP2350B (QFN-80, 48 GPIO) and a CH569W | met | `hardware/`, generated from `hardware/gen/board.py` (D-010) |
| R-02 | CH569 on a USB 3.0 connector | met | USB3 Micro-B, AC caps on SSTX, ESD on all pairs (D-008) |
| R-03 | SD card on the CH569's SD/eMMC pins | met | 4-bit SD on the eMMC controller (D-003) |
| R-04 | RP2350B on USB 2.0 through a USB-C connector | met | USB-C, 5.1k CC pull-downs, 27 Ω series, ESD |
| R-05 | The RP2350 can program the CH569, or at least enable its programming, for automated testing | met | Power switch + boot pin control (D-004) |
| R-06 | Shared I2C bus between the two chips | met | RP I2C1 GPIO26/27 ↔ CH569 PA14/PA15 (bit-bang), 4.7k pull-ups (D-018) |
| R-07 | Shared UART between the two chips | met | RP UART1 GPIO24/25 ↔ CH569 UART1 PA7/PA8 |
| R-08 | Parallel bus with clock: the RP2350 sends high-speed data, the CH569 exports it over USB 3 | met (8-bit) | CH569 HSPI 8-bit + handshake, direct connection (D-002, D-003, D-018; 16-bit asked first, conflicts with the SD card) |
| R-09 | Logic analyser: 8 RP2350 pins sampled and streamed over the parallel bus | met | GPIO0–7, 100 Ω series, LA IN header |
| R-10 | One RGB LED per chip (first asked close to its chip; 2026-10-24: may sit further away) | met | Discrete RGB on PWM pins (D-005), at the board edge on its chip's half (D-018) |
| R-11 | Breakout I2C bus on each chip, separate from the shared bus (CH569: bit-bang allowed) | met | RP I2C0 GPIO36/37; CH569 PB12/PB13 bit-banged; headers with pull-ups (D-018) |
| R-12 | CH569 powered from its own USB3 VBUS through an RP2350-controlled switch; ideal diodes so the two USB connectors cannot back-feed each other | met | D-007, D-009 |
| R-13 | Board 50×70 mm, angled corners, parts on both sides, main chips on the same side as the USB connectors and the SD socket | met | D-011 |
| R-14 | 2.54 mm 2x1 header for a physical jumper to program a blank CH569 | met | CH BOOT JP, PA5 → 1k → GND (D-004) |
| R-15 | Two user buttons for the RP2350 and two for the CH569 (2026-10-24: may sit away from the chips) | met | RP GPIO31/39, CH569 PA12/PA13, 10k pull-ups, at the board edges (D-018) |
| R-16 | USB3 Micro-B with through-hole legs, for a firm mechanical hold | met | Amphenol GSB343K33HR, project footprint (D-013) |
| R-17 | The RP2350 can put the CH569 in its bootloader the same way as the BOOT button | met | Checked on the netlist, sequence in D-004 |
| R-18 | Made and assembled by JLCPCB; BOM with LCSC part numbers | met (v1.0 files) | D-014, D-016, D-022; `hardware/jlcpcb/` (gerbers, BOM, CPL); 2 parts must be consigned |
| R-19 | CH569 exposes the SD card (FAT32) as a USB drive **and** a serial port to the host; the RP2350 keeps its own USB identity so the host (and Claude) can tell the two apart | met at USB2 on board #1 (USB3 not reached yet) | D-026; RP2350 `2e8a:0009` "rp569 RP2350B", CH569 `1a86:fe2c` "rp569 CH569" (D-025) |
| R-20 | The SD card at its maximum speed while mounted; when it is unmounted the CH569 serial ports appear, and a serial command switches back (ports gone, card mounted) | met at USB2 on board #1: 5.0 MB/s write, 17.6 MB/s read in drive mode; modes + flags | D-028, D-029 |
| R-21 | Firmware variant: the CH569 reads the RP2350-CH569 8-bit bus and streams 16 MB/s to the host | met at USB2 on board #1 (16.05 MB/s, every word checked); practical maximum 44.7 MB/s (USB2 bulk ceiling) | D-031, D-033 |

## 2. Design decisions

Newest first. Each entry: context, choice, alternatives, rationale, source (datasheet section).

## D-036 — KiCad files are the source of truth; generators deprecated; production files from KiCad (status: accepted, 2026-11-21)
Choice (user): from board v1.2 on, `hardware/rp569-routed.kicad_sch`, `.kicad_pcb` and `.kicad_pro` are the design,
edited in KiCad. `hardware/gen/` (board.py, build.sh, gen_sch/pcb/pro/bom.py, gen_fab.py) is deprecated, kept for
history (`hardware/gen/README.md`); the generated `rp569.kicad_pcb/pro` are deleted. Production files are exported
by the user in KiCad with the Fabrication Toolkit plugin (`hardware/fabrication-toolkit-options.json`) into
`hardware/production/` (gerber zip, bom.csv, positions.csv, designators.csv, netlist.ipc) and
`hardware/gerber_to_order/`; `hardware/jlcpcb/` is the old v1.1 set. Part numbers live in the schematic's LCSC/MPN
fields. The `EasyEDA` library entry (a Windows path) is removed from `hardware/fp-lib-table`; H5's footprint is
embedded in the board. Archives `hardware_v*.zip` and `*.bak` are git-ignored.
Why: the v1.2 changes were made directly in KiCad, so board.py no longer matches the board, and keeping the two in
sync costs more than it gives once the board is hand-routed. Alternative: carry the v1.2 changes back into
board.py (rejected). Supersedes the generator part of D-022 (gen_fab.py DRC gate): run the DRC in KiCad before
exporting; `.claude/skills/kicad-board/drc_check.py` still checks the board (now against `rp569-routed.kicad_pro`).

## D-038 — GND pour on In2 (status: accepted, 2026-12-20)
Asked by the user. Zone `GND_In2` on In2.Cu, same outline and settings as the In1 GND zone (0.1/0.1 mm, solid pads,
priority 0); In2 tracks (ADC, 5V_CH, HSPI) cut it into 9 pieces, each tied to GND by at least one via. In1 stays the one
continuous reference plane. Alternative: a power plane on In2, not needed with the existing rail pours.

## D-037 — CH569 current, 5V_CH and 5V_SYS measured by the RP2350 (status: accepted, 2026-12-20)
Asked by the user while v1.2 is still open; schematic and placement done by script, routing by the user.
- Current: R53 100 mΩ 1 % 1206 (RL12FTNR100, 500 mW) in series after the AP2171W; its output and C5 are now net
  `5V_CH_RAW`, everything after the shunt stays `5V_CH` (both CH569 bucks, so CH569 + SD card). U13 INA180A1 (20 V/V,
  pinout A: 1 OUT, 2 GND, 3 IN+, 4 IN-, 5 VS, TI SBOS741H Table 6-1), then R54 1 kΩ / C52 100 nF (1.6 kHz) to ADC4
  (GPIO44): **2 V/A**, about 1.6 A full scale against the AP2171W 1 A rating; 100 mV drop at 1 A. U13 runs from +3V3,
  so its output cannot exceed the ADC supply.
- Voltages: 5V_CH on ADC3 (GPIO43, R55/R56, C54), 5V_SYS on ADC2 (GPIO42, R57/R58, C55): 100k/100k, 100 nF at the
  chip because of the 50 kΩ source. Reading x 2.
- J4 pins 6-8 (ADC2-4) now carry these signals: do not drive them. ADC0/ADC1 (pins 4, 5) stay free.
Alternatives: INA180A2 (50 V/V) with 50 mΩ: half the drop, 1.3 A full scale only; shunt before the switch: would also
see the switch, no benefit. ADC0-2 instead of ADC2-4: no difference, the free pins stay next to each other.

## D-035 — Board v1.2: USB pairs re-routed, SerDes header, 1V2_CH measured by the RP2350 (status: accepted, 2026-11-21)
Changes against v1.1 (board #1, `rp569-routed.kicad_pcb` at d93d27b), made by the user in KiCad; numbers measured on
the staged board with pcbnew (track length per net, vias per net).
- USB3 SuperSpeed (fix for D-032): USB3_SSRX P/N 33.91/33.89 mm, 1 via per leg (was 44.5/37.9 mm, 0/3 vias);
  USB3_SSTX 13.57/13.80 mm, 1 via per leg (was 15.4/10.1 mm); CH_SSTX 20.30/20.30 mm. ESD TPD2EUSB30 (U1, U10, U11,
  U12) moved to B.Cu, in line with the pairs. Target from D-032: skew <= ~1 mm, symmetric vias: met.
- USB2 pairs: USB3_D 34.27/34.27, USBC_D 23.18/23.16, RP_USB_D 15.52/15.52 mm, symmetric vias (was 5-9 mm skew).
  Negative legs renamed `*_DM` -> `*_DN` (USB3_DN, USBC_DN, RP_USB_DN); firmware unaffected.
- SerDes test path: CH569 GXM/GXP (pins 65/66, CH569DS1 chapter 16, was unconnected) routed as nets GXN/GXP, a
  coupled pair (54.31 mm each, 1 via each) to H5, a 2-pin 0.1" header (PZ254V-11-02P). No series pads or test pads
  (the todo proposal): the pair goes straight to the header, so no AC coupling on the board. Peer = a second rp569.
- 1V2_CH monitor: R52 1 kΩ from 1V2_CH to RP_ADC5 (GPIO45/ADC5, RP2350 datasheet GPIO/ADC table), no divider (1.2 V
  < 3.3 V ADC reference). RP_ADC5 is still EXT header pin 9, so that header pin now carries 1V2_CH: no solder jumper.
  With the CH569 off, 1V2_CH is unpowered: the GPIO45 input must stay an input (no pull-up, no output) so it does not
  back-feed the rail (power.md rules); 1 kΩ limits the current if it is driven by mistake.
- Copper pours on the power rails (+3V3, +3V3_SW, 3V3_CH, 3V3_CH_SW, 1V2_CH, 1V2_CH_SW) besides GND; 118 parts
  moved, 25 changed side (decoupling, the L1/L3 bucks on B.Cu); vias 424 -> 240.
Alternatives: solder jumper on ADC5 to keep the EXT pin free (not done, one pin lost); SerDes on an RJ45 (not fitted,
header is enough for the first tests). Open: 5 DRC errors (QR code too close to vias), see todo; board.py out of sync, see D-036.

## D-034 — CH569 crystal check, watchdog / software reset, user-mode trap (status: accepted, 2026-11-20)
Tests 4 and 9 of the CH569 feature list, variant 0, board #1.
Crystal: the RP2350 drives 12 MHz XOSC / 12000 = 1 kHz on GPIO21 (GPOUT0, RP2350 datasheet GPIO function table;
net HSPI_TREQ = CH569 PA9 = TMR0 capture, CH569DS1 pin table and 8.3.3), command `clkout`; the CH569 sums 1000
rising-to-rising TMR0 periods (exact to +-1 tick at 80 MHz = 0.0125 ppm), command `xtal`. Result: the CH569 clock
runs **+5.1..+5.3 ppm** relative to the RP2350 crystal (+-0.01 ppm run to run). Two crystals' errors combined, both
far inside the USB3 +-300 ppm budget: the clock is ruled out for the USB3 failure (D-032).
Watchdog: arming with the SDK `WWDG_ResetCfg(ENABLE)` after `R8_WDOG_COUNT = 0` resets the chip 1.68 s later
(8-bit counter at Fsys/524288, CH569DS1 3.2.4) and the firmware restarts (back on USB 2.3 s after arming);
`R8_RST_BOOT_STAT` then says watchdog (10). `SYS_ResetExecute()` restarts it too (flag 00). Command `lastreset`,
`wdtest`. Correction of D-028 / D-030: the "software reset leaves the chip dead" finding came from the
`__disable_irq()` before it. The firmware runs in **user mode** (startup `mret` with MPP = 00), where `csrc/csrs
mstatus` trap; bisected on the board (mask/unmask alone hangs the chip, `gintenr` CSR 0x800 works, QingKe V3 manual).
Not done: low-power sleep / wake (no current measurement on the board), a fed watchdog in the main loop (possible
now: a hang would restart the CH569 by itself). Alternatives for the crystal check: frequency counter on the host
(needs an instrument), USB SOF timing (host clock +-500 ppm, too coarse).

## D-033 — Variant 1 maximum streaming speed: 44.7 MB/s, set by USB2 bulk (status: accepted, 2026-11-19)
Requested by user ("find out what is the max streaming speed for the device in practice"). Measured on board #1,
counter pattern, every word checked on the host, 6-10 s runs (`maxbench.py`-style sweep: RP2350 rate x bus clock):

| Stage | Limit found | What lifts it |
|---|---|---|
| RP2350 core 1 (CRC-16/USB table, 1024 words/packet) | 20.8 MB/s | crc mode 9: CRC of the counter packets from precomputed per-bit contributions (CRC is affine: <= 64 XORs/packet) |
| PIO HSPI sender (2 instr/byte, 150 MHz sys) | = bus clock: 74.7 MB/s at 75 MHz | - (0 CRC errors up to 75 MHz) |
| CH569 bulk IN, single buffer + `RB_USB_INT_BUSY` | 22.7 MB/s | double-buffered EP2 with auto-NAK off while 2 packets are armed: **44.7 MB/s** |
| USB2 high-speed bulk on this host | 44.7-44.9 MB/s | USB3 (board v1.1, D-032) |
| Host reader (pyusb, sync reads) | lossless to ~35-40 MB/s with 512 kB reads; 1-3 packets/s lost at 35-40, more above | async multi-URB reader (libusb1) |

Choice: the CH569 runs variant 1 at 120 MHz (`STREAM_FREQ`), EP2 double-buffered (CH569DS1 table 12-4: TX_EN +
BUF_MOD, DATA0 from UEP2_TX_DMA, DATA1 from UEP2_RX_DMA); packets sent are counted from the data toggle, auto-NAK
(INT_BUSY) only while fewer than two are armed, TX_CTRL written only while no IN can complete (see
`docs/ch569-hardware-notes.md` USB2 and HSPI). RP2350: 12 us idle gap between packets (`GAP_US`, in ISR) so the
CH569 reads the RX toggle before the next packet starts. Practical figures: **44.7 MB/s sustained** with the RP2350
unthrottled on a 75 MHz bus (61 MB/s offered, ring overflows counted and dropped whole packets); **~40 MB/s with
occasional single-packet host gaps**; 16 MB/s clean. Alternatives: interrupt-driven HSPI R_DONE (shorter latency,
smaller gap; not needed below the USB ceiling); larger ring (11.9 KB RAMX spare = 2 slots).

## D-032 — USB3 SuperSpeed on board #1: link training fails, cause = SS pair routing (status: open, 2026-11-19)
Test plan step 3. Facts: USB 3.0 Micro-B cable on a 5 Gb/s laptop port (usb1-port1, SS peer usb2-port1), other USB3
devices work on this PC. CH569 link counters (console `usb3`, `LINK_IRQHandler`): every attempt gets receiver
detect (the host's termination on the CH569 TX pair), termination present and LINK_TXEQ (LFPS polling done, host ->
CH569 RX works at low frequency), then LINK_DISABLE; LINK_RDY never; the CH569 falls back to USB2 (480 Mb/s).
The host logs nothing on usb2-port1. Same result with LINK_CFG = 0x1C2 / 0x042 / 0x0C2 / 0x182 (TX swing, no
de-emphasis, no RX EQ; the library trains with 0x140, as HydraUSB3). Pins checked (CH569DS1 pins 4/5 SSTXA/B,
7/8 SSRXA/B; USB 3.0 Micro-B pins 6/7 SSTX, 9/10 SSRX; AC caps on TX only), 30 MHz crystal load ~11 pF vs CL 12 pF
(tens of ppm, budget +-300). Routing (`board_metrics.py`): USB3_SSRX P/N 44.5/37.9 mm (skew 6.5 mm, 0/3 vias, 4.7 %
of N off the In1 plane), USB3_SSTX 15.4/10.1 mm (skew 5.3 mm); a USB3 pair should be matched to about 1 mm (bit =
200 ps ~ 30 mm). Conclusion: the 5 Gb/s pairs convert to common mode; LFPS (low frequency) survives, the 5 Gb/s
training does not. Fix: board v1.1, SS pairs routed as coupled, length-matched pairs, symmetric vias (or none),
continuous reference plane (handoff item "USB pairs as coupled pairs", open before ordering). Cheap test meanwhile:
short cable / other host port / USB3 hub (host RX equalisation differs). Firmware is ready: the variant-0
composite and its descriptors were checked, `-DUSB3_LINK_CFG=...` stays as a PHY experiment hook.
CH569DS1 on USB3 hardware (checked 2026-11-19): chapter 17 only states the two SS pairs and that A/B may be wired
+/- or -/+ (polarity free); V33USB (pin 3) and V12USB (pin 6) need 0.1 uF each (present); V12USB 1.15-1.3 V,
V33USB 3.15-3.5 V (3V3_CH measured 3.17 V; 1V2_CH not measured on the board); the 30 MHz HSE feeds the USB PHY (no
ppm figure). No impedance, skew, via or layout guidance and no reference circuit: the routing rules come from the
USB 3.0 spec (90 ohm differential, intra-pair matching ~1 mm). Second USB3 cable (2026-11-19, after a replug to
get VBUS): identical counters (6 rx_detect, 6 txeq, 0 ready): not the cable. Remaining cheap test: other port / USB3 hub.

## D-031 — Firmware variant 1 "stream": RP2350 -> 8-bit HSPI -> CH569 -> USB bulk at 16 MB/s (status: accepted, 2026-11-19)
Requested by user (test plan step 2), major = variant (D-025): variant 1 = CH569 `firmware/ch569` `VARIANT=stream`
(`src-stream/`, `version-stream.yaml` 1.0.x) + RP2350 target `rp569_rp2350_stream` (`version-stream.yaml` 1.0.x).
RP2350: PIO `src/hspi_tx.pio` is the HSPI "up" end (HD0-7 GPIO8-15, HRCLK GPIO16 side-set, HRACT/HRVLD GPIO17/18, HTACK
GPIO19 jmp pin), clock running continuously, 2 instructions per byte (25 MHz byte clock, 25 MB/s raw); core 1 builds
4096-byte counter packets, paces them (default 16 MB/s) and computes the CRC; DMA feeds the PIO. CH569: HSPI "down"
end, 8-bit, dual RX registers re-armed per packet into a 20 x 4 KB RAMX ring (trash slot when full), USB2 high-speed
vendor device (`rp569 CH569 stream`, bulk IN 0x82, statistics on vendor request 0x60), polled. Host: `python -m rp569
stream [s] [MB/s]` (pyusb, reader in its own process, numpy check of every word).
Protocol facts found on board #1 (CH569DS1 10.2 is silent on them): HRVLD must rise while HRCLK is low, never on a
rising edge (else a stale first byte shifts the packet); header = TLL2B [1:0], TSQN [5:2], USDF [31:6], sent LSB
first; the CRC is **CRC-16/USB** (poly 0x8005 reflected, init and final XOR 0xFFFF) over header + payload, low byte
first (32-variant sweep); with it the CRC check is clean (1 bad packet right after a CH569 power-up, dropped).
Open: RX_LEN0/1 read 0/1 (payload length taken as the fixed 4096); RB_HSPI_NUM_MIS stays set on most packets whatever
RX_SC is set to (counted, unused); the host sees an occasional start-up gap (<= 8 packets) from the pyusb reader.
Result: 20 s runs at 16.00 MB/s sent, 16.05 MB/s at the host, 322 MB checked, 0 gaps in steady state.
Alternatives: third mode in firmware 0.x (rejected by the user: a variant); CDC serial (tty layer); logic-analyser data
(later, on top of this path). Sources: CH569DS1 chapter 10, CH56xSFR.h HSPI registers, HydraUSB3 BSP CH56x_hspi.c.

## D-030 — CH569 RST# and card detect behaviour (status: accepted, 2026-11-19)
Tested on board #1. RST# (pin 30 PB15, CH569DS1 config bit 4 RESET_EN): with the factory RESET_EN = 0 the RP2350's
pulse on GPIO28 does nothing (PB15 is a GPIO); with RESET_EN = 1 it resets the CH569, which reloads and runs the
firmware (so does a software reset: the "dead chip" was a trap, D-034). RESET_EN set on board #1 with a patched wch-ch56x-isp
(`firmware/tools/wch-ch56x-isp-resetpin.patch`); `ch reset` releases the card first. Card detect (pin 35 PA20,
SD_DET, 100k pull-up to 3V3_CH, Hirose DM3AT detect switch): low = card in. The CH569 debounces it (50 ms) and in
drive mode releases / re-identifies the card on removal / insertion, so a swapped card is never served with the old
card's geometry; it reports the state on the link (`\x01SDIN`/`\x01SDOUT` -> RP2350 `CH569 card: in|out`, `ch status`).
Sources: CH569DS1 pin table (30 PB15, 35 PA20), config register bit 4, §3.2; board.py nets CH569_RST_N, SD_DET.

## D-029 — CH569 drive mode: full-speed MSC data phases, mode flags (status: accepted, 2026-11-19)
Context: in drive mode (D-028) nothing else shares USB, so one MSC command may own the bus. Choice (USB2 high-speed
path, `msc_fast.c`, ported from phantomdrive): USB interrupt off and EP0 NAKed for the data phase; READ10 = one
CMD18 into an 80-sector ring with AUTOGAPSTOP, USB one sector behind; WRITE10 = 80-sector chunks received by polling,
one CMD25 each, the next chunk received while the card programs. Board #1: 5.0 MB/s write, 17.6 MB/s read (32 MB
of numbered sectors, 0 wrong), from 3.8 / 8.4 MB/s. The USB3 path keeps the per-packet loop until a SuperSpeed link
can be tested. Mode flags for host software (user request): USB product string "rp569 CH569 drive|serial", and a
link line `\x01MDRV`/`\x01MSER` that the RP2350 turns into `CH569 mode: ...` on its serial port and `ch status`.
Alternatives: different PID per mode (breaks VID/PID discovery and udev rules); CDC serial-state notification (no
serial port in drive mode). Sources: phantomdrive src/msc_read.c, msc_write.c, emmc_ops.h; CH569DS1 EMMC + USBHS
registers (RB_USB_INT_BUSY, RB_USB_ST_TOGOK, RB_EMMC_AUTOGAPSTOP).

## D-028 — CH569 drive mode / serial mode, switched in place (status: accepted, 2026-11-19)
Requested by user: the drive at full speed while it is mounted; once it is unmounted the serial ports appear, and a
serial command brings the drive back. Choice: two USB personalities on the same VID/PID/serial: drive = MSC only
(IF0), serial = link CDC (IF0/1) + console CDC (IF2/3). Drive -> serial on a host eject (SCSI START STOP UNIT LoEj=1
Start=0) or the RP2350's `ch eject` (`\x01SDREL`); serial -> drive on console `mount` or `ch mount` (`\x01SDMNT`,
answered `\x01SDON`/`\x01SDERR`). "Power off" of the card = release (flush, CMD0, clock stopped): its supply is
3V3_CH with no switch (board.py, microSD pin 4). The switch re-enumerates in place (USB off 300 ms, state cleared,
USB restarted): a software reset seemed to leave the chip dead (corrected in D-034: a user-mode trap, the reset itself works).
Alternatives: composite drive + serial (D-026, both at once, the serial traffic competes with the card); RP2350
power-cycling the CH569 per switch (slower, no logical gain without a card power switch); a card load switch on the
next board revision (possible later). Sources: CH569DS1 §3.2 (reset), SCSI SBC START STOP UNIT, USB CDC 1.10 / IAD.

## D-027 — CH569 drive: multi-block SD transfers, SD high-speed mode (status: accepted, 2026-11-19)
Context: the MSC path did one SD command per 512-byte sector (0.25 MB/s write, 1 MB/s read) and clocked the card at
48 MHz without switching it to high speed (default speed is 25 MHz max). Choice: READ10/WRITE10 move 64 sectors per
CMD18 / CMD25 through the existing 40 KB MSC buffers, USB keeps one packet per main-loop pass with the USB IRQ live
(serial ports keep working during copies); CMD6 selects high speed before the 48 MHz clock, else 24 MHz.
Result on board #1: 3.8 MB/s write, 8.4 MB/s read. Alternative: phantomdrive's pipelined loop (USB IRQ masked, SD and
USB overlapped) for more speed, at the cost of pausing the serial ports during transfers: left open (todo).
Sources: SD Physical Layer spec v6.00 §4.3.10 (CMD6) and §4.6.2 (busy), CH569DS1 EMMC registers (R32_EMMC_TRAN_MODE,
R16_EMMC_INT_FG), HydraUSB3 BSP `EMMCCardReadMulSec`/`WriteMulSec`, phantomdrive `sd.c` / `msc_read.c` / `msc_write.c`.

## D-026 — CH569 USB2 fallback = the same composite as USB3; link UART rate fixed (status: accepted, 2026-11-19)
Context: board #1 only reaches high-speed, where the vendor USB2 stack was drive-only ("WCH USB2.0 DEVICE", no
serial number), so no serial port and no python discovery (R-19). Choice: `CH56x_usb20.c` rewritten with the
SuperSpeed layout: IF0 MSC (EP 0x82/0x03), IAD IF1/IF2 link CDC (0x81, 0x84/0x04), IAD IF3/IF4 console CDC (0x85,
0x86/0x06), class EF/02/01, same product string and serial; CDC pumps shared, register set chosen by `Link_Sta`.
UART1 stays at 115200 whatever line coding the host sets (`LINK_FOLLOW_HOST_BAUD 0`): cdc_acm/ModemManager set
9600 on open and the RP2350 side is fixed (`LINK_BAUD`). Alternatives: wch-ch56x-lib USB2 stack (new dependency,
bigger change); drive-only USB2 and serial on USB3 only (no serial port with a USB2 cable or port, which is what we
have today). Sources: CH56xSFR.h USB device registers (`R8_UEPn_*`, `R32_UEPn_*_DMA`), USB CDC 1.10 / IAD ECN,
`CH56x_usb30.c` for the layout.

## D-025 — Host python library, version scheme, sync hooks (status: accepted, 2026-10-24)
Requested by user. `python/rp569` (pyserial): ports found by role from VID/PID + product string ("rp569 RP2350B" on
2e8a:0009, "rp569 CH569" on 1a86:fe2c) + USB interface number (CH569: 1 = link CDC, 3 = console CDC) + serial
number = chip unique ID; explicit ports of another role and wrong `version` identities are refused. One method per
firmware command, marked `@command(name)`. Firmware commands are one table per firmware (`COMMANDS-BEGIN/END`);
the CH569 debug port became a console (`help`, `version`, `status`). Versions: major.minor.patch in
`firmware/*/version.yaml` (compiled in with `git describe`) and `python/rp569/_version.py`; `version` prints
version, git hash, build date and chip UID (RP2350 `pico_get_unique_board_id`; CH569 8 factory bytes at flash ROM
0x77FE4, CH569DS1 §2.2.3, read as in HydraUSB3). Git pre-commit hook (`.githooks/`, `tools/install_hooks.sh`):
`tools/check_commands.py` refuses a commit whose firmware tables and library disagree; `tools/bump_versions.py`
bumps the patch of each touched component. **Major/minor are changed by the user only.**
Roles (user, 2026-11-19): **patch** = every change, bumped by the hook (Claude); **minor** = the user's
releases; **major** = the main firmware variant, the same major on the CH569 and the RP2350 of one variant
(set by the user when a new variant starts). The SD benchmark log (`firmware/ch569/sd_benchmarks.csv`)
records the full x.y.z.
Alternatives: USB vendor requests for version/UID (no human-usable CLI), libusb matching (more setup on Windows).

## D-024 — First firmware for both chips (status: accepted, 2026-10-24; not run on hardware yet)
Requested by user: `firmware/rp2350` and `firmware/ch569`, each with its build script.
- **RP2350B**: Pico SDK 2.2 (`~/.pico-sdk/sdk/2.2.0`), custom board header `firmware/rp2350/boards/rp569.h`
  (RP2350B, 16 MB flash, UART0 debug on GPIO32/33). USB CDC command line (stdio_usb, mirrored on UART0):
  `set R|G|B 0|1`, `dfu` (`reset_usb_boot`), `ch on|off|cycle|boot|reset|status|send`, `adc`, `btn`. CH569 control
  follows D-004 with the post-D-018 pins (PWR_EN GPIO29, FLG# GPIO30, RST# GPIO28, boot strap GPIO8). At normal
  power-up GPIO8 only gets the weak pull-up so the CH BOOT jumper/button still win; link lines are inputs without
  pull-up while the CH569 is off.
- **CH569W**: fork of the user's CH569_Composite (USB3 composite: CDC bridge + debug CDC + SD MSC), adapted:
  bridge on UART1 PA7/PA8 (the RP2350 link) with an echo of every received byte, debug on UART0 PB5/PB6
  (`RB_PIN_UART0` cleared, PA5 = boot), no SD ownership line, status on the RGB LED PB0–PB2, SDK `PRINT` waits on
  the selected debug UART.
Alternatives: a CDC-only CH569 stack from scratch (more work, no SD); HydraUSB3 / wch-ch56x-lib (USB2+USB3 CDC, a
later option if the USB2 fallback needs a serial port). Source: CH569DS1 pin table (pins 12/13 PA8/PA7 TXD1/RXD1,
38/39 PB5/PB6 RXD0/TXD0, PA5/PA6 RXD0_/TXD0_), CH56xSFR.h `R8_PIN_ALTERNATE`; RP2350 datasheet GPIO functions
(UART1 F2 on GPIO24/25, UART0 F2 on GPIO32/33, ADC on GPIO40–47).

## D-023 — Rounded corners, silkscreen labels (status: accepted, 2026-10-24)
Requested by user. Board corners: the 3 mm 45° chamfers of D-011 become 3 mm-radius arcs through the same tangent
points (`gen/gen_pcb.py` for new boards, `gen/round_corners.py` applied to the routed board). The arc lies outside
the chamfer line, so the board only gains area and nothing had to move; the GND zone outlines keep their chamfered
polygon (the fill stops slightly short of the edge in the corners). Silkscreen: pin labels for every header on
B.SilkS, mirrored (`gen/add_header_labels.py`); the RP2350 BOOTSEL button (SW1) is labelled `RPDFU` (USB DFU mode)
and the CH569 boot button (SW5) `BOOT` on F.SilkS, in place of their reference designators (references unchanged
for BOM/CPL). DRC unchanged: 0 unconnected, 0 errors.

## D-022 — v1.0 production files from the routed board (status: accepted, 2026-10-24)
The board to fabricate is `hardware/rp569-routed.kicad_pcb` (+ `rp569-routed.kicad_pro` with the project rules):
the KRT autoroute (D-019, D-020) finished by hand (D-021), tagged v1.0. `hardware/rp569.kicad_pcb` stays the
generated, unrouted board. `hardware/gen/gen_fab.py` runs a DRC gate (0 unconnected, 0 errors; result in
`hardware/reports/drc-routed.json`), then writes `hardware/jlcpcb/rp569-gerbers.zip` (gerbers + Excellon, JLCPCB's
KiCad settings), `rp569-bom.csv` and `rp569-cpl.csv` (CPL from the routed board, since the autorouter's decap
cleanup may move caps). Before ordering: USB pairs as coupled pairs, silkscreen cleanup, impedance check, rotation
check in JLCPCB's preview (`.claude/todo.md`).

## D-021 — Signal tracks allowed on In1.Cu for this design (status: accepted, 2026-10-24)
Context: hand-finishing the routed board (now `hardware/rp569-routed.kicad_pcb`), the last links (HSPI, inter-chip UART, CH EXT
header lines, VBUS into the TPS2121, …) could not be routed without In1. Moving those 62 segments to In2.Cu
creates 40 crossings and 12 shorts (In2 is already full there).
Choice (user): keep short signal/power tracks on In1.Cu, the GND reference plane, for this revision.
Checked: the In1 GND fill stays one piece; under the USB pairs the only reference gaps are via antipads
(1–2 mm stretches near pads), none from In1 tracks. Do not route anything else on In1 near the USB pairs.
Alternatives for a later revision: 6-layer stack, or a placement that frees In2 (see D-018–D-020).

## D-020 — Corridor between the chips kept clear: TPS2121 at the USB-C, sense dividers at their rail, pull-ups at their chip (status: accepted, 2026-10-24)
Context: of the 21 links KRT left on the D-019 board, most ran through the corridor between the RP2350 and the
CH569. The placer had put the TPS2121 (U2) and its six passives there (centroid of VBUS_C from the top and
VBUS_3 from the right edge), the CH3V3 sense divider up by the RP2350 ADC pin, and the inter-chip pull-ups
half-way along their lines.
Choice (gen_pcb.py): TPS2121 fixed at (33.5, 7.5), next to the USB-C VBUS pins; its dividers, ILIM resistor and
SS cap follow its PMUX_* pins. Sense dividers placed at the rail they measure (VBUS3 at the USB3 connector,
CH3V3 at the 3V3_CH buck inductor), so only the high-impedance sense line runs to the RP2350. A pull-up to +3V3
(RP2350 rail) sits at its RP2350 pin, one to 3V3_CH at its CH569 pin.
Rationale: frees the HSPI / control corridor; power traces stay short, the long runs are thin signal lines.

## D-019 — HSPI and Power net classes at 0.1 mm clearance (status: accepted, 2026-10-24; KRT routing under trial)
Context: KiCadRoutingTools (KRT) with QFN fanout of both chips left 13 of ~405 connections at 0.1 mm clearance
everywhere, but 32 when the 0.15 mm (HSPI, Power) and 0.13 mm (USB) class clearances were kept (Freerouting:
35). The 0.4 mm-pitch escapes do not fit at 0.15 mm.
Choice (user, 2026-10-24): Power (VBUS, 5 V, switch nodes) 0.15 → 0.1 mm, HSPI 0.15 → 0.1 mm, USB pairs keep
0.13 mm to other nets. Track widths unchanged.
Alternatives: keep every class and hand-finish ~30 links; 6-layer board.
Rationale: 0.1 mm is JLCPCB standard; nothing on the 5 V nets needs more; HSPI runs are 2–3 cm on one board,
the extra crosstalk is the accepted cost (firmware can lower drive strength / slew if needed); USB keeps margin
for its 90 Ω impedance.
Routing: `hardware/gen/route_krt.sh <workdir>` (KRT chain, documented in `docs/layout.md`); Freerouting
(`route.py`) stays as a documented option.

## D-018 — Routability: HSPI series resistors dropped, pins reassigned by chip side, buttons/LEDs at the edges (status: accepted, 2026-10-24)
Context: after D-017 the autorouter still left ~40–60 of ~420 connections; the leftovers sat in the HSPI corridor
(four 33 Ω arrays between the chips) and on the CH569 bottom/left edge. The user allowed (2026-10-24): dropping the
HSPI series resistors, reassigning the reassignable pins, moving buttons and LEDs away from the chips.
Choice:
- HSPI: RP2350 GPIO8–23 wired straight to the CH569 (2–3 cm on one board, no termination). The 4 × 4D02 33 Ω arrays
  are gone. Firmware: keep RP2350 drive strength low (4 mA) and slew limited on these pins if ringing shows up.
- RP2350 GPIO24–39 (RP2350 datasheet §1.2.3 table 3): UART1 24/25 → CH569 (F2), I2C1 26/27 link (F3),
  28 CH569_RST_N, 29 CH569_PWR_EN, 30 CH569_PWR_FAULT_N (lower right side, toward the CH569 and its power switch);
  32/33 UART0 debug (F2, top-right corner, toward RP EXT); 36/37 I2C0 breakout (F3, top side, toward RP I2C);
  LEDs on 34/35/38 (PWM9A/9B/11A); buttons on 31/39. The two UARTs and the two I2C buses stay on different instances.
- CH569 generic GPIOs (CH569DS1 table 1-2): EXT header = PA17 + bottom pins PB3, PB4, PA16, PB7, PB8, PB9, PB22,
  PB10, PB23, PB11, PB24 (header pin order = chip pin order); CH I2C (bit-bang) PB12/PB13 (bottom-right corner,
  toward the right-edge header); I2C link (bit-bang) PA14/PA15 (right side, toward the RP2350); buttons PA12/PA13;
  SD card detect PA20 (bottom-left corner, next to the socket). LEDs stay on PB0–PB2 (PWM/timer pins).
  HSPI, SD, USB, UARTs, RST# and PA5 (boot) are unchanged.
- Buttons and LEDs fixed at the board edges, each on its chip's half (gen_pcb `fixed`).
Alternatives: 6-layer board, 55×75 mm board, smaller vias, hand-finishing in pcbnew; kept for later if needed.
Rationale: removes 16 connections and 4 parts from the densest area; every reassigned line now leaves its chip on
the side facing its destination.

## D-017 — v0.3 placement and routing setup (status: accepted, 2026-10-24)
Placement from pin sides: RP2350B at (25, 19) rotated 90° (GPIO8–23 face down), CH569 at (25, 46) rotated 270°
(HSPI pins up, USB3 pins at its top-right corner next to the USB3 connector). Bottom keep-out = QFN pad box + 1.2 mm,
0.4 mm part spacing, passives turned toward their net partners.
Net classes: `Rail` 0.2/0.1 mm for +3V3, 3V3_CH, 1V2_CH, 1V1 and GND (Freerouting cannot neck a 0.3 mm track into
the 0.2 mm QFN pins); `Power` 0.3 mm only for VBUS / 5 V / switch nodes (clearance 0.1 mm since D-019). Hole-to-copper clearance 0.2 mm.
Routing (`hardware/gen/route.py`): In1 is the GND plane; Freerouting places no via for a plane net, so the script
puts a locked via beside every SMD GND pad (and 4 in each exposed pad) before export. Freerouting 2.1.0 is used
patched so that `-mp` works (`hardware/gen/patch_freerouting_mp.py`): the stock jar ignores it and its job
timeout stops mid-pass.

## D-016 — Stackup JLC04161H-7628 and JLCPCB design rules; autorouting with Freerouting (status: proposed, 2026-10-23)
Stackup: JLCPCB 4-layer 1.6 mm JLC04161H-7628 (L1–L2 prepreg 7628, 0.2104 mm, er 4.4). In1/In2 = GND planes.
USB3/USB2 90 Ω differential on F.Cu over In1: 0.24 mm / 0.13 mm gap (IPC-2141A estimate ~91 Ω). **Confirm with
JLCPCB's impedance calculator**, or order controlled impedance. Rules: track/clearance 0.15/0.1 mm default, power
0.3 mm, vias 0.3/0.5 mm (JLCPCB standard, no extra cost).
Routing: `hardware/gen/route.py` (Freerouting 2.1.0, Java 21) routes the generated board. Freerouting does not
route coupled differential pairs, so the USB pairs need a manual check / re-route in pcbnew.

## D-015 — Power OR = TI TPS2121 instead of 2 × LM66100 (status: accepted, 2026-10-23)
Context: LM66100 is not stocked by JLCPCB (D-014). User chose the TPS2121 (C485916, 28k in stock).
Choice: TPS2121RUXR in VCOMP mode (datasheet SLVSEA3F §10.5): IN1 = VBUS_C, IN2 = VBUS_3, OUT = 5V_SYS; PR1 = CP2 =
GND, so the higher input wins (IN2 on a tie); OV1/OV2 dividers 23.7k/4.99k → inputs above 1.06 × 28.69/4.99 ≈ 6.1 V
are rejected; RILM 100k (range 18–100k) ≈ 1.2 A typical, load < 0.3 A; SS 10 nF (TI example); ST tied to GND.
Symbol and footprint (RUX0012A land pattern) generated by `gen/mk_lib.py` and `gen/mk_fp.py` from the datasheet.

## D-014 — JLCPCB assembly, LCSC part numbers in board.py (status: accepted, 2026-10-23)
Requirement R-18. Choice: every part gets an LCSC number from the JLCPCB catalogue (jlcparts snapshot 2026-10-23),
preferring Basic parts and large stock. `gen_bom.py` writes JLCPCB BOM + CPL files to `hardware/jlcpcb/`.
Substitutions made for availability: RGB LED → LiteOn LTST-C19HE1WT (G/B resistors 100 Ω, D-005); 2.2 µH →
FTC303020D2R2MBCA; LM66100 ×2 → TPS2121 (D-015). Not at JLCPCB, consigned: CH569W, GSB343K33HR. Details: docs/bom.md.

## D-013 — USB3 Micro-B = Amphenol GSB343K33HR, through-hole shell legs (status: accepted, 2026-10-23)
Requirement R-16: through-hole mounting legs for a firm mechanical hold. The Connfly DS1104-01 (D-008) is all-SMD
and is the only USB3 Micro-B footprint in the KiCad 10 library.
Choice: Amphenol GSB343K33HR (10 SMD contacts at 0.65 mm, 2 shell DIP legs, L = 1.0 mm; the `1` variant has 1.4 mm
tails for thicker boards). Footprint `rp569:USB3_Micro-B_Amphenol_GSB343K33HR`, generated by `hardware/gen/mk_fp.py`
from the drawing's recommended PCB layout: pads 0.40 × 1.35 mm, slots 0.50 × 1.30 mm at 12.55 mm, slot centre line
1.45 mm from the PCB edge. The annular ring (0.25 mm) is my choice, the drawing does not give it. Shell legs on GND.
Source: datasheet/GSB343K33HR/gsb343k33hr.pdf (rev C), product spec ps-7428.pdf. Other candidate: ATTEND 209E-BE01.

## D-012 — Debug UART of the RP2350 moved onto the RP EXT header (status: proposed)
Context: 50×70 mm leaves no edge room for a separate 3-pin RP UART header. GPIO30/31 became user buttons.
Choice: RP EXT 1x10 = 3V3, DBG_TX (GPIO32), DBG_RX (GPIO33), ADC0–5, GND. CH EXT shrinks to 2x07 (PB3/PB4 → CH buttons).

## D-011 — Board 50×70 mm, two-sided, chamfered corners (status: accepted, 2026-10-23; corners rounded by D-023)
Requested by user: 50×70 mm, angled corners, parts on both sides, main chips on the same side as the
USB connectors and the microSD. Choice: 3 mm 45° chamfers; RP2350/USB-C top half, CH569/USB3/microSD bottom
half, all on F.Cu; small passives and the flash on B.Cu; USB ESD and SSTX caps forced to F.Cu.
Also added on request: CH569 boot jumper (2-pin 2.54 mm, PA5 → GND via 1k), 2 user buttons per chip,
RGB LEDs placed next to their chip.

## D-010 — KiCad files generated from a Python netlist (status: accepted)
Choice: hardware/gen/board.py is the single source; gen_sch/gen_pcb/gen_pro produce the KiCad files; build.sh runs ERC/DRC+parity.
Rule: once routing starts, gen_pcb.py must no longer be run (it would wipe the routing). Use Update PCB from Schematic. See docs/layout.md.

## D-009 — CH569 load switch = AP2171W instead of TPS2553 (status: proposed)
Context: TPS2553 is not in the KiCad standard library; AP2171W is (SOT-23-5, 1 A current limit, active-high EN, FLG# open-drain).
Choice: AP2171W. Check that 1 A covers the CH569 + SD card peak current.

## D-008 — USB3 connector = USB3 Micro-B (Connfly DS1104-01) (status: superseded by D-013)
Context: KiCad lib has no USB3 Type-B footprint. A USB-C SuperSpeed port would need an orientation mux.
Choice: USB3 Micro-B receptacle (device), SSTX AC caps 100 nF, TPD2EUSB30 ESD on all 3 pairs.
Alternative: USB3 Type-A plug like phantomdrive (stick form factor).

## D-007 — Power paths: ideal-diode OR for 5V_SYS, switched 5V_CH from USB3 VBUS (status: proposed)
Choice: VBUS_C and VBUS_3 ORed (first two LM66100 ideal diodes, now one TPS2121, D-015) → 5V_SYS (RP2350 side, no back-feed between connectors).
CH569 powered only from VBUS_3 through a current-limited load switch (AP2171W, D-009), EN = RP2350 GPIO35 (pull-down), FAULT# → GPIO39.
Optional DNP link 5V_SYS → switch input to run the CH569 without a USB3 cable.
Requested by user 2026-10-23. Details: docs/power.md.

## D-006 — CH569 power follows phantomdrive (status: proposed)
Choice: dedicated 3V3 and 1V2 TLV62569 bucks for the CH569 (external 1.2 V on V12CORE/V12USB), fed from switched 5V_CH (D-007).
Source: docs/ch569-hardware-notes.md.

## D-005 — Discrete RGB LEDs on PWM pins (status: proposed)
Choice: one discrete RGB LED per chip. RP2350 GPIO34/35/38 (PWM9A/9B/11A, D-018); CH569 PB0 (TMR1_), PB1 (PWM2), PB2 (PWM3).
Part (D-014): LiteOn LTST-C19HE1WT, common anode to the chip's 3.3 V rail, GPIO sinks; 330 Ω red, 100 Ω green/blue.
Alternatives: WS2812/SK6812 (1 pin, but 5 V supply/levels and a timing-critical protocol on the CH569).
Rationale: works at 3.3 V on both chips, PWM in hardware on both.

## D-004 — CH569 bootloader entry and reflashing driven by the RP2350 (status: accepted, checked 2026-10-23)
Context: automated CH569 flashing driven by the RP2350. RST# (PB15) is disabled by default (RESET_EN = 0), so
the CH569 only samples its boot pin PA5 at power-up. PA5 is also HSPI HD0.
Choice: the RP2350 does in firmware what the BOOT button does by hand:
1. GPIO8 (HSPI_D0) drives low. It reaches PA5 directly (the 33 Ω array was dropped by D-018). The BOOT button
   and the boot jumper pull the same node low through 1 kΩ, so the RP2350 pulls harder than the button.
2. GPIO29 (CH569_PWR_EN, GPIO35 before D-018) goes low: the AP2171W turns 5V_CH off, both CH569 bucks stop. GPIO47 (CH3V3_SENSE)
   confirms 3V3_CH has gone down.
3. GPIO29 goes high: the CH569 powers up with PA5 low and starts the USB bootloader (`4348:55E0`) on the
   USB3 connector's USB2 lines. The host flashes with `wch-ch56x-isp` within ~10 s.
4. GPIO8 is released and becomes HSPI D0 again.
Conditions: VBUS_3 present (the USB3 cable is needed for flashing anyway, or fit the DNP 0 Ω from 5V_SYS).
Driving GPIO8 low while the CH569 is unpowered is safe (no back-power through a low level).
Conflict cases: jumper fitted or button held while GPIO8 drives high → 3.2 mA through 1 kΩ + 33 Ω, harmless,
but the RP2350 wins and the CH569 boots its application. Firmware must leave GPIO8 low or Hi-Z at CH569 power-up
when the user wants the jumper to take effect. A blank RP2350 leaves GPIO8 as an input with its default pull-down,
which does not fight the jumper.
RST# stays wired to GPIO28 (GPIO34 before D-018; open-drain, 10k to 3V3_CH) for when RESET_EN is set in the CH569 config.
Alternatives: 2-wire debug from the RP2350 (TCK/TIO share pins with HTACK/HTCLK, protocol not public).
Source: CH569DS1 pin table (pin 15 PA5, pin 30 PB15) and config bits §2; project/hydrausb3/wch-ch56x-isp/README.md
(boot pin PA5, alternative PA13, 10 s timeout); phantomdrive SW1 on PA5. Netlist trace: hardware/gen/board.py.

## D-003 — Parallel bus width vs SD card pin conflict (status: accepted — option (a), 2026-10-23)
Context: CH569DS1 pin table: HSPI HD4..HD7 = PA2,PA1,PA0,PB21 (= eMMC MD7..MD4),
HD8..HD11 = PB20..PB17 (= MD3..MD0), HD13 = PB16 (= MCMD). A 4-bit SD card needs MD0..MD3 + MCMD + clock.
Consequence: 16-bit HSPI and an SD card on the eMMC controller cannot coexist. 8-bit HSPI (HD0..HD7) + 4-bit SD can.
Options: (a) 8-bit HSPI + 4-bit SD on eMMC controller (fits the 8-channel logic analyser naturally);
(b) 16-bit HSPI + SD in SPI mode on CH569 SPI0/SPI1 (slow, ~few MB/s);
(c) 16-bit HSPI, no SD card.
Decision: (a) 8-bit HSPI on HD0..HD7 + 4-bit SD card on the eMMC controller (MD0..MD3, MCMD, clock).
HD8..HD31 and MD4..MD7 are not used as such and stay free for GPIO (MD4..MD7 = HD4..HD7 are taken by HSPI).
Source: datasheet/CH569DS1.pdf, pin description table (pins 15–29, QFN68). Verify in the PDF.

## D-002 — RP2350 → CH569 data link uses CH569 HSPI in 8-bit mode (status: accepted, width changed by D-003)
Context: Need high-throughput RP2350 → CH569 → USB3 path.
Choice: RP2350 PIO emulates an HSPI transmitter (8 data HD0..HD7 + clock + handshake lines).
Alternatives: SerDes (not reachable from RP2350), SPI (too slow).
Open: exact HSPI handshake, max clock achievable with RP2350 PIO + board routing.

## D-001 — Separate crystals per chip (status: proposed)
Context: User wants a clock shared between RP2350B and CH569.
Choice: Each chip keeps its own reference crystal (CH569 30 MHz, RP2350 12 MHz). The shared
clock is the parallel-bus data clock, driven by RP2350 PIO toward CH569 HSPI.
Rationale: CH569 USB3 PLL has tight jitter requirements; a GPIO-generated clock is a risk.
