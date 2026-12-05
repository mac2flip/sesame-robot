# Parts and build checklist

This tracks what we know for **our** Sesame fork. “Planned” means the item or fit has not been confirmed in hand.

| Item | Quantity | Current note |
| --- | ---: | --- |
| Waveshare ESP32-S3-Zero | 1 | Owned; identified from photos |
| 180-degree MG90S positional metal-gear servos | 8 working, spares useful | Confirm exact variant and test one before assembly |
| 0.96-inch 128 × 64 SSD1306 I2C OLED | 1 | Candidate selected; check connector order, I2C address, and fit in top cover |
| Regulated 5 V servo supply | 1 | Select after checking real servo draw; upstream baseline is 5 V / 3 A capable |
| Servo distribution harness or compact perfboard | 1 | Must carry motor current; solderless breadboard is for signals and one-servo tests only |
| Common-ground and signal wire | As needed | Label all eight motor signals before bundling |
| Switch, battery, regulator, and connectors | To be decided | Only needed for untethered operation; choose as one compatible power system |
| Printed body parts and fasteners | Per upstream BOM | Obtain a print quote; check controller mounting and USB/antenna clearance |
| USB-C data cable | 1 | For programming and serial tests |

## Fit and assembly checks

- Confirm whether the owned OLED PCB matches the top-cover slot. Its display glass and mounting holes may look similar while the PCB size or connector position differs.
- Test the Waveshare board inside the body before securing it. It is a different shape from the Lolin board, and its ceramic antenna needs clearance.
- Confirm servo horns, screws, and arm travel before applying power to a fully assembled leg.
- Keep a record of the purchased display, servo, power-supply, and print-service product links once the exact items are known.

## Milestones

- [x] Fork the upstream Sesame repository.
- [x] Identify the controller as Waveshare ESP32-S3-Zero.
- [x] Record the proposed S3 GPIO map and power plan.
- [ ] Confirm the actual OLED module's voltage rating, address, and dimensions.
- [ ] Choose and verify a servo power source and distribution method.
- [ ] Flash a basic test and verify USB serial.
- [ ] Test one OLED and one servo on the bench.
- [ ] Test all eight motor indices and calibrate travel.
- [ ] Test-fit printed body, controller, OLED, and wiring.
- [ ] Run initial standing and walking motions.

See the upstream [BOM](../../hardware/bom/README.md) for stock component specifications and the [build guide](../build-guide/README.md) for assembly order.
