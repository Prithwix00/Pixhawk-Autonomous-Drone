# Mission Planner Parameters and Calibration Notes

## Flight Controller

* Flight Controller: Pixhawk
* Firmware: ArduCopter
* Ground Control Software: Mission Planner
* Frame Type: Quadcopter X Configuration

---

# Parameters Backup

The actual parameter file can be exported from:

Mission Planner → Config/Tuning → Full Parameter List → Save to File

Example:

```text
FRAME_CLASS,1
FRAME_TYPE,1
AHRS_GPS_USE,1
ARMING_CHECK,1
BATT_MONITOR,4
BATT_CAPACITY,10000
COMPASS_USE,1
GPS_TYPE,1
RTL_ALT,1500
LAND_SPEED,50
FS_THR_ENABLE,1
FS_BATT_ENABLE,2
```

Note:
The exact values depend on battery specifications, frame size, GPS model, ESC calibration, and flight tuning.

---

# Calibration Notes

## Accelerometer Calibration

Status: Completed

Procedure:

1. Connected Pixhawk to Mission Planner.
2. Selected Accelerometer Calibration.
3. Positioned drone in six orientations:

   * Level
   * Left Side
   * Right Side
   * Nose Up
   * Nose Down
   * Upside Down
4. Saved calibration values.

Purpose:

Ensures accurate attitude estimation and stable flight.

---

## Compass Calibration

Status: Completed

Procedure:

1. External compass enabled.
2. Live Calibration initiated.
3. Drone rotated through all axes.
4. Calibration completed successfully.

Purpose:

Provides accurate heading information for navigation and autonomous missions.

---

## Radio Calibration

Status: Completed

Equipment:

* FlySky FS-i6 Transmitter
* FlySky Receiver
* PPM Encoder

Procedure:

1. Powered transmitter.
2. Connected receiver to Pixhawk through PPM encoder.
3. Opened Radio Calibration.
4. Moved all sticks to full range.
5. Moved all switches through positions.
6. Saved calibration.

Channels Configured:

* Channel 1: Roll
* Channel 2: Pitch
* Channel 3: Throttle
* Channel 4: Yaw
* Channel 5: Flight Modes

---

## ESC Calibration

Status: Completed

Procedure:

1. Removed propellers.
2. Connected battery.
3. Entered ESC calibration mode.
4. Completed throttle range synchronization.

Purpose:

Ensures all motors respond equally to throttle commands.

---

## Motor Verification

Status: Completed

Motor Layout:

Motor 1 → Front Right

Motor 2 → Rear Left

Motor 3 → Front Left

Motor 4 → Rear Right

Verification:

* Motor numbering checked.
* Rotation directions verified.
* Propeller orientation confirmed.

---

## GPS Calibration and Verification

Status: Completed

GPS Module:

* Neo-M8N GPS

Verification:

* GPS lock acquired.
* Satellite count greater than 10.
* Home position established.
* Mission Planner map location verified.

Purpose:

Enables waypoint navigation, Return-To-Launch (RTL), and autonomous flight.

---

## Flight Modes Configured

* Stabilize
* Alt Hold
* Loiter
* RTL (Return To Launch)
* Auto Mission

---

## Failsafe Settings

Radio Failsafe:
Enabled

Battery Failsafe:
Enabled

Ground Control Station Failsafe:
Enabled

RTL configured as recovery action.

---

## Mission Planning

Waypoint missions created using Mission Planner.

Procedure:

1. Defined waypoints on map.
2. Assigned altitude values.
3. Uploaded mission to Pixhawk.
4. Verified mission execution in AUTO mode.

Capabilities:

* Autonomous waypoint navigation
* Position hold
* Return To Launch
* GPS-guided missions

---

# Safety Checklist

Before Every Flight

* Battery fully charged
* GPS lock available
* Compass healthy
* Receiver connected
* Flight modes verified
* Propellers secured
* Telemetry active
* Home location set
* Failsafe configured

Flight tests performed successfully after calibration and parameter verification.
