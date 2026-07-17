# Isaac Sim ↔ ROS 2 Navigation Demo

This repository documents my internship task demonstrating the integration of **NVIDIA Isaac Sim** with **ROS 2 Jazzy** using the **Nova Carter** robot and the **Navigation2 (Nav2)** stack.

---

# Objective

The objective of this task was to establish bidirectional communication between Isaac Sim and ROS 2, allowing the Nova Carter robot to autonomously navigate a warehouse environment using Nav2.

---

# Environment

- Ubuntu 24.04
- ROS 2 Jazzy
- NVIDIA Isaac Sim 5.1
- Nova Carter Warehouse Scenario

---

# Technologies

- ROS 2
- NVIDIA Isaac Sim
- Navigation2 (Nav2)
- RViz2
- AMCL
- LiDAR
- ROS 2 Bridge

---

# System Architecture

```
Isaac Sim
     │
ROS 2 Bridge
     │
Navigation2 (Nav2)
     │
RViz2
     │
Navigation Goal
     │
Planner
     │
/cmd_vel
     │
Nova Carter
     │
LiDAR / TF / Odometry
     │
ROS 2 Topics
```

---

# Launch Commands

```bash
cd ~/IsaacSim-ros_workspaces/jazzy_ws

source /opt/ros/jazzy/setup.bash

source install/setup.bash

ros2 launch carter_navigation carter_navigation.launch.py
```

---

# Features Demonstrated

- ROS 2 Bridge communication
- Navigation2 (Nav2)
- AMCL localization
- Path planning
- Autonomous navigation
- Obstacle avoidance
- RViz visualization

---

# Results

The Nova Carter robot successfully:

- Connected with ROS 2.
- Received navigation goals.
- Planned collision-free paths.
- Avoided obstacles using costmaps.
- Reached the target autonomously.

---

# Demo Video

🎥 **Watch the demo here:**

[![Isaac Sim ROS2 Navigation Demo](https://img.youtube.com/vi/j2UMK8u56Jo/maxresdefault.jpg)](https://youtu.be/j2UMK8u56Jo)

---

# Documentation

Additional setup instructions are available in:

`docs/setup.md`
