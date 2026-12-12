---
title: Mohammed Al Rasbi
---

# Interpretation Board

**Mohammed Al Rasbi · Team 105 · RAS 304**

Team 105 developed a handheld LiDAR prototype to communicate nearby obstacles through sound and vibration. My subsystem receives distance readings from the data-collection board and drives an audible warning and a vibration motor in the grip. Its local circuitry regulates power for the Curiosity Nano and both driver modules.

The final integration firmware uses three proximity bands. An object within 100 cm starts the alert. As the object moves through the 60 cm and 25 cm thresholds, the tone rises and the vibration pulses come closer together. The speaker and motor were exercised during bench bring-up. The integration firmware built in MPLAB X, and its end-to-end LiDAR behavior remains to be verified on the assembled system.

## Design documentation

- [Block diagram and team interface](01-Block-Diagram/Block-Diagram.md)
- [Final component selections and PIC configuration](02-Component-Selection/Component-Selection.md)
- [Bill of materials](03-BOM/BOM.md) and [estimated power budget](05-Power-Budget/Power-Budget.md)
- [Schematics](04-Schematic/schematic.md) and [manufactured PCB](06-PCB-Design/index.md)
- [Microcontroller code and hardware verification](microcontroller-code/index.md)
- [Hardware V2.0](hardware-v2/index.md) and [project downloads](resources/index.md)

[Team 105 project website](https://ras304-f26-105.github.io/RAS304-F26-105/)
