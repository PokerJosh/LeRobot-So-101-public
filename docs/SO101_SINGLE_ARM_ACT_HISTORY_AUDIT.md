# SO101 单臂 ACT 历史项目只读审计报告

日期：2026-08-23 ｜ 方式：只读扫描（未修改/移动/删除任何文件，未 import 硬件模块，未操作 git 状态）

标记说明：**CONFIRMED** = 有直接文件/日志/数据证据；**LIKELY** = 强推断；**UNKNOWN** = 无证据。

---

## 1. 总时间线（CONFIRMED，来自 mtime 与日志）

| 时间 | 活动 | 位置 |
|---|---|---|
| ~2026-05 及以前 | SO100 时代，内部 LeRobot fork | [REDACTED-INTERNAL-REPO]（[REDACTED-INTERNAL-GIT-HOST] 内部仓库） |
| 2026-06-02→06-04 | lerobot v0.5.1 新栈，SO101 遥操作/采集，首次 ACT 训练 | code/git/lerobot |
| 2026-06-04→06-15 | ACT/SmolVLA 多轮训练（最高 500k 步），~44 次真机 eval 采集 | lerobot/outputs/train + HF cache <HF_USER>/ |
| ~2026-06-08 | so101_ros_teleop_project 克隆，ROS2 Jazzy teleop/相机/MoveIt 跑通（无策略推理） | so101_ros_teleop_project |
| 2026-06-11 | robot 仓库：ROS2 workspace，定点抓放 MVP | robot |
| 2026-06-16→20 | lerobot 工作树打包为 ACT.zip（22.5G，含 checkpoint + conda 环境） | code/git/ACT.zip |
| 2026-06-23 | SO101 三相机单臂数据采集（so101_single_demo_*） | HF cache local/ |
| 2026-08-21→22 | 转向 Piper：ACT 训练 + 带护栏真机部署 | piper_project + /path/to/outputs |

---

## 2. 候选项目清单

| 项目 | ROBOT | ARM_COUNT | ACT | REAL_ROBOT | 等级(0-5) |
|---|---|---|---|---|---|
| **code/git/lerobot** | SO101 | 单臂(6维) | YES(核心) | YES | **5**（有真机部分成功 demo） |
| piper_project | Piper | 单臂(7维) | YES | YES | 5（Piper，非 SO101） |
| so101_ros_teleop_project | SO101 | 单臂 | 仅上游脚手架 | YES(teleop/MoveIt) | 3（无本地 ACT 推理） |
| robot | SO101 | 单臂 | NO(MoveIt状态机) | YES | 4 |
| [REDACTED-INTERNAL-REPO] | SO100 | 单臂 | 有训练代码 | 历史上有(文档) | 本机 2 / 历史文档 4 |
| piper_safety_project | Piper | 单臂 | NO | 库 | 1 |
| vla_adaptation_project | Piper | 单臂 | NO | NO | 1（数据适配准备） |
| gs_playground | 仿真 | - | NO | NO | 0（未修改上游克隆） |

**结论：真正成功跑通的 SO101 单臂 ACT 项目 = `/path/to/workspace/code/git/lerobot`（LEVEL 5）**，act_so101_pick_cube 系列在真机上做过 eval，`makedown.md` 记录"第 1 次能抓，后面抓不住"（数据分布窄/过拟合）。全程无任何双臂(12/14维)资产。

---

## 3. 数据集清单（CONFIRMED）

### SO101 单臂训练数据（state/action = 6 维，CONFIRMED 单臂）
位于 `~/.cache/huggingface/lerobot/<HF_USER>/`，v3.0，30fps，任务 "Pick up the cube and place it in the target area."，相机 front+wrist (480x640)：
- `so101_pick_cube_20260604_201636` — 50 eps / 16,031 frames / 92M ← **makedown.md 确认用于首个 ACT 训练**
- `so101_pick_cube_20260611_210747` — 50 eps / 25,286 frames
- `so101_pick_cube_20260611_213714` — 50 eps / 30,676 frames（对应 500k 训练 run）
- `so101_pick_cube_20260612_164619` — 100 eps / 44,648 frames / 310M ← 最大精选集（lk_test 为其副本）
- `so101_pick_cube_20260612_115417` — 50 eps / 89,818 frames / 551M（frames 最多）
- 另有 ~10 个小数据集 + ~14 个空 stub
- SO101_SINGLE_ARM_DATASET = YES（全部）

