---
title: "Autonomous Mobile Manipulation System Based on Leo Rover"
excerpt: "Integrated Leo Rover mobile base, RPLiDAR, RealSense camera, and myCobot arm for autonomous exploration, SLAM, and pick-and-place sorting with >90% task success rate (Oct 2025 – Apr 2026)."
collection: portfolio
date: 2026-04-01
---

*Oct 2025 – Apr 2026*

## Overview

Integrated a **Leo Rover** mobile base, sensors, and a **myCobot** arm to complete autonomous exploration, obstacle avoidance, object recognition, grasping and sorting in a **30 m²** enclosed environment within **20 minutes**, with a reported task success rate **above 90%**.

## Technical Details

- Achieved coordinate transformation of target object from the camera frame to robot frame using `tf2`; implemented robotic pick-and-place tasks using **MoveIt 2**, leveraging RRT based motion planning for general manipulator movements.
- Validated the manipulator motion planning and execution process in **Rviz2** and **Gazebo**.
- Integrated **RPLiDAR** with `slam_toolbox` to perform 2D Simultaneous Localization and Mapping (**SLAM**), visualizing LiDAR data and mapping results in RViz2.
- Designed a finite state machine (**FSM**) to coordinate navigation, object recognition, grasping, sorting and placement.
- Assembled and checked the RealSense camera, RPLiDAR and robotic arm and interfaces.

## Tools & Technologies

Leo Rover, myCobot, ROS 2, `tf2`, MoveIt 2, RRT Motion Planning, Gazebo, RViz2, RPLiDAR, `slam_toolbox`, RealSense Camera, FSM

## Demo Videos

### System Demonstration

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/leo-rover-demo.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/leo-rover-demo.mp4">download the video (MP4)</a> instead.
</video>

### Robot Operation Clip

<video controls playsinline preload="metadata" style="width: 100%; max-width: 720px; border-radius: 6px;">
  <source src="/files/videos/leo-rover-clip.mp4" type="video/mp4">
  Your browser does not support the video tag. You can <a href="/files/videos/leo-rover-clip.mp4">download the video (MP4)</a> instead.
</video>

<!-- Add GitHub repository link here when ready -->
<!-- Example:
- **Code:** [GitHub Repository](https://github.com/niruiyang1106-droid/<repo-name>)
-->
