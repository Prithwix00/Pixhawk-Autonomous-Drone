# Flight Modes Configuration

## Overview

The drone is configured with multiple flight modes using the Pixhawk Flight Controller and Mission Planner software. These flight modes provide varying levels of manual control, stabilization, autonomous navigation, and safety functionality.

The flight modes are assigned to a three-position switch on the FlySky FS-i6 transmitter and can be changed during flight.

---

# Flight Mode Assignment

| Switch Position | Flight Mode | Purpose                               |
| --------------- | ----------- | ------------------------------------- |
| Position 1      | Stabilize   | Manual flight with automatic leveling |
| Position 2      | Loiter      | GPS-assisted position hold            |
| Position 3      | Auto        | Autonomous waypoint navigation        |
| Emergency       | RTL         | Return to Launch                      |
| Backup          | Alt Hold    | Altitude stabilization                |

---

# 1. Stabilize Mode

## Description

Stabilize mode is the primary manual flight mode. The Pixhawk automatically levels the drone while the pilot controls roll, pitch, yaw, and throttle.

## Features

* Self-leveling
* Pilot-controlled movement
* Fast response
* Suitable for manual operation

## Usage

Used during:

* Initial takeoff
* Manual flight operations
* Flight testing
* Pilot training

## Advantages

* Easy to control
* Stable flight characteristics
* Ideal for beginners

---

# 2. Alt Hold Mode

## Description

Alt Hold mode automatically maintains altitude while allowing manual horizontal movement.

## Features

* Automatic altitude maintenance
* Pilot-controlled roll, pitch, and yaw
* Reduced pilot workload

## Usage

Used when:

* Hovering at a fixed altitude
* Taking aerial photographs
* Monitoring specific locations

## Advantages

* Stable hovering
* Smooth altitude control
* Improved flight precision

---

# 3. Loiter Mode

## Description

Loiter mode uses GPS and compass data to hold the drone at a fixed geographical position.

## Features

* GPS position hold
* Automatic drift correction
* Automatic altitude maintenance

## Requirements

* GPS lock acquired
* Compass calibrated
* Sufficient satellite count

## Usage

Used for:

* Surveillance
* Observation missions
* Stable aerial photography
* Holding position during mission planning

## Advantages

* Minimal pilot input required
* Excellent stability
* Accurate position maintenance

---

# 4. Auto Mode

## Description

Auto mode enables fully autonomous flight using pre-programmed waypoints created in Mission Planner.

## Features

* Autonomous waypoint navigation
* Automatic altitude control
* Mission execution
* Automatic route following

## Mission Workflow

1. Create mission in Mission Planner
2. Upload waypoints to Pixhawk
3. Arm drone
4. Switch to Auto Mode
5. Drone follows mission automatically

## Applications

* Mapping
* Surveying
* Area inspection
* Autonomous navigation

## Advantages

* Repeatable flight paths
* Reduced pilot workload
* High mission accuracy

---

# 5. RTL (Return To Launch)

## Description

RTL automatically returns the drone to its takeoff location using GPS.

## Features

* Automatic return navigation
* Safe landing sequence
* Failsafe protection

## Trigger Conditions

RTL may activate when:

* Pilot selects RTL mode
* Radio signal lost
* Low battery condition
* Ground station communication failure

## RTL Sequence

1. Ascend to RTL altitude
2. Navigate to home location
3. Hover briefly
4. Land automatically

## Advantages

* Improved flight safety
* Recovery during emergencies
* Reduced risk of fly-away incidents

---

# Failsafe Configuration

## Radio Failsafe

Action:
RTL

Purpose:
Returns drone safely if transmitter signal is lost.

---

## Battery Failsafe

Action:
RTL

Purpose:
Protects battery from deep discharge.

---

## GPS Failsafe

Action:
RTL or Land

Purpose:
Ensures safe recovery during navigation issues.

---

# Flight Mode Verification Procedure

Before every flight:

1. Power on transmitter.
2. Connect battery.
3. Wait for GPS lock.
4. Verify flight modes in Mission Planner.
5. Toggle flight mode switch.
6. Confirm correct mode changes.
7. Perform control surface check.
8. Verify RTL operation.

---

# Recommended Flight Sequence

### Pre-Flight

* GPS Lock Acquired
* Battery Fully Charged
* Compass Healthy
* Home Position Set

### Takeoff

Flight Mode:
Stabilize

### Hover Test

Flight Mode:
Alt Hold

### Position Hold Test

Flight Mode:
Loiter

### Autonomous Mission

Flight Mode:
Auto

### Emergency Recovery

Flight Mode:
RTL

---

# Safety Notes

* Never engage Auto mode without GPS lock.
* Always test RTL before autonomous missions.
* Verify compass calibration before flight.
* Remove propellers during motor testing.
* Monitor battery voltage continuously.
* Confirm correct flight mode assignment before takeoff.

---

# Mission Planner Configuration

Path:

```text
Mission Planner
 └── Initial Setup
      └── Flight Modes
```

Configured Modes:

```text
Switch Position 1 → Stabilize
Switch Position 2 → Loiter
Switch Position 3 → Auto
Emergency Mode → RTL
Backup Mode → Alt Hold
```

---

# Operational Status

* Accelerometer Calibration Completed
* Compass Calibration Completed
* Radio Calibration Completed
* ESC Calibration Completed
* GPS Lock Verified
* Flight Modes Configured
* RTL Tested
* Autonomous Mission Tested
* Flight Ready
