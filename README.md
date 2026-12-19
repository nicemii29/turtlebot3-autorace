# TurtleBot3 AutoRace

**ROS 2 autonomous driving with camera perception, LiDAR and mission-based control**  
IRC TurtleBot3 AutoRace · 2025–2026

We built a modular autonomous driving system for TurtleBot3 to navigate competition tracks with camera-based lane following, mission detection, LiDAR obstacle avoidance and Nav2-based tunnel navigation.

I organized and led the 2025 AutoRace preparation study and participated in the IRC AutoRace project. Our main challenge was to integrate different perception and control methods into a single ROS 2 mission sequence.

## Camera calibration

<p align="center">
  <img src="assets/undistort_compare.jpg" width="800" alt="Comparison of raw wide-angle camera image and corrected checkerboard image">
</p>

The wide-angle downward-facing camera is corrected using checkerboard calibration. Undistortion maps are computed once; subsequent frames are remapped and published as compressed images on `/camera`. A separate front-facing camera publishes on `/camera2`.

## System architecture

```mermaid
flowchart TD
    A["Downward camera /camera"] --> L["Lane following"]
    A --> P["Parking"]
    A --> T["Tunnel entrance"]
    B["Front camera /camera2"] --> S["Traffic light"]
    B --> I["Intersection"]
    B --> G["Level crossing"]
    C["2D LiDAR /scan"] --> O["Construction"]
    C --> N["External Nav2 stack"]
    T -->|"initial pose + navigation goal"| N
    S --> H["Mission state / lane mode"]
    I --> H
    G --> H
    P --> H
    O --> H
    T --> H
    K["Core mission sequencer"] --> H
    H --> L
    L --> V["/cmd_vel"]
    I --> V
    O --> V
    P --> V
    T --> V
    N --> V
    V --> R["TurtleBot3"]
```

Each mission is a ROS 2 node with a Boolean activation topic. Mission-specific logic returns control to lane following through `/lane_state` and `/lane_mode`. The central core node sequences all six missions and a final lane-following segment using Boolean state topics, completion callbacks and delayed activation timers. Individual mission nodes can also be tested manually. The implementation does not include a dedicated velocity arbiter.

## Implemented modules

| Package | Perception and control |
|---|---|
| [camera_ros](src/camera_ros) | Checkerboard calibration, image undistortion and compressed camera publishing |
| [lane_detection](src/lane_detection) | Perspective transform, Sobel magnitude, morphological dilation, connected components and steering |
| [traffic_light](src/mission/traffic_light) | HSV color segmentation and signal-driven lane activation |
| [intersection](src/mission/intersection) | Hough circle detection and brightness-based direction classification |
| [construction](src/mission/construction) | Front LiDAR distance threshold and timed obstacle-avoidance sequence |
| [parking](src/mission/parking) | White-pixel ratio in a region of interest and timed parking sequence |
| [level_crossing](src/mission/level_crossing) | Red-stripe segmentation, centroid-slope estimation and lane stop/resume signaling |
| [tunnel](src/mission/tunnel) | Sign detection, AMCL initial pose and Nav2 NavigateToPose action |
| [core](src/core) | Camera/mission launch files and automatic mission sequencing |

### Lane following

A trapezoidal image region is transformed into a 640 × 120 bird's-eye view. Gaussian filtering, Sobel gradients, dilation and connected-component filtering isolate line features. The controller estimates a contour-centroid position in the selected half of the image and reduces linear speed as the steering demand increases. A separate intersection mode lowers the control gains and speed.

### Mission control

Construction and parking use 0.1-second ROS timers to advance timed motion states. Tunnel traversal combines a camera-based entrance trigger with an external map-based Nav2 stack. Separating the motion states from sensor callbacks makes individual mission logic easier to tune.

### Tunnel map and mission sequencing

<p align="center">
  <img src="assets/tunnel_map.png" width="220" alt="Occupancy grid used for tunnel navigation">
</p>

For the tunnel, we use an [occupancy map](maps/map.pgm) and [map configuration](maps/map.yaml) with a resolution of 0.05 m/cell. The core coordinates the transition between camera-based driving and map-based navigation.

The intended sequence is traffic light → intersection → construction → parking → level crossing → tunnel → final lane following. Completion messages trigger the next phase; timed activation allows the robot to continue lane following between missions.

## Repository guide

- [Source packages](src) — nine ROS 2 Python packages, launch files and package tests.
- [Tunnel map files](maps) — PGM occupancy grid and YAML configuration.
- [Reproduction guide](docs/reproduction.md) — workspace setup and launch instructions.
- [Technical notes (Korean)](docs/technical-notes-ko.md) — algorithms, design decisions and lessons learned.

## Future work

- Adapt color thresholds to changing lighting conditions.
- Replace time-based parking and avoidance maneuvers with odometry-based motion feedback.
- Parameterize tunnel poses and Nav2 configuration for different tracks.
- Improve mission transitions, velocity command arbitration and final shutdown handling.

**Tools:** ROS 2 · Python · OpenCV · NumPy · Nav2 · TurtleBot3 · Jetson Orin NX (project hardware)
