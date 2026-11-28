<h1 align="center">BITBot2</h1>

<p align="center">
  <b>A differential-drive robot that navigates in two ways: following a path you draw on a camera feed, and driving itself with ROS 2 Nav2.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-ArUco-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Gazebo-Sim-F58113?style=flat-square" />
  <img src="https://img.shields.io/badge/ESP32-micro--ROS-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
</p>

<p align="center">
  <a href="#1-draw-a-path-opencv--aruco">Path following demo</a> ·
  <a href="#2-autonomous-navigation-nav2-in-gazebo">Nav2 demo</a> ·
  <a href="#system-architecture">Architecture</a>
</p>

> 🔒 **Source code is private.** BITBot2 is a research project under faculty supervision at BIT Mesra, and a paper is in preparation. The code will be released after publication.

---

## 1. Draw a path (OpenCV + ArUco)

<p align="center">
  <a href="media/bitbot2_opencv_path_following.mp4">
    <img src="media/bitbot2_opencv_preview.gif" width="560" alt="BITBot2 following a hand-drawn path" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (real robot, 45 s)</sub>
</p>

An overhead USB camera watches the floor. You draw a path in the OpenCV window with the mouse, and the robot drives along it.

- **Localisation:** an ArUco marker (`DICT_4X4_50`) on the robot's top plate gives its pixel position and heading in every frame. The known marker size converts pixels to centimetres.
- **Path tracking:** the drawn polyline is trimmed as the robot moves along it. The trimming uses the closest point on the polyline, not only its vertices, so the robot can join the path partway through.
- **Control:** a heading-error controller produces forward and turn commands. These are published as `TwistStamped` to `diff_drive_controller` with reliable QoS.
- **Actuation:** a custom `ros2_control` hardware interface converts wheel velocities to `/wheel_cmd`. The ESP32 receives them over **micro-ROS (WiFi/UDP)**, drives the motors through an L298N, and publishes encoder feedback on `/wheel_feedback`.

**Controls:** left mouse button draws the path, right mouse button clears it, `x` quits (the robot is sent a zero twist before the camera is released).

---

## 2. Autonomous navigation (Nav2 in Gazebo)

<p align="center">
  <a href="media/bitbot2_nav2_simulation.mp4">
    <img src="media/bitbot2_nav2_preview.gif" width="560" alt="BITBot2 navigating autonomously with Nav2 in Gazebo" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (Gazebo + RViz, 77 s)</sub>
</p>

The same robot description runs in Gazebo with a 360° GPU lidar. It maps an indoor world and then navigates to goal poses on its own.

| Stage | What runs |
|---|---|
| **Simulation** | Gazebo Sim world (`custom_world.sdf`), `ros_gz_bridge`, the same `diff_drive_controller` setup as the real robot |
| **Odometry fusion** | `robot_localization` EKF fuses wheel odometry with IMU yaw rate |
| **Mapping** | `slam_toolbox` (online async) builds the occupancy grid |
| **Localisation** | AMCL on the saved map |
| **Planning** | NavFn global planner with a simple smoother |
| **Control** | DWB local planner, voxel/obstacle and inflation costmap layers (robot radius 0.22 m) |
| **Recovery** | Spin, back-up, drive-on-heading and wait behaviours |
| **Goals** | RViz *2D Goal Pose*, waypoints, or the `nav2_simple_commander` script (`--x --y --yaw` from the terminal) |

---

## System architecture

```text
                    ┌──────────────── PC (ROS 2 Humble) ────────────────┐
 USB camera ──► OpenCV + ArUco ──► TwistStamped ──► diff_drive_controller
                                                         │
   Nav2 (sim) ──► cmd_vel ─────────────────────────────►─┘
                                                         ▼
                                      ros2_control hardware interface (C++)
                                                         │  /wheel_cmd
                    └────────────────────────────────────┼──────────────────┘
                                          micro-ROS (WiFi/UDP)
                                                         ▼
                              ESP32 (ESP-IDF): PID ─► L298N ─► N20 motors
                                    encoders + IMU ─► /wheel_feedback
```

## Repository layout

| Folder | What's inside |
|---|---|
| `opencv_bitbot2_ws/` | Python vision app: ArUco pose, path drawing, path planner, controller, ROS 2 publisher |
| `ros2_bitbot2_ws/` | `bitbot2_description` (URDF/xacro, Gazebo worlds, RViz), `bitbot2_hardware` (C++ `ros2_control` plugin), `bitbot2_bringup` (launch files, controllers, EKF, Nav2, SLAM configs) |
| `esp32_bitbot2_ws/` | ESP-IDF firmware: micro-ROS node, motor driver, encoders, PID, IMU, OLED display |

## Hardware

ESP32 dev board · L298N dual H-bridge · 2× N20 gear motors with encoders · IMU · OLED display · USB camera (overhead) · printed ArUco marker · caster wheel

---

<p align="center">
  <a href="../README.md">← All project demos</a>
</p>
