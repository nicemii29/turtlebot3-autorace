# Setup and execution

[Back to README](../README.md)

## Requirements

- Linux with a compatible ROS 2 distribution (e.g. Humble).
- Python, NumPy, OpenCV with GUI support, colcon, ROS 2 Python packages, std_msgs, sensor_msgs, geometry_msgs, launch, launch_ros and nav2_msgs.
- TurtleBot3 bringup and camera devices; a separately configured Nav2 stack and tunnel map for the tunnel module.

Install OpenCV, NumPy and the ROS 2 launch dependencies before building. Regenerate camera calibration data when using a different camera. Only load trusted calibration files.

## Build locally

Clone or extract the repository. Open a terminal at its root (the directory containing `src/`). Source your installed ROS distribution, then build the workspace. For example, for Humble:

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

Use the actual installed distribution if it is not Humble. The camera calibration file is read relative to the Python source. Use a symlink build so the camera calibration file remains accessible.

## Inspect camera inputs independently

Check USB camera numbering in a controlled environment. The camera nodes use OpenCV indices 0 and 2, which may not match your hardware.

```bash
ros2 launch core cameras.launch.py
ros2 topic list
ros2 topic hz /camera
ros2 topic hz /camera2
```

Run the calibration tool only if needed for your downward camera. It collects images in a local calibration_images directory using a 7 × 9 inner-corner checkerboard configuration.

```bash
ros2 run camera_ros calibration
```

## Inspect mission nodes

The launch file below starts the lane controller and six mission nodes; it does not launch a complete TurtleBot3 bringup or Nav2 stack.

Only proceed in simulation, or with the physical platform secured on blocks and wheel actuation disabled until topic behavior is verified. Multiple nodes can publish velocity messages; inspect and enforce command arbitration before enabling motion. Do not activate competing missions simultaneously.

```bash
ros2 launch core missions.launch.py
ros2 topic list
ros2 topic info /cmd_vel
```

For an isolated traffic-light test, with motion disabled, publish the activation message:

```bash
ros2 topic pub --once /traffic_light_state std_msgs/msg/Bool "{data: true}"
```

Start the central mission controller only after camera, mission and required Nav2 nodes are ready, and after validating state transitions and velocity arbitration with motion disabled.

```bash
ros2 launch core core.launch.py
```

The tunnel node additionally requires a map, working localization, navigation action server, transforms and correct initial/goal poses. The project includes the map in maps/map.yaml and maps/map.pgm, but not a tuned Nav2 configuration. With TurtleBot3 Nav2 installed, use an absolute path to the map when launching the external navigation stack, e.g. from the repository root:

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py map:="$(pwd)/maps/map.yaml"
```

Check goal handling and mission timing in simulation before enabling robot motion.
