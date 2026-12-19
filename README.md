# MP3/FM Player – 4-layer PCB

A portable MP3 player and FM radio on a custom 4-layer PCB, designed in KiCad around an ATmega328P.
Battery powered with USB-C charging, an OLED display, a rotary encoder for control, and a headphone jack that also works as the FM antenna.

![3D render](docs/render_top.png)

> **Status:** Rev 2.0 – design complete: schematic, fully routed 4-layer layout (0 unrouted nets) and JLCPCB manufacturing files. Not yet fabricated.

---

## Features

- **MCU:** ATmega328P-AU with 8 MHz crystal, programmed over a 6-pin AVR ISP header
- **FM radio:** RDA5807M receiver over I²C, 32.768 kHz reference crystal
- **MP3 playback:** DFPlayer Mini module (microSD) over UART
- **Audio routing:** TS5A23157 analog switch selects FM or MP3 to the 3.5 mm jack
- **Antenna:** the headphone cable doubles as the FM antenna
- **Display:** I²C OLED header
- **Controls:** EC11 rotary encoder with push button + two navigation buttons
- **Power:** single-cell Li-ion with TP4056 charger (USB-C), DW01A + FS8205A protection, AP2112K-3.3 LDO, battery-voltage sensing on the ADC

## Schematic

The schematic is split into five functional blocks:

| Block | Contents |
|---|---|
| Power | USB-C input, TP4056 charger, DW01A/FS8205A battery protection, AP2112K 3.3 V regulator, power switch |
| MCU | ATmega328P, crystal, ISP header, encoder and buttons |
| Audio Sources | RDA5807M FM receiver, DFPlayer Mini header |
| Audio Out | TS5A23157 source selector, output coupling, 3.5 mm jack |
| OLED | I²C display header |

Full schematic: [`docs/schematic.pdf`](docs/schematic.pdf)

## PCB

| | |
|---|---|
| Layers | 4 (F.Cu, In1.Cu, In2.Cu, B.Cu) |
| Pads / vias | 223 / 106 |
| Nets | 63 |
| Assembly | 48 SMD parts by JLCPCB, 10 through-hole parts hand-soldered |

![PCB layout](docs/pcb_layout.png)

## Design notes

- The board grew out of an earlier perfboard prototype (Arduino Nano, DFPlayer Mini, SSD1306, LiPo).
- Schematic review caught two issues before layout: the audio coupling capacitor placement and the FM antenna LC tank topology.
- All SMD parts were chosen from the LCSC catalogue so they can be placed by JLCPCB. The RDA5807M was out of stock for assembly, so it is excluded from the assembly order and soldered by hand.

## Repository layout

```
mp3fm_player.kicad_pro   KiCad project
mp3fm_player.kicad_sch   Schematic
mp3fm_player.kicad_pcb   PCB layout
lib/                     Custom symbols, footprints and 3D models
production/              Gerbers, drill files, BOM and CPL for JLCPCB
docs/                    Schematic PDF, renders and photos
```

## Tools

KiCad · JLCPCB (fabrication + PCBA) · LCSC parts
