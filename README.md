# Line Follower Robot (LFR) – ESP32 V1 & Arduino Nano V2

An autonomous Line Follower Robot developed in two iterations, progressing from an ESP32-based prototype to a custom PCB-based implementation using Arduino Nano.

## Project Overview

This project focuses on designing and developing an autonomous Line Follower Robot capable of detecting and following a predefined path using an array of IR sensors.

The robot was developed in two versions, with improvements in hardware integration, sensor interfacing, PCB design and reliability.

## Version 1 – ESP32-Based LFR

The first version was developed using an ESP32 microcontroller.

- ESP32 as the main controller.
- 8-channel analog IR sensor array for line detection.
- Dual DC motor drive.
- Motor control using a motor driver.
- PID-based line-following algorithm.
- Software-based sensor interfacing and motor control.

### V1 Prototype

![ESP32 Line Follower Robot](lfr_v1.jpg)

## Version 2 – Arduino Nano-Based LFR with Custom PCB

The second version involved redesigning the electronics around an Arduino Nano and developing a dedicated PCB for improved hardware integration.

### Why Arduino Nano instead of ESP32?

One of the main challenges encountered in V1 was the limited availability of reliable analog input channels on the ESP32 for interfacing with the 8-channel IR sensor array.

Although the ESP32 provides multiple ADC-capable GPIOs, practical pin availability and ADC resource restrictions made it difficult to use all eight sensors reliably. Some ADC2 resources also conflict with Wi-Fi operation, introducing potential reliability issues.

To overcome these limitations, Arduino Nano was selected for V2 because it provides eight analog input pins (A0–A7), allowing the sensor array to be interfaced more straightforwardly.

The switch helped simplify sensor acquisition and avoid the ADC/Wi-Fi resource conflicts encountered during ESP32 development.

### V2 Hardware Improvements

- Arduino Nano as the main controller.
- Custom-designed PCB for component integration.
- Dedicated analog inputs for the 8-channel IR sensor array.
- Improved hardware organization and wiring.
- More straightforward sensor interfacing and debugging.

### V2 Prototype

![Arduino Nano LFR V2](lfr_v2.jpg)

## PCB Design

The custom PCB was designed to integrate the controller and robot electronics into a compact hardware platform.

### PCB Layout

![LFR PCB](lfr_pcb.jpg)

### PCB Schematic

![LFR PCB Schematic](lfr_pcb_sch.png)

## Mechanical Design

The robot chassis was designed for the LFR assembly and fabricated using 3D printing.

**3D Model:** [Download Chassis STL](chassis_lfr_final.stl)

## Robot Performance and Testing

The robot was tested to evaluate its line-following operation and overall hardware performance.

![LFR Performance](lfr_perf.jpg)

## Project Files

| File | Description |
|---|---|
| `chassis_lfr_final.stl` | 3D-printable robot chassis |
| `linefollower.zip` | PCB/project archive |
| `lfr_pcb.jpg` | PCB photograph |
| `lfr_pcb_sch.png` | PCB schematic |
| `lfr_perf.jpg` | Robot performance/testing |
| `lfr_v1.jpg` | ESP32-based V1 |
| `lfr_v2.jpg` | Arduino Nano-based V2 |

## Technologies and Tools

- **Microcontrollers:** ESP32, Arduino Nano
- **Sensors:** 8-channel analog IR sensor array
- **Control:** PID-based line following
- **Electronics:** Custom PCB design
- **Mechanical Design:** 3D modelling and STL fabrication
- **Programming:** Embedded C/C++ and Arduino framework

## Development Journey

The project demonstrates the transition from an ESP32-based prototype to a dedicated Arduino Nano-based PCB implementation, addressing practical hardware constraints and improving the overall integration of the robot.

---

**Project:** Line Follower Robot  
**Development:** V1 – ESP32 | V2 – Arduino Nano + Custom PCB
