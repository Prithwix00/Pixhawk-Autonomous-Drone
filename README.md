# Autonomous GPS-Based Quadcopter Drone Using Pixhawk

## Project Overview

This project presents the design, assembly, configuration, calibration, and testing of an autonomous GPS-enabled quadcopter built using the Pixhawk Flight Controller.

The drone supports both manual flight and autonomous waypoint navigation through Mission Planner. It integrates GPS positioning, compass navigation, radio control communication, and multiple failsafe mechanisms to ensure safe and reliable operation.

The primary objective of this project was to build a stable, mission-capable drone capable of autonomous navigation while maintaining complete manual control when required.

---

## Repository Structure

```
Pixhawk-Drone-Project/
├── README.md
├── config/
│   └── flight-modes.md
├── diagrams/
│   ├── Pixhawk System Architecture.png
│   └── wiring diagram.jpg
├── docs/
│   ├── assembly_guide.md
│   ├── calibration_guide.md
│   └── wiring diagram.jpg
├── hardware/
│   └── components_list.md
├── images/
│   ├── back view.jpeg
│   ├── pixhawk image.jpeg
│   ├── side view.jpeg
│   └── top view.jpeg
├── mission_planner/
│   ├── parameters.md
│   ├── Standard Params.png
│   └── screenshots/
│       ├── fail safe caliberation.png
│       ├── frame.png
│       ├── gauges.png
│       ├── MS Home Interface.png
│       ├── params tuning.png
│       ├── path mapping.png
│       ├── radio caliberation.png
│       └── Standard Params.png
└── videos/
    └── flight_demo.mp4
```

---

# Key Features

- Autonomous Waypoint Navigation
- GPS-Based Positioning
- Return To Launch (RTL)
- Loiter Mode
- Altitude Hold
- FlySky Radio Control
- Mission Planner Integration
- Compass Navigation
- Battery Monitoring
- Radio Failsafe Protection
- Autonomous Mission Execution
- GPS Position Hold
- Real-Time Flight Monitoring

---

# Hardware Components

| Component | Quantity |
|------------|----------|
| Pixhawk Flight Controller | 1 |
| Brushless Motors | 4 |
| ESCs (Electronic Speed Controllers) | 4 |
| GPS Module (Neo-M8N) | 1 |
| Compass Module (Integrated with GPS) | 1 |
| FlySky FS-i6 Transmitter | 1 |
| FlySky iA6B Receiver | 1 |
| PPM Encoder | 1 |
| Power Module | 1 |
| LiPo Battery | 1 |
| Power Distribution Board | 1 |
| Quadcopter Frame | 1 |
| Propellers | 4 |
| Landing Gear | 1 Set |

See [Components List](hardware/components_list.md) for the full bill of materials and wiring details.

---

# System Architecture

![Pixhawk System Architecture](diagrams/Pixhawk%20System%20Architecture.png)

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

### Wiring Diagram

![Wiring Diagram](diagrams/wiring%20diagram.jpg)

---

# Hardware Setup

### Hardware Gallery

<table>
<tr>
<td align="center">
<img src="images/top%20view.jpeg" width="320"><br>
<b>Top View</b>
</td>

<td align="center">
<img src="images/pixhawk%20image.jpeg" width="320"><br>
<b>Pixhawk Connections</b>
</td>
</tr>

<tr>
<td align="center">
<img src="images/side%20view.jpeg" width="320"><br>
<b>GPS Module Installation</b>
</td>

<td align="center">
<img src="images/back%20view.jpeg" width="320"><br>
<b>Receiver Connections</b>
</td>
</tr>
</table>

---

# Flight Demonstration

The drone was successfully tested in both manual and autonomous flight modes.

### Flight Video

📹 Click below to view the flight test video:

[Flight Demonstration Video](videos/flight_demo.mp4)

---

# Flight Test Highlights

- Successful Takeoff
- Stable Hovering
- GPS Lock Verification
- Altitude Hold Testing
- Loiter Mode Testing
- Autonomous Waypoint Navigation
- Return To Launch (RTL)
- Safe Landing

---

# Flight Modes

See [Flight Modes Configuration](config/flight-modes.md) for switch assignments and detailed setup.

## Stabilize Mode

Provides self-leveling while allowing full manual control of roll, pitch, yaw, and throttle.

### Applications

- Manual Flight
- Initial Takeoff
- Flight Testing

---

## Alt Hold Mode

Automatically maintains altitude while allowing pilot-controlled movement.

### Applications

- Hovering
- Aerial Observation
- Stable Flight

