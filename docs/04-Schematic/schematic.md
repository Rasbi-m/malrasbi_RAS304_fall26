# Schematics

Mohammed Al Rasbi | Team 105 | Interpretation board

## Manufactured-board schematic

The PIC18F57Q43 Curiosity Nano receives distance data over the J2 UART header and controls the speaker amplifier and vibration motor driver. The input protection and regulator supply the 5 V rail. During bench bring-up, D4 was reported installed in reverse. The verification firmware keeps the D4 output low.

![Manufactured-board schematic](Manufactured-Schematic.png)

[Download the manufactured-board schematic PDF](Manufactured-Schematic.pdf) · [See the fabricated PCB and design archive](../06-PCB-Design/index.md)

## Grouped schematic

This one-page layout groups the power supply, Nano controller, data and expansion connectors, audio output, vibration output, and indicators into separate sections. Matching labels connect the sections electrically.

![Grouped interpretation board schematic](Grouped-Schematic.png)

[Download the grouped schematic PDF](Grouped-Schematic.pdf) | [Download the grouped KiCad schematic project](Grouped-KiCad.zip)

## Fully wired schematic

This layout shows the original wiring between the board's sections.

![Fully wired interpretation board schematic](Schematic.png)

[Download the fully wired schematic PDF](Schematic.pdf) | [Download the PCB and original KiCad project](../06-PCB-Design/Project.zip)
