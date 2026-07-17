# Setup Guide

## Prerequisites

- Ubuntu 24.04
- ROS 2 Jazzy
- NVIDIA Isaac Sim 5.1

## Launch Procedure

Open a terminal:

```bash
cd ~/IsaacSim-ros_workspaces/jazzy_ws

source /opt/ros/jazzy/setup.bash

source install/setup.bash

ros2 launch carter_navigation carter_navigation.launch.py
```

Open Isaac Sim and load:

- Nova Carter Warehouse

Press **Play**.

Wait for RViz to launch.

Use **Nav2 Goal** in RViz to send the robot to a target location.
