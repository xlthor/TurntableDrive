# TurntableDrive – Arduino TMC2209 Motor Control

## Project Description
This project controls a stepper motor via a **TMC2209 driver** using an Arduino.
It is designed to precisely drive a turntable at two fixed speeds (approx. 33 RPM and 45 RPM).

## Stepper vs. Classical Drive Comparison

For a detailed audiophile comparison of stepper motor vs. classical platter drives, see [docs/STEP_vs_CLASSICAL.md](./docs/STEP_vs_CLASSICAL.md).

## Technical Setup

The project uses **SoftwareSerial** for UART communication with the TMC2209 and allows **fine speed adjustment via a potentiometer**.
LEDs indicate whether the target speed has been reached.

---

## Features
- Stepper motor control via TMC2209
- Two selectable speeds (33 RPM / 45 RPM) via digital switch
- Fine speed adjustment with a potentiometer
- Status indication via green/red LEDs
- Smooth acceleration and deceleration of motor speed
- UART communication via SoftwareSerial
- Standby and hold current control for protection

---

## Hardware
- Arduino Uno
- NEMA14 stepper motor with 0.9° step angle, 500 mA and 7 Ncm torque, adjusted for microstepping
- TMC2209 stepper driver
- Switch for speed selection
- Potentiometer for fine speed adjustment. I used a ten-turn high-precision potentiometer for fine-tuning
- LEDs (green/red) for status
- voltage regulators (5V, 6V)
- Power supply 12V/2A (external)
- Wiring according to pinout:

| Function            | Arduino Pin |
|--------------------|------------|
| Enable (EN)         | 2          |
| Direction (DIR)     | 3 (unused) |
| Step (STEP)         | 4 (unused) |
| Speed Switch        | 8          |
| UART RX (SoftSerial)| 7          |
| UART TX (SoftSerial)| 6          |
| Green LED           | 11         |
| Red LED             | 9          |
| Potentiometer       | A5         |

RX and TX are named from the Arduino's point of view. The motor is controlled via UART only, so the STEP and DIR pins are configured but not used.

The speed switch connects pin 8 to GND; the internal pull-up is enabled, so no external resistor is needed.

The entire setup has been designed into a shield which could be plugged on top of the arduino. Cabling is therefore reduced to 4 wires to the stepper, two wires to the switch and three wires to the potentiometer (5V, GND, wiper to A5). A standard power supply with 12V/2A is used. On the shield, there are two active voltage regulators: 5V for the Arduino and 6V for the stepper.


---

## Software / Libraries
- [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial)
- [Streaming](https://www.arduino.cc/reference/en/libraries/streaming/)
- [TMC2209 Arduino Library](https://github.com/janelia-arduino/TMC2209)

---

## Installation
1. Open Arduino IDE
2. Load the sketch `Motorsteuerung_tmc2209_RC1.ino`
3. Install required libraries (`SoftwareSerial` is already included with the Arduino AVR boards package):
   - `Streaming`
   - `TMC2209`
4. Wire the components according to the pinout table
5. Upload the sketch to your Arduino
6. Optional: open the serial monitor at 115200 baud to see debug output

---

## Usage
- Switch open (HIGH) → 33 RPM
- Switch closed (LOW) → 45 RPM
- LEDs indicate when the target speed is reached
- Potentiometer connected to A5 allows fine speed adjustment of ±5 %
- Ramping up from standstill to 33 RPM takes about 8 seconds. The switch and potentiometer are not read during a ramp

```text
Green LED = Target speed reached
Red LED   = Target speed not yet reached
```

- The sketch runs continuously (`loop()`) and ramps to the selected speed (open loop, no speed feedback)

---

## Calibration
The speed factors match this specific motor, pulley and platter. To adapt them to another setup:
1. Set the potentiometer to its center position (dead zone, no correction)
2. Select 33 RPM, wait for the green LED and measure the platter speed
3. New factor = 142.0 × 33.33 / measured RPM → use it in `speed330`
4. Set the factor in `speed450` to 1.35 × the new `speed330` factor

---

## Notes
- `RUN_CURRENT_PERCENT` may need adjustment depending on the motor and power supply to avoid overheating
- Microsteps per step: 64 (optimized for 0.9° motors)
- Internal 12 MHz clock calculation: `microsteps_per_second = microsteps_per_period * 0.715`
- Smooth acceleration/deceleration is controlled by `accel` and `speedChangeDelay`
- Potentiometer reading is averaged to reduce noise, with a small deadzone around mid-value

---

## License
Apache License 2.0 – see [LICENSE](./LICENSE).

