# LeRobot SO-101: Real-Robot ACT Imitation Learning

This repository documents a real-robot imitation learning project on a **SO-101 single arm** using [Hugging Face LeRobot](https://github.com/huggingface/lerobot) (v0.5.1), **ACT (Action Chunking with Transformers)** policy training, dual-camera visual observation, and real-robot deployment/evaluation.

Built on Hugging Face LeRobot v0.5.1. The upstream source tree is retained for reproducibility. SO101-specific modifications, real-robot experiment notes, training/deployment workflow and evaluation history are the project-specific contributions documented in this repository. Upstream files keep their original Apache-2.0 headers and license (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).

## Project-specific contributions

The parts that are this project's own work, on top of upstream LeRobot:

- SO101 single-arm real robot
- leader–follower teleoperation
- front + wrist dual-camera data collection (50–100 episode datasets, 30 FPS)
- ACT / ResNet18 + CVAE, chunk_size = 100, training up to 500k steps
- real-robot ACT deployment with rollout logging (`eval_act_*` datasets)
- partial task success — honestly reported, no fabricated success rates
- generalization / narrow-distribution failure analysis

## Overview

- **Robot**: SO-101 single arm (6-DoF: shoulder pan/lift, elbow, wrist flex/roll, gripper)
- **Teleoperation**: SO-101 leader arm + follower arm
- **Cameras**: front camera (Intel RealSense D435) + wrist camera (generic USB camera, MJPG)
- **Policy**: ACT (ResNet18 backbone + CVAE), chunk_size = 100, n_action_steps = 100, single-arm 6D actions
- **Training**: up to 500k steps
- **Deployment**: real-robot closed-loop rollouts on the physical SO-101 arm

## Pipeline

```
Teleoperation (leader -> follower)
        ↓
Data Collection (dual camera, 30 FPS)
        ↓
LeRobot Dataset (v3.0)
        ↓
ACT Training (ResNet18 + VAE, chunk 100)
        ↓
Checkpoint
        ↓
Real-Robot Evaluation
```

## Hardware

- SO-101 single arm (leader + follower pair)
- Front camera: Intel RealSense D435 (640×480 @ 30 FPS)
- Wrist camera: generic USB camera (640×480 @ 30 FPS, MJPG)
- Follower on `/dev/ttyACM1`, leader on `/dev/ttyACM0`
- GPU workstation (CUDA) for training

Device mapping, motor IDs and camera wiring used in the original experiments are recorded in [docs/so101_project_notes.md](docs/so101_project_notes.md).

## Dataset

The historical project collected multiple SO-101 single-arm demonstration datasets (LeRobot dataset format v3.0, 30 FPS, front + wrist cameras, 50–100 episodes per dataset, task: *"Pick up the cube and place it in the target area."*).

The datasets, checkpoints, and eval rollouts are **not** included in this repository (they are multi-GB training assets). Only source, configs, commands, and documentation are published.

## ACT Configuration

Best-performing historical checkpoint:

```
Policy:            ACT (ResNet18 + VAE)
chunk_size:        100
n_action_steps:    100
Action space:      single-arm 6D (joint positions)
Observation:       front + wrist camera images, robot state
Training:          up to 500k steps, batch_size 32
```

## Real Robot Evaluation (honest results)

The ACT policy was successfully deployed on the real SO101 arm. Real-robot rollouts demonstrated **partial task success**. The experiments also exposed **generalization issues caused by a narrow demonstration distribution / overfitting**.

A representative observation from the original experiment notes was that **the first grasp could succeed while subsequent trials were less reliable**. No rigorous success-rate statistics were collected, so none are claimed here.

## Failure Analysis

The main lessons from this project:

- **Offline training success ≠ real-world robustness.** A policy that fits the training episodes can still fail quickly on the physical robot.
- **Narrow visual / trajectory distribution.** Demonstrations were collected with a consistent start pose and object position, so the policy overfit to that slice of the world.
- **Behavior-cloning overfitting.** Increasing training steps did not fix rollouts; the bottleneck was data diversity, not optimization.
- **Real-world distribution shift.** Small changes in lighting, cube position, or initial arm pose degraded performance noticeably.

The SO-101 experiments motivated later investigation into visual distribution shift and shortcut learning on subsequent robot platforms (separate later work, not part of this repository).

## Repository Structure

This repository contains the **complete LeRobot v0.5.1 source tree** so it can be cloned and installed as-is, plus the SO101-specific work on top of it.

> Based on Hugging Face LeRobot v0.5.1.
> The upstream source tree is retained for reproducibility.
> SO101-specific modifications, real-robot experiment notes,
> training/deployment workflow and evaluation history are the
> project-specific contributions documented in this repository.

```
├── README.md                   # this file (project README)
├── docs/
│   ├── UPSTREAM_README.md                     # the original Hugging Face LeRobot README
│   ├── SO101_ENGINEERING_NOTES.md             # sanitized engineering notes: wiring, commands, pitfalls
│   ├── SO101_SINGLE_ARM_ACT_HISTORY_AUDIT.md  # read-only history audit of the original project
│   └── so101_project_notes.md                 # original engineering notes (sanitized)
├── patches/
│   └── so101_modifications.patch              # full diff of this tree vs upstream LeRobot v0.5.1
├── src/lerobot/                # full upstream package incl. the few modified files
├── tests/                      # upstream test suite (+1 added test)
├── examples/, docs/, media/, docker/, benchmarks/   # upstream LeRobot v0.5.1 content
├── LICENSE / NOTICE            # Apache-2.0 (upstream LeRobot) + attribution
└── pyproject.toml, setup.py, Makefile, ...          # upstream packaging
```

The upstream README is preserved at [docs/UPSTREAM_README.md](docs/UPSTREAM_README.md); everything under `src/`, `tests/`, `examples/`, `docs/source/`, `media/`, `docker/`, and `benchmarks/` is upstream LeRobot v0.5.1 code (Apache-2.0, original headers retained) — it is **not** this project's own work. The project-specific parts are the modified files listed below, `docs/SO101_*`, and `patches/`.

### What was changed vs upstream, and why

| File | Change |
|---|---|
| `cameras/opencv/camera_opencv.py` | Tolerate cameras that report `False` on `set(...)` while applying params; retry transient `read()` failures (plain USB wrist camera) |
| `policies/factory.py` | Keep SmolVLA tokenizer path aligned with a local VLM directory for fully offline finetuning |
| `scripts/lerobot_teleoperate.py` | Default teleop FPS 60 → 30 to reduce load |
| `utils/visualization_utils.py` | Rerun init: dynamic free port, fallback from native viewer to web viewer, headless-aware |

## Training

On a clean LeRobot v0.5.1 environment with the dataset available locally:

```bash
lerobot-train \
  --policy.type=act \
  --policy.repo_id=<your_user>/act_so101_pick_cube \
  --policy.push_to_hub=false \
  --dataset.repo_id=<your_user>/so101_pick_cube \
  --output_dir=outputs/train/act_so101_pick_cube \
  --job_name=act_so101_pick_cube \
  --policy.device=cuda \
  --batch_size=32 \
  --steps=50000
```

(Original experiments ran this configuration up to 500k steps; see the audit report for the run history.)

## Deployment

Real-robot evaluation used `lerobot-record` with `--policy.path` pointing at the checkpoint's `pretrained_model` directory (the one containing `config.json`, not the training output root):

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --robot.cameras="{ front: {type: intelrealsense, serial_number_or_name: <serial>, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: '/dev/video6', width: 640, height: 480, fps: 30, fourcc: 'MJPG'}}" \
  --display_data=true \
  --dataset.repo_id=<your_user>/eval_act_$(date +%Y%m%d_%H%M%S) \
  --dataset.single_task="Pick up the cube and place it in the target area." \
  --dataset.num_episodes=10 \
  --dataset.episode_time_s=60 \
  --dataset.reset_time_s=30 \
  --dataset.fps=30 \
  --dataset.push_to_hub=false \
  --policy.path=outputs/train/act_so101_pick_cube/checkpoints/last/pretrained_model
```

Data collection and teleoperation commands are in [docs/so101_project_notes.md](docs/so101_project_notes.md).

## Safety

> **Real robot execution can cause hardware damage.** Before any rollout: verify calibration, joint limits, initial pose, and a working emergency stop. Keep the workspace clear. The commands above move real motors and should only be run by someone familiar with the hardware.

## Acknowledgments

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) — the upstream framework this project is built on (Apache-2.0).
- The ACT policy follows [Aloha: Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://tonyzhaozh.github.io/aloha/) (Zhao et al., 2023).
