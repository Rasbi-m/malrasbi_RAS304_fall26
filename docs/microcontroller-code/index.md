# Microcontroller Code

Mohammed Al Rasbi | Team 105 | Interpretation board

## Hardware verification firmware

The PIC18F57Q43 Curiosity Nano runs an independent bench test for the speaker and vibration motor. Pressing the Nano’s SW0 button plays a short siren through the PAM8302 amplifier and starts a timed effect through the DRV2605L. D2 indicates activity, and three quick flashes after a test indicate that the motor driver did not acknowledge an I²C command.

[Download the MPLAB X bench-verification project ZIP](Team105_ButtonSiren.X.zip)

Extract the ZIP and open `Team105_ButtonSiren.X` in MPLAB X. The archive includes the XC8 source, project configuration, and production HEX.

## Verification points

| Check | What to show |
| --- | --- |
| Power | Measure the J1 input, then the regulated rail from TP1 (+5 V) to TP2 (GND). Confirm the regulated rail reaches the Nano VTG and both driver VIN pins. |
| Programming | Use MPLAB X over USB and confirm that the programmer reports completion. |
| J2 team header | With power off, check continuity from J2 pin 8 to TP2. J2 pin 1 is Nano RX (RC3). J2 pin 2 is Nano TX (RC2). The verification firmware exercises the onboard outputs. Use a UART source to demonstrate reception separately. |
| Audio | With the button test active, observe the filtered input at U3 A+ relative to GND and the amplifier’s differential output across TP7 and TP8. Keep the scope ground at TP2 or use a differential probe across the output. Confirm the speaker sounds. |
| Haptics | Press SW0 and feel the motor pulse. Its driver is commanded over I²C using RB1 (SCL) and RB2 (SDA). |

The assembled board’s power LED and approximately 5 V rail were reported during bring-up. The button-test firmware was programmed successfully. Oscilloscope measurements and the individual checkoff are separate verification steps.

## Team integration firmware

The integration project takes LiDAR distance over UART at 115200 baud, 8N1. Its alert begins at 100 cm. The tone moves through approximately 750 Hz, 1.2 kHz, and 1.8 kHz while the vibration pulse interval decreases from 650 ms to 400 ms to 250 ms at the closer distance bands. This project built successfully in MPLAB X. The integrated LiDAR hardware test remains to be verified.

[Download the MPLAB X LiDAR integration project ZIP](Team105_Proximity.X.zip)

[Individual block diagram](../01-Block-Diagram/Block-Diagram.md) · [Schematics](../04-Schematic/schematic.md) · [Manufactured PCB](../06-PCB-Design/index.md)
