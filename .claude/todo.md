# TODO

## Open design questions (verify against datasheets)

- [ ] CH569 eMMC controller with an SD card: confirm SD (not only eMMC) is supported in 4-bit
      mode (init sequence, 3.3 V signalling; no UHS 1.8 V switching).
- [ ] CH569 I2C: datasheet only mentions I2C in the DVP/sensor context, no I2C peripheral found → bit-banged. Confirm.
- [ ] Logic analyser: 8 RP2350B inputs sampled by PIO → parallel bus. Pick sample rate target, input protection/level (3.3 V, series R), header.
- [x] ~~CH569 programming path~~ → D-004 proposed (power-cycle + PA5). Original options: — pick one (see specification.md):
      (a) RP2350 drives RESET# + boot strap, host flashes via USB ISP (`wchisp`);
      (b) UART ISP driven by RP2350 (only if CH569 bootloader supports UART);
      (c) RP2350 acts as 2-wire debug probe (RVSWD-like) — needs protocol research.
- [ ] HSPI framing: HSPI is a packetised protocol (header, valid/req/ack lines, CRC options).
      Confirm the exact handshake so RP2350 PIO can emulate the TX side; bus width is 8-bit (D-003); pick clock.
- [ ] Clocks: CH569 30 MHz crystal (own, for USB3 PLL), RP2350 12 MHz crystal (own).
      The shared "clock" is the HSPI data clock driven by RP2350 — not a system clock.
- [ ] CH569 power rails (3.3 V + core rail?) and USB3 connector choice (USB-C SS w/ mux vs USB-B 3.0 / USB-C single orientation).
- [ ] RP2350B GPIO budget: 8 data + clk + ~3 ctrl + UART(2) + shared I2C(2) + breakout I2C(2) + RESET/BOOT(2)
      + logic analyser inputs(8) + RGB LED (1 if WS2812-type, 3 if discrete) + USB, SWD, QSPI flash.
- [ ] RGB LED type per chip: addressable (WS2812/SK6812, 1 pin, 5 V-ish timing) vs discrete RGB (3 PWM pins). CH569 side: check free GPIO/PWM.
- [ ] CH569 breakout I2C: pick 2 free GPIOs (bit-bang), not colliding with HSPI/eMMC/UART.

## Tasks

