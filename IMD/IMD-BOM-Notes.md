# IMD fault latch — BOM and assembly notes

- **Q1–Q3:** NXP BC547C, TO-92, quantity 3. This revision is wired for the purchase pinout specified for this project: **1 emitter / 2 base / 3 collector**. Check the exact purchased parts before fitting; the NXP package drawing was not independently verified. Do not substitute onsemi BC547CBU using the same orientation (its datasheet p. 1 specifies 1 collector / 2 base / 3 emitter). The CAD symbol template is not a distributor specification. Buy by the specified manufacturer and verified pinout, not by the template's catalog number. On the PCB the square pad is pin 1; follow the E/B/C silkscreen.
- **Q1–Q5:** PCB hole diameter 0.80 mm; the outer holes are spaced 1.32 mm from the center hole rather than 1.27 mm for copper clearance. Confirm fit with the actual leads before assembly.
- **LED4:** Latch tripped LED (amber), existing component retained.
- **J4:** IMD cockpit indicator lamp connector, existing component retained. Pin 1 protected +12 V; pin 2 lamp low-side return. Existing 100 mA silkscreen note retained; this limit was not newly validated.
- **K1:** Songle SRD-12VDC-SL-C; five 1.30 mm holes. Verify actual relay pin locations and de-energized/energized continuity before using it in the shutdown loop.
