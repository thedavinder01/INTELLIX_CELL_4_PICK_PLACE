
# 🤖 INTELLIX CELL 4.0
### 6-DOF Robotic Arm | RTOS-Based Simulation | Industrial Automation

![Version](https://img.shields.io/badge/Version-4.0-blue)
![Platform](https://img.shields.io/badge/Platform-Web-orange)
![Robotics](https://img.shields.io/badge/Robotics-6--DOF-green)
![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-red)
![Status](https://img.shields.io/badge/Status-Prototype-success)
![Mode](https://img.shields.io/badge/Mode-Offline-purple)

## 📌 Project Overview

**INTELLIX CELL 4.0** is an interactive, software-based digital twin of a six-degree-of-freedom (6-DOF) robotic arm designed to simulate industrial automation, robotic motion control, and intelligent pick-and-place operations.

The platform integrates robotic kinematics, RTOS-inspired task scheduling, automated material handling, and live operational monitoring within a unified browser-based simulation environment.

The project demonstrates the practical application of robotics, embedded systems, industrial automation, and real-time control concepts without requiring physical hardware.

---

## 🚀 Key Features

- Six-Degree-of-Freedom Robotic Arm
- Interactive Robotic Workcell Simulation
- Automated Pick-and-Place Operations
- Intelligent Object Sorting
- Forward and Inverse Kinematics
- RTOS-Inspired Task Scheduling
- Manual Joint Control
- Automated Gripper Mechanism
- Live Joint Position Monitoring
- Tool Center Point (TCP) Monitoring
- Adjustable Motion Speed
- Simulated Gravity and Object Handling
- Emergency Stop and Reset Controls
- Day and Night Interface Modes
- Live Task Execution Monitoring
- Inventory Management
- Exportable Operational Logs
- Offline Browser-Based Execution
- ESP32 FreeRTOS Firmware Reference

---

## 📸 Project Screenshots

### 01 — Industrial Workcell Overview

Interactive robotic workcell displaying the six-axis robotic arm, object inventory, control panel, and industrial operating environment.

![Workcell Overview](01-overview.png)

### 02 — Motion Control & RTOS Task Monitoring

Live robotic joint control, motion demonstration, and RTOS-inspired task execution monitoring.

![Motion Control](02-motion-demo.png)

### 03 — Automated Pick & Place Operation

Automated material handling and object sorting using inverse kinematics and mission sequencing.

![Auto Sorting](03-auto-sort.png)

### 04 — Night Mode Interface

Dark-themed industrial control interface designed for enhanced visual monitoring.

![Night Mode](04-night-mode.png)

---

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Operator Control Interface] --> B[Mission Controller]
    B --> C[RTOS-Inspired Scheduler]
    C --> D[Motion Control System]
    D --> E[Forward and Inverse Kinematics]
    E --> F[6-DOF Robotic Arm]
    F --> G[Gripper Control]
    G --> H[Object Handling]
    H --> I[Box and Bucket]
    C --> J[Live Telemetry]
    J --> K[Operational Logs]
```

---

## 🦾 Robotic Arm Configuration

| Axis | Joint Configuration |
|---|---|
| J1 | Base Rotation |
| J2 | Shoulder Movement |
| J3 | Elbow Movement |
| J4 | Wrist Rotation |
| J5 | Wrist Pitch |
| J6 | Tool Rotation |
| End Effector | Object Gripper |

---

## 🏭 Automated Pick & Place Workflow

The automated mission follows a structured sequence:

1. Object Selection
2. Destination Selection
3. Inverse Kinematics Calculation
4. Gripper Opening
5. Object Approach
6. Object Grasping
7. Vertical Lifting
8. Robotic Transportation
9. Object Release
10. Arm Retraction
11. Inventory and Log Updates

### Automatic Sorting Logic

| Object Type | Destination |
|---|---|
| Cube | Box |
| Cylinder | Bucket |

---

## 🖥️ Operating Modes

### Manual Control Mode

- Individual robotic joint adjustment
- Manual gripper operation
- Adjustable movement speed
- Interactive workspace navigation
- Live position monitoring

### Automatic Control Mode

- Automated object selection
- Pick-and-place mission execution
- Inverse kinematics-based movement
- Automatic object sorting
- Sequential mission execution
- Live inventory updates

### Emergency Control Mode

- Emergency motion stop
- System reset
- Object position restoration
- Mission interruption

---

## 📡 Live System Monitoring

The simulation provides live operational monitoring of:

| Parameter | Description |
|---|---|
| Joint Target | Commanded joint position |
| Joint Actual | Current simulated joint position |
| TCP Coordinates | Tool center point position |
| Task Trace | Simulated task execution activity |
| Gripper Status | Gripper operating condition |
| Object Inventory | Object and container tracking |
| Operational Logs | Recorded system events |
| Mission Status | Current pick-and-place operation |

---

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| HTML5 | Application Structure |
| CSS3 | Industrial User Interface |
| JavaScript | Simulation and Control Logic |
| ESP32 | Reference Embedded Platform |
| FreeRTOS | Reference Firmware and Scheduling Concepts |
| Forward Kinematics | Robotic Position Calculation |
| Inverse Kinematics | Automated Motion Calculation |
| Digital Twin | Virtual Robotic Environment |

---

## 📥 Installation & Execution

### System Requirements

- Google Chrome or Microsoft Edge
- Windows, Linux, or macOS
- Extracted project files

### Installation Steps

1. Download the project ZIP file.
2. Extract the ZIP file.
3. Open the project directory.
4. Locate the `index.html` file.
5. Open the file using Chrome or Edge.
6. Start controlling the robotic arm.

No external dependencies, package installation, server configuration, or internet connection are required.

---

## 🎮 Control Interface

| Control | Function |
|---|---|
| Pick & Place | Execute selected object-handling mission |
| Auto Sort All | Automatically sort available objects |
| Joint Sliders | Adjust robotic joint positions |
| Gripper Open | Open the gripper |
| Gripper Close | Close the gripper |
| Motion Demo | Demonstrate robotic movements |
| Speed Control | Adjust movement speed |
| Emergency Stop | Freeze simulated robotic motion |
| Reset | Restore command availability |
| Reset Objects | Restore initial object positions |
| Day/Night Mode | Switch interface appearance |
| Export Logs | Export operational data |
| Orbit | Rotate workspace viewing angle |
| Zoom | Adjust workspace viewing distance |

---

## 🔬 Technical Implementation

### Robotic Kinematics

The robotic arm implements forward kinematics and restricted analytical inverse kinematics for calculating joint positions and downward-facing tool orientations.

### Task Scheduling

The browser-based simulation incorporates RTOS-inspired task sequencing and live task visualization to demonstrate coordinated robotic operations.

### Object Handling

Object interaction is implemented through proximity-based grasping, simulated gravity, and approximate container landing and stacking.

### Embedded System Reference

The project includes an earlier ESP32 FreeRTOS firmware example demonstrating embedded scheduling and control concepts. The firmware is retained as a reference for future hardware integration.

---

## ✅ Verification & Testing

The browser simulation was tested using Chromium with accelerated virtual scheduler execution.

| Test Parameter | Reported Result |
|---|---|
| Sequential Pick & Place Missions | 4 Completed |
| Box Inventory | 2 Objects |
| Bucket Inventory | 2 Objects |
| JavaScript Execution | No Errors Reported |

---

## ⚠️ Current Limitations

- Browser-based scheduling is not deterministic hard real-time execution.
- Inverse kinematics are restricted to a downward-facing tool orientation.
- Full rigid-body physics and collision avoidance are not implemented.
- Motor dynamics and physical hardware control are not implemented.
- ESP32 FreeRTOS reference firmware has not been compiled or hardware-tested.
- Emergency stop functionality is limited to the virtual simulation environment.

---

## 🔮 Future Enhancements

- Artificial Intelligence Integration
- Computer Vision-Based Object Detection
- RFID-Based Object Identification
- Industrial Conveyor Belt Automation
- ESP32 Hardware Integration
- FreeRTOS-Based Physical Robot Control
- Industrial PLC Integration
- IoT-Based Remote Monitoring
- Collision Detection and Avoidance
- Automated Path Planning
- Multi-Robot Coordination
- Industrial Sensor Integration
- MQTT Communication
- Cloud-Based Monitoring Dashboard
- Hardware-in-the-Loop Testing
- Advanced Industrial Digital Twin Environment

---

## 🎯 Application Areas

- Industrial Automation
- Robotics Research and Development
- Embedded Systems Engineering
- Smart Manufacturing
- Industry 4.0
- Automated Material Handling
- Warehouse Automation
- Robotics Education
- Industrial Control Systems
- Digital Twin Technology

---

## 👨‍💻 Developer

**Davinder Singh**

Embedded Systems | Robotics | IoT | Software Development | Industrial Automation

- GitHub: https://github.com/thedavinder01
- LinkedIn: https://www.linkedin.com/in/davinder-singh-78123838b/
- YouTube: https://www.youtube.com/@thedavinder_01

---

## 🌟 Project Vision

INTELLIX CELL 4.0 aims to bridge the gap between software simulation and physical industrial robotics by providing an interactive platform for exploring robotic motion, embedded control, intelligent automation, and real-time system design.

---

**INTELLIX CELL 4.0 — Engineering the Future of Intelligent Automation.**

© 2026 Davinder Singh
