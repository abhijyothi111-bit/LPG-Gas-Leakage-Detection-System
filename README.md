# LPG Gas Leakage Detection System

A low-cost Arduino-based safety system that detects LPG gas leakage using an MQ-2 gas sensor and provides an immediate audible warning. When gas is detected, a servo motor rotates to actuate the gas regulator and help stop further gas flow.

## Project Overview

The system uses the **digital output (D0)** of an MQ-2 gas sensor. After a 5-second startup stabilization period, the Arduino continuously reads the sensor state.

When gas is detected:

1. The buzzer produces a warning tone.
2. The servo motor rotates to **90°**.
3. The servo remains in the triggered position to prevent repeated actuation.

When no gas is detected, the buzzer is turned off.

## Hardware Requirements

- Arduino UNO
- MQ-2 gas sensor
- Passive buzzer
- Servo motor
- Gas regulator/mechanical shutoff arrangement
- Breadboard
- Jumper wires
- Power supply / battery

## Pin Connections

| Component | Arduino Pin |
|---|---|
| MQ-2 D0 | Digital Pin 2 |
| Buzzer | Digital Pin 3 |
| Servo signal | Digital Pin 9 |

## Working Principle

```text
MQ-2 Gas Sensor (D0)
        |
        v
   Arduino UNO
        |
   +----+----+
   |         |
   v         v
 Buzzer    Servo
 Warning   90 degrees
            |
            v
     Regulator Actuation
```

The MQ-2 digital output is read by the Arduino. The program waits 5 seconds after startup so the sensor can stabilize. If the sensor output becomes LOW, the Arduino activates the buzzer and moves the servo to 90°.

## Software

- Arduino IDE
- Arduino C/C++
- `Servo.h` library

`Servo.h` is a standard Arduino library used to control the servo motor.

## How to Run

1. Open `LPG_Gas_Leakage_Detection.ino` in Arduino IDE.
2. Connect the Arduino UNO and the components according to the pin table.
3. Select the correct Arduino board and COM port.
4. Upload the sketch.
5. Open Serial Monitor at **9600 baud**.
6. Allow the MQ-2 sensor to stabilize for approximately 5 seconds.
7. Test the system in a safe and controlled environment.

## Expected Behavior

### Normal condition
- MQ-2 digital output: HIGH
- Buzzer: OFF
- Servo: Initial position

### Gas detected
- MQ-2 digital output: LOW
- Buzzer: ON
- Servo: Moves to 90°

## Key Features

- Real-time digital gas-leak detection
- Audible warning using a buzzer
- Automatic servo-based regulator actuation
- 5-second sensor stabilization period
- Simple and low-cost hardware implementation
- Suitable as a prototype for domestic and industrial safety applications

## Limitations

- This implementation uses the MQ-2 **digital output**, so it does not calculate or display LPG concentration in PPM.
- The actual effectiveness of gas shutoff depends on the mechanical regulator/servo arrangement.
- MQ-series sensors can require proper calibration and environmental consideration.

## Project Documentation

The project documentation describes the aim as designing a low-cost, real-time LPG leakage detection system that detects leaks and automatically stops gas flow using electronic components. It specifies the Arduino UNO, MQ-2 sensor, buzzer and servo motor, along with the 5-second stabilization step.

## Future Improvements

- Add an LED status indicator.
- Add IoT/mobile notification capability.
- Add analog MQ-2 readings for concentration monitoring.
- Add a manual reset mechanism after gas detection.
- Improve mechanical regulator actuation and safety validation.

## Author

Abhilash
