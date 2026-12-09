# Simon Memory Game - ESP32 30-pin version

This is the version for the ESP32 DevKit 30-pin board in the Tinker Tailor Wearable Simon Game Video Kit. It plays exactly like the QT Py version.

Open this folder in PlatformIO, then build and upload.

## Wiring

| Part | ESP32 pin |
|---|---|
| Touch strip 1 (also starts the game) | D13 |
| Touch strip 2 | D14 |
| Touch strip 3 | D27 |
| Touch strip 4 | D33 |
| Touch strip 5 | D32 |
| LED data (DIN of LED 1) | D18 |
| LED + / - | 3V3 / GND |

Battery goes to the charger board, then the on/off switch, then VIN and GND.

## Tuning

On this board a touch makes the reading go **down** (on the S2/S3 QT Py it goes up), so the code is set up for that.

Serial Monitor at 115200 baud: `t` shows live touch readings, `c` re-calibrates (hands off the fabric). If a light touch doesn't register, lower `TOUCH_PERCENT` near the top of `main.cpp`.
