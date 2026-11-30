# Blood Pressure Monitor V1

An Arduino Nano prototype with a pressure sensor, analog conditioning, a cuff pump, and an LCD.

## How It Works

```text
Pressure sensor → AD620 → LM741 conditioning → Arduino Nano
Arduino Nano → LCD and pump/valve drivers
```

The bridge converts cuff pressure into a differential voltage. The analog front end amplifies and filters that voltage before the Nano samples it. The controller interfaces with the display and the pump and valve drivers. The schematic documents the hardware signal path. Clinical accuracy has not been established.

### Functional Blocks

- Pressure sensing — MPS20N0040D bridge and AD620 instrumentation amplifier.
- Signal conditioning — two LM741 stages and a supply section using LM7805 and ICL7660.
- Control and interface — Arduino Nano, 16×2 LCD and buttons.
- Actuation — transistor stages for the air pump, valve and buzzer.

## Design Files

```text
.
├── README.md
├── schematic/       Schematic files
└── pcb/             Altium PCB layout files
    ├── 2d/          PCB layout previews
    └── 3d/          PCB renders
```

## Schematic

- [blodd_sch.SchDoc](schematic/blodd_sch.SchDoc)

## Schematic Overview

![Schematic overview, V1](schematic/V1.png)

## PCB Layout (2D)

- [Altium PCB: blood pressure.PcbDoc](pcb/blood%20pressure.PcbDoc)

| Top | Bottom |
| --- | --- |
| ![PCB 2D top](pcb/2d/pcb-2d-top.svg) | ![PCB 2D bottom](pcb/2d/pcb-2d-bottom.svg) |

The bottom layout is mirrored to show the board as viewed from underneath.

## PCB Render (3D)

| Top | Bottom |
| --- | --- |
| ![PCB 3D top](pcb/3d/pcb-3d-top.png) | ![PCB 3D bottom](pcb/3d/pcb-3d-bottom.png) |

The previews were generated in KiCad from the Altium layout. The 3D views show component bodies where compatible models were available.
