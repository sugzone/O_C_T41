# 4U Loudest Warning port: working notes

**Git: Claude may commit and push in this repo, after asking the user first (per the global rule). Suggest commits at natural checkpoints.**

**Working rules (user, 2026-11-26)**
- **Existing designs are the source of truth.** Look first at the original O_C_T41 boards and docs (analog_rev3, control_rev3, the 2HP expanders, the 14HP panel, `README.md`), plus example projects the user supplies (e.g. modules with both Eurorack and 4U versions). When a question comes up, proactively show how the existing design already handles it. These notes can be wrong or out of date; don't treat them as more authoritative than the original design.
- **No schematic or power changes without talking them through with the user first.** Often an existing solution can be adapted. Don't search for or design solutions on your own; the user supplies the external examples.
- **Don't over-read decisions.** A decision covers the question being discussed at the time. Don't extend it into a broader rule, especially one that would break something that works in the original. When unsure, ask.
- Work one item at a time.

**Status tags used below**
- **[Original]**: how O_C_T41 already does it. This is the default.
- **[User decision]**: decided by the user, within the scope stated.
- **[Proposal]**: suggested; not decided.
- **[Superseded]**: no longer applies (kept for history).
- **[Unverified]**: a fact or reading not yet confirmed.

## Goal
Adapt O_C_T41 (Eurorack) to the 4U Loudest Warning (LW) format with a **3" NPW** front panel.
- Refs: https://github.com/PaulStoffregen/O_C_T41 · http://www.loudestwarning.co.uk/portfolio/4u-modular-specs/ · https://github.com/mixelpixx/Konnect
- Work in KiCad 10 through the Konnect MCP server.

## Status (2026-11-26)
- Konnect is connected and working (`.mcp.json` at the repo root, gitignored because it contains a local path).
- **The user is revising both panel layouts. No PCB design until they're final.** Several elements in the current drafts fall outside the 5.25" band.
- MIDI traced (see MIDI section). The TRS type is decided; the header change is pending.
- End of session 2026-11-26: open questions 2–6 resolved. Remaining: 1 (panel layout, user revising), 7 (OLED bench test, to-do), 8 (MIDI on the header bus, pending), 9 (Molex reverse protection, awaiting user examples).

## Planned changes
1. **New front panel**: one 3" NPW panel combining the elements of `14HP_PANEL`, the 2HP expanders' MIDI jacks, and the USB-C host port.
2. **Modified analog board**: banana jacks (Hypjolin-style; see Parts), separate trigger jacks, the bigger screen, plus **the MIDI TRS jacks and the `2HP_EXP_USB_C` USB-C host circuit moved onto it** [User decision, 2026-11-26]. The board width follows the panel.
3. **Control board**: the power connector changes to LW's 4-pin Molex. **[User decision]** Whether to widen it will be decided after the analog board is designed.
- Project files: the user isn't worried about keeping rev3 copies (git history plus upstream O_C_T41 cover that). **[User decision]** One copy of the analog board per panel layout: finish the schematic once, then duplicate.

