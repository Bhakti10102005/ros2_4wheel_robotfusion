# 4-Wheel Robot with LiDAR (ROS2 Humble)

A 4-wheel robot designed in Autodesk Fusion, exported to URDF, and simulated in Gazebo Classic with a LiDAR sensor.

**Flow:** Fusion → URDF → RViz → Gazebo → LiDAR `/scan`

## Learning resource

Lectures 28 to 33 of this ROS2 course cover Fusion and URDF:
https://www.youtube.com/redirect?event=video_description&redir_token=QVBBeU1haVkwbF9OOUVsNzFiVWRVaFNqcEh6NHxBTnNnTVlRaFVfWXA3azlFTC1xTkt5VzFBbGdpVlNFQTladU9ZUVJrV1pBQU5XdHdJanFvR0lOMy1ZbjZVLUJabDZ4R3ZSLXprcng4ZWR5Rk1lZ1RqREJTcGZnUUVOWTNPWlgy&q=https%3A%2F%2Frobotry.in%2Fcourse%2Frobotics-and-ros2-easy-guide-free%2F&v=bfDPdywp1mA

Thanks to Aryan Jagustee for the course.

## Repository contents

| Folder | Contents |
|---|---|
| `robot_description` | URDF, meshes, launch and config files |
| `4wheel_robot.f3d` | Fusion drawing |

The `robot_description` package is created automatically when the model is exported as URDF. The LiDAR sensor was then added in `urdf/robot.gazebo`.

## Requirements

- Ubuntu with ROS2 Humble
- Gazebo Classic

```bash
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-xacro ros-humble-joint-state-publisher ros-humble-joint-state-publisher-gui
```

## Build

```bash
mkdir -p ~/my_robot/src
cd ~/my_robot/src
git clone https://github.com/Bhakti10102005/ros2_4wheel_robotfusion/tree/75ced0c2cf2a340b6bf0769d9c962a9aac5ea87c
cd ~/my_robot
colcon build
source install/setup.bash
```

## View in RViz

```bash
ros2 launch robot_description display.launch.py
```

## Simulate in Gazebo

```bash
ros2 launch robot_description gazebo.launch.py
```

1. Press **Play** in Gazebo.
2. Add a box near the robot.
3. In a second terminal, run `source /opt/ros/humble/setup.bash`, then `rviz2`.
4. Set **Fixed Frame** to `base_link`.
5. Add the `/scan` LaserScan topic and set **Reliability Policy** to **Best Effort**.
6. <img width="887" height="532" alt="Screenshot 2026-12-27 132425" src="https://github.com/user-attachments/assets/662e33da-1dd0-4725-bbab-f74e98a32af4" />

