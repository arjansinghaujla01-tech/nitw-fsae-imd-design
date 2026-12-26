![IMD equivalent circuit](IMD/IMD-equivalent-circuit.png)

## IMD Architecture & Documentation Gaps:

Initial development began with a comparator circuit reading the Bender IMD’s PWM output.

shifting to OKHS, because it is more simple and the comparator complexity was not requried, a full breadboard test setup using a Hackaday-referenced DPDT relay architecture failed to operate; this was later replaced with a simpler CD4013BE dual flip-flop architecture driving an SPDT relay. Both architectures subsequently failed during bench testing because the Bender IMD does not operate at low voltages—a factory-set behavior absent from the datasheet.

## Testing & PCB Development Bottlenecks:

Due to the lack of high-voltage test equipment, full functional verification of the selected CD4013BE fault-latch circuit remains incomplete.

Transitioning from the breadboard prototype to a board-level design required learning PCB layout tools from scratch, leaving the ProtoFlow schematic and PCB design currently in progress, challenging since the actual circuit has not been verified
