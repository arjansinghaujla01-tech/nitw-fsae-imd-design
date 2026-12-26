# IMD-only in-place revision

Updated `IMD.kicad_sch` and `IMD.kicad_pcb` in the existing IMD project. The approved removals were applied to both files. The 105 × 80 mm two-layer outline is unchanged. The board is routed, with a filled B.Cu GND pour and the original notch below the relay-contact area. ERC: 0 errors, 0 warnings. DRC: 0 errors, 0 warnings, 0 opens, 0 shorts. The board has 259 trace segments and four vias.

## Circuit and connections

- U1 is a socketed CD4013BE. The first flip-flop clocks on a rising RESET button edge; D is high and SET is grounded. Diode-OR'ed OKHS fault and undervoltage signals assert asynchronous reset. The second flip-flop inputs are grounded. Recovering from a fault does not, by itself, generate a reset-button edge.
- The TPS3710DDCR supply monitor (the only surface-mount part) trips around 9 V and releases around 9.2 V nominal on the protected rail. It backs up the specified 1 µF / 100 kΩ fast-start clamp. See TI TPS3710 datasheet pp. 3, 5 and 10. This is not a substitute for supply-transient protection or bench validation.
- J1: pin 1 raw 12 V, pin 2 GND. J7 (J_IMD): pin 1 fused raw 12 V, pin 2 GND, pin 3 OKHS. The 1 A fuse does not reverse-protect the Bender; its supply is upstream of D6 as requested.
- J3 (J_RESET_REMOTE): pin 1 protected 12 V, pin 2 button return; connect a dry, momentary normally-open contact only. J4 (J_LAMP): pin 1 protected +12 V, pin 2 switched low side. Use a 12 V LED indicator with built-in current limiting or an external series resistor; 40 mA maximum intended load, not an on-board current limiter.
- J6 (J_SHUTDOWN): pin 1 COM, pin 2 NO, pin 3 NC. **Use COM and NO** so the de-energized relay opens the shutdown circuit. The contact circuit is low voltage only; validate at its real load.

## Grouped assembly quantities

The companion `IMD-BOM.csv` identifies each reference, exact footprint and ordering code. SK1 is a purchasing line; the socket fits the U1 mounting holes, not a separate socket site.

| Qty | Part / values | Package / mounting |
|---:|---|---|
| 1 + 1 | CD4013BE and socket | DIP-14, 7.62 mm row spacing |
| 1 | TPS3710DDCR | TSOT-23-6 (approved supervisor addition) |
| 5 | onsemi 2N7000 | TO-92, straight leads |
| 3 | 1N4148 | Axial DO-35 |
| 2 | 1N4007 | Axial DO-41 |
| 1 | BZX55C11, 11 V | Axial DO-35 |
| 1 | SRD-12VDC-SL-C, 12 V coil | Songle 5-pin THT SPDT |
| 1 | 1 A fuse | Radial THT, 5.08 mm pitch |
| 3 + 2 | 2-position + 3-position screw terminals | THT, 5.08 mm pitch |
| 3 | Blue power, green OK, red fault LEDs | 5 mm THT |
| 1 | Momentary B3F-4055 reset switch | Four-pin THT |
| 1 + 3 + 1 + 1 | 100 µF/25 V electrolytic; 100 nF ceramic; 10 nF ceramic; 1 µF/50 V ceramic | Radial THT |
| 15 | 1 kΩ ×2, 2.2 kΩ ×2, 3.3 kΩ ×1, 4.7 kΩ ×1, 10 kΩ ×4, 100 kΩ ×4, 220 kΩ ×1 | ¼ W axial |

## Footprint verification and open items

- Q2–Q6 use **1 Source, 2 Gate, 3 Drain** per onsemi’s 2N7000 datasheet p. 1. The onsemi/Fairchild BS170 is **1 Drain, 2 Gate, 3 Source** and is not a drop-in.
- The preserved K1 footprint measures **12.00 mm** between coil pads and between NO/NC, **12.20 mm** between those two columns, and **2.00 mm** from the coil column outward to the centered COM pad. Verified PCB nets: 1/4 coil, 5 COM, 2 NO, 3 NC. Songle’s PCB bottom-view drawing is on p. 2, but its graphical dimensions were not available for an independent readback. Check the purchased relay against a 1:1 print and verify contacts with a meter before ordering or assembly.
- The electrical netlist is verified. Some surviving schematic labels overlap graphics or other labels, and a few additions are outside their ideal section frames. The schematic was not redrawn or regenerated.
- The 59 mm mechanical reset-switch route triggered a termination advisory based on an assumed 1 ns CMOS edge, not a DRC error. Check remote harness transient susceptibility and switch bounce with the intended cabling.
- **Not released for vehicle use.** Bench-check fast and slow starts, brownouts, a broken OKHS wire, a reset held through fault recovery, contact opening time with the flyback diode fitted, relay pull-in at minimum rail and temperature, and lamp current/inrush. Verify actual shutdown-loop load against the relay and PCB, and confirm upstream protection against 12 V harness transients.
