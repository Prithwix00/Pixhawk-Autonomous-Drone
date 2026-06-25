# Calibration Guide (Mission Planner)

## Initial Setup

1. Install Mission Planner on the computer.
2. Connect Pixhawk using USB cable.
3. Select the correct COM port.
4. Click Connect.

---

## Firmware Installation

1. Open Mission Planner.
2. Select Initial Setup.
3. Select Install Firmware.
4. Choose ArduCopter firmware.
5. Wait for installation to complete.

---

## Accelerometer Calibration

Purpose:
Calibrates drone orientation and leveling.

Procedure:

1. Open Initial Setup → Mandatory Hardware → Accel Calibration.
2. Click Calibrate Accel.
3. Place drone in six positions:

* Level
* Left Side
* Right Side
* Nose Down
* Nose Up
* Upside Down

4. Wait for successful completion message.

Expected Result:

Accelerometer calibration completed successfully.

---

## Compass Calibration

Purpose:
Provides accurate heading and navigation.

Procedure:

1. Open Compass section.
2. Enable external compass.
3. Click Live Calibration.
4. Slowly rotate drone on all axes.

Rotate:

* 360° Roll
* 360° Pitch
* 360° Yaw

5. Continue until progress reaches 100%.

Expected Result:

Compass offsets generated successfully.

---

## Radio Calibration

Purpose:
Maps transmitter stick inputs.

Procedure:

1. Turn ON FlySky transmitter.
2. Open Radio Calibration.
3. Click Calibrate Radio.
4. Move all sticks to full range.
5. Move all switches through positions.
6. Click Save.

Verify:

* Roll
* Pitch
* Throttle
* Yaw

respond correctly.

---

## Flight Mode Configuration

Configure modes using transmitter switches.

Recommended:

* Stabilize
* Alt Hold
* Loiter
* RTL
* Auto

Verify mode changes inside Mission Planner.

---

## ESC Calibration

Purpose:
Synchronizes throttle ranges.

Procedure:

1. Remove all propellers.
2. Disconnect battery.
3. Hold safety button.
4. Connect battery.
5. Wait for ESC calibration tones.
6. Lower throttle when prompted.
7. Wait for completion tones.

Expected Result:

All ESCs respond equally.

---

## Motor Test

Purpose:
Verify motor numbering and rotation.

Procedure:

1. Remove propellers.
2. Open Motor Test.
3. Test motors individually.

Verify:

Motor A = Front Right

Motor B = Rear Left

Motor C = Front Left

Motor D = Rear Right

Correct rotation directions if required.

---

## GPS Verification

Procedure:

1. Move drone outdoors.
2. Wait for GPS lock.
3. Verify at least 8–12 satellites.
4. Confirm HDOP below 2.

Expected Result:

Stable GPS position and heading.

---

## Failsafe Configuration

Recommended Settings:

* Radio Failsafe = RTL
* Battery Failsafe = RTL
* GCS Failsafe = RTL

This ensures safe recovery during signal loss.

---

## Pre-Flight Checklist

Before Every Flight:

✓ Battery fully charged

✓ GPS lock acquired

✓ Flight mode verified

✓ Compass healthy

✓ Receiver functioning

✓ Propellers secure

✓ Home position set

✓ No loose wiring

✓ Telemetry active

✓ Mission uploaded correctly

---

## Mission Planning

1. Open Flight Plan tab.
2. Select waypoints on map.
3. Set altitude for each waypoint.
4. Click Write WPs.
5. Verify route.
6. Arm vehicle.
7. Switch to AUTO mode.

The drone will autonomously follow the programmed mission and return according to failsafe configuration.
