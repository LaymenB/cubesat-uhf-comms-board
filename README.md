# 1U CubeSat UHF Communications Board (437.5 MHz)

A half-duplex communications board for a 1U CubeSat in the 70 cm band. It takes telemetry from the satellite computer over UART, stores it in flash, and sends it to the ground station during an 8 to 10 minute pass.

Course project for ECE 09430, Intro to RF Electronics, Rowan University, Fall 2026.

![3D view of the board](images/board_3d.png)

## Overview

| Item | Design |
| --- | --- |
| Frequency | 437.5 MHz (70 cm band) |
| Transceiver | ADF7021-N with a 19.2 MHz TCXO |
| Microcontroller | MSP430FR5994 (SPI, UART, GPIO) |
| Transmit chain | PHA-1+ driver, 3 dB pad, AFT05MS004N power amplifier, 5th-order low-pass filter |
| Receive chain | NE85634 low-noise amplifier |
| T/R switch | PE4259 |
| Transmit power | +30 dBm (1 W) target |
| Board | 90 mm x 96 mm, 2 layers, 1.6 mm FR4 |

![Block diagram](images/block_diagram.png)

## Simulated matching results

From Keysight ADS S-parameter simulations at 437.5 MHz. The requirement was S11 below -15 dB.

| Network | Location | Result |
| --- | --- | --- |
| N1 | ADF7021-N output to 50 ohm | S11 = -29.7 dB |
| N2 | Driver to PA input | S11 = -17.3 dB |
| N3 | PA drain to switch | Matched for output power, not for return loss (S22 = -2.1 dB) |
| N4 | Switch to LNA input | S11 = -20.4 dB |
| N5 | LNA to ADF7021-N input | S11 = -26.8 dB |
| N6 | Low-pass filter | S11 = -46.5 dB, S21 = -31.2 dB at 875 MHz |

- PA harmonic balance: 14.7 dB of gain at 15 dBm input, or about 29.7 dBm output.
- 50 ohm microstrip width from LineCalc: 2.99 mm (FR4, er = 4.4, 35 um copper).

## Repository layout

| Folder | Contents |
| --- | --- |
| `hardware/altium` | Final schematics (six sheets) and PCB layout, Altium Designer |
| `hardware/kicad` | Earlier KiCad version of the design, kept for reference |
| `simulation` | Keysight ADS workspace and saved results |
| `report` | Project report (PDF and LaTeX source) |

## Status

This is a simulated design. The results above are not bench measurements.

**Not ready for manufacturing.** A design rule check on an earlier layout revision reported 28 violations, including 20 unrouted connections. Run a new check on `hardware/altium/CubeSat_COMMS.PcbDoc` and clear any errors before ordering boards.

## Opening the files

- **Altium:** open `hardware/altium/CubeSat_COMMS.PrjPcb`.
- **ADS:** open `simulation/CubeSat_COMMS_wrk`. The PA simulations need the AFT05MS004N S-parameter file and design kit, which are not included because they belong to the manufacturer. Download them from NXP, put the S-parameter file at `data/AFT05MS004N_SP.s2p`, and update the design kit paths in `lib.defs`.

## Author

Aymen Bahri, M.S. Electrical and Computer Engineering, Rowan University
