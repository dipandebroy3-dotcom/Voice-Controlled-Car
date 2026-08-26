# 🚗 Voice Controlled Car Using ESP32

A **Bluetooth-based voice-controlled robotic car** developed using the **ESP32 DevKit** and the **Dabble mobile application**.

The car receives voice commands through Bluetooth and uses an **L298N motor driver** to control four DC gear motors. The ESP32 controls the motors using digital direction signals and PWM-based speed control.

## ✨ Features

* 🎙️ Voice-controlled movement
* 📱 Bluetooth communication using Dabble
* 🚗 Four-wheel drive
* ⬆️ Forward movement
* ⬇️ Backward/reverse movement
* ⬅️ Left turn
* ➡️ Right turn
* 🔄 Continuous left/right rotation
* 🛑 Stop command
* ⚡ Adjustable motor speed
* 💃 Dance mode
* 🎛️ PWM-based motor speed control
* 🔌 ESP32 + L298N motor control

## 🧩 Components Used

| Component               | Quantity | Purpose                 |
| ----------------------- | -------: | ----------------------- |
| **ESP32 DevKit**        |        1 | Main microcontroller    |
| **L298N Motor Driver**  |        1 | Controls the motors     |
| **DC Gear Motors**      |        4 | Drives the four wheels  |
| **Wheels**              |        4 | Vehicle movement        |
| **Robot Car Chassis**   |        1 | Mechanical structure    |
| **Li-ion Batteries**    |        4 | Power supply            |
| **Battery Holder/Pack** |        1 | Holds the batteries     |
| **Jumper Wires**        |        — | Electrical connections  |
| **Dabble App**          |        1 | Voice/Bluetooth control |

> **Note:** No ultrasonic sensor, IR sensor, servo motor, object detection, or cliff detection is used in the current version of this project.

## 🧠 System Architecture

```text
             🎙️ Voice Command
                    │
                    ▼
          📱 Dabble Mobile App
                    │
             Bluetooth
                    │
                    ▼
              ESP32 DevKit
                    │
          Direction + PWM Signals
                    │
                    ▼
             L298N Motor Driver
              ┌─────┴─────┐
              │           │
              ▼           ▼
       Right Motors    Left Motors
         Motor 1         Motor 3
         Motor 2         Motor 4
              │           │
              └─────┬─────┘
                    ▼
                 🚗 Car
```

## ⚙️ Working Principle

1. The user gives a voice command through the **Dabble application**.
2. Dabble sends the command to the ESP32 through **Bluetooth**.
3. The ESP32 receives the command using the **Terminal module** of the DabbleESP32 library.
4. The command is processed by the `controlWithVoice()` function.
5. The ESP32 generates direction signals for the L298N.
6. PWM signals control the motor speed.
7. The L298N drives the four DC motors through two motor-control channels.
8. The car performs the requested movement.

## 🔌 ESP32–L298N Connections

The following connections are based directly on the current source code.

| L298N Pin | ESP32 Pin | Code Variable      |
| --------- | --------: | ------------------ |
| **ENA**   |   GPIO 22 | `enableRightMotor` |
| **IN1**   |   GPIO 16 | `rightMotorPin1`   |
| **IN2**   |   GPIO 17 | `rightMotorPin2`   |
| **ENB**   |   GPIO 23 | `enableLeftMotor`  |
| **IN3**   |   GPIO 18 | `leftMotorPin1`    |
| **IN4**   |   GPIO 19 | `leftMotorPin2`    |

### Motor Outputs

```text
L298N OUT1 + OUT2
        │
        ├── Right Motor 1
        └── Right Motor 2

L298N OUT3 + OUT4
        │
        ├── Left Motor 1
        └── Left Motor 2
```

The exact physical motor terminals should be connected according to the motor driver's output arrangement and the required rotation direction.

## 🎮 Voice Commands

The current program supports the following commands:

| Voice Command  | Function                  |
| -------------- | ------------------------- |
| `forward`      | Move forward              |
| `backward`     | Move backward             |
| `reverse`      | Move backward             |
| `back`         | Move backward             |
| `right`        | Quick right turn          |
| `turn right`   | Quick right turn          |
| `left`         | Quick left turn           |
| `turn left`    | Quick left turn           |
| `rotate right` | Continuously rotate right |
| `rotate left`  | Continuously rotate left  |
| `stop`         | Stop the car              |
| `speed 150`    | Set motor speed to 150    |
| `dance`        | Perform dance movement    |

### Speed Control

The program uses 8-bit PWM:

```cpp
const int PWMResolution = 8;
```

Therefore, the motor speed can be controlled from:

```text
0 → 255
```

The default motor speed is:

```cpp
#define MOTOR_SPEED 200
```

and the turning speed is:

```cpp
#define TURNING_SPEED 150
```

## 📡 Bluetooth

The ESP32 is initialized with the Bluetooth device name:

```cpp
Dabble.begin("MyVoiceCar");
```

Therefore, **MyVoiceCar** is the Bluetooth name used by the vehicle.

## 💻 Software & Libraries

* **Arduino IDE**
* **ESP32 Board Package**
* **DabbleESP32 Library**
* **Dabble Terminal Module**
* **Embedded C/C++**

The program begins with:

```cpp
#define CUSTOM_SETTINGS
#define INCLUDE_TERMINAL_MODULE
#include <DabbleESP32.h>
```

The Terminal module is used to receive the voice-command text from the Dabble application.

## 🗂️ Project Structure

```text
Voice-Controlled-Car/
│
├── Voice_Controlled_Car.ino
├── README.md
│
└── images/
    ├── car.jpg
    └── circuit.jpg
```

## 🎯 Applications

* Educational robotics
* Embedded systems projects
* Voice-controlled vehicles
* Bluetooth-controlled robots
* Robotics demonstrations
* ESP32-based projects
* Wireless motor-control applications

## 🚀 Future Improvements

Possible future upgrades include:

* 📷 ESP32-CAM for live video streaming
* 🌐 Web-based vehicle control
* 📱 Custom Android application
* 🗣️ Improved voice recognition
* 🔋 Battery-level monitoring
* 📍 GPS-based tracking
* 🤖 Autonomous navigation as a future version

## 📚 Learning Outcomes

This project provides practical experience with:

* ESP32 programming
* Bluetooth communication
* DabbleESP32 library
* Voice-command processing
* L298N motor-driver interfacing
* DC motor control
* PWM speed control
* Direction control using GPIO
* Embedded-system development
* Basic robotics

## 👨‍💻 Author

**Dipan Debroy**

B.Tech — Electronics & Communication Engineering
Assam University, Silchar

---

⭐ **If you find this project interesting, consider giving the repository a star!**

> **Built with ESP32, electronics, and a passion for robotics. 🤖🚗**
