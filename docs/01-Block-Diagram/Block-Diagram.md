---
title: Individual Block Diagram
---

# Interpretation Board Block Diagram

The interpretation board takes LiDAR distance readings from the collection board and produces audio and tactile alerts. The LiDAR sweep motor is part of the scanning subsystem.

![Final interpretation board block diagram](Final-Block-Diagram.svg)

| Block | Contribution to the prototype |
| --- | --- |
| Input protection and 5 V regulator | F1 and D1 protect the input path, and U1 feeds a shared regulated rail to the Nano and both drivers. D3 shows that the rail is energized. |
| J2 interface | J2 pin 1 carries collection-board TX to Nano RC3/RX at 115200 baud, 8N1. Pin 8 shares ground. Pin 2 routes Nano RC2/TX and is reserved by the receive-only integration firmware. Pins 3–7 are unused. |
| Controller | The Nano validates distance readings and chooses an alert level based on the closest recent valid reading. D2 indicates an active alert. |
| Audio path | RB0 supplies the tone through the input filter and RB3 enables the PAM8302. The amplifier drives LS1 so the user can hear changes in proximity. |
| Haptic path | RB1/SCL and RB2/SDA control the DRV2605L over I²C. The driver pulses the grip motor at a faster rate for closer objects. |
| J4 and test points | The expansion header exposes spare GPIO, power, and ground. Dedicated test pads help isolate power, serial, speaker, and haptic problems during bring-up. |

[Final diagram image and editable source ZIP](Final-Block-Diagram.zip) · [Manufactured schematic](../04-Schematic/schematic.md)
