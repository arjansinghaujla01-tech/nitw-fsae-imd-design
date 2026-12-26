# Formula Student IMD Fault Latch — schematic revision

Scope: existing IMD.kicad_sch. No PCB placement, rerouting, outline or fabrication export. Display names and the shutdown-net names automatically propagated to existing PCB metadata; the existing copper geometry was not rerouted and that PCB does not implement this revision.

## Connections changed

| Reference(s) | Saved change |
|---|---|
| J20, J21, D20, C20, LED20, R21, R22 | Removed the seven approved duplicates. |
| J1, D1, C1, C21 | J1 remains raw +12 V / GND. D1 is now 1N5819: pin 1/anode to raw +12 V, pin 2/cathode to +12V_PROT. C1 retains the original 10 µF, now 50 V radial, positive to +12V_PROT and negative to GND. C21 moved to +12V_PROT/GND. No regulator. |
| J2, R2, R23, C22, D22 | Kept J2 reference, changed the existing 2-position terminal to 3-position: pin 1 raw +12 V before D1, pin 2 GND, pin 3 raw OKHS. R2 is the sole 2.2 kΩ pull-down on raw OKHS. R23 is 2.2 kΩ series to IMD_OKHS_CLEAN; C22 is 10 nF to GND there. D22 retains BZX55C11, cathode on clean OKHS, anode on GND. |
| Q1, R4, R5 | Q1 is BC547C. R4 now takes filtered OKHS, not raw, and changes from 4.7 kΩ to 47 kΩ to avoid loading the filter. Q1 emitter is at GND, collector is FAULT with the original R5 10 kΩ pull-up. |
| U1, C2, C4, D5, R14, SK1 | U1 pin 14 protected 12 V, pin 7 GND, C2 100 nF across that supply. Pins 3, 5, 8, 9, 10, 11 grounded. Pin 1 is latched OK (Q). Pins 12 and 13 have no-connect markers. Pin 2 has no functional load but still reaches existing bare test pad TP8; literal no-connect was not saved because the editor flagged the disconnected pin without an NC marker. SK1 remains the virtual socket footprint. As approved, pin 4 remains RESET1, fed by FAULT through D5 plus the existing C4/R14 power-on reset; no direct FAULT-to-pin-4 tie. C4 remains 100 nF, R14 remains 100 kΩ. |
| D2, D3, R6, J3, SW1, C3, R7–R9 | D2 cathode changed from raw to filtered OKHS. D3 cathode stays on BTN. Both anodes feed SET_NODE at U1 pin 6. R6 changes 10 kΩ → 100 kΩ. R9 changes 10 kΩ → 4.7 kΩ. Removed the old 1 kΩ series legs R7/R8 so J3 pin 1 (protected 12 V) and pin 2 (BTN) are directly in parallel with SW1. SW1 pads 1/3 are protected 12 V; pads 2/4 are BTN. C3 100 nF remains BTN to GND. |
| Q2, Q4, R10, R24, R26, LED2, R3 | Q4 buffers U1 pin 1. Q4 drain to protected 12 V, gate to Q, source to Q_BUFFERED. Q_BUFFERED drives the green LED through R3 (previously driven by raw OKHS) and Q2 base through R10 (4.7 kΩ → 2.2 kΩ). R24 1 kΩ pulls down the buffer source; R26 2.2 kΩ pulls down Q2 base. Q2 emitter GND and collector COIL_LOW. |
| K1, D4, LED3, R11, J5 | Retained coil pins 1 (protected 12 V) and 4 (COIL_LOW), with D4 cathode on pin 1 and anode on pin 4 (now DO-41 1N4007). LED3/R11 remain across the coil, indicating electrical drive, not independent feedback of contact closure. J5 terminal order changed: pin 1 SHTDN_IN → K1 NO/pin 2; pin 2 SHTDN_OUT → K1 COM/pin 5. NC/pin 3 remains unconnected. |
| Q3, Q5, Q6, R12, R13, R25, R27, LED4, J4 | Removed Q-bar from both fault loads. Q5 drain is protected 12 V, gate FAULT, source FAULT_BUFFERED. R25 1 kΩ pulls down the buffer source. FAULT_BUFFERED drives Q3 base through R13 (4.7 kΩ) and drives Q6 gate. R27 2.2 kΩ pulls down Q3 base. LED4 anode is fed from protected 12 V through R12; cathode goes to Q3 collector. Q6 switches J4.2 (LAMP-) to GND. J4.1 remains protected 12 V. The amber fault LED and lamp follow present FAULT, not the latch memory or the separate startup reset pulse. |
| LED1, R1 | Kept the blue power LED and original 3.3 kΩ resistor on protected 12 V; LED now through-hole. |

## Part and footprint list

The companion `IMD-schematic-parts.csv` contains all 48 BOM references, each with its exact saved Value and footprint ID, plus manufacturer and order identifiers. All resistors are axial ¼ W. C2–C4/C21/C22 are leaded ceramics. C1 is radial electrolytic. D2/D3/D5 and D22 are DO-35; D1/D4 are DO-41. LED1–LED4 are 5 mm through-hole (blue, green, amber, amber). The following schematic references are excluded from the purchase BOM:

| Refs | Value | Footprint | Connection |
|---|---|---|---|
| H1–H4 | M3 mounting hole | ProtoFlow.pretty:MountingHole_3.2mm_M3_Pad | Isolated, unchanged |
| TP1, TP2 | Ground test pad | ProtoFlow.pretty:TestPoint_THTPad_D1.5mm_Drill0.7mm | GND |
| TP3 | Protected 12V test pad | Same test pad footprint | +12V_PROT |
| TP4 | Raw OKHS test pad | Same test pad footprint | OKHS |
| TP5 | FAULT test pad | Same test pad footprint | FAULT |
| TP6 | Latch SET test pad | Same test pad footprint | SET_NODE |
| TP7 | Latched OK test pad | Same test pad footprint | Q |
| TP8 | Unused complementary output test pad | Same test pad footprint | U1.2 only; no functional load |
| TP9 | Reset button test pad | Same test pad footprint | BTN |
| TP10 | Relay coil low test pad | Same test pad footprint | COIL_LOW |

Power and ground symbols have no physical footprint.

## Pinouts and verification limits

- Q1–Q3 onsemi BC547CBU, TO-92, use flat-side C–B–E: pin 1 collector, pin 2 base, pin 3 emitter (onsemi BC550/D p. 1; BC547CBU catalog datasheet p. 2). Do not use a generic alternate without checking its own pinout.
- Q4/Q5 onsemi 2N7000 use 1=S, 2=G, 3=D (onsemi NDS7002A/D p. 1). Q6 STP55NF06L uses 1=G, 2=D, 3=S, tab on drain. Its ±16 V gate absolute maximum and on-resistance at 5 V are in the ST datasheet pp. 3–4.
- For the nominal 12 V supply, J4 is intended for the previously specified 100 mA steady lamp load; the actual lamp inrush, connector wiring and vehicle supply transients were not tested. The Bender high-side output is assumed active-high at this supply; its source characteristics could not be independently verified from a readable Bender datasheet.
- Reset is level-sensitive: holding the button can set the latch when OKHS becomes valid. The nominal 11 V clamp is not a guarantee of a fixed voltage under every source/current condition.
- ERC is connectivity only. Before using this in a vehicle, bench-verify relay pickup/dropout over the supply range, power-up and brownout with OKHS high and low, open OKHS, held reset, fault trip/rearm, indicator behavior, and the shutdown-loop opening time. The old PCB has not been synchronized or validated for this schematic.