## Design decisions [User decision unless tagged]
- **Panel drafts**: `sample layouts/orn8 screen high.pdf` and `orn8 screen low.pdf` (also in `~/Documents/affinity photo/orn8/`). Name "ORN8", footer "CYBERCRIMINAL". Same elements; only the vertical order differs. Which one is undecided, and both are being revised.
- **Jacks**: banana jacks for all signal I/O (CV in/out, triggers, audio in/out) instead of 3.5 mm. MIDI in/out stays on 3.5 mm TRS jacks, in on the left and out on the right.
- **Arrangement** (as drawn): inputs on the left (1–8, in L/R), trigger inputs 1–4 in a middle column (labels to the left), outputs on the right (A–H, out L/R).
- **Controls**: two encoders, buttons A/X/B/Y, plus a "Z" button (smiley label). Keep the original encoder and button parts (PEC11R, TL1105SP + 1R cap) (confirmed 2026-11-26).
- **Screen**: EastRising ER-OLEDM024-3G (2.4", SSD1309).
- **USB**: one front-panel USB-C port for **host**. It replaces the original USB-A/USB-C host expanders. See the USB section for power.
- **Graphics only (not parts)**: text and jack labels, the MIDI icon, the decorative outline around the USB port and MIDI jacks, and two horizontal lines 11.7 mm in from the top and bottom edges.
- **Parts sourcing**: link as many SMD parts as possible through the JLCPCB KiCad plugin; separate BOM for the rest.
- **Assembly**: JLCPCB places **surface-mount parts only**. The user hand-solders all through-hole parts (USB-C, banana leads, encoders, buttons, headers, etc.), so JLCPCB stock matters only for SMD parts.
- **Front panel (prototype)**: a black, silkscreened JLCPCB PCB with no copper, **1.6 mm** thick (±10%).
- **Panel-to-board gap: 9.0 mm** (approved 2026-11-26). Same as the original. See Stack-up.
- **Encoder panel hole: 7.0 mm** (approved; the user's 6 mm pot asset). No washer on the encoders.

## Loudest Warning format
From the user's `~/Documents/GitHub/lw-panel-design-templates` (README and templates) and the user:
- Panel height 175 mm. **3" NPW actual (Doepfer-tolerance) width: 75.5 mm.**
- Mounting holes: 3.2 mm, 3 mm from the top and bottom edges, spaced NMW − 1" (50.8 mm for 3").
- PCB band: 5.25" (133.35 mm), 20.825 mm (7/8" − 1.4 mm) in from each edge. It accounts for the rails: **everything behind the panel, including the whole 72 × 43 mm screen module, must sit inside this band.**
- **Power: ±12 V only; no +5 V rail.** Connection is a **4-pin Molex**, usually +12 V / GND / GND / −12 V (user). The Random*Source 4U PSD info agrees (MTA-156: pin 1 +12, pins 2–3 0 V, pin 4 −12, with order depending on header orientation).
- **Panel hole sizes:** use the user's `lw-panel-design-templates/panel mount assets/panel mount assets.pdf` (and `.af`). If a part differs a lot, ask the user first.
  - Banana jack: 8.33 mm double-D. **Exception: banana jacks use manufacturer models** (see Parts).
  - Mini jack (3.5 mm): 6 mm. Used for the WQP419GR MIDI TRS.
  - E-Switch button cap: 6 mm. Used for the TL1105SP + 1R cap.
  - 6 mm pot: 7 mm. Used for the PEC11R encoders (same M7 bushing).
  - Mounting holes: 3.2 mm round or pill.
  - Also listed: 1/4" jack 11 mm, mini toggle 6 mm, sub-mini toggle 5 mm, 3 mm LED 3.2 mm, 5 mm LED 5.2 mm, 3 mm LED with cover 4 mm, 5 mm LED with cover 6.4 mm.
  - **No asset for** the USB-C cutout or the screen window (uncommon parts). Size them from the original 14HP panel's USB-C slot (oval 9.15 × 3.35 mm) and the screen datasheet; check with the user.
- Original 14HP panel holes, for reference: encoders 7.5 mm, jacks 6.1 mm, buttons 5.15 mm, USB-C slot oval 9.15 × 3.35 mm.

## Power
- **[Original]** control_rev3 never used a Eurorack +5 V. Its 10-pin IDC (J32) carries ±12 only, and the board derives everything from ±12:
  - `+4V`: U13 LMR54406F buck from +12VA. The README calls it ≈4.25 V and says it's limited to 600 mA; the Teensy typically uses ≈110 mA, plus the SD card. It powers the Teensy, which makes its own 3.3 V.
  - `+5VA`: U14 LP2985 LDO, for the analog parts.
  - Teensy 3.3 V output: powers the OLED and the logic.
  - Teensy host-port VBUS (≈4.1 V): powers USB host devices (see USB).
- **Change for LW:** the connector goes from a 10-pin IDC to a 4-pin Molex. The reverse-protection (diode bridge) needs re-checking for the new connector.
- **User rule:** no power-circuit changes without talking them through first, using example projects the user supplies (e.g. modules with Eurorack and 4U versions).
- Teensy 4.1 draw (PJRC): ≈100 mA at 600 MHz, less at 528 MHz. Phazerville's clock hasn't been checked.
- **User concern:** case power supplies are expensive (a full 17 NPW Serge panel can draw ≈400 mA). Rough +12 V equivalents, assuming ≈88% converter efficiency [Unverified]: Teensy ≈40 mA; new OLED ≈25 mA typical / ≈85 mA worst; a USB device drawing 500 mA at 5 V ≈240 mA.

