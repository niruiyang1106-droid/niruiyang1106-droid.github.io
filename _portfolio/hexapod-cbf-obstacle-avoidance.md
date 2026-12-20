---
title: "CBF-Based Obstacle Avoidance for a Hexapod Robot"
excerpt: "18-DOF hexapod simulation and control platform with omnidirectional tripod gait, A* global planning, and CBF-QP reactive obstacle avoidance (May 2026 – Sep 2026)."
collection: portfolio
date: 2026-09-01
---

*May 2026 – Sep 2026*

## Overview

Developed an 18-DOF hexapod simulation and control platform using **Python** and **CoppeliaSim (V-REP)**; implemented omnidirectional tripod gait, **A\*** algorithm global path planning and waypoint tracking, and reactive obstacle avoidance combining **Control Barrier Functions (CBFs)** with **Quadratic Programming (QP)**.

## Technical Details

- Derived forward and inverse kinematics for the 3-DOF leg and established a unified foot position representation through coordinate transformations and the mounting geometry of all six legs.
- Built a control interface using the CoppeliaSim ZeroMQ Remote API; implemented tripod gait phase scheduling and swing/stance foot trajectories for forward, lateral and rotational motions.
- Represented the environment with a local occupancy grid, generated global paths and reference waypoints using A\* algorithm for navigation.
- Used a CBF-QP safety controller to adjust commanded velocity online, according to robot-obstacle distance from proximity sensors, for obstacle avoidance.

## Tools & Technologies

Python, CoppeliaSim (V-REP), ZeroMQ Remote API, Kinematics, A\* Path Planning, Control Barrier Functions (CBF), Quadratic Programming (QP)

## Demo Video

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/hexapod-cbf-demo.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/hexapod-cbf-demo.mp4">download the video (MP4)</a> instead.
</video>

<!-- Add GitHub repository link here when ready -->
<!-- Example:
- **Code:** [GitHub Repository](https://github.com/niruiyang1106-droid/<repo-name>)
-->
