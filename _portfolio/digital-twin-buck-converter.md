---
title: "Application of Digital Twin in Monitoring Power Electronic Converters"
excerpt: "Digital-twin model of a buck DC-DC converter using fourth-order Runge-Kutta and adaptive PSO for capacitor/inductor degradation estimation with <0.1% error (Jul 2024 – Apr 2025)."
collection: portfolio
date: 2025-04-01
---

*Jul 2024 – Apr 2025*

## Overview

Developed a digital-twin model of a buck DC-DC converter using the **fourth-order Runge-Kutta** method and **particle swarm optimization (PSO)** for capacitor and inductor degradation estimation, with parameter estimation error **below 0.1%** in **MATLAB/Simulink** simulations.

## Technical Details

- Modeled MOSFET switching behaviour and component parasitic parameters, built a discrete time numerical model based on fourth-order Runge-Kutta method, and compared its output voltage and inductor current against a MATLAB/Simulink reference model with PID control.
- Used adaptive PSO algorithm for parameter estimation under normal and degraded conditions.

## Tools & Technologies

MATLAB/Simulink, Python (NumPy, Matplotlib), Fourth-Order Runge-Kutta (RK4), Adaptive Particle Swarm Optimization (PSO), Incremental PI Control, Interactive Web Simulator

## Media & Links

- **Code:** [GitHub Repository](https://github.com/niruiyang1106-droid/digital-twin-buck-converter)
- **Interactive Demo:** [Live Digital Twin Simulator](https://niruiyang1106-droid.github.io/digital-twin-buck-converter/)
- **Simulation Results:**

![Digital Twin Estimation Results](/images/digital-twin-results.png)