## Parts
Datasheets are in `datasheets/`.

**Screen: EastRising ER-OLEDM024-3G** (`ER-OLEDM024-3_Datasheet.pdf`)
- SSD1309, 128×64, green on black. Interfaces: 4-wire SPI, I2C, 6800/8080 parallel.
- Outline 72.00 × 43.00 mm; mounting holes 68.00 × 39.00 mm; bezel 62.10 × 38.80 mm; visual area 57.00 × 29.50 mm; active area 55.01 × 27.49 mm; PCB 1.20 mm.
- 16-pin 2.54 mm header: 1 VCC, 2 GND, 3–11 DB7–DB0 (SPI: D0 = SCLK, D1 = SDIN), 12 E/RD, 13 R/W, 14 DC, 15 RES, 16 CS.
- Supply 3.0–3.6 V (logic typ 3.3). Max 680 mW with all pixels on; sleep current 1 mA.
- **Not stated in the datasheet:** how SPI mode is selected.
- Datasheet errors: the ordering table says "20x4 Character OLED"; operating temp is −40–70 °C in the datasheet vs −40–85 °C on the website.
- **Firmware:** Phazerville main has only `SH1106_128x64_driver.cpp`. SSD1309 support was added in PSv1.8.3 (commit 893662f0, for the ER-OLEDM-024-2) and reverted in PSv1.9 for framerate/CPU; it lives on branch `large-OLED-patch`. It may need column-offset and orientation tweaks for the -3. The user isn't concerned.

**Banana jacks: Cinch (Johnson) 108-0904-001, green** (`pi-CCS-JOHN-108-0904-001.pdf`)
- Insulated, solder lug, panel-mounted. Panel hole: double-D, Ø8.33 mm round sides, 6.35 mm across the flats; panel up to 8.80 mm.
- Head Ø11.13 mm (sets minimum spacing). Overall 19.05 mm; thread 5/16-32 UNEF, 11.91 mm. Lug hole Ø2.39 mm; up to 16 AWG.
- 15 A, 7000 Vrms, 2.4 pF contact-to-panel.
- **Wiring: the user prefers the Hypjolin approach** (github.com/triglav-modular/Hypjolin, `hypjolin-panel.kicad_pcb`). The board has a circular cutout for each jack to pass through and a plated pad where the lead is soldered. Its footprint `Connector_B:Banana_Jack_1Pin` has a 7 mm NPTH hole and one pad (1.1 mm drill) ≈4.94 mm off-centre. The user built a Hypjolin with Cinch jacks and the hole size was fine.
- **Hole sizes (panel and PCB): use manufacturer models** (first the JLCPCB library via the KiCad plugin, then Mouser or Digikey), not hand sizing. The user's 8.33 mm panel asset agrees with the Cinch drawing.