- [ ] Enable GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/docs`) and check the site renders.

- [ ] Review and publish the Hackaday drafts (`docs/hadposts/`), add a before/after ratsnest screenshot.


- [ ] Power (D-007): confirm parts (LM66100, TPS2553, TLV62569) and stock; size the TPS2553 current limit from the CH569 current draw.
- [ ] Check that the CH569 I/Os don't clamp the shared I2C / inter-chip lines while the CH569 is unpowered (power.md rules).
- [ ] Review `docs/pinmap.md` v0.2 (D-018 reassignment) with the user, then freeze it.
- [ ] Confirm the HSPI packet format (header/CRC, Table 10-x) so the PIO TX program can be written.
- [ ] Read HydraUSB3 schematic + `HydraUSB3_V1_CH569_HSPI.ods` to answer the HSPI/eMMC pin-collision and power-rail questions above.
- [ ] Collect datasheets/reference designs into `docs/` (CH569 EVT schematic, RP2350 hardware design guide).
- [ ] Block diagram (`docs/`).
- [ ] Review schematic v0.1 (`hardware/rp569-schematic.pdf`) with the user.
- [ ] Confirm the 90 Ω width/gap (0.24/0.13 mm, D-016) with JLCPCB's impedance calculator.
- [ ] Hand-review v0.3 placement (RP2350 VREG loop, buck loops, USB3 caps/ESD, crystals). See `docs/layout.md`.
- [ ] In1 GND plane in 3 pieces at the bottom left (DRC-clean, stitched): move SD_D1 / CH_PB11 (and CH_PB8, CH_PB3) off In1 to get one plane.
- [ ] **Board v1.2 bring-up checks** (layout done 2026-11-21, D-035):
  - USB3: console `usb3` must show `ready` > 0 and `lsusb -t` 5000M (D-032).
  - 1V2_CH on GPIO45/ADC5 through R52 (1 kΩ): add the reading to the RP2350 CLI next to 3V3_CH, with the matching
    python `@command`; EXT header J4 pin 9 (ADC5) now carries 1V2_CH, do not drive it. Check 1.15-1.3 V (CH569DS1 V12USB).
  - SerDes (H5 = GXN/GXP): no-peer check first (`RB_SERD_DN_TST`, `R16_SERD_ANA_CFG1` bit 9, internal voltage on GXM),
    then two boards over a short twisted pair, then Cat6, 300 -> 600 -> 1200 Mb/s, count CRC/sequence errors
    (HydraUSB3 `wch-ch56x-bsp` `drv/CH56x_serdes.*`). Background in done.md 2026-11-20 / D-035.
  - SerDes power (~60 mA RX+TX, CH569DS1 current table): add to the AP2171W 1 A budget item below.
- [ ] D-037 readings in the RP2350 CLI (ADC4 current 2 V/A, ADC3 5V_CH x 2, ADC2 5V_SYS x 2) with the python `@command`.
- [ ] `board_metrics.py`: count arcs and use the `*_DN` net names (it reports false USB skew on v1.2).
- [ ] v1.2 board: 5 DRC errors, all the F.Silkscreen QR code (13.8, 37.1) within 1 mm of HSPI_D4-D7 / 3V3_CH vias:
  cosmetic, exported as is on 2026-12-20; move or shrink the barcode at the next board edit.
- [ ] Schematic PDF `hardware/rp569-schematic.pdf` and `docs/bom.md` table are v1.1: re-export / add H5, R52.
- [ ] HSPI lengths: 19.9–32.6 mm vs RCLK 20.6 mm; tune outliers only if the bus runs near its limit (target ~±10 mm).
- [ ] Silkscreen: ~68 labels over copper, connector/button labels (header pin labels on B.SilkS and RPDFU/BOOT done).
- [ ] Silkscreen cleanup.
- [ ] Consigned part: CH569W; GSB343K33HR now C3197750, 62 in stock on 2026-12-20 (LM66100 replaced by TPS2121, D-015).
- [ ] Check JLCPCB rotations in the placement preview; recheck stock before ordering.
- [ ] Confirm the 3.3 µH alternative against the RP2350 HW design guide (AOTA-B201610S3R3 has 119 in stock).
- [ ] Check AP2171W 1 A limit vs. CH569 + SD peak current (D-009).

## Firmware (D-024; `firmware/`, skill `firmware`)

- [ ] Hardware check of the python library (`python3 -m rp569 ports` / `versions`, `link_test.py`): port roles, CH569 UID read at 0x77FE4.
- [ ] CH569 USB3 (D-032): link training fails on board #1 (SS pair skew 6.5 / 5.3 mm, single-leg vias on SSRX_N). Board v1.2 re-routes them as coupled, matched pairs (D-035). Meanwhile try a short cable / other port / USB3 hub. Then confirm the composite (and the MSC write fix) on USB3; decide whether the USB2 fallback needs a serial port (wch-ch56x-lib).
- [ ] CH569 UID: `chip_uid.c` reads `0xF7F9BF11` at every address of 0x77FE0–0x77FFC (stale ROM data register), so the USB serial is `11BFF9F711BFF9F7` on board #1 instead of the bootloader's UID 8A-82-48-26-3B-38-0D-E1. Same sequence/registers as HydraUSB3 `FLASH_ROMA_READ`; `R8_GLOB_ROM_CFG` reads 0x00 and a safe-mode write does not stick. Try: read before `SystemInit`/clock change, compare with WCH's EVT `GetUniqueID`/ISP library. Lead (2026-11-20):
  `0xf7f9bf11` is a `.word` in our vector table (`startup_CH56x.S`), so the read returns our image; and never mask
  interrupts with `__disable_irq()` (user mode: it traps, D-034), use `gintenr`.
- [ ] Streamed WRITE10 (one CMD25 through the ring with AUTOGAPSTOP, `MSC_WRITE_STREAM`): broken, disabled. On
  2026-11-19 it corrupted the FAT32 boot sector of card MSSD0 (single-sector writes: the n = 1 mode needs TRAN_MODE
  bit 6; multi-block failed with write I/O errors). Next attempt only with raw writes to a test region far from the
  filesystem (e.g. the last 64 MB of the card), never through a mounted volume.
- [ ] Card MSSD0 (DCFC-DA1E): user to repair (`sudo fsck.vfat`, backup boot sector) or reformat.
- [ ] CH569 drive speed on USB3: port `msc_fast.c` to the SuperSpeed endpoints (1024 B packets, ERDY) once a SuperSpeed link works; USB2 is at 5.0 / 17.6 MB/s.
- [ ] Card 573B-9367: FAT dirty flag from the early unclean power cuts, and FAT writes lost at 20:07:15 (2026-11-19, reflash under a stuck write): `sudo fsck.vfat -a /dev/sdb1` once (user, needs root).
- [ ] Add the ModemManager-ignore lines to `/etc/udev/rules.d/60-rp569.rules` (`docs/toolchain.md`, needs sudo).
- [ ] Install wch-ch56x-isp permanently (built in the scratchpad 2026-11-19: `git clone --recursive https://github.com/hydrausb3/wch-ch56x-isp`, `make`, copy to `~/.local/bin`).
- [ ] Variant 1 next: logic analyser on GPIO0-7 over the stream path; USB3 bulk (stage 3); RX_LEN0/1 and RB_HSPI_NUM_MIS meaning (D-031 open points).
- [ ] Variant 1 host reader: async multi-URB (python `libusb1`, needs install: user) so 44 MB/s is lossless; sync
  pyusb reads lose 1-3 packets/s at 35-40 MB/s (D-033). Optional: HSPI R_DONE by interrupt (shorter RP2350 gap),
  2 more ring slots (11.9 KB RAMX spare).
- [ ] CH569 test 1: HSPI CH569 -> RP2350 (CH569 HSPI TX, RP2350 PIO receiver on HD0-7 + HTCLK/HTREQ/HTVLD, HTRDY).
- [ ] CH569 low-power sleep / wake on the link UART (no current measurement on board #1: function only); optional
  fed watchdog in the variant 0 main loop (a hang would restart the CH569 by itself, D-034).
- [ ] RP2350: I2C link and breakout I2C commands; PWM dimming for the LEDs (GPIO34/35/38 are PWM9A/9B/11A).
