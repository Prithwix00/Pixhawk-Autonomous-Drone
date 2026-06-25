# Assembly Guide

## Overview

This project is a Pixhawk-based autonomous quadcopter built using four brushless motors, four Electronic Speed Controllers (ESCs), a GPS module, a FlySky transmitter and receiver system, a PPM encoder, and Mission Planner for configuration and mission planning.

---

## Required Components

### Hardware Components

* Pixhawk Flight Controller
* Neo-M8N GPS Module
* FlySky FS-i6 Transmitter
* FlySky iA6B Receiver
* PPM Encoder
* 4 × Brushless Motors
* 4 × ESCs (Electronic Speed Controllers)
* Power Distribution Board (PDB)
* LiPo Battery (3S/4S)
* Power Module
* Quadcopter Frame (F450 or similar)
* Propellers (CW and CCW)
* Battery Straps
* Landing Gear

### Software

* Mission Planner
* USB Cable for Pixhawk
* Windows PC/Laptop

---

## Frame Assembly

### Step 1: Assemble the Frame

1. Assemble the quadcopter frame according to the manufacturer's instructions.
2. Ensure all arms are tightly secured.
3. Verify that motor mounting positions are rigid and vibration-free.

---

### Step 2: Install Motors

1. Mount one motor on each arm.
2. Secure motors using the appropriate screws.
3. Ensure motor wires are facing toward the center of the frame.

Motor numbering:

Motor 1 – Front Right (CW)

Motor 2 – Rear Left (CW)

Motor 3 – Front Left (CCW)

Motor 4 – Rear Right (CCW)

---

### Step 3: Connect ESCs

1. Mount one ESC on each arm.
2. Connect the three motor wires to each ESC.
3. Secure all connections using heat shrink tubing or cable ties.
4. Connect ESC power leads to the Power Distribution Board.

---

### Step 4: Install Power Distribution System

1. Mount the Power Distribution Board (PDB) at the center of the frame.
2. Connect all ESC power leads to the PDB.
3. Connect the battery connector to the PDB.
4. Verify correct polarity before connecting the battery.

---

### Step 5: Mount the Pixhawk

1. Install vibration-damping foam beneath the Pixhawk.
2. Mount Pixhawk exactly at the center of gravity.
3. Align the arrow on Pixhawk toward the front of the drone.
4. Secure using double-sided foam tape.

---

### Step 6: Connect Power Module

1. Connect the power module between battery and PDB.
2. Connect the power module signal cable to the POWER port on Pixhawk.
3. Verify LED indicators illuminate when battery is connected.

---

### Step 7: Connect ESC Signal Wires

Connect ESC signal outputs to Pixhawk MAIN OUT ports:

* MAIN OUT 1 → Motor 1
* MAIN OUT 2 → Motor 2
* MAIN OUT 3 → Motor 3
* MAIN OUT 4 → Motor 4

---

### Step 8: Connect GPS Module

1. Mount GPS on a raised mast.
2. Keep GPS away from power wires and ESCs.
3. Connect GPS cable to Pixhawk GPS port.
4. Connect compass cable to I2C port if integrated.

---

### Step 9: Connect Receiver and PPM Encoder

1. Connect FlySky receiver outputs to PPM encoder.
2. Connect PPM encoder output to RC IN on Pixhawk.
3. Power receiver through Pixhawk or external BEC.

Signal Flow:

FlySky Transmitter
→ FlySky Receiver
→ PPM Encoder
→ Pixhawk RC IN

---

### Step 10: Install Propellers

Important:

Propellers should be installed only after all calibrations are completed.

Motor directions:

* Motor 1: Clockwise (CW)
* Motor 2: Clockwise (CW)
* Motor 3: Counter Clockwise (CCW)
* Motor 4: Counter Clockwise (CCW)

Verify rotation direction before final installation.

---

## Wiring Summary

Battery
→ Power Module
→ Power Distribution Board

Power Distribution Board
→ ESC 1 → Motor 1
→ ESC 2 → Motor 2
→ ESC 3 → Motor 3
→ ESC 4 → Motor 4

Pixhawk
→ GPS Module
→ PPM Encoder
→ FlySky Receiver
→ ESC Signal Outputs

The hardware assembly is now complete.
