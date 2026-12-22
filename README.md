# Real-Time Line Following Robot | Arduino & PID Control

An Arduino-based mobile robot that follows a black line using five IR reflectance sensors, closed-loop steering, and two independently driven DC motors. This team project combines embedded programming, control theory, and practical hardware–software integration.

**Technologies:** Arduino · C++ · PID/PD Control · PWM · IR Sensors · L298N · DC Motors

## Robot in action

![The physical line-following robot](images/image1.jpeg)

[Watch the robot in action (YouTube video)](https://www.youtube.com/shorts/Qr4VZQx2bH8)

## How it works

```mermaid
flowchart LR
    A["5 IR sensors"] --> B["Estimate line position"]
    B --> C["Calculate position error"]
    C --> D["PID steering controller"]
    D --> E["Left / right PWM and direction"]
    E --> F["Motor driver and DC motors"]
    F --> G["Robot motion"]
    G --> A
```

1. The sensor array measures surface reflectance. The QTRSensors library maps the black line's estimated position to a range of 0–4000.
2. The controller calculates lateral error as `2000 - position`.
3. The proportional, integral and derivative terms generate a steering correction. The current tuning sets the integral gain to zero, so the active behavior is PD control within a PID implementation.
4. The correction is subtracted from the left motor's base command and added to the right motor's command. PWM controls speed magnitude and direction pins control motor direction.
5. The control loop repeats continuously as the robot moves.

## Hardware and wiring

| Component | Purpose |
| --- | --- |
| Arduino Uno / Nano-compatible board | Runs the firmware and control loop |
| Five analog IR reflectance sensors | Estimate line position |
| L298N motor driver | Drives the two DC motors |
| Two DC motors, chassis and battery | Provide differential-drive motion and power |

### Technical schematic

![Technical wiring diagram](images/image3.png)

### Wiring overview

![Visual wiring diagram](images/image4.png)

Firmware pin assignments:

| Signal | Arduino pins |
| --- | --- |
| IR sensors | A1–A5 |
| Left motor PWM and direction | D3, D5, D6 |
| Right motor PWM and direction | D9, D10, D11 |

## Control algorithm

| Parameter | Firmware setting |
| --- | --- |
| Base PWM command | 105 |
| Maximum PWM magnitude | 145 |
| Center position | 2000 |
| Configured Kp / Ki / Kd | 1.65 / 0 / 3.70 |
| Gain scaling | Each configured gain divided by 10 in the current code |
| Startup calibration | 400 calibration iterations |

The controller uses the discrete error, accumulated error, and change in error between loops. The loop does not explicitly use a fixed sampling interval, so the gains are implementation-specific.

## Engineering challenges and solutions

- **Sensor calibration:** startup calibration establishes a reflectance range for each sensor, and per-sensor thresholds help determine line visibility.
- **Steering oscillations:** iterative controller tuning balances correction strength and damping.
- **Motor control:** signed differential commands are limited to the configured maximum before being converted into PWM magnitude and direction.
- **Integration and debugging:** the robot was assembled and tested as a complete system, bringing together sensor wiring, firmware and motor control.

## Source code and usage

- [arduino-line-follower.ino](arduino-line-follower.ino) — original Arduino firmware.
- [images/](images/) — robot photo and wiring diagrams.
- [LICENSE](LICENSE) — MIT License.

To reproduce the project, install the **QTRSensors** library in the Arduino IDE, open the sketch, choose the appropriate board and port, and verify the wiring and power supply before uploading. During startup calibration, expose the IR sensors to both the line and background. Test with the wheels safely lifted before placing the robot on a track.

## Skills demonstrated

- Embedded C++ and Arduino programming
- Feedback control and PID/PD tuning
- PWM and differential DC motor control
- IR sensor calibration and integration
- Circuit wiring, system integration and troubleshooting

## Limitations

This is an educational prototype. The current firmware includes line-loss handling, but robust recovery across different tracks and lighting conditions has not been quantitatively validated. Controller timing and gain tuning depend on the implementation and physical robot.

**Author:** Omri Ohana — B.Sc. Electrical and Electronics Engineering student (team project).
