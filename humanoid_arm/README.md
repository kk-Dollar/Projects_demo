<h1 align="center">Humanoid Arm</h1>

<p align="center">
  <b>Vision-guided bimanual pick, place and handover with an OpenArm humanoid in MuJoCo.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/MoveIt_2-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat-square" />
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/kk-Dollar/Humanoid_arm"><b>Source code →</b></a>
</p>

---

## Demo

<p align="center">
  <a href="media/humanoid_arm_handover.mp4">
    <img src="media/humanoid_arm_preview.gif" width="560" alt="OpenArm picks a cube, hands it over and places it" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (MuJoCo + MoveIt 2, 17 s)</sub>
</p>

## What's happening

1. **See:** an RGB-D chest camera runs a **YOLOv8** detector, trained on synthetic MuJoCo images, to find the cube. Depth back-projection and TF2 turn the detection into a 3D world pose.
2. **Grasp:** **MoveIt 2** plans the right arm to a hover pose. The right **wrist camera** refines the cube pose, then a Cartesian approach closes the gripper.
3. **Hand over:** the right arm moves to a handover pose computed from the left arm's live end-effector position. The left wrist camera finds the cube in the right hand and the left arm grasps it.
4. **Place:** the right hand releases and retreats, the left arm places the cube, and both arms return home.

Every phase has a timeout and aborts safely to home if planning or detection fails.

## Stack

| Layer | Tools |
|---|---|
| Robot | OpenArm v2: two 7-DOF arms with grippers |
| Simulation | MuJoCo + `mujoco_ros2_control` |
| Perception | YOLOv8n (Ultralytics), OpenCV, RGB-D back-projection, TF2, EMA smoothing |
| Planning | MoveIt 2 `move_group`, C++ `MoveGroupInterface` commander |
| Middleware | ROS 2 Humble |

---

<p align="center">
  <a href="../README.md">← All project demos</a>
</p>
