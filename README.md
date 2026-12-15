<h1 align="center">🎬 Project Demos</h1>

<p align="center">
  Demo videos of my robotics projects: real robots and simulations.<br/>
  Click a card to open the project page with the video, stack and architecture.<br/>
  <a href="https://kk-dollar.github.io/Projects_demo/"><b>▶ Watch them in the interactive player</b></a>
</p>

---

### 🤖 Mobile Robots

<p align="center">
  <a href="bitbot2/README.md#1-draw-a-path-opencv--aruco"><img src="assets/thumbnails/bitbot2_opencv.jpg" width="49%" alt="BITBot2: OpenCV path following" /></a>
  <a href="bitbot2/README.md#2-autonomous-navigation-nav2-in-gazebo"><img src="assets/thumbnails/bitbot2_nav2.jpg" width="49%" alt="BITBot2: Nav2 autonomous navigation" /></a>
</p>

| Project | What it shows | Stack | Code |
|---|---|---|---|
| [**BITBot2**](bitbot2/README.md) | Differential-drive robot that follows a hand-drawn path (OpenCV + ArUco) and navigates autonomously with Nav2 in Gazebo | ROS 2 · Nav2 · ros2_control · OpenCV · Gazebo · ESP32 · micro-ROS | 🔒 private (paper in progress) |

### 🦾 Manipulation

<p align="center">
  <a href="humanoid_arm/README.md"><img src="assets/thumbnails/humanoid_arm.jpg" width="49%" alt="Humanoid Arm: vision-guided pick, place and handover" /></a>
  <a href="car_painting_cell/README.md"><img src="assets/thumbnails/car_painting_cell.jpg" width="49%" alt="Car Painting Cell: UR10 on a gantry painting a car" /></a>
  <a href="servox/README.md"><img src="assets/thumbnails/servox.jpg" width="49%" alt="ServoX: 3-DOF arm driven by MoveIt 2" /></a>
</p>

| Project | What it shows | Stack | Code |
|---|---|---|---|
| [**Humanoid Arm**](humanoid_arm/README.md) | Bimanual OpenArm detects a cube with YOLOv8, grasps it, hands it from right to left and places it | ROS 2 · MoveIt 2 · MuJoCo · YOLOv8 · OpenCV · C++ | [repo](https://github.com/kk-Dollar/Humanoid_arm) |
| [**Car Painting Cell**](car_painting_cell/README.md) | UR10 on a 3-axis gantry paints a full car body with auto-generated, collision-checked spray paths (77 % coverage) | RoboDK · Python API · NumPy · trimesh | [repo](https://github.com/kk-Dollar/Car-painting-robot) |
| [**ServoX**](servox/README.md) | 3D-printed 3-DOF servo arm executing MoveIt 2 plans on real hardware via ros2_control and micro-ROS | ROS 2 · MoveIt 2 · ros2_control · micro-ROS · ESP32 · C++ | [repo](https://github.com/kk-Dollar/ServoX) |

### 🧠 Robot Learning

<p align="center">
  <a href="aloha_act/README.md"><img src="assets/thumbnails/aloha_act.jpg" width="49%" alt="ALOHA ACT: learned bimanual cube transfer" /></a>
</p>

| Project | What it shows | Stack | Code |
|---|---|---|---|
| [**ALOHA · ACT**](aloha_act/README.md) | Action Chunking Transformer doing bimanual cube transfer in MuJoCo: 83 % closed-loop success over 500 episodes | PyTorch · LeRobot · ACT · MuJoCo | [repo](https://github.com/kk-Dollar/Robot-Imitation-Learning) |

### ⚡ Mini projects

<p align="center">
  <a href="gesture_motor/README.md"><img src="assets/thumbnails/gesture_motor.jpg" width="49%" alt="Gesture Motor: finger count sets motor speed over WiFi" /></a>
</p>

| Project | What it shows | Stack | Code |
|---|---|---|---|
| [**Gesture Motor**](gesture_motor/README.md) | Raised fingers seen by a webcam set a DC motor's speed, sent over WiFi to an ESP32 with a 500 ms failsafe | MediaPipe · OpenCV · ESP32 · UDP · C++ | [repo](https://github.com/kk-Dollar/robomanthan_assignment) |

---

<p align="center">
  <a href="https://github.com/kk-Dollar">← Back to my GitHub profile</a>
</p>
