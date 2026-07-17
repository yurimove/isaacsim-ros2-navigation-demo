# Isaac Sim ↔ ROS 2 Navigation Demo

## Objective

Set up bidirectional communication between NVIDIA Isaac Sim and ROS 2, then control the Nova Carter robot using the ROS 2 Navigation Stack (Nav2).

## Environment

- Ubuntu 24.04
- ROS 2 Jazzy
- NVIDIA Isaac Sim 5.1
- Nova Carter Warehouse Scenario

## Features Demonstrated

- Launch Isaac Sim with the Nova Carter warehouse.
- Connect Isaac Sim with ROS 2.
- Launch the Navigation2 stack.
- Visualize the robot in RViz.
- Send navigation goals using Nav2 Goal.
- Autonomous path planning and navigation.

## Commands Used

```bash
cd ~/IsaacSim-ros_workspaces/jazzy_ws

source /opt/ros/jazzy/setup.bash

source install/setup.bash

ros2 launch carter_navigation carter_navigation.launch.py
```

## Demo

The attached video demonstrates the complete workflow, including launching the navigation stack, visualizing the robot in RViz, and autonomous navigation to user-defined goals.
