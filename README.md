# Med-IRA

Med-IRA is a hospital robot project with a complete 3D robot model, ROS-compatible URDF description, STL parts, assembled robot models, and project documentation.

## Contents

- `med_ira_description/` - ROS package files, URDF robot description, and mesh assets
- `med_ira_stl/` - Individual and assembled STL models
- `med_ira.urdf` - Top-level URDF robot description
- `My_Artifact/` - Project documentation, PDF, and HTML simulator artifact
- `med_ira_explainer.mp4` - Project explainer video

## ROS 2 / RViz2 / Gazebo Classic

The `med_ira_description` package is a ROS 2 package for RViz2 and Gazebo Classic.

Build it from a ROS 2 workspace:

```bash
mkdir -p ~/ros2_ws/src
cp -r /path/to/Med-IRA/med_ira_description ~/ros2_ws/src/
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

View the robot in RViz2:

```bash
ros2 launch med_ira_description display.launch.py
```

Spawn the robot in Gazebo Classic:

```bash
ros2 launch med_ira_description gazebo.launch.py
```

The Gazebo launch publishes `/med_ira/cmd_vel` for differential-drive control and publishes `/med_ira/scan` and `/med_ira/camera/image_raw` sensor topics.

## Project Files

The repository includes the robot chassis, wheels, caster wheels, motors, battery, driver board, medicine compartment, processing unit, communication module, robotic arms, touchscreen shell, microphone/speaker, head display, and camera beacon.
