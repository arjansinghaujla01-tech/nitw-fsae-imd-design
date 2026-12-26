# Formula Student IMD Fault Latch: project knowledge
12V-only discrete/CMOS latch: IR155 OKHS -> Q1 fault stage -> CD4013 latch -> Q2 relay driver, Q3 lamp driver. Schematic first, layout after approval.

## Status
- Phase: Done
- Last working on: IMD-only revision saved in place; PCB fully routed and ERC/DRC pass. Physical relay and vehicle shutdown validation remain outstanding.
- Board: 105 × 80 mm · 2 layers; Preserve existing Edge.Cuts; replace obsolete copper and silkscreen.
- 12 V input and protection: decided
- Bender OKHS filter and clamp: decided (J2 is now 3-position: raw +12 V/GND/OKHS. R2 2.2k pulldown, R23 2.2k series, C22 10nF, D22 BZX55C11. R4 now 47k to avoid loading the filtered node.)
- Additional CD4013 fault latch: decided (Add the requested through-hole latch, reset and inverter without changing the existing circuitry.)
- 12 V input: decided (J1 and D1 remain; D1 now 1N5819; C1 is the original 10 µF value, through-hole radial.)
- Single CD4013 latch and reset interlock: planned (SET AND and parallel reset are implemented; retains startup reset via C4/R14/D5. U1.2 is TP8-only, no functional load.)
- Shutdown relay and fault lamp: planned (2N7000 Q4/Q5 isolate Q and FAULT. Q2 remains BC547C relay switch, Q3 drives fault LED, Q6 STP55NF06L switches lamp. J5.1 NO/SHTDN_IN, J5.2 COM/SHTDN_OUT.)
- Remote reset series protection: decided
- Bender OKHS conditioning: planned

## Parts chosen (settled; do not search again)
- Input terminal: KF128-5.08-2P-AA (C474952)
- Reverse diode: 1N4007 (C2985028)
- Power LED: XL-502UGD (C2895548)
- Bender terminal: KF128-5.08-3P-AA (C474953)
- Latch: CD4013BE (C5199)
- MOSFET: 2N7000 (C232838) - Through-hole onsemi TO-92; catalog pin table S-G-D.
- Latch socket: IC-14PNarrow (C2325)
- Pushbutton: B3F-4055 (C84931)
- Low-side switches: 2N7000 (C232838), TO-92, Q4, Q5 - Existing parts; onsemi datasheet pp. 2–3 documents 60 V drain rating and 5.3 Ω max at 4.5 V / 75 mA / 25 °C. Validate the relay and lamp on the bench, including lamp inrush.
- 470 Ω axial series resistor: MF1/4W-470Ω±1% T (C119317), R28 - Specified 470 Ω, 250 mW axial metal film.

## Decisions (settled)
- Parts: Terminals C474952 (KF128 24A), CD4013BE C5199, socket C2325, SRD-12VDC-SL-C C30431, BC847C C7420337, 1N4148W C81598, SS34 C8678, 1N4007 SMA C727081, LEDs XL-32… - All in stock at JLCPCB with CAD
- Relay pinout: coil 1&4, COM 5, NO 2, NC 3 - derived from footprint/symbol drawing; confirm against Songle page 2
- Missing input nets: Add the earlier requested input block - User chose the separate power and filtered OKHS block; existing circuitry remains untouched.
- Startup and output drive: Retain C4/R14/D5 and buffer Q and FAULT - Approved by the user; avoids loading CD4013 outputs and the FAULT 10 kΩ pull-up.
- Simplified output stages: Two low-side MOSFET switches, one for Q and one for QN; no PCB changes - Eliminates the CD4013 DC base-drive problem while preserving output polarity.
- Project scope: Edit existing IMD.kicad_sch and IMD.kicad_pcb in place; keep project name and files.
- Power-good supervisor: TI TPS3710DDCR, with nominal 9.2 V rising threshold; fifth 2N7000 inverts its output for diode-OR into asynchronous reset. - Hardware undervoltage detection does not rely on the RC gate pulse.
- Manual reset: Use CD4013 positive-edge clock, D tied high, SET held low, and asynchronous reset asserted on fault or undervoltage.
- Startup supervisor authorization: User approved adding a power-good/reset supervisor.

