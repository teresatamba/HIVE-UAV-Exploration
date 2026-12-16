
[![release](https://img.shields.io/badge/%E2%80%A2%20release-v1.0-blue)](https://github.com/teresatamba/HIVE-UAV-Exploration)
[![Ubuntu 20.04 ROS Noetic](URL_GAMBAR_2)](URL_TUJUAN_2)
[![License](URL_GAMBAR_3)](URL_TUJUAN_3)
[![platform](URL_GAMBAR_4)](URL_TUJUAN_4)
[![platform](URL_GAMBAR_5)](URL_TUJUAN_5)

Welcome to **HIVE-UAV Exploration**, a modular autonomy stack for unmanned aerial vehicles 🛸. It combines simulation, sensing, 3D mapping, path planning, and flight control for autonomous navigation and unknown-space exploration.

**Author:** Teresa Tamba, National Taipei University of Technology (NTUT)  
**Contact:** t113999409@ntut.edu.tw  

If this project helps your research, please consider giving us a ⭐ on GitHub!

## News
* **2026-12-16:** Initial release of the simulation environment and autonomous navigation framework.

## Table of Contents
1. [The Autonomy Modules Introduction](#i-the-autonomy-modules-introduction)
2. [Installation Guide](#ii-installation-guide)
3. [Run Autonomy DEMO](#iii-run-autonomy-demo)
4. [Simulation](#iv-simulation)

## 🧩 I. The Autonomy Modules Introduction

Core packages inside this workspace:

- 🚀 **`autonomous_flight`**: Coordinates sensing, mapping, planning, and control for mission execution.
- 🗺️ **`global_planner`**: Computes high-level waypoints and frontier goals for unknown exploration.
- 🧭 **`local_planner`**: Generates short-horizon trajectories with real-time obstacle avoidance.
- 🧱 **`map_manager`**: Builds 3D occupancy grids and Euclidean Signed Distance Fields (ESDF).
- 👁️ **`onboard_detector`**: Tracks moving obstacles using depth cameras or LiDAR data.
- 🖥️ **`remote_control`**: Provides RViz layouts, goal markers, and visualization launch files.
- ⏱️ **`time_optimizer`**: Allocates smooth, dynamically feasible time profiles along paths.
- 🎯 **`tracking_controller`**: Executes position, velocity, and attitude tracking on quadrotors.
- 🛤️ **`trajectory_planner`**: Optimizes continuous B-spline and polynomial flight trajectories.
- 🎮 **`uav_simulator`**: Runs lightweight Gazebo and ROS physics simulations for UAV testing.

---

## ⚙️ II. Installation Guide

Tested on **Ubuntu 20.04 LTS** with **ROS Noetic** 🐧.

### 1. Prerequisites
Verify that **ROS Noetic (Desktop-Full)** is installed and sourced in your terminal:
```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 2. Install System & ROS Dependencies
Install OctoMap, MAVROS, Gazebo ROS packages, build tools, and GeographicLib datasets:
```bash
sudo apt update
sudo apt install -y \
    ros-${ROS_DISTRO}-octomap* \
    ros-${ROS_DISTRO}-mavros* \
    ros-${ROS_DISTRO}-vision-msgs \
    ros-${ROS_DISTRO}-gazebo-ros-pkgs \
    ros-${ROS_DISTRO}-gazebo-ros-control \
    python3-rosdep \
    build-essential \
    git

sudo bash /opt/ros/${ROS_DISTRO}/mavros/install_geographiclib_datasets.sh
```

### 3. Clone & Build the Workspace
Create a Catkin workspace, clone this repository with its submodules, resolve dependencies, and compile:
```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src

git clone --recursive https://github.com

cd ~/catkin_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y

catkin_make
# Tip: Use `catkin_make -j2` on systems with 8 GB RAM or less

echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
echo "source ~/catkin_ws/src/HIVE-UAV-Exploration/uav_simulator/gazeboSetup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🎮 III. Run Autonomy DEMO

Open **three separate terminal tabs** to run the simulation demo:

1. **Terminal 1 — Start Gazebo Simulator:**
   ```bash
   roslaunch uav_simulator start.launch
   ```

2. **Terminal 2 — Open RViz Visualizer:**
   ```bash
   roslaunch remote_control dynamic_navigation_rviz.launch
   ```

3. **Terminal 3 — Start Autonomous Flight:**
   * **Goal navigation & dynamic obstacle avoidance:**
     ```bash
     roslaunch autonomous_flight dynamic_navigation.launch
     ```
   * **Autonomous exploration in unknown environments:**
     ```bash
     roslaunch autonomous_flight dynamic_exploration.launch
     ```

> **💡 Tip:** Once the UAV hovers in RViz, select **2D Nav Goal** from the top toolbar and click-drag on the map to assign a destination.

---

## 🛸 IV. Simulation & Real Flight

Switch seamlessly between **Gazebo Simulation** and **Physical Hardware** (Pixhawk/PX4 paired with an onboard computer such as NVIDIA Jetson or Intel NUC).

### 🔄 Switching Branches
```bash
cd ~/catkin_ws/src/HIVE-UAV-Exploration/autonomous_flight
git checkout simulation   # Gazebo simulation mode
# OR
git checkout real_flight  # Real-world hardware mode
```

### Checklist Before Real-World Flight
Review and tune the following settings in `autonomous_flight/cfg/` and `tracking_controller/cfg/`:

- **Flight Controller (`mavros/px4.launch`):** Confirm `fcu_url` serial port (e.g., `/dev/ttyACM0` or `/dev/ttyTHS1`) and baudrate (`921600`).
- **Odometry Input (`odom_topic`):** Point to your VIO/SLAM or FCU odometry topic (e.g., `/vins_estimator/imu_propagate`).
- **Depth Camera (`depth_image_topic`):** Match your onboard RGB-D topic (e.g., `/camera/depth/image_rect_raw`).
- **Flight Boundaries (`map_size_x/y/z`):** Restrict workspace bounds to match your physical flight arena.
- **Controller Tuning (`tracking_controller`):** Calibrate `hover_thrust` and position/velocity gains gradually.

> **⚠️ Safety Note:** Validate every parameter change in Gazebo first, keep a manual RC transmitter active for instant override, and perform initial hardware flights inside a netted testing cage.
