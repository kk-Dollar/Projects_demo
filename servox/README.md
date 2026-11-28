<h1 align="center">ServoX</h1>

<p align="center">
  <b>A 3D-printed, 3-DOF servo arm with a gripper, driven end to end by ROS 2: MoveIt 2 → ros2_control → micro-ROS over WiFi → ESP32 → servos.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/MoveIt_2-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-micro--ROS-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/kk-Dollar/ServoX"><b>Source code →</b></a>
</p>

---

## Demo

<p align="center">
  <a href="media/servox_moveit_demo.mp4">
    <img src="media/servox_preview.gif" width="300" alt="ServoX following MoveIt 2 plans" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (real hardware, 1 min 6 s)</sub>
</p>

MoveIt 2 plans a motion in RViz (on the monitor), and the real arm in front executes the same trajectory.

## What's happening

1. **Plan:** MoveIt 2 plans for the `arm` and `gripper` groups using named poses, joint goals or Cartesian xyz targets sent to a small C++ commander node.
2. **Control:** `ros2_control` trajectory controllers send joint commands to a **custom C++ hardware interface**, which publishes them on `/arm/command`.
3. **Transport:** the **micro-ROS** agent bridges those commands over WiFi/UDP to the ESP32.
4. **Actuate:** the ESP32 firmware clamps each command to the joint's limits, rate-limits motion in a 50 Hz loop for smooth movement, and drives SG90 servos through a PCA9685 PWM board. It publishes joint states back on `/arm/state`. If commands stop for 500 ms, the arm holds its position.

## Stack

| Layer | Tools |
|---|---|
| Planning | MoveIt 2, KDL kinematics, SRDF named poses |
| Control | ros2_control, custom `SystemInterface` plugin (C++) |
| Comms | micro-ROS over WiFi (UDP) |
| Firmware | ESP-IDF, FreeRTOS, PCA9685 over I²C |
| Hardware | 3D-printed arm, SG90 servos, ESP32 |

---

<p align="center">
  <a href="../README.md">← All project demos</a>
</p>
