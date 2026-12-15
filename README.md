# IcePilot

A Raspberry Pi 4 HAT that turns the Pi into an ArduPilot autopilot running on QNX, with a Lattice iCE40 Ultra (iCE5LP4K) FPGA as I/O and safety coprocessor.

This repository holds the KiCad 10 project (schematic + PCB) and its part libraries.

| Top | Bottom |
|---|---|
| ![Board top](docs/images/board-top.png) | ![Board bottom](docs/images/board-bottom.png) |

**Schematic:** [docs/IcePilot-schematic.pdf](docs/IcePilot-schematic.pdf)

## Features

- **FPGA I/O:** iCE5LP4K-SG48 drives 16 bidirectional servo channels (DShot capable) through 2× TXS0108E level shifters, with 3.3 V / 5 V output selectable per bank of 8. Also handles RCIN, safety switch/LED, buzzer and an RGB status LED. Talks to the Pi over SPI.
- **Sensors:** ICM-40609-D and BMI270 IMUs (SPI), BMP581 barometer, MMC5983MA magnetometer.
- **Power monitoring:** ADS1115 ADC for power-module voltage/current, `+5V` and the servo rail.
- **CAN:** MCP2518FD controller + TCAN332 transceiver, jumper-selectable termination.
- **Ports:** Cube/Pixhawk-style JST-GH connectors (GPS1, TELEM1, DEBUG, I2C, CAN) and a Molex CLIK-Mate POWER input; 3×17 servo/RCIN header.
- **Power:** power-module input and servo rail OR-ed by an LM66200 ideal diode into the Pi 5 V rail. Inputs must stay ≤ 5.5 V.

## Repository layout

```
IcePilot.kicad_pro / .kicad_sch / .kicad_pcb   KiCad project (root sheet + sub-sheets)
fp-lib-table, sym-lib-table                    project libraries (paths relative to ${KIPRJMOD})
lib/                                           symbols, footprints and 3D models
docs/                                          schematic PDF and board renders
```

Open `IcePilot.kicad_pro` in KiCad 10. No global library setup is needed beyond KiCad's standard libraries.
