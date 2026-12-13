---
layout: page
title: "Thesis Research: Diesel Engine Aftertreatment Diagnostics and Control"
summary: "Formulated an identifiable plug-flow reaction model, convex-optimization aging detection framework (MECC, JDSMC'26), and hierarchical MPC + nonlinear adaptive robust urea dosing controller with Cummins Inc."
image: "/assets/cummins/sys.png"
permalink: /research/cummins_project/
---

<img src="/assets/cummins/sys.png" alt="Diesel engine aftertreatment system overview">

### Problem
- Determine catalyst aging in-situ from on-road truck sensor data and design resource-constrained dosing controls.

### Objective
- Formulate an identifiable plug-flow reaction and discrete switched nonlinear model validated against real-world test-cell and truck data, paired with a statistical detection framework and hierarchical urea dosing controller.

### Requirements
- Parameter identifiability
- Robustness of aging signatures and fault detection mechanisms

<img src="/assets/cummins/SCR-ASC_ModelReduction_horizontal.png" alt="SCR-ASC model reduction diagram">

## Key Results

### Dynamic Modeling: Discrete Switched Nonlinear Model
- Achieved a two-fold prediction improvement compared to a standard CSTR model
- Captured the interplay between residence time and sampling rate
- Modeled catalyst saturation and desaturation regimes

<img src="/assets/cummins/automata.png" alt="Hybrid automata representation of catalyst saturation and desaturation">

### Parameter and State Estimation
- Formulated a nonlinear model that is linear in parameters
- Designed a state observer for catalyst storage
- Implemented saturated system identification using linear programming

<img src="/assets/cummins/aging.png" alt="Aging signature parameter separation">

### Aging Signatures &amp; Control
- Extracted saturated catalyst system parameters and constructed a statistical detection framework for catalyst aging using convex optimization (**MECC**, **JDSMC'26**).
- Synthesized a hierarchical urea dosing controller combining Model Predictive Control (MPC) and nonlinear adaptive robust control for resource-constrained embedded ECUs.

## Technical Areas &amp; Methods

### Statistical Signal Processing: Estimation and Detection
- Sum-of-Squares filtering
- Kalman Filtering
- Statistical Detection Theory
- Set Membership Filtering and Estimation

### System Identification
- Recursive Least-Squares
- Persistence of Excitation (PE) and Parsimony
- Closed-Loop System Identification

### Dynamic Modeling &amp; Nonlinear Control
- Discrete-time systems, small perturbation, and averaging in nonlinear systems
- First-principles and uncertainty modeling
- Stability of switched systems and handling parameter uncertainties
- Convex Optimization

### Tools &amp; Languages
- Python (analysis, signal processing, optimization, plotting)
- MATLAB (System Identification Toolbox)
- C++ (Eigen, CMake)

## Industry Collaboration
- Collaborated with the Aftertreatment Systems team at Cummins with bi-weekly technical presentations and reviews.
- Co-developed and submitted research proposals for 2024 and 2025 (~$120k annual grant).
