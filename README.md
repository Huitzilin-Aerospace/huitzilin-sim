# Huitzilin Aerospace: Simulation 
> ROS 2 and Gazebo architecture for autonomous wildfire combat UAVs.

## About the Project
This repository contains the simulation environment for **Huitzilin Aerospace**, an early-stage engineering initiative for autonomous UAV technology for wildfire combat. 

It provides a high-fidelity environment to test quadcopter flight dynamics and autonomous navigation algorithms before physical deployment.

<!-- Visual Helper -->

## Installation (End Users)
To run this simulation, you need an Ubuntu system with ROS 2 and Gazebo Harmonic installed.

**1. Create a workspace and clone the repository:**
```bash
mkdir -p ~/huitzilin_ws/src
cd ~/huitzilin_ws/src
git clone [https://github.com/Huitzilin-Aerospace/huitzilin-sim.git](https://github.com/Huitzilin-Aerospace/huitzilin-sim.git)
```
***2. Install ROS dependencies:***
```bash
cd ~/huitzilin_ws
rosdep install --from-paths src --ignore-src -r -y
```

***3. Build from the workspace:***
```bash
colcon build --symlink-install
```

## Developer Instructions
Understand that this workspace is divided into three packages:
* huitzilin_bringup: Contains the launch files and Gazebo bridge configurations.
* huitzilin_description: House the quacdopter URDF, RViz conrigurations and meshes.
* huitzilin_teleop: Contains the Python node that translates Twist messages into RPMs.
  
To launch the simulation environment:
```
source install/setup.bash
ros2 launch huitzilin_bringup huitzilin_gazebo.launch.xml
```
(This command initializes Gazebo, spawns the URDF mode, boots RViz2 and starts the teleop node)

## Contributor Expectations
We welcome contributions, particularly in optimizing the simulation.
* Please use **Conventional Commits** for all pull requests.
* Ensure all nodes and dependenecies are installed before submitting a PR.
* Do not push compiled binaries or .vscode databases.

## Known Issues
* Physics Engine Instability: Applying an instantaneous high RPM input can lead to segmentation fault. The physics semem somehow unrealistic.
* Teleop Tuning: The keyboard inputs are translated rigidly. A smoothing function is required for more organic flight control. 
* Lack of Flight Controller: The navigation is missing a proper flight controller, which is why the drone can only take off and land. PX4 implementation is expected in the next commit.