---

## Loiter Mode

Uses GPS to hold the drone at a fixed geographical position.

### Applications

- Surveillance
- Observation
- Aerial Photography

---

## Auto Mode

Executes waypoint missions uploaded through Mission Planner.

### Applications

- Mapping
- Surveying
- Autonomous Navigation

---

## RTL (Return To Launch)

Automatically returns the drone to the launch location using GPS navigation.

### Trigger Conditions

- Manual RTL Selection
- Radio Signal Loss
- Battery Failsafe
- Emergency Recovery

---

# Mission Planner Configuration

The drone was configured using Mission Planner.

### Completed Configurations

- Firmware Installation
- Accelerometer Calibration
- Compass Calibration
- Radio Calibration
- ESC Calibration
- GPS Configuration
- Flight Mode Assignment
- Battery Monitoring
- Failsafe Configuration

See [Mission Planner Parameters](mission_planner/parameters.md) for the configured parameter set.

---

# Mission Planner Screenshots

<table>
<tr>
<td align="center">
<img src="mission_planner/screenshots/MS%20Home%20Interface.png" width="350"><br>
<b>Mission Planner Home Interface</b>
</td>

<td align="center">
<img src="mission_planner/screenshots/Standard%20Params.png" width="350"><br>
<b>Standard Parameters</b>
</td>
</tr>

<tr>
<td align="center">
<img src="mission_planner/screenshots/radio%20caliberation.png" width="350"><br>
<b>Radio Calibration</b>
</td>

<td align="center">
<img src="mission_planner/screenshots/fail%20safe%20caliberation.png" width="350"><br>
<b>Failsafe Configuration</b>
</td>
</tr>

<tr>
<td align="center">
<img src="mission_planner/screenshots/path%20mapping.png" width="350"><br>
<b>Waypoint Mission Planning</b>
</td>

<td align="center">
<img src="mission_planner/screenshots/frame.png" width="350"><br>
<b>Frame Configuration</b>
</td>
</tr>

<tr>
<td align="center">
<img src="mission_planner/screenshots/gauges.png" width="350"><br>
<b>Flight Gauges</b>
</td>

<td align="center">
<img src="mission_planner/screenshots/params%20tuning.png" width="350"><br>
<b>Parameter Tuning</b>
</td>
</tr>
</table>

---

# Documentation

Detailed project documentation is available below:

- [Assembly Guide](docs/assembly_guide.md)
- [Calibration Guide](docs/calibration_guide.md)
- [Flight Modes Guide](config/flight-modes.md)
- [Components List](hardware/components_list.md)
- [Mission Planner Parameters](mission_planner/parameters.md)

---

# Safety Features

## Radio Failsafe

Automatically activates RTL when transmitter communication is lost.

---

## Battery Failsafe

Triggers RTL when battery voltage falls below configured thresholds.

---

## GPS Recovery

Provides autonomous navigation and safe return functionality.

---

## Home Position Lock

Stores takeoff location for accurate Return-To-Launch operation.

---

# Project Workflow

1. Assemble Frame
2. Install Motors and ESCs
3. Mount Pixhawk
4. Connect GPS Module
5. Configure Receiver and PPM Encoder
6. Perform Sensor Calibration
7. Configure Flight Modes
8. Verify GPS Lock
9. Upload Mission Through Mission Planner
10. Execute Flight Tests

---

# Project Results

### Successfully Achieved

- Stable Manual Flight
- GPS Lock Acquisition
- Loiter Mode Functionality
- Altitude Hold Stability
- Autonomous Mission Execution
- Return To Launch Operation
- Safe Landing Procedures

---

# Future Enhancements

- Obstacle Avoidance System
- Computer Vision Integration
- Real-Time Object Detection
- AI-Based Navigation
- Drone Swarm Communication
- Telemetry Dashboard
- Live Video Streaming
- Autonomous Surveillance Missions

---

# Project Status

| Task | Status |
|--------|--------|
| Frame Assembly | ✅ Completed |
| Wiring | ✅ Completed |
| GPS Integration | ✅ Completed |
| Pixhawk Configuration | ✅ Completed |
| Radio Calibration | ✅ Completed |
| Compass Calibration | ✅ Completed |
| ESC Calibration | ✅ Completed |
| Mission Planning | ✅ Completed |
| Flight Testing | ✅ Completed |
| Autonomous Navigation | ✅ Verified |

---

# Author

**Prithwi RAJ Mal**

Drone Development • Embedded Systems • Pixhawk • Robotics • Autonomous Navigation
