![IMD equivalent circuit](IMD/IMD-equivalent-circuit.png)

## IMD early versions:

Initial development began with a comparator circuit reading the Bender IMD’s PWM output, shifting to OKHS, because it is more simple and the comparator complexity was not required, a full breadboard test setup using a Hackaday-referenced DPDT relay architecture failed to operate; this was later replaced with a simpler CD4013BE dual flip-flop architecture driving an SPDT relay. Both architectures subsequently failed during bench testing because the Bender IMD does not operate at low voltages—a factory-set behavior absent from the datasheet. The PCB was designed on the basis of the latter design due to its simplicity.

## Testing & PCB Development Bottlenecks:

Due to the lack of high-voltage test equipment, full functional verification of the selected CD4013BE fault-latch circuit remains incomplete, leaving the ProtoFlow schematic and PCB design currently in progress.