**MIDI TRS: QingPu WQP-WQP419GR** [User decision] (`w-qp-419gr_drawings_(1).pdf`). Tayda sells it "without nut"; the nut is sourced separately.
- [Original] The expander's J7 (value "MIDI_JACK") uses footprint `Jack_3.5mm_QingPu_WQP-PJ398SM_Vertical_CircularHoles` with T/R/S pads, so it's a 3-pin TRS. (Earlier notes said PJ366ST; that wasn't confirmed from the files.)
- Specs are in Stack-up. The pin mapping is [Unverified].

**Encoders SW6–SW7: Bourns PEC11R-4220K-S0024** [Original] (`bom.txt:67`; `pec11r.pdf`)
- Code: 4 = PC pins rear facing; 2 = 24 detents; 20 = 20 mm shaft; K = knurled; S = push switch; 0024 = 24 PPR.
- 12 mm body, M7 × 0.75 bushing (washer and nut supplied); 10 mA @ 5 VDC; bounce 2 ms max; 30k cycles.
- **Footprint check (2026-11-26):** the schematic's `RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm…` footprint matches the PEC11R. A–C–B at 2.5 mm pitch with 1.0 mm holes, 7.5 mm from the shaft centre; switch pins 5.0 mm apart, 7.0 mm from the centre. The only difference: 2.6 mm round lug holes 11.2 mm apart vs Bourns' 1.8 × 2.6 mm slots ≈11.4 mm apart. The original builds used the PEC11R on this footprint. "s1s2-swap" doesn't matter (SPST switch).

**Buttons SW1–SW5: E-Switch TL1105SPF100Q + 1RLGR cap** [Original] (`bom.txt:66`; `tl1105.pdf`)
- 6 × 6 mm tact; 50 mA @ 12 VDC; 100k cycles. SP = cap-compatible square actuator (2.8 mm); F100 = 100 ± 50 gf; Q = silver.
- 1R cap: round, Ø5 × 9 mm (E-Switch cap catalog). Footprint `SW_PUSH_6mm`.

**USB-C receptacle: Shouhan TYPC-14PLC-H10.0** [Original] (`USB-C_connector_datasheet.pdf`; the original used it on a SparkFun-style vertical footprint)
- Fully through-hole vertical: 14 contact pins plus 4 shell tabs. DIM.H = 10.0 ± 0.25 mm.
- USB 2.0 pinout: A1/A12/B1/B12 GND, A4/A9/B4/B9 VBUS, A5 CC1, B5 CC2, A6/B6 D+, A7/B7 D−. Rated 5 A / 20 V; 10,000 cycles.

**Other original parts:** mono jacks PJ-301M (WQP518MA; not used in the new design); original OLED "1.3 inch" generic SH1106 module (`bom.txt:28`, no part number).

**[Superseded] Adafruit 5993 (USB-C breakout) / 5999 (CH334F hub):** considered before deciding to adapt the original `2HP_EXP_USB_C` circuit. The 5993 has 5.1k CC pull-downs (device), so it would need rework for host use.

## Stack-up
Heights are above the analog board. **Gap 9.0 mm** [User decision, matches the original], set by the TRS jack bodies (the original's PJ398SM bodies are also 9 mm). With the 1.6 mm panel, the panel front is at 10.6 mm. As in the original, the panel-nutted jacks (here the MIDI TRS) help hold the board.
- **Encoder:** body 6.5 mm (board to mounting surface; read at 400 dpi from `pec11r.pdf` p.2); pins 3.7 mm. Bushing LB = 7 mm, so the tip is at 13.5 mm. Panel front 10.6 + 2.0 mm nut = 12.6 mm, leaving ≈0.9 mm of thread (no washer). The body sits 2.5 mm short of the panel, as in the original. Knurled shaft extends 13 mm beyond the bushing.
- **Button:** body 3.6 mm, actuator top 7.5 mm. The 1R cap (9 mm) puts the top at ≈12.6 mm if fully seated, ≈2 mm proud of the panel [Unverified: how far the cap seats onto the stem].
- **Screen** (datasheet p.6 side view, my reading [Unverified]): glass plus PCB 4.0 mm max; header plastic ≈2.5 mm; pins reach 8.5 mm from the module PCB. With the glass against the panel back, the module's back is at ≈5.0 mm, so **it can solder directly to the board through its header, as the original does.** Original README "Rev 3 issues": the display pads should sit ≈1 mm higher (towards the top edge), because builders had to bend the pins. Don't repeat this.
- **Banana:** ≈12.7 mm extends behind the 1.6 mm panel. It passes through the analog board and protrudes ≈2.1 mm behind it. Nut thickness isn't given; it fit in the user's Hypjolin build.
- **USB-C:** 10.0 mm, so its top is ≈0.6 mm below the panel front, inside the cutout (as in the original).
- **MIDI TRS (WQP419GR):** body 9 mm; bushing 5.5 mm (4.5 mm threaded), Ø6. Footprint and dimensions are the same as the Thonkiconn PJ301M-12. 3 pins, no switch contacts; from the symbol, 1 is the sleeve, 2 the ring, 3 the tip [Unverified]. Pads: 1 = 0.6 × 1.3, 2 = 0.6 × 1.5, 3 = 0.5 × 1.5 slots. Thread past the panel: 3.9 mm.

## USB
**[Original] How O_C_T41 does USB host**
- Teensy 4.1's micro-USB is device-only (Phazerville uses it for device MIDI). Host goes through the Teensy 4.1's separate 5-pin host header, driven by USBHost_t36. Phazerville (`src/Main.cpp:52–54`) supports one hub and two host MIDI devices.
- `2HP_EXP_USB_C`:
  - J1 USB-C (USB 2.0; both sides of D+/D− tied together).
  - J2 5-pin header to the Teensy host port: 1 VBUS, 2 D−, 3 D+, 4 GND, 5 SHLD.
  - CC pins: 5.1k to GND (device) **or** 45.3k to VBUS (host); "ONLY POPULATE DEVICE OR HOST, NOT BOTH". The hardware readme says 45.3k suits the stock ≈4.2 V VBUS and 56k suits 5 V.
- **VBUS (README "Teensy Voltage and USB Host"):**
  - The Teensy host port supplies ≈4.1 V to USB devices. That's below USB 2.0's 4.4 V minimum, but most low-power devices work.
  - It comes from the +4V buck (600 mA limit, shared with the Teensy and SD card).
  - For full 5 V, the README recommends a powered hub (CH334 MTT suggested), or modding the supply to 5 V (more power use).
- Mechanics: the expander has no mounting holes; its jacks' panel nuts hold it, and the USB-C height matches the jack height. The original panel's USB slot is plated; JLCPCB cuts it properly, OSH Park didn't.

**[User decision] Adapt the original `2HP_EXP_USB_C` circuit onto the new analog board.** USB-C hand-soldered.

**Power: [User decision, 2026-11-26] keep the original arrangement** (Teensy host-port VBUS ≈4.1 V, 45.3k host CC resistors). The Teensy 4.1 switches host-port VBUS through a TPD3S014 current-limit switch (PJRC forum and protosupplies; the exact threshold on the Teensy isn't published; the TI part is a 500 mA-class device) [Unverified on the board].

Background (from before the decision):
- The user doesn't want to provide enough bus power to run controllers. The plan is to document that users should power their controllers independently (e.g. a powered controller or hub). The user may change their mind. The alternative they weighed was a full 500 mA supply.
- This does **not** mean "no VBUS at all". VBUS must stay present for detection: self-powered devices and USB-C attach detection rely on it, and the CC pull-ups need a source. The user approved VBUS for signalling.
- **The original already supplies VBUS** (≈4.1 V via the Teensy host port), which also powers small devices like the Korgs. Whether to keep the original arrangement as is, or limit it, is to be discussed with the user.
- If the original arrangement is kept, the host CC resistors stay at 45.3k.

**Reference findings (2026-11-26)**
- USB 2.0 (as quoted in TI USB power-switch datasheets TPS2551/TPS2062A/TPS2553-Q1): low-power devices draw ≤ 100 mA; high-power devices draw ≤ 100 mA at power-up, then up to 500 mA after enumeration; every device must enumerate on 100 mA.
- USB-C: the lowest level a host can advertise is "Default USB power" (56k Rp = 500 mA for USB 2.0); 100 mA can't be advertised.
- A charging or battery device facing a current limit sits at that limit. It can't exceed it, but VBUS sags or the port cycles, and the limiter runs hot.
- As I understand USB 2.0 [Unverified, not re-checked]: a device shouldn't connect its data pull-up without VBUS present; many self-powered devices and hubs follow this.
- Controller draw (user's list):
  - Korg nanoKEY2 < 100 mA; Korg nanoKONTROL2 < 100 mA (korg.com).
  - Arturia KeyStep mk2: no figure; the manual says the supply must give "at least 5V and 100mA" and to lower LED intensity near that limit.
  - No published draw: Arturia KeyStep (original; bus-powered, 9 V / 500 mA adapter rating), OXI One MK2 (2200 mAh battery; the original One has a "Device Self Powered" mode, MK2 unverified), Light Reft Monolit (bus-powered per retailers). Measuring is the only way to know.
- Not yet researched: what host-capable instruments (e.g. Novation Peak) supply; whether the USB MIDI/Audio class specs say anything about bus power.

## OLED power
- **[Original]** The OLED runs from the Teensy's 3.3 V output (connector J28 on control_rev3). PJRC: "The recommended maximum for external 3.3V usage is 250mA."
- **Open question:** does the bigger screen fit in that budget? This is a capacity question only. **[Proposal, undecided]** A separate 3.3 V regulator (e.g. an LDO from +4V) only if a measurement shows the Teensy's 3.3 V isn't enough.
- Other loads on `+3V3` (datasheet figures): PCM1808 ≈6–8 mA; MCP33131D 0.29 mA; R119 MIDI-in pull-up 7.0 mA while low; R120/R122/R123 pull-ups 0.7 mA each; others negligible. **≈18 mA worst case.** Plus QWIIC (J38, F1 100 mA fuse) if used. The SD card is on the same Teensy 3.3 V regulator (U4 TLV75733P); its current isn't verified.
- New screen estimates [Unverified; nothing measured; assumes 85% boost efficiency]: all-on worst ≈227 mA; 30% lit ≈80–100 mA; typical UI ≈60–80 mA (weakest number).
  - Basis: the ER-OLED024-2 series datasheet p.11 (same panel): ICC at 13 V is 18.5/23.1 mA (30%), 27.1/33.9 (50%), 42.3/52.9 (100%) typ/max, at contrast 0xDF. Phazerville uses 0xCF (≈93% of that).
  - The user is skeptical of the ≈5× ratio vs a 1.3" screen; a measurement will settle it.
- Old 1.3" screen estimate: ≈44 mA all-on, ≈10 mA typical [Unverified; assumes a charge-pump doubler]. The LWOC 1.3" UG-2864HSWEG01 datasheet gives 17.3–28.9 mA at 50–100% lit.
- **Bench test plan (to do):**
  - Wiring: Teensy (3.3 V logic). Module VCC from a separate 3.3 V supply with a meter in series. Grounds tied. Never 5 V on VCC. Power the module before or with the Teensy. Check the module for SPI-mode jumpers. O_C_T41 pins: MOSI 26, SCK 27, RST 38, DC 39, CS 40.
  - Step 1: a pattern sketch with Phazerville's settings (contrast 0xCF, pre-charge 0xF1, VCOMH 0x40). Patterns: sleep; on, all off; 10/20/30/50/100% lit; checkerboard. U8g2's SSD1309 support is [Unverified].
  - Step 2: Phazerville `large-OLED-patch` on typical screens (optionally Phazerville-Screen-Capture for lit fractions). Unchecked: whether the patch sends `0x8D, 0x14`, and whether a bare Teensy boots without the DAC/ADC/HW_ID.
  - Also measure the original 1.3" OLED in a built O_C_T41 if available.

## Triggers
- **[Original] documented mod (README "External Trigger"):** "Cut JP1-JP4 apart to disconnect the triggers from CV1-CV4. Then wire external trigger jacks to J24 and J25. 100K resistors are also recommended between each trigger input and GND, to prevent false triggering when the cable is 'floating'." The 2HP expanders' trigger jacks use exactly this (R3/R4 100k tip-to-GND).
- **[User decision]** Separate trigger jacks (24 jacks total) with 100k pull-downs, i.e. the original's mod. Keep the LM339 trigger circuit (U1, R27–R30 100k in, R31–R34 1M feedback, `/THRES` ≈1.50 V from the R125/R124 divider on control_rev3).
- **[User decision, 2026-11-26] No separate testing of the 100k.** It's the original author's documented mod; the user isn't concerned about very-high-impedance sources.
  - **Future troubleshooting:** this was untested. If a prototype has trigger problems (missed triggers from a weak or high-impedance source, false triggers, or latching), suspect the 100k pull-downs first.
- 4U trigger levels: Serge (Paperface 50 guide) CV is "0 to (typically) +5V", triggers in the same range, some higher; ±12 V max. CGS/Elby ~5 V (secondary sources). Target: 0–5 V, tolerant of ±12 V.
- Other designs (reference only): LWOC (transistor input, no CV pull-down); CLee Orgone Accumulator (changed 100k to 51k to stop latching, different circuit); DrJ3RK PulseLatch/Divider (100k to GND); North Coast Synthesis (switched banana sockets are rare; pull-downs or ≈1M normalling are the alternatives).

## MIDI
**[Original] Circuit (control_rev3), ending at J33** (1×04 "MIDI" header, on B.Cu, facing away from the analog board):

| J33 pin | Path | Role |
|---|---|---|
| 1 | R141 + R142 + R143 (3 × 75 Ω) → H11L1 (U27) LED anode | IN source (DIN 4) |
| 2 | U27 LED cathode; D5 1N4148W across the LED | IN sink (DIN 5) |
| 3 | +4V → R116 100 Ω → D4 5.1 V zener → R139 75 Ω | OUT source (DIN 4) |
| 4 | Teensy 35 → U23 74LV1T125 (+4V) → R117 100 Ω → D3 zener → R140 75 Ω | OUT sink (DIN 5) |

- U27 output → Teensy 34 (`/MIDI_IN`), with an R119 470 Ω pull-up to 3.3 V. U27 runs on +4V.
- README: for the 5 V supply mod, change R139/R140 to 120 Ω. OUT drive depends on the +4V rail.
- DIN pin roles come from README `pictures/midi_din5_wiring.png`. The repo never states a TRS type.
- **Connection:** builders hand-wire J33 to the expander's J8. The inter-board headers don't carry MIDI.
- **Expander (2HP_EXP_USB_C):** J8 pin 1 goes to the tip, pin 2 to the ring. The sleeve goes through JP1 (solder jumper, open by default) to GND. The readme says to bridge it on the MIDI Out jack only. Each expander has one MIDI jack, so there's one expander for IN and one for OUT.

**[User decision, 2026-11-26] TRS Type A** (MIDI Association RP-054): tip = DIN 5 (sink), ring = DIN 4 (source), sleeve = DIN 2 (shield). Type B (Arturia, Novation, 1010music) swaps tip and ring.
- Mapping: J33.1 → IN ring, J33.2 → IN tip, J33.3 → OUT ring, J33.4 → OUT tip. Sleeve: grounded on OUT only (as JP1), floating on IN.

**[Pending, user] Carry MIDI over the inter-board header bus by enlarging an existing header** (e.g. 2×07 → 2×09). The user will assess this together with other possible header-bus changes before deciding.
- Existing spare: only pin 7 of J28 ↔ J23. J29 pins 1 and 3 aren't spare (they go through R103/R104).
- MIDI needs 4 conductors. Keep the IN pair isolated from GND (opto LED floats).
- The alternatives were a new dedicated 4-pin header pair, or the original's hand wiring.

## Jack switching findings (analog_rev3, traced from the .kicad_pcb)
PJ398SM jacks have a switch pin (TN) normalled to the tip; banana jacks don't.
- **Outputs** (J9–J16 DAC A–H, J18/J20 audio out): TN not connected, so no effect.
- **CV inputs** (J1–J8): TN to GND; tip → 100k → MCP6002 inverting input (virtual ground). Floating vs grounded behaves the same apart from slightly more noise pickup.
- **Audio in** (J17/J19): TN to GND; tip → 1 µF → 100k → MCP6022 inverting input. No functional change.
- **Triggers**: J1–J4 tips also feed triggers 1–4 via bridged JP1–JP4 → J24/J25 → 100k → LM339 + inputs (1M hysteresis; `/THRES` ≈1.50 V via control J30.5 → analog J26.5; header pairing matched by power-pin pattern, physical positions not checked). A floating trigger input latches in its last state, e.g. stuck on after a cable is pulled mid-gate. The original's 100k pull-down mod fixes this.

## Current boards (Edge.Cuts outlines, KiCad file version 20241229)
| Board | Path | Outline | Footprints |
|---|---|---|---|
| analog_rev3 | hardware/analog_rev3/ | 50.80 × 107.95 mm | 202 |
| control_rev3 | hardware/control_rev3/ | 48.26 × 105.41 mm | 127 |
| 14HP_PANEL | hardware/14HP_panel_and_expanders/14HP_PANEL/ | 71.12 × 128.50 mm | 43 |
| 2HP_EXP_USB_A | hardware/14HP_panel_and_expanders/2HP_EXP_USB_A/ | 10.16 × 99.22 mm | 11 |
| 2HP_EXP_USB_C | hardware/14HP_panel_and_expanders/2HP_EXP_USB_C/ (files named `2HP_EXT_USB_C.*`) | 10.16 × 99.22 mm | 15 |

## Open questions for the user
1. Which panel layout, high or low? (Being revised.)
7. OLED bench test (to-do): settle the 3.3 V budget; SPI-mode selection on the module.
8. MIDI over the header bus: enlarge an existing inter-board header (pending; assess with other header-bus changes, not yet). See MIDI.
- Resolved 2026-11-26: 2 (keep original encoders and buttons), 3 (keep original VBUS), 4 (decide on widening after the analog board design), 5 (one copy per layout), 6 (no separate trigger pull-down testing).
9. 4-pin Molex: re-check reverse protection for the new connector, with user-supplied example projects.
