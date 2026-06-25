# Hardware Components List

## Project Title

**Autonomous GPS-Based Quadcopter Drone using Pixhawk Flight Controller**

---

# Overview

This drone is a Pixhawk-based quadcopter designed for manual and autonomous flight operations. The system integrates GPS navigation, Mission Planner waypoint missions, FlySky radio control, and safety failsafe mechanisms.

---

# Bill of Materials (BOM)

| Component                          | Quantity | Purpose                                                                                 |
| ---------------------------------- | -------- | --------------------------------------------------------------------------------------- |
| Pixhawk Flight Controller          | 1        | Main flight controller responsible for stabilization, navigation, and autonomous flight |
| Brushless Motors                   | 4        | Generate thrust and lift for flight                                                     |
| Electronic Speed Controllers (ESC) | 4        | Control motor speed based on Pixhawk commands                                           |
| FlySky FS-i6 Transmitter           | 1        | Remote control transmitter                                                              |
| FlySky Receiver (iA6B)             | 1        | Receives commands from transmitter                                                      |
| PPM Encoder                        | 1        | Converts receiver PWM signals into PPM signal for Pixhawk                               |
| GPS Module (Neo-M8N)               | 1        | Provides positioning and navigation data                                                |
| Compass (Integrated with GPS)      | 1        | Provides heading information                                                            |
| Power Module                       | 1        | Supplies regulated power to Pixhawk and monitors battery voltage/current                |
| LiPo Battery                       | 1        | Main power source for the drone                                                         |
| Power Distribution Board (PDB)     | 1        | Distributes battery power to ESCs                                                       |
| Quadcopter Frame                   | 1        | Structural body of the drone                                                            |
| Propellers (CW)                    | 2        | Clockwise rotating propellers                                                           |
| Propellers (CCW)                   | 2        | Counter-clockwise rotating propellers                                                   |
| Landing Gear                       | 1 Set    | Protects frame during landing                                                           |
| Battery Strap                      | 1        | Secures battery to frame                                                                |
| USB Cable                          | 1        | Used for Pixhawk configuration                                                          |
| Telemetry Module (Optional)        | 1        | Enables wireless communication with Mission Planner                                     |

---

# Flight Controller

## Pixhawk

The Pixhawk flight controller serves as the central processing unit of the drone.

### Responsibilities

* Flight stabilization
* Sensor fusion
* GPS navigation
* Waypoint mission execution
* Failsafe management
* Flight mode switching
* Motor control

### Connected Components

* GPS Module
* Compass
* Receiver
* PPM Encoder
* ESC Outputs
* Power Module

---

# Propulsion System

## Brushless Motors

### Quantity

4

### Function

Convert electrical energy into mechanical rotation to generate lift and thrust.

### Motor Layout

| Motor Number | Position    | Rotation                |
| ------------ | ----------- | ----------------------- |
| Motor 1      | Front Right | Clockwise (CW)          |
| Motor 2      | Rear Left   | Clockwise (CW)          |
| Motor 3      | Front Left  | Counter Clockwise (CCW) |
| Motor 4      | Rear Right  | Counter Clockwise (CCW) |

---

## Electronic Speed Controllers (ESC)

### Quantity

4

### Function

Regulate motor speed according to throttle commands received from Pixhawk.

### Connections

ESC Signal → Pixhawk MAIN OUT

ESC Power → Power Distribution Board

ESC Motor Output → Brushless Motor

---

# Navigation System

## GPS Module

### Model

Neo-M8N GPS

### Function

Provides:

* Latitude
* Longitude
* Altitude
* Ground Speed
* Satellite Information

### Features

* Waypoint Navigation
* Return To Launch (RTL)
* Loiter Mode
* Auto Missions

---

## Compass

### Function

Provides heading information used for navigation and orientation.

### Importance

Essential for:

* GPS navigation
* RTL
* Autonomous missions
* Direction estimation

---

# Radio Control System

## FlySky FS-i6 Transmitter

### Function

Allows pilot to manually control the drone.

### Controls

* Roll
* Pitch
* Yaw
* Throttle
* Flight Mode Selection

---

## FlySky Receiver

### Function

Receives radio signals from transmitter.

### Output

PWM Channels

Connected to PPM Encoder.

---

## PPM Encoder

### Function

Combines multiple PWM channels into a single PPM signal.

### Benefit

Reduces wiring complexity and simplifies Pixhawk receiver connection.

---

# Power System

## LiPo Battery

### Function

Primary energy source for the drone.

### Responsibilities

* Powers motors
* Powers Pixhawk
* Powers GPS and receiver

### Battery Parameters

Configured according to battery capacity and voltage specifications.

---

## Power Module

### Function

Provides:

* Voltage monitoring
* Current monitoring
* Regulated power to Pixhawk

### Safety Features

* Low battery monitoring
* Failsafe triggering

---

## Power Distribution Board (PDB)

### Function

Distributes battery power to all ESCs.

### Connections

Battery → PDB

PDB → ESCs

---

# Software Components

## Mission Planner

Mission Planner is used for:

* Firmware installation
* Sensor calibration
* Flight mode configuration
* Parameter tuning
* Mission planning
* Telemetry monitoring

### Configured Features

* Accelerometer Calibration
* Compass Calibration
* Radio Calibration
* ESC Calibration
* GPS Configuration
* Flight Modes
* Failsafe Settings

---

# Flight Modes Configured

| Flight Mode | Purpose                          |
| ----------- | -------------------------------- |
| Stabilize   | Manual stabilized flight         |
| Alt Hold    | Maintains altitude automatically |
| Loiter      | GPS position hold                |
| RTL         | Return to launch point           |
| Auto        | Executes waypoint missions       |

---

# System Architecture

```text
FlySky Transmitter
        │
        ▼
FlySky Receiver
        │
        ▼
PPM Encoder
        │
        ▼
Pixhawk Flight Controller
        │
 ┌──────┼──────┐
 │      │      │
 ▼      ▼      ▼
GPS   Compass  ESC Outputs
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
   ESC1      ESC2      ESC3
     │         │         │
 Motor1    Motor2    Motor3

               ESC4
                │
             Motor4
```

---

# Project Status

* Frame Assembly Completed
* Wiring Completed
* Sensor Calibration Completed
* GPS Configuration Completed
* Radio Calibration Completed
* ESC Calibration Completed
* Flight Testing Completed
* Mission Planning Completed
* Autonomous Navigation Verified

---

# Future Improvements

* Obstacle Avoidance System
* Computer Vision Integration
* Real-Time Object Detection
* Telemetry Dashboard
* Autonomous Surveillance Missions
* AI-Based Path Planning
