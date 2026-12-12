# PCB Design

Mohammed Al Rasbi | Team 105 | Interpretation board

## Manufactured board

The fabricated board is the 100 × 100 mm, two-layer interpretation board. The views and design archive below correspond to the Gerber ZIP sent to production.

| Front copper and silkscreen | Back copper and silkscreen |
| --- | --- |
| ![Manufactured PCB front layout](Manufactured-Front.png) | ![Manufactured PCB back layout](Manufactured-Back.png) |
| [Front layout PDF](Manufactured-Front.pdf) | [Back layout PDF](Manufactured-Back.pdf) |

- [Gerber and drill ZIP sent to production](Manufactured-Gerbers.zip)
- [Editable KiCad project for the manufactured PCB](Manufactured-KiCad.zip)
- [Manufacturing DFM report](AlRasbi_Mohammed_DFM.pdf)
- [Bench firmware and verification notes](../microcontroller-code/index.md)

## Physical PCB photographs

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));gap:1rem">

<figure style="margin:0;min-width:0"><div style="position:relative;aspect-ratio:1;overflow:hidden;border-radius:6px"><div style="position:absolute;inset:0;transform:rotate(0deg)"><img src="bare-front.jpg" alt="Bare PCB, front" style="position:absolute;max-width:none;width:148.3498%;height:auto;left:-27.3927%;top:-63.8614%"></div></div><figcaption>Bare PCB, front</figcaption></figure>

<figure style="margin:0;min-width:0"><div style="position:relative;aspect-ratio:1;overflow:hidden;border-radius:6px"><div style="position:absolute;inset:0;transform:rotate(0deg)"><img src="bare-back.jpg" alt="Bare PCB, back" style="position:absolute;max-width:none;width:140.0312%;height:auto;left:-14.4860%;top:-58.4112%"></div></div><figcaption>Bare PCB, back</figcaption></figure>

<figure style="margin:0;min-width:0"><div style="position:relative;aspect-ratio:1;overflow:hidden;border-radius:6px"><div style="position:absolute;inset:0;transform:rotate(0deg)"><img src="assembled-front.jpg" alt="Assembled PCB, front" style="position:absolute;max-width:none;width:124.1713%;height:auto;left:-14.7790%;top:-56.9061%"></div></div><figcaption>Assembled PCB, front</figcaption></figure>

<figure style="margin:0;min-width:0"><div style="position:relative;aspect-ratio:1;overflow:hidden;border-radius:6px"><div style="position:absolute;inset:0;transform:rotate(90deg)"><img src="assembled-back.jpg" alt="Assembled PCB, back" style="position:absolute;max-width:none;width:145.0000%;height:auto;left:-24.1935%;top:-64.8387%"></div></div><figcaption>Assembled PCB, back</figcaption></figure>

</div>

The front views show the component side before and after soldering. The assembled front includes the Curiosity Nano, audio amplifier, haptic driver, speaker and vibration motor. The rear views show the bare routing and the solder joints after assembly.

## November 20 footprint revision

The 100 × 100 mm, two-layer board uses a PIC18F57Q43 Curiosity Nano to turn distance data into sound and vibration. The November 20 footprint revision updates the connector and regulator drills, LED pads, and heatsink clearance.

| Front copper and silkscreen | Back copper and silkscreen |
| --- | --- |
| ![Front PCB layout](Front.png) | ![Back PCB layout](Back.png) |
| [Front PDF](Front.pdf) | [Back PDF](Back.pdf) |

- [Gerbers and drill files](AlRasbi_Mohammed_Team105.zip)
- [Editable KiCad project](Project.zip)
- [Printable 1:1 fit sheet](PCB-1to1-Fit.pdf)
- [One-board DigiKey order list](DigiKey-Order-List.csv)

KiCad reports zero DRC violations, zero unconnected items, zero schematic-to-PCB discrepancies, and zero schematic ERC messages. [DRC report](DRC.rpt) · [ERC report](ERC.rpt)

Run a new manufacturer DFM check on the Gerber ZIP above. The [November 17 JLCDFM report](AlRasbi_Mohammed_DFM.pdf) documents the preceding revision.
