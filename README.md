# MPU-6050 IMU Breakout Board (KiCad)

A small 2-layer PCB (about 23 x 16 mm) for the MPU-6050 accelerometer and gyroscope sensor.

> **Status:** VLOGIC connection fixed. Not yet checked with ERC/DRC or tested on hardware.

## Features
- MPU-6050 6-axis IMU with I2C interface
- AP2112K-3.3 regulator (5 V input, 3.3 V output)
- I2C pull-up resistors (2.2 kΩ)
- AD0 pulled low (I2C address 0x68)
- Power LED

## Pinout (J1)
| Pin | Name |
|-----|------|
| 1 | +5V |
| 2 | GND |
| 3 | SCL |
| 4 | SDA |
| 5 | XDA |
| 6 | XCL |
| 7 | AD0 |
| 8 | INT |

## Folders
- `kicad/` : KiCad project (made with KiCad 10)
- `gerbers/` : Gerber and drill files (to be exported)
- `bom/` : Bill of materials
