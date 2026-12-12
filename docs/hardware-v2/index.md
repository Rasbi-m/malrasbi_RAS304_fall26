# Hardware V2.0

## Power entry and thermal design

The current [manufactured schematic](../04-Schematic/schematic.md#manufactured-board-schematic) shows J1 feeding F1 and D1 before the L7805CV produces the shared 5 V rail. That circuit was simple to assemble and verify, but the linear regulator converts the voltage difference into heat. The [power budget](../05-Power-Budget/Power-Budget.md) estimates roughly 2.28 W at a 12 V input in its conservative margin case. A second revision would use an efficient regulated supply matched to the team’s agreed source voltage. If the team provides regulated 5 V, a protected 5 V input could eliminate the need to feed the linear regulator. I would define the allowed input range and current first, then verify the rail at TP1 while the sound and vibration start together. A separate path for external power and the USB-connected Nano would make programming behavior easier to diagnose.

## Assembly and fabrication

The [PCB page](../06-PCB-Design/index.md) shows the fabricated revision and the later footprint revision. I would make a full-scale fit check with the actual connector, fuse holder, regulator, heatsink, and driver breakouts before releasing the Gerbers. The Nano orientation, J2 pin 1, and LED cathodes should be unmistakable on the board. D4’s reversed installation during bring-up shows why the assembly drawing and silkscreen both need clear polarity marks. Marking the headers by function and leaving room for a probe between modules would also reduce troubleshooting time after soldering. The fabrication archive, assembly drawing, and BOM should all carry the same release identifier so the parts order can be matched to the board being built.

## Signals and outputs

The schematic exposes UART, I²C and both differential actuator outputs at dedicated test points. I would group the pads for each measurement and place a nearby ground reference for power and logic measurements. The J2 connector would retain its key and pin numbering, with the RX-to-TX direction and common ground printed near the header. The speaker and vibration outputs would use keyed two-wire connectors rated for their loads. These changes would make the board easier to remove from the enclosure and let the audio, motor, and UART path be tested independently before any full-system demonstration. I would compare both alert outputs at the three distance thresholds and measure the 5 V rail under simultaneous load before accepting the revision.
