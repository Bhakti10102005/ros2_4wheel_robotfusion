# 4-Wheel Robot with LiDAR (ROS2 Humble)

A 4-wheel robot designed in Autodesk Fusion, exported to URDF, and simulated in Gazebo Classic with a LiDAR sensor.

**Flow:** Fusion → URDF → RViz → Gazebo → LiDAR `/scan`

## Learning resource

Lectures 15 to 21 of this ROS2 course cover Fusion and URDF:
[ROS2 video lectures](PASTE_LINK_HERE)

Thanks to Aryan Jagustee for the course.

## Repository contents

| Folder | Contents |
|---|---|
| `robot_description` | URDF, meshes, launch and config files |
| `fusion` | Fusion drawing and demo video |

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
git clone PASTE_YOUR_REPOSITORY_URL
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
