# Our Sesame build

This is the build record for our version of [Sesame](https://github.com/dorianborian/sesame-robot). We are using the original project's four-leg, eight-servo design as the starting point. Our main adaptation is the controller: a **Waveshare ESP32-S3-Zero** in place of the Lolin ESP32-S2 Mini used by the hand-wired guide.

## Current decisions

| Area | Choice | Status |
| --- | --- | --- |
| Robot | Sesame quadruped, two servos per leg | Chosen as the reference design |
| Main controller | Waveshare ESP32-S3-Zero already owned | Board identified from photos; not wired or flashed yet |
| Servo control | Eight direct ESP32 GPIO signals using Sesame's ESP32Servo firmware | Planned; no PCA9685 in this build |
| Face display | 0.96-inch, 128 × 64 SSD1306 I2C OLED | Candidate display; physical fit and address to verify |
| Servos | Eight 180-degree MG90S metal-gear positional servos | Required by upstream design; exact purchased units to confirm |
| Servo power | Regulated 5 V source sized for all eight servos; common ground with ESP32 | Supply and distribution method to finalize |
| Printed parts | Sesame STLs made by a print service | Service, material, and controller mounting to finalize |
| Control | Sesame firmware's Wi-Fi access point and web controller | Planned; not tested on this board |

The Raspberry Pi Zero 2 and larger Freenove ESP32 boards are available for other experiments, but are not needed for the first walking build. The ESP32-S3-Zero handles motion signals, display, and Wi-Fi. This is separate from our earlier rover architecture, where an ESP32 handled Wi-Fi/camera and an Uno handled control.

## Documents

- [Controller and wiring plan](controller-and-wiring.md): GPIO map, power boundaries, firmware settings, and bench checks.
- [Build checklist](build-checklist.md): parts and measurements to confirm before final assembly.

## Current stage

The GitHub fork exists. The board has been identified from front and back photos. No wiring, flashing, fit test, or walking test has been reported yet. Keep observations in this folder as the physical build progresses.

The upstream [BOM](../../hardware/bom/README.md), [wiring guide](../wiring-guide/README.md), and [firmware guide](../../firmware/README.md) remain the source for the stock Sesame build. This folder records our deviations and open decisions.
