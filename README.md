# Autonomous Self-Balancing Robot

## Overview
A custom-built, two-wheeled autonomous self-balancing robot engineered from scratch. The system utilizes an **ESP32** microcontroller, an **MPU6050** IMU sensor, and **TB6612** motor drivers. It actively maintains its balance using a custom **PID control loop** running at ~400Hz and a mathematical **Complementary Filter** for accurate sensor fusion.

## Why I Built It
Most first-year engineering projects are purely software-based. I wanted to challenge myself by building a project that sits at the intersection of **Software Engineering, Mathematics, and Hardware**. Building a self-balancing robot forced me to learn about noisy real-world data (sensor drift), real-time processing constraints, and control theory (PID algorithms).

## Features
- **Real-Time Sensor Fusion**: Combines accelerometer and gyroscope data using a Complementary Filter (`alpha = 0.98`) to eliminate noise and gyro drift.
- **Custom PID Controller**: A meticulously tuned Proportional-Integral-Derivative loop (`Kp=24, Ki=820, Kd=1.2`) that dynamically adjusts motor speeds based on tilt error.
- **Integral Anti-Windup**: Custom logic (`integral *= 0.99995`) to gradually decay the integral term, preventing the motors from overcompensating after large disturbances.
- **High-Frequency Control Loop**: Optimized the code to run at a consistent ~400Hz using the ESP32's `micros()` timing.

## Tech Stack
- **Microcontroller**: ESP32
- **Language**: C++ (Arduino Framework)
- **Sensors**: MPU6050 (6-axis IMU)
- **Motor Driver**: TB6612FNG Dual DC Motor Driver
- **Communication**: I2C (100kHz) and high-resolution Hardware PWM

## Architecture
1. **Input Phase**: The ESP32 requests raw accelerometer and gyroscope data from the MPU6050 via I2C.
2. **Filtering Phase**: The raw data is passed through a Complementary Filter. The accelerometer provides long-term absolute angle stability, while the gyroscope provides rapid, short-term angular velocity changes.
3. **Control Phase**: The calculated tilt angle is fed into the PID equation alongside the `targetAngle` (calibrated to 1.51 degrees due to physical center of mass).
4. **Output Phase**: The resulting output is translated into directional logic and 8-bit PWM signals, which are sent to the TB6612 driver to spin the wheels.

## Demo / Screenshots
*(Add a photo of your robot here! Example: `![Robot Image](./docs/robot.jpg)`)*
*(Add a link to a YouTube video of it balancing here!)*

## Technical Challenges
1. **Sensor Noise and Gyro Drift**: Initially, raw accelerometer data was far too noisy due to motor vibrations, and gyroscope data drifted over time. **Solution**: I researched and implemented a Complementary Filter, prioritizing gyro data for immediate reactions (`98%`) and accelerometer data to correct long-term drift (`2%`).
2. **Battery Voltage Drop**: As the batteries drained, the motors produced less torque for the same PWM signal, destabilizing the robot. **Solution**: I spent hours re-tuning the PID values specifically for different voltage levels, eventually settling on a robust `Ki = 820` with a dampening `beta = 0.75` multiplier.
3. **Integral Windup**: The robot would sometimes overcorrect violently after being pushed. **Solution**: I implemented a custom anti-windup decay mechanism (`integral *= 0.99995;`), which ensures the accumulated error doesn't completely saturate the motor output.

## Lessons Learned
- **Hardware is Unforgiving**: Unlike software where a bug throws an error, a bug in hardware means the robot violently crashes into the wall. It taught me the importance of incremental testing.
- **Math in Code**: Translating theoretical calculus (Integrals and Derivatives in the PID loop) into discrete C++ code relying on delta-time (`dt`) gave me a profound appreciation for control systems.
- **Tuning is an Art**: I learned that theoretical PID values rarely work on the first try. Physical variables like friction, battery voltage, and weight distribution require meticulous, empirical tuning.

## Installation
1. Clone the repository: `git clone https://github.com/shivansh-gaurav/esp32-self-balancing-robot.git`
2. Open `self_balancing_robot.ino` in the Arduino IDE or PlatformIO.
3. Ensure the ESP32 board package is installed.
4. Install the `MPU6050` library by Jeff Rowberg.
5. Compile and upload to the ESP32.

## Folder Structure
```text
📦 esp32-self-balancing-robot
 ┣ 📂 self_balancing_robot
 ┃ ┗ 📜 self_balancing_robot.ino # Main C++ source code containing PID and filters
 ┗ 📜 README.md                  # Project documentation
```

## Future Improvements
- Implement a Bluetooth Low Energy (BLE) interface to adjust PID constants from a smartphone in real-time instead of recompiling.
- Upgrade to an LQR (Linear-Quadratic Regulator) control algorithm for optimal state-space control.

## License
MIT License