### SO101 三相机采集（2026-06-23，local/）
`so101_single_demo_20260623_*`：8 个非空集（5 eps / 4489-4490 frames 各，27M-140M），相机 third_person+wrist+top，6 维。UNKNOWN：是否训练过（无对应 checkpoint）。LIKELY 为后来采集实验。

### eval 轨迹数据（CONFIRMED 真机 eval 证据）
- 33x `eval_act_*`（front+wrist）+ `eval_act_20260612_103452`（6,969 frames）— ACT 真机 rollout 录制
- 3x `eval_smolvla_*`（camera1/2）— SmolVLA rollout

### Piper 数据（非 SO101，略）
local/ 下 92 eps 正式集 + 派生集（当前项目，见前次审计）。

---

## 4. ACT checkpoint 清单（CONFIRMED，架构一致：act / chunk_size=100 / n_action_steps=100 / resnet18 / VAE / lr=1e-5）

位于 `/path/to/workspace/code/git/lerobot/outputs/train/`：
| Run | checkpoint 步数 | 对应 dataset | 备注 |
|---|---|---|---|
| act_so101_pick_cube | 20k-180k(9个)+last | ${HF_USER}/act_so101_pick_cube | |
| act_so101_pick_cube_0604 | 20k-500k(5个)+last | 同上 | **makedown.md 确认真机部署用的就是这个 run 的 last/pretrained_model** |
| act_so101_pick_cube_20260611_213714 | 500000 | so101_pick_cube_20260611_213714 | |
| act_so101_pick_cube_20260612_164619 | 20k-340k(17个)+last（日志显示跑到 ~354k/500k 中断） | so101_pick_cube_20260612_164619 | 最后一次 SO101 ACT 训练 |
| smolvla_so101_pick_cube | 2k, 500k | — | SmolVLA（非 ACT），3 相机 camera1/2/3 256x256 |

SINGLE/BIMANUAL = SINGLE（6 维）；每个 checkpoint ~207MB model.safetensors。ACT.zip(22.5G) 为以上全部的完整快照（~06-16 打包，LIKELY 为迁移训练服务器用）。

---

## 5. SO101 单臂 ACT 成功链（最核心结论）

```
SUCCESS CHAIN #1 (CONFIRMED)

数据采集链:
  so101_leader (/dev/ttyACM0) → so101_follower (/dev/ttyACM1)
  → 相机: laptop(D435 SN<realsense_serial>, 前方) + /dev/video6 (腕部)
  → lerobot-record (lerobot v0.5.1, 30fps)
  → Dataset: ~/.cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_201636 等
             (6维 state/action: shoulder_pan, shoulder_lift, elbow_flex, wrist_flex,
              wrist_roll, gripper; 单位与 SO100/SO101 常规一致，degree + gripper 归一化)

训练:
  脚本: lerobot-train (官方 CLI)
  命令: lerobot-train --dataset.repo_id=${HF_USER}/so101_pick_cube_... \
         --policy.type=act --steps=500000 ... (完整命令见 makedown.md §11)
  输出: lerobot/outputs/train/act_so101_pick_cube_0604/checkpoints/last/pretrained_model

真机部署:
  脚本: lerobot-record --policy.path=outputs/train/act_so101_pick_cube_0604/checkpoints/last/pretrained_model
  (CONFIRMED: makedown.md §12.3 记录; 33 个 eval_act_* 数据集为真机 rollout 录制回存)

结果: LEVEL 5（部分成功）
  "第 1 次能抓，后面抓不住" — makedown.md §13 明确记录，
  自我诊断为数据分布窄/过拟合。这是 SO101 ACT 真机效果的权威记录。

Demo 录像: 无独立 mp4 文件; demo 画面保存在 eval_act_* 数据集的 videos/chunk-*/ 内
```

---

## 6. 已验证可复用命令（来自 makedown.md，标记为 DOCUMENTED ONLY——文档记录完整但本机 shell history 未逐条核对）

```bash
# 遥操作
lerobot-teleoperate --teleop.type=so101_leader --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 --teleop.port=/dev/ttyACM0

# 采集
lerobot-record --dataset.repo_id=${HF_USER}/so101_pick_cube_$(date +%Y%m%d_%H%M%S) \
  --robot.type=so101_follower --teleop.type=so101_leader \
  --robot.port=/dev/ttyACM1 --teleop.port=/dev/ttyACM0 \
  --robot.cameras='{...}' (见 makedown.md 原文)

# 训练
lerobot-train --dataset.repo_id=${HF_USER}/so101_pick_cube_20260604_201636 \
  --policy.type=act --output_dir=outputs/train/act_so101_pick_cube_0604 --steps=500000

# 真机部署(eval)
lerobot-record --dataset.repo_id=${HF_USER}/eval_act_$(date ...) \
  --policy.path=outputs/train/act_so101_pick_cube_0604/checkpoints/last/pretrained_model ...
```

