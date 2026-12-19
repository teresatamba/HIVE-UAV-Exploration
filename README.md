# HIVE: Hierarchical Perception-Driven UAV Exploration

[![release](https://img.shields.io/badge/%E2%80%A2%20release-v1.0-blue)](https://github.com)
[![Noetic Ubuntu 20.04](https://github.com/teresatamba/HIVE-UAV-Exploration/actions/workflows/Ubuntu20.04-build.yaml/badge.svg)](https://ubuntu.com)
[![license](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com)
[![Linux platform](https://img.shields.io/badge/platform-linux--64-orange.svg)](https://ubuntu.com)
[![Linux platform](https://img.shields.io/badge/platform-linux--arm-brown.svg)](https://ubuntu.com)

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
5. [Write at the End](#v-write-at-the-end)

---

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

### 📹 Simulation Benchmark Demos

---

#### Part 1: Baseline Ablation (Without Visibility Constraint & Curiosity-Driven Gain)
The following baseline demonstrations show the exploration behavior across **Static Maze**, **Colonnade**, and **Underground Tunnel** **before** integrating the **Visibility Constraint** into the *Guided Kinodynamic Local Planner* and **Curiosity-driven Information Gain** into the *Zero-Shot Global Path Planner*:

* **1a. Baseline — Static Maze (30 × 40 × 2 m³)**



https://github.com/user-attachments/assets/76c25817-3106-4590-8a99-4fc65c7ac4c5



<p align="center">
  <em>
    <strong>Video 1a: Baseline Static Maze</strong> (blind corners & narrow hallways) <strong>before</strong> adding Visibility Constraint (Local Planner) and Curiosity-driven Information Gain (Global Planner).
  </em>
</p>


#### Part 2: Proposed Framework (With Visibility Constraint & Curiosity-Driven Gain)
The following demonstrations showcase the full **HIVE-UAV Exploration** performance **after** integrating the **Visibility Constraint** into the *Guided Kinodynamic Local Planner* and **Curiosity-driven Information Gain** into the *Zero-Shot Global Path Planner*:

* **2. Static Maze (30 × 40 × 2 m³)**


https://github.com/user-attachments/assets/dbd3f53b-66e8-4ad0-b284-f632b82ed611


<p align="center">
  <em>
    <strong>Video 2: Proposed HIVE-UAV Exploration in Static Maze</strong> with Visibility-Constrained Guided Kinodynamic Local Planning and Curiosity-driven Zero-Shot Global Path Planning.
  </em>
</p>

* **3. Dynamic Maze (30 × 40 × 2 m³)**



https://github.com/user-attachments/assets/fe285d26-a18e-4e9e-bef3-93155b9c9843

<!-- Drag & drop video .mp4 Dynamic Maze Anda di baris kosong ini -->

<p align="center">
  <em>
    <strong>Video 3: Proposed HIVE-UAV Exploration in Dynamic Maze</strong> navigating blind corners while avoiding moving pedestrians in real time.
  </em>
</p>

* **4. Dynamic Colonnade (32 × 15 × 2 m³)**



https://github.com/user-attachments/assets/92786578-3d38-4441-8e81-77d9e65997cb

<!-- Drag & drop video .mp4 Dynamic Colonnade Anda di baris kosong ini -->

<p align="center">
  <em>
    <strong>Video 4: Proposed HIVE-UAV Exploration in Dynamic Colonnade</strong> handling dense pillars, severe occlusions, and dynamic obstacles.
  </em>
</p>

* **5. Underground Tunnel (40 × 10 × 5 m³)**



https://github.com/user-attachments/assets/f2c44505-1e66-4927-bf39-e62b59ddbef1

<!-- Drag & drop video .mp4 Underground Tunnel Anda di baris kosong ini -->

<p align="center">
  <em>
    <strong>Video 5: Proposed HIVE-UAV Exploration in Underground Tunnel</strong> performing full 3D Z-axis navigation around multi-height obstacles (0.5–4.5 m).
  </em>
</p>


## 🛸 IV. Simulation

This framework includes a lightweight Gazebo and ROS simulation environment (`uav_simulator`) for testing autonomous navigation and unknown-space exploration safely.

### 🔄 Switch to Simulation Branch
Ensure the `autonomous_flight` package is checked out to the `simulation` branch:
```bash
cd ~/catkin_ws/src/HIVE-UAV-Exploration/autonomous_flight
git checkout simulation
```

### ⚙️ Simulation World & Sensor Configuration
You can customize the simulated environment, quadrotor dynamics, and onboard sensors inside `uav_simulator`:
- **Worlds (`uav_simulator/worlds/`):** Choose between Static Maze, Colonnade, Underground Tunnel, or Office benchmark environments.
- **Sensor Plugins (`uav_simulator/urdf/`):** Adjust RGB-D camera resolution, depth range, and LiDAR scan rates.
- **Environment Setup (`gazeboSetup.bash`):** Automatically exports Gazebo model and plugin paths when sourced in `~/.bashrc`.


---

## ✍️ V. Write at the End

This repository concludes my graduate research work at **National Taipei University of Technology (NTUT)**, and I would like to share it to contribute to the autonomous UAV research community. At the beginning, I truly felt the frustration as an autonomous robotics researcher due to the lack of a comprehensive, modular development framework. As a result, I hope this codebase provides fellow researchers with an accessible and easy-to-understand platform, allowing them to focus on algorithm and theory design rather than building the entire software pipeline from scratch. 

Meanwhile, this research and the developed framework are continuously evolving and can be further improved; thus, I am actively looking for collaborators in research and development to advance aerial robot autonomy. Please don't hesitate to reach out via email (`t113999409@ntut.edu.tw`) for potential collaboration!
