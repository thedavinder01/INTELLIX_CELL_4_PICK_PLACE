# INTELLIX CELL 4.0 — 6-DOF RTOS Pick & Place

Offline browser-based digital twin. Extract the ZIP and open `index.html` in Chrome or Edge. No external dependencies.

## Screenshots

**Overview — day mode, idle**
![Overview](01-overview.png)

**Motion demo — joint controls and RTOS task trace**
![Motion demo and RTOS scheduler](02-motion-demo.png)

**Auto sort mission in progress**
![Auto sort mid-mission](03-auto-sort.png)

**Night mode**
![Night mode](04-night-mode.png)

## Usage
- Pick an object and Box or Bucket; click **Pick & place**.
- **Auto sort all** routes cubes to Box and cylinders to Bucket.
- The automatic sequence uses inverse kinematics for a downward-facing tool, opens, approaches, grasps, lifts, moves, releases and retracts.
- Manual joint sliders, gripper buttons, orbit (drag), zoom (scroll), speed, motion demo, stop/reset and day/night themes are provided. Manual grasp requires the tool to be close to the object, pointing down, and closing around it.
- **Reset objects** returns all items to their initial locations and freezes the current commanded pose. Emergency stop freezes simulated motion; reset enables new commands.
- Task trace, joint targets/actuals, TCP coordinates, inventory and exportable logs update live.

## Model and limitations
The arm uses forward kinematics and a restricted downward-tool analytic IK. Grasp proximity, release gravity and approximate bin landing/stacking are simulated; no full rigid-body collision solver, path collision avoidance, motor dynamics or hardware control. Browser timing is not hard real-time. The retained ESP32 FreeRTOS firmware is an earlier scheduling/control example, not the new browser pick-and-place implementation; it has not been compiled or hardware-tested.

## Verification
Chromium test using accelerated virtual scheduler steps verified four sequential pick-and-place missions and final box/bucket counts (2 each). Browser JavaScript loaded without errors. 