ROS 侧（practice_notes 记录，DOCUMENTED ONLY）：teleop.launch.py、cameras.launch.py（自制 local_cameras.yaml）、follower_moveit_demo.launch.py 均真机跑通过。

---

## 7. Calibration 与相机（CONFIRMED）

- 电机标定：`~/.cache/huggingface/lerobot/calibration/robots/so_follower/so101_single_follower.json` + `teleoperators/so_leader/so101_single_leader.json`（单臂 SO101 专用，6 关节含 gripper）。另有双臂版本若干。
- ROS 标定：`so101_ros_teleop_project/so101_bringup/config/hardware/lerobot_{follower,leader}_arm.json`（id 1-6, homing_offset, range）。
- 端口（makedown.md CONFIRMED）：leader=/dev/ttyACM0, follower=/dev/ttyACM1, 腕相机=/dev/video6, D435 SN=<realsense_serial>。
- SO101 训练数据相机 = 2 路（front 480x640 + wrist 480x640 @30fps）。6-23 采集实验为 3 路。
- 注意：piper/piper_safe 的 calibration 缓存为空（Piper 标定不在这台机器缓存里）。

---

## 8. Pre/Post-processing 链（对 Piper ACT 有参考价值，CONFIRMED 代码存在）

SO101 走官方 LeRobot 0.5.1 路径：dataset → policy_preprocessor（normalize, min-max）→ ACTPolicy.select_action（temporal ensemble, chunk 100/100）→ policy_postprocessor（unnormalize）→ 电机命令。lerobot-record --policy.path 自动加载 processor JSON。Piper 的 act_deploy_v2.py（2026-08-22，带护栏部署 + 14 次 rollout 日志）是更成熟的参考，含启动恢复、跟踪误差护栏。

---

## 9. 可复用性分类

### A. 强烈建议保留并复用
1. `code/git/lerobot/makedown.md` — 全套已验证命令 + 设备表 + 问题诊断（最高价值文档）
2. `~/.cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_*` 全部非空数据集
3. `code/git/lerobot/outputs/train/act_so101_pick_cube_*` 全部 checkpoint（尤其 0604 last 与 20260612_164619）
4. `~/.cache/huggingface/lerobot/calibration/.../so101_single_{leader,follower}.json`
5. `eval_act_*` 数据集（真机 rollout 记录，复盘用）
6. `piper_project` 的 act_deploy_v2.py 护栏部署模式（Piper/SO101 通用思路）

### B. 有参考价值
so101_ros_teleop_project（teleop/相机/MoveIt 实践笔记 + 自制 local_cameras.yaml、D435/AprilTag launch）；robot 仓库定点抓放状态机；[REDACTED-INTERNAL-REPO] 的相机补丁与中文采集指南；piper_safety_project 安全库；vla_adaptation_project 的 piper 适配配置。

### C. 官方/重复
gs_playground（未改克隆）；so101_ros_teleop_project 的上游推理/policy_server 代码（本地未用过）；piper_project 内嵌上游 lerobot 源码；<HF_USER>/lk_test（164619 的副本）。

### D. 废弃/失败/不确定
14 个空 dataset stub + 大部分空 eval stub；piper_demo_new_20260821_184850_v2_abandoned_partial_conversion；so100_test_prod_50times_0518（checkpoint 已不在本机，仅文档）；ACT.zip（内容与 lerobot/outputs 重复，22.5G，确认冗余后可归档机械盘）。

---

## 10. 空间统计（只读 du）

| 项 | 大小 |
|---|---|
| code/git/ACT.zip | 22G（与 lerobot/outputs 重复，LIKELY 可归档） |
| code/git/lerobot | 26G（含 outputs/train checkpoints 与内嵌 conda 环境 exit/） |
| code/git/gs_playground | 7.2G（未用） |
| /path/to/outputs (Piper) | ~14.7G |
| HF cache <HF_USER>/ (SO101) | 2.1G |
| HF cache local/ + 原始 Piper 图像 | ~30G |
