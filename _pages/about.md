---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am **Ruiyang Ni**, an MSc student in Robotics at **The University of Manchester**. I earned my BEng in Electronic Science and Technology with First Class Honors from **Xi'an Jiaotong-Liverpool University (XJTLU)**.

My interests focus on **robotic motion planning and control**, **autonomous mobile manipulation**, and **power electronics**.

---

## Education

**The University of Manchester** — MSc in Robotics (Merit)  
*Sep 2025 – Dec 2026*

**Xi'an Jiaotong-Liverpool University** — BEng in Electronic Science and Technology (First Class Honors)  
*Sep 2021 – Jul 2025*

---

## Projects

### [CBF-Based Obstacle Avoidance for a Hexapod Robot](/portfolio/hexapod-cbf-obstacle-avoidance/)
*May 2026 – Sep 2026*

- **Outcome:** Developed an 18-DOF hexapod simulation and control platform using Python and CoppeliaSim (V-REP); implemented omnidirectional tripod gait, A\* algorithm global path planning and waypoint tracking, and reactive obstacle avoidance combining Control Barrier Functions (CBFs) with Quadratic Programming (QP).
- Derived forward and inverse kinematics for the 3-DOF leg and established a unified foot position representation through coordinate transformations and the mounting geometry of all six legs.
- Built a control interface using the CoppeliaSim ZeroMQ Remote API; implemented tripod gait phase scheduling and swing/stance foot trajectories for forward, lateral and rotational motions.
- Represented the environment with a local occupancy grid, generated global paths and reference waypoints using A\* algorithm for navigation.
- Used a CBF-QP safety controller to adjust commanded velocity online, according to robot-obstacle distance from proximity sensors, for obstacle avoidance.

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/hexapod-cbf-demo.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/hexapod-cbf-demo.mp4">download the video (MP4)</a> instead.
</video>

[Project details →](/portfolio/hexapod-cbf-obstacle-avoidance/) · [GitHub →](https://github.com/niruiyang1106-droid/hexapod-cbf-navigation)

### [Autonomous Mobile Manipulation System Based on Leo Rover](/portfolio/leo-rover-mobile-manipulation/)
*Oct 2025 – Apr 2026*

- **Outcome:** Integrated a Leo Rover mobile base, sensors and a myCobot arm to complete autonomous exploration, obstacle avoidance, object recognition, grasping and sorting in a 30 m² enclosed environment within 20 minutes, with a reported task success rate above 90%.
- Achieved coordinate transformation of target object from the camera frame to robot frame using `tf2`; implemented robotic pick-and-place tasks using MoveIt 2, leveraging RRT based motion planning for general manipulator movements.
- Validated the manipulator motion planning and execution process in Rviz2 and Gazebo.
- Integrated RPLiDAR with `slam_toolbox` to perform 2D Simultaneous Localization and Mapping (SLAM), visualizing LiDAR data and mapping results in RViz2.
- Designed a finite state machine (FSM) to coordinate navigation, object recognition, grasping, sorting and placement.
- Assembled and checked the RealSense camera, RPLiDAR and robotic arm and interfaces.

**System Demonstration**

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/leo-rover-demo.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/leo-rover-demo.mp4">download the video (MP4)</a> instead.
</video>

**Robot Operation Clip**

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/leo-rover-clip.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/leo-rover-clip.mp4">download the video (MP4)</a> instead.
</video>

[Project details →](/portfolio/leo-rover-mobile-manipulation/)

### [Application of Digital Twin in Monitoring Power Electronic Converters](/portfolio/digital-twin-buck-converter/)
*Jul 2024 – Apr 2025*

- **Outcome:** Developed a digital-twin model of a buck DC-DC converter using fourth-order Runge-Kutta method and particle swarm optimization (PSO) for capacitor and inductor degradation estimation, with parameter estimation error below 0.1% in MATLAB/Simulink simulations.
- Modeled MOSFET switching behaviour and component parasitic parameters, built a discrete time numerical model based on fourth-order Runge-Kutta method, and compared its output voltage and inductor current against a MATLAB/Simulink reference model with PID control.
- Used adaptive PSO algorithm for parameter estimation under normal and degraded conditions.

[Project details →](/portfolio/digital-twin-buck-converter/) · [GitHub →](https://github.com/niruiyang1106-droid/digital-twin-buck-converter) · [Live Demo →](https://niruiyang1106-droid.github.io/digital-twin-buck-converter/)

---

## Internship

**Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences**  
*Engineering Assistant | Jun 2026 – Sep 2026*

- Formulated rigid body dynamics equations for an exoskeleton using the Euler-Lagrange equation and developed a layered dynamics model comprising human skeleton and exoskeleton subsystems.
- Built a MATLAB-OpenSim simulation workflow and generated 30 individualized OpenSim human models from anthropometric data and body-segment parameters; evaluated the models through kinematic simulation and inverse dynamics analysis in OpenSim.
- Converted individualized OpenSim models to MuJoCo (MJCF) and checked segment masses, inertias, joint coordinate frames and motion consistency.

[View Experience page →](/experience/)

---

## Awards & Technical Skills

- **Award:** Provincial Third Prize, 3rd College Electrical and Electronic Engineering Innovation Competition.
- **Languages:** English – C1 (IELTS 7.0); Mandarin.
- **Simulation & Tools:** CoppeliaSim, Gazebo, Rviz2, OpenSim, MuJoCo, MATLAB/Simulink, PLECS.
