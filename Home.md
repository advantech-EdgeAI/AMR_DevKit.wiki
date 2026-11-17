# 2D LiDAR Mapping and Navigation

This guide provides step-by-step instructions for implementing Simultaneous Localization and Mapping (SLAM) and autonomous navigation using the onboard 2D LiDAR on the Advantech AMR platform.

## Prerequisites

Before proceeding with the mapping and navigation setup, ensure your system meets the following requirements:

- **Advantech AMR DevKit**: Installed and properly configured on the Advantech MIC-732-AO. For setup instructions, refer to the [Advantech AMR DevKit](https://github.com/advantech-EdgeAI/AMR_DevKit) README.
- **Motion Firmware**: Updated to version `AMR50_V2.1.29` or later.

## Installation Guide

### 1. Install SLAM and Navigation Packages

Connect the MIC-732-AO to the internet and install the required ROS 2 Humble packages for mapping and navigation:

```bash
sudo apt update
sudo apt install -y \
    ros-humble-slam-toolbox \
    ros-humble-navigation2 \
    ros-humble-nav2-bringup
```

## Usage / Quick Start

### 1. Creating a Map (SLAM)

Ensure the lower-level chassis ROS 2 service container is running, then launch the hardware bringup and SLAM nodes in separate terminals.

- **Terminal 1: Start Hardware Bringup**

  ```bash
  ros2 launch amr_description bringup.launch.py
  ```

- **Terminal 2: Start SLAM Toolbox**

  ```bash
  ros2 launch amr_description slam.launch.py
  ```

Slowly move AMR around the environment. You will observe the map boundaries gradually expanding in RViz. Once the environmental features and boundaries are clearly defined, save the generated map to your workspace:
<img width="729" height="422" alt="image" src="https://github.com/user-attachments/assets/819aa9d2-b79c-4738-a594-c3179c33d850" />


```bash
mkdir -p /home/mic-732/ros2_ws/maps
ros2 run nav2_map_server map_saver_cli -f /home/mic-732/ros2_ws/maps/test_map
```

### 2. Autonomous Navigation

Ensure the lower-level chassis ROS 2 service container is running, then execute the following commands across separate terminals to initialize the navigation stack.

- **Terminal 1: Start Hardware Bringup**

  ```bash
  ros2 launch amr_description bringup.launch.py
  ```

- **Terminal 2: Launch Navigation Stack**

  ```bash
  ros2 launch amr_description navigation.launch.py map:=/home/mic-732/ros2_ws/maps/test_map.yaml
  ```

- **Terminal 3: Initialize Global Localization**

  ```bash
  ros2 service call /reinitialize_global_localization std_srvs/srv/Empty
  ```
User 2D Goal Pose in Rivz and AMR will move to destination.
<img width="749" height="424" alt="image" src="https://github.com/user-attachments/assets/67e52094-123b-4160-9bc8-10cbf1e8dc6a" />

 

⚠️ **Important Notice**

If the robot's initial pose in RViz does not align with its actual physical location on the map, use the **2D Pose Estimate** tool in the RViz toolbar to manually set the robot's correct position and orientation.
<img width="745" height="418" alt="image" src="https://github.com/user-attachments/assets/9bd0ea47-b323-47ef-bc66-cdd23960bee2" />

