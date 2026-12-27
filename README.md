![IMD equivalent circuit](IMD/IMD-equivalent-circuit.png)

## IMD Architecture & Documentation Gaps:

Initial development began with a comparator circuit reading the Bender isometer ir155 3203 PWM output shifting to OKHS, because it is more simple and the comparator complexity was not requried, a full breadboard test setup using a [Hackaday-referenced DPDT relay architecture](https://hackaday.io/project/183384-latching-circuit) failed to operate; this was later replaced with a simpler CD4013BE dual flip-flop architecture driving an SPDT relay. Both architectures subsequently failed during bench testing because the Bender IMD does not operate at low voltages—a factory-set behavior absent from the datasheet.

## Testing & PCB Development Bottlenecks:

Due to the lack of high-voltage test equipment, full functional verification of the selected CD4013BE fault-latch circuit remains incomplete. For the PCB circuit the cd4013be architecture was chosen since it was the most simple, though it remains incomplete as of now.
