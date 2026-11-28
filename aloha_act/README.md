<h1 align="center">ALOHA · ACT</h1>

<p align="center">
  <b>An Action Chunking Transformer (ACT) policy doing bimanual cube transfer on the ALOHA benchmark in MuJoCo, evaluated closed-loop with a real success rate.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/LeRobot-Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/ACT-Imitation_Learning-6E40C9?style=flat-square" />
  <img src="https://img.shields.io/badge/MuJoCo-gym--aloha-1F6FEB?style=flat-square" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/kk-Dollar/Robot-Imitation-Learning"><b>Source code →</b></a>
</p>

---

## Demo

<p align="center">
  <a href="media/aloha_act_eval.mp4">
    <img src="media/aloha_act_preview.gif" width="520" alt="ACT policy transferring a cube between two ALOHA arms" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (live closed-loop inference, 51 s)</sub>
</p>

The video is a live viewer running the policy episode after episode. The overlay shows the episode, the staged reward (touched → lifted → transferred → held by the other arm) and the running success rate.

## What's happening

- **Task:** `AlohaTransferCube-v0`. The right ViperX arm picks up the red cube, lifts it, and hands it to the left arm.
- **Policy:** ACT, about 51 M parameters. From the top camera image and the 14-dim joint state, it predicts a chunk of future actions at once, which keeps motion smooth and reduces compounding errors.
- **Evaluation:** closed-loop rollouts in `gym-aloha` (MuJoCo), with success taken from the environment's own `is_success` signal.

## Results

| Episodes | Success |
|---|---|
| 50 | 72 % |
| **500** | **83.0 %** (415 / 500), close to the published 87.6 % |

The remaining gap comes from running a newer MuJoCo (3.8.1) than the original evaluation used.

## The other track: OpenArm

The same repo has a research track that trains ACT for an OpenArm pick-up task. The policy reaches the cube but doesn't grasp it. The repo documents why: a render domain gap between the dataset's renderer and the simulator, plus behaviour-cloning covariate shift. Every other hypothesis was tested and ruled out.

## Stack

| Layer | Tools |
|---|---|
| Learning | PyTorch, Hugging Face LeRobot, ACT |
| Simulation | MuJoCo via `gym-aloha` / `dm-control`, headless EGL rendering |
| Training | Kaggle free-GPU notebook with checkpoint resume |
| OpenArm track | `openarm_mujoco`, dora-rs dataflow |

---

<p align="center">
  <a href="../README.md">← All project demos</a>
</p>
