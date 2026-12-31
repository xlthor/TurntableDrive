# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-sketch Arduino Uno firmware (`Motorsteuerung_tmc2209_RC1.ino`) driving a belt-driven turntable at 33⅓ / 45 RPM with a 0.9° NEMA14 stepper and a TMC2209 driver. Low noise and smooth rotation are the design goals, hence StealthChop, low run current and slow ramps. `docs/STEP_vs_CLASSICAL.md` explains the rationale.

## Build and upload

`arduino-cli` is not on PATH; use the one bundled with Arduino IDE. The `--config-file` makes it find the libraries in `E:\Arduino\libraries` (`TMC2209` by janelia-arduino, `Streaming`). PowerShell:

```powershell
$cli = "C:\Program Files\Arduino IDE\resources\app\lib\backend\resources\arduino-cli.exe"
$cfg = "$env:USERPROFILE\.arduinoIDE\arduino-cli.yaml"

& $cli compile -b arduino:avr:uno --config-file $cfg --warnings all .
& $cli board list                                                   # find the COM port
& $cli upload -b arduino:avr:uno --config-file $cfg -p COMx .
& $cli monitor -p COMx --config baudrate=115200
```

The sketch folder and the `.ino` must keep the same name. There are no automated tests; a compile is the only check possible without the hardware.

## Architecture

**The motor is driven over UART only.** `moveAtVelocity()` writes the TMC2209's VACTUAL register and the chip generates the steps itself. The STEP and DIR pins are configured but unused; direction comes from `enableInverseMotorDirection()`. EN is never written explicitly and stays LOW (driver enabled) after `pinMode`.

**Speed units** are microsteps per period (VACTUAL), not RPM or steps/s: `microsteps/s = value * 0.715` with the chip's internal 12 MHz clock. `speed330` and `speed450` derive from `baseSteps`, which scales with `mcstepsperstep`, so changing the microstepping keeps the RPM. The factors `2.95` and `142.0` are empirical calibration for this motor/pulley/platter; `191.7` is 142.0 × 1.35 (45 / 33⅓), so change both together.

**Control loop** (`loop()`, about every 50 ms):
1. `selectRpm()` sets `stepperSpeed` from the switch (HIGH = 33, LOW = 45). It compares floats with `==` against `speed330`/`speed450`, so `stepperSpeed` must only ever hold one of those two values; trim goes into `correctedSpeed`.
2. `getSpeedCorrection()` averages 10 passes of the A5 potentiometer and returns a ±5 % offset with a dead zone around the middle. It is stateful: the offset is recalculated only when the average moves by more than 3 counts.
3. If the target differs from `currentSpeed`, a **blocking** ramp runs in steps of `accel` every `speedChangeDelay` ms (roughly 8 s from standstill to 33). Switch and potentiometer are not read during a ramp. Red LED = ramping, green = target reached.

## Pitfalls

- UART pins: in code `SW_RX` = 7 and `SW_TX` = 6 (`SoftwareSerial(SW_RX, SW_TX)`).
- `SPEED_SWITCH` switches to GND and relies on `INPUT_PULLUP`; the shield has no resistor, so keep the pull-up enabled.
- `int` is 16-bit on the Uno; speed values exceed it (about 84000 / 113000), so use `long` or `float`.
- `RUN_CURRENT_PERCENT` (15) is deliberately low; raising it affects motor heat and noise.
