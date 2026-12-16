# 🚁 TeTa UAV Autonomy Framework

Welcome to **HIVE-UAV Exploration**, a versatile and modular framework for autonomous unmanned aerial vehicles (UAVs) 🛸. This framework comprises distinct components (simulator, perception, mapping, planning, and control) to achieve autonomous navigation, unknown exploration, and target inspection.

👩‍💻 **Author**: Teresa Tamba  
📧 **Contact Email**: t113999409@ntut.edu.tw  

If you find this work helpful, kindly show your support by giving us a free ⭐️!

---

## 📑 Table of Contents
1. [The Autonomy Modules Introduction](#i-the-autonomy-modules-introduction)
2. [Installation Guide](#ii-installation-guide)
3. [Run Autonomy DEMO](#iii-run-autonomy-demo)
4. [Simulation & Real Flight](#iv-simulation--real-flight)

---

## 🧩 I. The Autonomy Modules Introduction

The functionality of each autonomy module included in this framework:

- 🚀 **`autonomous_flight`**: The high-level autonomous flight package integrating perception, mapping, planning, and control for various missions.
- 🗺️ **`global_planner`**: The global waypoint and frontier-based exploration planner library for autonomous robots.
- 🧭 **`local_planner`**: The local trajectory generation and real-time obstacle avoidance planner library.
- 🧱 **`map_manager`**: The 3D occupancy and ESDF volumetric mapping library for autonomous navigation.
- 👁️ **`onboard_detector`**: The dynamic obstacle detection and multi-object tracking algorithm using depth/LiDAR sensors.
- 🖥️ **`remote_control`**: The RViz configurations, interactive goal markers, and launch files for visualization and mission monitoring.
- ⏱️ **`time_optimizer`**: The optimal trajectory time-allocation library ensuring smooth and dynamically feasible flight.
- 🎯 **`tracking_controller`**: The nonlinear trajectory tracking controller (position, velocity, and attitude) for quadrotors.
- 🛤️ **`trajectory_planner`**: The B-spline and polynomial trajectory optimization library.
- 🎮 **`uav_simulator`**: The lightweight Gazebo/ROS-based physics and sensor simulator for UAVs.

---

### 2. Install System & ROS Dependencies

Install all required ROS packages (**OctoMap**, **MAVROS**, **Vision Msgs**, **Gazebo ROS**, and **GeographicLib** datasets) along with `rosdep` to ensure every package dependency is satisfied:

```bash
# Update package index
sudo apt update

# Install core UAV, mapping, perception, and simulation packages
sudo apt install -y \
    ros-\${ROS_DISTRO}-octomap* \
    ros-\${ROS_DISTRO}-mavros* \
    ros-\${ROS_DISTRO}-vision-msgs \
    ros-\${ROS_DISTRO}-gazebo-ros-pkgs \
    ros-\${ROS_DISTRO}-gazebo-ros-control \
    python3-rosdep \
    build-essential \
    git

# Install GeographicLib datasets (Required by MAVROS for global/local coordinate transforms)
sudo bash /opt/ros/\${ROS_DISTRO}/mavros/install_geographiclib_datasets.sh
```

---

### 3. Clone & Build the Workspace

Create a Catkin workspace, clone this repository along with its submodules (`.gitmodules`), install any remaining package dependencies via `rosdep`, and compile:

```bash
# 1. Create and enter the Catkin workspace
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src

# 2. Clone this repository recursively (includes all submodules)
git clone --recursive https://github.com

# (Optional) If you already cloned without --recursive, run:
# cd ~/catkin_ws/src/HIVE-UAV-Exploration && git submodule update --init --recursive

# 3. Automatically install any missing ROS dependencies
cd ~/catkin_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# 4. Build the workspace
catkin_make
# Note: On machines with <= 8GB RAM, use `catkin_make -j2` to prevent memory overflow

# 5. Source the workspace and Gazebo simulator environment permanently
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
echo "source ~/catkin_ws/src/HIVE-UAV-Exploration/uav_simulator/gazeboSetup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 🎮 III. Run Autonomy DEMO

Follow these steps to launch the autonomous navigation and unknown exploration demo in simulation. Open **three separate terminal tabs** and run the following commands:

1. **Terminal 1 — Launch the UAV Gazebo Simulator:**
   ```bash
   roslaunch uav_simulator start.launch
   ```

2. **Terminal 2 — Launch RViz Visualization:**
   ```bash
   roslaunch remote_control dynamic_navigation_rviz.launch
   ```

3. **Terminal 3 — Launch Autonomous Flight Node:**
   * **For Dynamic Obstacle Avoidance & Goal Navigation:**
     ```bash
     roslaunch autonomous_flight dynamic_navigation.launch
     ```
   * **For Autonomous Unknown Environment Exploration:**
     ```bash
     roslaunch autonomous_flight dynamic_exploration.launch
     ```

> **💡 Tip:** Once RViz opens and the drone hovers at its takeoff altitude, use the **2D Nav Goal** tool in the top toolbar to click and drag a target waypoint on the map.

---

## 🛸 IV. Simulation & Real Flight

This framework supports seamless switching between **Gazebo Simulation** and **Real-World Hardware Deployment** (e.g., Pixhawk/PX4 with an onboard companion computer such as NVIDIA Jetson or Intel NUC).

### 🔄 Switching Modes
Navigate to the `autonomous_flight` package to switch between branches or configuration profiles:
```bash
cd ~/catkin_ws/src/TeTa-UAV-Autonomy/autonomous_flight
git checkout simulation   # For Gazebo simulation
# OR
git checkout real_flight  # For physical UAV deployment
```

### Checklist for Real-World Flight
Before deploying on a physical drone, verify the following configurations inside `autonomous_flight/cfg/` and `tracking_controller/cfg/`:

| Component | Configuration File / Parameter | Description |
| :--- | :--- | :--- |
| **Flight Controller** | `mavros/px4.launch` (`fcu_url`) | Verify serial port (`/dev/ttyACM0` or `/dev/ttyTHS1`) and baudrate (`921600`). |
| **State Estimation** | `odom_topic` | Remap to your VIO/SLAM odometry topic (e.g., `/vins_estimator/imu_propagate` or `/mavros/local_position/odom`). |
| **Depth Sensor** | `depth_image_topic` | Match your onboard RGB-D camera topic (e.g., Intel RealSense `/camera/depth/image_rect_raw`). |
| **Safety Geofence** | `map_size_x`, `map_size_y`, `map_size_z` | Set strict bounding box limits for your indoor/outdoor flight test area. |
| **Controller Gains** | `tracking_controller` PID/geometric gains | Tune thrust hover percentage (`hover_thrust`) and velocity/position gains safely. |

> **⚠️ Safety Warning:** Always test new parameter configurations in Gazebo simulation first, keep a manual RC transmitter ready to switch back to **Position/Stabilize** mode at any time, and conduct initial real-flight tests in a netted flight arena.
