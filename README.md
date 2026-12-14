# RoboChief

**An open-source holonomic robot built to move fast.**

RoboChief is a compact, affordable research platform with three omni wheels for **agile indoor robotics**. It
combines commodity hardware with a **ROS 2** software stack, for research on high-speed navigation, trajectory
control, multi-robot systems and autonomous logistics.

| | |
|---|---|
| Top speed | 8+ m/s |
| Acceleration | 4+ m/s² |
| Payload | 25 kg |
| Runtime | 8 h mixed use |
| Size | Ø 440 mm, 118 mm tall |

**[Project page](https://robochief.github.io)** · [Interactive 3D model](https://robochief.github.io/explore.html) · [Driving demo](https://robochief.github.io/demo.html)

## Where to start

You don't need a robot to try the software. Everything runs on ROS 2 Humble (Ubuntu 22.04).

| I want to... | Start with | You also need |
|---|---|---|
| see the robot navigate and dock in simulation | [robochief-nav2](https://github.com/robochief/robochief-nav2) | all the repositories below; its README lists every command |
| test my own code on a simulated robot | [robochief-gazebo](https://github.com/robochief/robochief-gazebo) | `robochief-ros2-control`, `robochief-description` |
| drive a real RoboChief | [robochief-ros2-control](https://github.com/robochief/robochief-ros2-control) | nothing else; it also runs without motors, on mock hardware |
| use the planner or controller in my own Nav2 setup | [robochief-nav2-plugins](https://github.com/robochief/robochief-nav2-plugins) | nothing else |
| view the robot model | [robochief-description](https://github.com/robochief/robochief-description) | nothing else |

**New here?** Follow the [installation steps of robochief-nav2](https://github.com/robochief/robochief-nav2#install),
then start the warehouse demo and set a goal in RViz:

```bash
ros2 launch robochief_nav2_bringup warehouse.launch.py
```

![RoboChief docking in the simulated warehouse](https://raw.githubusercontent.com/robochief/robochief-nav2/main/docs/docking.gif)

## How the repositories fit together

```mermaid
flowchart TD
    plugins["<b>robochief-nav2-plugins</b><br/>planner, controller, costmap layer"]
    nav2["<b>robochief-nav2</b><br/>decides where to drive"]
    control["<b>robochief-ros2-control</b><br/>turns velocities into wheel speeds"]
    robot(["Real robot"])
    gazebo["<b>robochief-gazebo</b><br/>simulated robot and warehouse"]
    description["<b>robochief-description</b><br/>robot model and meshes"]

    plugins -->|"included as submodule"| nav2
    nav2 -->|"/cmd_vel"| control
    control -->|"/odom, TF"| nav2
    control <-->|"CAN or USB"| robot
    control <-->|"simulated wheels"| gazebo
    description -->|"meshes and dimensions"| gazebo
```

The simulation uses the same drive controller as the real robot. Code that drives on `/cmd_vel` and reads `/odom`
has the same interface on both.

### [robochief-ros2-control](https://github.com/robochief/robochief-ros2-control): driving the robot

The base of the stack. It talks to the three motor controllers (VESC) over CAN or USB, converts `/cmd_vel` into
wheel speeds, and publishes odometry and the battery state. It also has the bringup launch file, gamepad driving,
and the guides for motor controller setup and calibration.

### [robochief-description](https://github.com/robochief/robochief-description): the robot model

The URDF/Xacro model with dimensions, joints and meshes. Use it to show the robot in RViz, to publish its TF tree,
or to add your own sensors and attachments.

### [robochief-gazebo](https://github.com/robochief/robochief-gazebo): the simulation

RoboChief in Gazebo Classic, in a warehouse, with a 2D lidar and a rear depth camera. Drive it on `/cmd_vel`, or
start it with the stock Nav2 configuration and AMCL or SLAM to compare against.

### [robochief-nav2](https://github.com/robochief/robochief-nav2): autonomous navigation

The complete navigation setup: configuration, behaviour trees and launch files for goals, waypoints, area coverage
and AprilTag docking, with an RViz panel to control them. It also has a lightweight demo that runs without Gazebo.

### [robochief-nav2-plugins](https://github.com/robochief/robochief-nav2-plugins): the navigation algorithms

The C++ plugins behind `robochief-nav2`: a planner for smooth spline paths, a controller that drives them as
time-optimised trajectories and swerves around obstacles, a controller for groups of robots carrying a load
together, and a costmap layer for motion capture. `robochief-nav2` already includes it as a submodule, so clone it
separately only for your own Nav2 setup.

## Current status

- **Simulation:** driving, navigation, waypoints, coverage and docking work without any hardware.
- **Real robot:** driving, odometry and point-to-point navigation work, tested at up to 5.2 m/s with motion capture
  for localization and obstacles. Docking and coverage have so far been tested in simulation only. You need a
  localization (for example AMCL, SLAM or motion capture) and an obstacle source of your own.
- **Hardware:** documentation and build instructions are in preparation.

> **Safety:** RoboChief is fast. Before driving a real robot, read the safety note in
> [robochief-ros2-control](https://github.com/robochief/robochief-ros2-control) and keep an emergency stop within reach.

## Questions and contributions

Report bugs and ask questions in the issues of the repository concerned. For anything else, contact
[Aaron Xavier](mailto:aaron.xavier@tu-dortmund.de) or [Karol Rösner](mailto:karol.roesner@tu-dortmund.de).

## License

The software is licensed under the Apache License 2.0. RoboChief is developed by TU Dortmund University and the
Fraunhofer Institute for Material Flow and Logistics.
