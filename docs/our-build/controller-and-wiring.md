# ESP32-S3-Zero controller and wiring plan

## Controller

Use the **Waveshare ESP32-S3-Zero** shown in our photos. Its silk labels are GPIO numbers, except `5V`, `GND`, `3V3`, `B`, `TX`, and `RX`. The `B` button is BOOT, not a servo output. The board has native USB-C for flashing. The original Lolin S2 Mini wiring diagram does **not** give the right physical pin locations for this board.

The Sesame firmware has an ESP32-S3 Distro Board V3 signal map. All of those signal GPIOs are exposed on the Waveshare board, so use that map for the first build:

| Sesame motor index | Leg label in upstream firmware guide | ESP32-S3-Zero GPIO |
| --- | --- | ---: |
| 0 | R1 | 4 |
| 1 | R2 | 5 |
| 2 | L1 | 6 |
| 3 | L2 | 7 |
| 4 | R4 | 10 |
| 5 | R3 | 11 |
| 6 | L3 | 12 |
| 7 | L4 | 13 |
| OLED SDA | I2C data | 8 |
| OLED SCL | I2C clock | 9 |

The labels R1/R2/L1/L2/R4/R3/L3/L4 follow the upstream [firmware pin table](../../firmware/README.md); check each physical servo against the upstream leg assembly guide before fastening horns.

## Power connections

- Servo **signal** leads go to their GPIOs in the table.
- All eight servo **positive** leads go to a separate regulated **5 V servo rail**. Size the source and wiring for simultaneous servo current; upstream specifies a 5 V / 3 A capable source as its baseline.
- All eight servo **ground** leads and the ESP32 **GND** must share a common ground.
- The OLED uses `3V3`, `GND`, `SDA` (GPIO8), and `SCL` (GPIO9), provided the exact module is rated for 3.3 V operation.
- Do not route eight-servo current through the ESP32 board, its USB connector, or a solderless breadboard rail. Use a suitable power distribution harness or soldered board.
- During USB bench testing, keep the servo 5 V rail separate from USB 5 V; join grounds. Before a final single-supply layout, verify the board's allowed 5 V input path and avoid back-feeding the USB host.

The ESP32 GPIOs are **3.3 V logic**. Never connect servo power or battery voltage to a GPIO or `3V3` pin. If battery-powered, use an appropriately rated regulator to make the servo 5 V rail. The final battery, switch, connector, and regulator are still to be chosen.

## Firmware configuration

In [`firmware/sesame-firmware-main.ino`](../../firmware/sesame-firmware-main.ino), enable exactly one pin configuration:

```cpp
#define I2C_SDA 8
#define I2C_SCL 9
const int servoPins[8] = {4, 5, 6, 7, 10, 11, 12, 13};
```

Comment out the active Lolin S2 Mini `I2C_SDA 33`, `I2C_SCL 35`, and `servoPins` lines. The source currently defaults to the Lolin map, so selecting the S3 map is a required code change before flashing. In Arduino IDE choose **ESP32S3 Dev Module** and enable **USB CDC On Boot**, as described in the [upstream firmware guide](../../firmware/README.md). The guide recommends ESP32Servo 3.0.9. These settings have not yet been compiled or tested on our Waveshare board.

## Bench sequence

1. Photograph and label the board orientation and every motor connector. Check for shorts with power off.
2. Flash a basic board test over USB and confirm the serial port. Waveshare says to hold BOOT while connecting USB when entering download mode.
3. Connect only the OLED and confirm that its I2C address and image orientation match the firmware.
4. Power one loose servo from the external 5 V rail, join grounds, and test its assigned GPIO at a conservative angle before attaching a horn.
5. Test each motor index separately, then add the remaining servos. Confirm direction, travel limits, and current draw before full walking motions.
6. Transfer the working harness to a compact soldered layout. Check controller and antenna clearance against the printed frame.

Do not infer successful operation from the pin table alone. Record actual test results and any remapped pins here.
