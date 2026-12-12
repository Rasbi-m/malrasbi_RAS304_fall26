# Schematics

Mohammed Al Rasbi | Team 105 | Interpretation board

## Manufactured-board schematic

The PIC18F57Q43 Curiosity Nano receives distance data over the J2 UART header and controls the speaker amplifier and vibration motor driver. The input protection and regulator supply the 5 V rail. During bench bring-up, D4 was reported installed in reverse. The verification firmware keeps the D4 output low. The assembled front photograph shows a leaded ceramic capacitor at C1. The schematic identifies its intended electrical role and value. The installed capacitor marking was not recorded in the photo.

![Manufactured-board schematic](Manufactured-Schematic.png)

[Download the manufactured-board schematic PDF](Manufactured-Schematic.pdf) · [Download the matching editable KiCad ZIP](../06-PCB-Design/Manufactured-KiCad.zip)

## Grouped schematic

This one-page layout groups the power supply, Nano controller, data and expansion connectors, audio output, vibration output, and indicators into separate sections. Matching labels connect the sections electrically.

![Grouped interpretation board schematic](Grouped-Schematic.png)

[Download the grouped schematic PDF](Grouped-Schematic.pdf) | [Download the grouped KiCad schematic project](Grouped-KiCad.zip)

## November 20 fully wired schematic

This layout accompanies the November 20 footprint revision and shows the connections between the board’s sections.

![Fully wired interpretation board schematic](Schematic.png)

[Download the fully wired schematic PDF](Schematic.pdf) | [Download the PCB and original KiCad project](../06-PCB-Design/Project.zip)
