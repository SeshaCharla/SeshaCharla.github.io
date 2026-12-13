---
layout: page
title: "Multi-Rotor Actuator Robust Control, Identification, and Fault Diagnosis"
summary: "Developed FPGA back-EMF RPM sensing (MECC'22), actuator system identification (ACC'24), and adaptive robust control (MECC'24) for uncertainty rejection and fault diagnosis."
image: "/assets/motor-prop/motor-prop.png"
permalink: /research/motor-prop/
---

<img src="/assets/motor-prop/motor-prop.png" alt="Multirotor motor-propeller testbench and architecture">

## Objective
- Improve actuator dynamic response using real-time rotor angular velocity feedback.
- Use real-time parameter estimates to detect and diagnose actuator faults.

## Key Results
- Developed FPGA-based back-EMF RPM sensing (**MECC'22**), actuator system identification (**ACC'24**), and adaptive robust control (**MECC'24**).
- Identified and compensated for input uncertainty introduced by an unknown nonlinear filter in the ESC.
- Demonstrated convergence of real-time parameter estimates to true values under Persistence of Excitation (PE).
- Proposed a fault detection and isolation framework driven by shifts in parameter estimates.
- LabVIEW Code Repository: [MotorPropIO-Labview](https://github.com/SeshaCharla/MotorPropIO-Labview)

<img src="/assets/motor-prop/param_est.png" alt="Real-time parameter estimation convergence results">

## Implementation on NI-myRIO
- Used LabVIEW for I/O operations, signal processing, PWM generation, and the real-time control loop.
- Deployed cross-compiled C++ shared libraries (`.so`) for core estimation and control computations at every sampling instant.
- Implemented an interrupt-based RPM sensing algorithm.
- Offloaded RPM sensing onto the FPGA to reduce CPU interrupt overhead.

<img src="/assets/motor-prop/implementation.png" alt="NI-myRIO hardware implementation diagram">