## Worked out
- Existing design: Existing +12V_PROT and OKHS remain unmodified; new input connectors and filter create separate 12V_SUPPLY and IMD_OKHS_CLEAN nets, with common GND.
- Driver limits: Songle coil nominal 30mA (page 1); BC547CBU 100mA absolute maximum (onsemi page 1). CD4013B output drive characterized on TI page 6; FAULT 10k pull-up can source only ~1.2mA even with output pulled to 0V. Preserve RESET logic levels with high-impedance buffering.
- PCB placement-only milestone: IMD.kicad_pcb: 62 footprints (48 BOM incl. unchanged virtual SK1, 10 TP, 4 M3), 105 × 80 mm, two layers, 2 mm corners; 0 DRC errors, 0 silk warnings, 100 open connections on 25 nets, zero tracks/vias/zones.
- Diode cathode bands on PCB: D1 and D22 band pad 2; D2, D3, D4, D5 band pad 1. Saved pad nets agree with the schematic; no pin swaps.
- Tripped buffer: Q5 G now U1.2 QN, S is LATCH_TRIPPED_BUFFERED, D remains +12V_PROT. R13/R25/Q6 unchanged.
- K1 baseline geometry: Top view, COM (173.9,135): coil pads (+2,±6), NO (+14.2,+6), NC (+14.2,−6). Coil-to-contact columns 12.2 mm, COM offset 2.0 mm outward from coils.
- BC547 purchase pinout: Q1–Q3: 1 E→GND, 2 B→unchanged base net, 3 C→original collector net. Intended NXP BC547C per user-specified E-B-C, exact NXP datasheet not verified. No onsemi or CAD-template ordering code in instance BOM.
- Drills and verification: D1 exact 1.00 mm, D2/D3/D5 exact 0.80 mm, Q1–Q5 0.80 mm with 1.32 mm hole pitch, K1 unchanged 1.30 mm. ERC 0/0; PCB 0 DRC errors and 0 silk warnings, intentionally 100 open connections, zero tracks/vias.
- Remote reset and protection: R28 470 Ω/250 mW C119317 between +12V_PROT and REMOTE_RESET_FEED (J3.1 only); J3.2 and SW1 unchanged; D1 is 1.10 mm.
- Final routing widths: 0.40 mm signals; 1.00 mm raw/protected power, coil and GND tracks; 1.50 mm shutdown contacts; 0.60 mm J4-only supply branch and LAMP-. No width shortfalls. Applicable net classes and B.Cu zone use 0.30 mm clearance; board-wide fallback remains 0.20 mm.
- Final ground and ERC/DRC: B.Cu GND zone with thermal reliefs and relay contact notch; solid at C2.2/U1.7. No B.Cu signal routing in the U1/C2 region; one 1.00 mm protected supply spur reaches R6.1 at the western edge. ERC/DRC 0 errors and 0 warnings; 294 tracks, six vias, zero open connections.
- Schematic text: Reference and value collisions cleaned up without changing connectivity. Existing graphical overlaps between some connected net labels remain.
- Direct-drive simplification check: 10 kΩ from a 12 V rail delivers at most ~1.1 mA base drive; relay branch ~30 mA plus green LED, lamp branch ~40 mA plus red LED. BC547-family saturation not established at those base currents; '40 mA' not verified. Keep current output wiring pending decision.
- Schematic-only limitation: Component-property edits auto-followed to PCB metadata and were reversed. Text-position-only changes saved without touching PCB; no placement, routing, copper or PCB pad net changes made.
- Approved MOSFET wiring, pending application: Q2 and Q3 become 2N7000 TO-92 with S=1 (GND), G=2 direct from Q and QN respectively, D=3 to COIL_LOW and LATCH_TRIPPED_LOW respectively. R26 and R27 100 kΩ gate-to-GND, remove R10/R13 as well as Q4/Q5/Q6, R24/R25, LED2/R3. Preserve Q1 BC547C, relay flyback, red LED with R12, green LED with R11, and J4.1 protected supply. Projected 40 BOM references + 10 test points + 4 mounting holes.
- MOSFET revision: Applied two onsemi 2N7000 (S/G/D pads 1/2/3), Q and QN with 100 kΩ pull-downs, and green/red LEDs. J4.2 now LATCH_TRIPPED_LOW.
- Revision C checks: 105 × 80 mm, 2 layers, ERC 0/0, DRC 0/0, 178 tracks, 4 vias, 0 opens, 40 BOM references plus 10 TP/4 holes. Board preserves J1–J5, K1, U1 and hole placement.
- Revision C routing: 0.4 mm general signals, 1.0 mm protected/raw and coil routing except 0.6 mm J4-only feed, 0.6 mm lamp return, 1.5 mm shutdown traces and shutdown net-class clearance. All assigned electrical net classes at least 0.3 mm; board-wide fallback still 0.2 mm. Bottom GND thermal zone notched around contacts; C2.2/U1.7 solid.
- Revision C release cautions: Not vehicle-validated. Bench-check Q1 physical E-B-C, OKHS/reset priority including concurrent SET/RESET, start/brownout and relay timing, transient immunity, and J4 inrush. D5 is existing axial 1N4148, not 1N4148W. Three older schematic net-label overlap findings remain; shortening title notes caused duplication with native frames, original titles retained.
- Saved baseline before conversion: Existing IMD schematic uses +12V_PROT, RC/diode direct RESET1 and asynchronous SET_NODE; current 105 × 80 mm routed board is not the requested 5-MOSFET revision. No schematic or PCB edits applied in this pass.
- Startup interlock blocker: Specified 1 µF series capacitor and 100 kΩ to GND form a 100 ms high-pass; 1 V/s ramp produces only about 100 mV at Q_powerup gate, so OKHS clamp cannot force a reset. Need a level-sensitive power-good/reset solution or an explicit supply ramp restriction.
- In-place edit gate: Successful dry application gated by 23 removals and RESET_BUTTON_NODE legacy routed-length warning. Confirm deletions explicitly; accept the temporary finding due to legacy routing, then correct/review reset routing and consider connector input conditioning.
- Final IMD-only ERC/DRC: 46 BOM references with socket as purchasing line. ERC 0/0; DRC 0/0, 0 unrouted, 259 traces, 4 vias, notched B.Cu GND pour. Project and board paths unchanged.
- Latch behavior: CD4013 rising RESET button clock with D high and SET low. Diode-OR fault and undervoltage drive asynchronous R. TPS3710 nominal 9.2 V rising threshold; 1uF/100k MOS clamp retained. Dedicated TPS3710 is only SMD.
- Shutdown and relay footprint: J6.1 COM, J6.2 NO, J6.3 NC. K1: 1/4 coil, 5 COM, 2 NO, 3 NC. Measured 12.0 mm vertical, 12.2 mm column spacing, 2.0 mm offset; independent graphical confirmation/physical fit outstanding.

## Next steps
1. Confirm purchased K1 physical fit and pin continuity.
2. Bench-validate supply ramps, held RESET/fault recovery, broken OKHS, relay timing, actual harness immunity, and lamp inrush before vehicle use.
