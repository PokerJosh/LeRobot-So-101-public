# LeRobot / SO101 使用汇总

本文档整理当前上下文里已经确认过的问题、最终结论、可直接运行的命令，以及已经踩过的坑，便于后续复用。

## 1. 当前已确认的设备映射

### 1.1 机械臂串口

- `leader`：`/dev/ttyACM0`
- `follower`：`/dev/ttyACM1`

更稳定的 `by-id`：

- `leader`：`/dev/serial/by-id/<leader_serial_by_id>`
- `follower`：`/dev/serial/by-id/<follower_serial_by_id>`

### 1.1.1 双机械臂串口

- `follower left`：`/dev/ttyACM1`
- `follower right`：`/dev/ttyACM2`
- `leader left`：`/dev/ttyACM0`
- `leader right`：`/dev/ttyACM3`

### 1.2 SO101 电机 ID

- `1` -> `shoulder_pan`
- `2` -> `shoulder_lift`
- `3` -> `elbow_flex`
- `4` -> `wrist_flex`
- `5` -> `wrist_roll`
- `6` -> `gripper`

### 1.3 相机映射

- 前视相机 `front`：Intel RealSense D435
- RealSense 序列号：`<realsense_serial>`
- 腕部相机 `wrist`：普通 USB 摄像头
- 当前可用节点：`/dev/video6`

## 2. 已确认的软件与代码结论

### 2.1 `camera_opencv.py` 已做兼容修改

已处理的问题：

- 某些摄像头在 `set width/height/fps/fourcc` 时返回 `False`，但实际参数已生效
- 普通 USB 摄像头偶发 `read` 失败

当前处理方式：

- 如果请求值和实际值一致，则仅打印 `warning`，不中断
- 增加读取重试，降低普通 USB 摄像头偶发失败导致的中断

### 2.2 普通 USB 摄像头稳定性一般

已验证现象：

- 不挂相机时，双臂遥操可稳定运行较长时间
- 挂普通 USB 摄像头后，更容易出现卡顿、读帧失败或不稳定

结论：

- 稳定性优先时，优先只用 D435
- 必须双相机时，`/dev/video6` 能用，但不如 D435 稳

## 3. 双相机遥操命令

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --robot.cameras="{ front: {type: intelrealsense, serial_number_or_name: <realsense_serial>, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: '/dev/video6', width: 640, height: 480, fps: 30, fourcc: 'MJPG'}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM0 \
  --teleop.id=leader \
  --fps=30 \
  --display_data=true \
  --display_compressed_images=true
```

## 3.1 双机械臂 SO101 命令整理

说明：

- 双机械臂机器人类型使用 `bi_so_follower`
- 双机械臂遥操作器类型使用 `bi_so_leader`
- 双臂校准文件不是一个总文件，而是左右臂各一份
- 如果校准时提示 `Press ENTER to use provided calibration file...`，按 `Enter` 是复用旧校准；输入 `c` 再回车才会重新进入 `middle` 校准流程

### 3.1.1 电机初始化

注意：

- `lerobot-setup-motors` 对双臂需要按单臂分别执行

```bash
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM1
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM2
lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM0
lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM3
```

### 3.1.2 双机械臂 follower 校准

```bash
lerobot-calibrate \
  --robot.type=bi_so_follower \
  --robot.id=bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM1 \
  --robot.right_arm_config.port=/dev/ttyACM2
```

重校准时：

- 左臂提示时输入一次 `c`
- 右臂提示时再输入一次 `c`

### 3.1.3 双机械臂 leader 校准

```bash
lerobot-calibrate \
  --teleop.type=bi_so_leader \
  --teleop.id=bimanual_leader \
  --teleop.left_arm_config.port=/dev/ttyACM0 \
  --teleop.right_arm_config.port=/dev/ttyACM3
```

重校准时：

- 左臂提示时输入一次 `c`
- 右臂提示时再输入一次 `c`

### 3.1.4 双机械臂遥操作

```bash
lerobot-teleoperate \
  --robot.type=bi_so_follower \
  --robot.left_arm_config.port=/dev/ttyACM1 \
  --robot.right_arm_config.port=/dev/ttyACM2 \
  --robot.id=bimanual_follower \
  --teleop.type=bi_so_leader \
  --teleop.left_arm_config.port=/dev/ttyACM0 \
  --teleop.right_arm_config.port=/dev/ttyACM3 \
  --teleop.id=bimanual_leader \
  --display_data=true
```

### 3.1.5 双机械臂采数

```bash
lerobot-record \
  --robot.type=bi_so_follower \
  --robot.left_arm_config.port=/dev/ttyACM1 \
  --robot.right_arm_config.port=/dev/ttyACM2 \
  --robot.id=bimanual_follower \
  --teleop.type=bi_so_leader \
  --teleop.left_arm_config.port=/dev/ttyACM0 \
  --teleop.right_arm_config.port=/dev/ttyACM3 \
  --teleop.id=bimanual_leader \
  --display_data=true \
  --dataset.repo_id=${HF_USER}/bimanual_so101_$(date +%Y%m%d_%H%M%S) \
  --dataset.single_task="Bimanual SO101 task" \
  --dataset.fps=30 \
  --dataset.num_episodes=50 \
  --dataset.episode_time_s=60 \
  --dataset.reset_time_s=30 \
  --dataset.streaming_encoding=true \
  --dataset.encoder_threads=2 \
  --dataset.push_to_hub=false
```

### 3.1.6 双机械臂校准文件位置

默认目录：

```bash
/path/to/hf_cache/huggingface/lerobot/calibration
```

实际文件通常是：

```bash
/path/to/hf_cache/huggingface/lerobot/calibration/robots/so_follower/bimanual_follower_left.json
/path/to/hf_cache/huggingface/lerobot/calibration/robots/so_follower/bimanual_follower_right.json
/path/to/hf_cache/huggingface/lerobot/calibration/teleoperators/so_leader/bimanual_leader_left.json
/path/to/hf_cache/huggingface/lerobot/calibration/teleoperators/so_leader/bimanual_leader_right.json
```

## 4. 采集数据命令

注意：

- `lerobot-record` 里应使用 `--dataset.fps=30`
- 不要写成顶层 `--fps=30`
- 动态时间戳应使用 `$(date +%Y%m%d_%H%M%S)`，不要写成 `${date +...}`

### 4.1 双相机采数

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --robot.cameras="{ front: {type: intelrealsense, serial_number_or_name: <realsense_serial>, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: '/dev/video6', width: 640, height: 480, fps: 30, fourcc: 'MJPG'}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM0 \
  --teleop.id=leader \
  --display_data=true \
  --display_compressed_images=true \
  --dataset.repo_id=${HF_USER}/so101_pick_cube_$(date +%Y%m%d_%H%M%S) \
  --dataset.single_task="Pick up the cube and place it in the target area." \
  --dataset.fps=30 \
  --dataset.num_episodes=50 \
  --dataset.episode_time_s=60 \
  --dataset.reset_time_s=30 \
  --dataset.streaming_encoding=true \
  --dataset.encoder_threads=2 \
  --dataset.push_to_hub=false
```

### 4.2 更稳的正式采数建议

如果更看重稳定性，建议关闭显示：

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --robot.cameras="{ front: {type: intelrealsense, serial_number_or_name: <realsense_serial>, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: '/dev/video6', width: 640, height: 480, fps: 30, fourcc: 'MJPG'}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM0 \
  --teleop.id=leader \
  --display_data=false \
  --dataset.repo_id=${HF_USER}/so101_pick_cube_$(date +%Y%m%d_%H%M%S) \
  --dataset.single_task="Pick up the cube and place it in the target area." \
  --dataset.fps=30 \
  --dataset.num_episodes=50 \
  --dataset.episode_time_s=20 \
  --dataset.reset_time_s=10 \
  --dataset.streaming_encoding=true \
  --dataset.encoder_threads=2 \
  --dataset.push_to_hub=false
```

## 5. 方向键、MobaXterm、VNC 的使用结论

### 5.1 方向键含义

- 在 `Recording episode N` 阶段按右方向键：结束当前 episode
- 在 `Reset the environment` 阶段按右方向键：结束 reset，进入下一条 episode
- `Esc`：停止整个采集

### 5.2 为什么有时像要按两次

因为录制和 reset 是两个阶段：

- 第一次右键：结束录制
- 第二次右键：结束 reset

### 5.3 MobaXterm 现象

MobaXterm 下常看到：

```text
^[[C
```

这通常只是右方向键的终端回显，不一定代表功能失效。

### 5.4 VNC 桌面结论

在 VNC 桌面中的终端运行时，方向键通常更容易正常工作，但要注意：

- 终端窗口必须有焦点
- 不要连续狂按
- 有时会有一点延迟

## 6. 数据存储位置

默认根目录：

```bash
/path/to/hf_cache/huggingface/lerobot
```

某次实际数据集目录示例：

```bash
/path/to/hf_cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_194412
```

主要内容：

- 表格数据：`data/chunk-000/file-000.parquet`
- 元数据：`meta/episodes/chunk-000/file-000.parquet`
- 数据集信息：`meta/info.json`
- 前视视频：`videos/observation.images.front/chunk-000/file-000.mp4`
- 腕部视频：`videos/observation.images.wrist/chunk-000/file-000.mp4`

## 7. “第二次采集没有相机数据”问题的最终结论

最终结论：

- 第二次采集并不是没有数据
- 多个 episode 默认可能共用同一个 MP4 文件
- 每个 episode 的视频时间段记录在 `meta/episodes/...parquet` 里

也就是说：

- `episode 0` 可能对应同一个 MP4 的前一段
- `episode 1` 可能对应同一个 MP4 的后一段

这不是丢数据，而是 chunk 化存储方式。

## 8. 打开 MP4 的命令

当前系统已确认可用：

```bash
xdg-open /path/to/hf_cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_194412/videos/observation.images.front/chunk-000/file-000.mp4
```

或：

```bash
gio open /path/to/hf_cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_194412/videos/observation.images.front/chunk-000/file-000.mp4
```

如需 `ffplay`：

```bash
sudo apt-get install -y ffmpeg
```

## 9. 录制数据回放

### 9.1 视频回放

直接打开视频文件即可，见上一节。

### 9.2 轨迹回放

`lerobot-replay` 是回放数据集中的动作轨迹，不是运行训练好的模型。

```bash
lerobot-replay \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --dataset.repo_id=${HF_USER}/so101_pick_cube_20260604_194412 \
  --dataset.episode=0
```

## 10. 为什么部署模型用 `lerobot-record` 而不是 `lerobot-replay`

区别如下：

- `lerobot-replay`
  - 回放已有数据集里的动作
  - 不做模型推理
  - 属于轨迹重播

- `lerobot-record --policy.path=...`
  - 连接相机和机器人
  - 实时运行模型推理
  - 同时记录新的评测数据
  - 属于模型部署/评测

## 11. ACT 训练命令

### 11.1 本机训练 ACT

注意：

- `lerobot-train` 必须显式写 `--policy.repo_id`
- 如果不想上传 Hugging Face，要加 `--policy.push_to_hub=false`

```bash
lerobot-train \
  --policy.type=act \
  --policy.repo_id=${HF_USER}/act_so101_pick_cube \
  --policy.push_to_hub=false \
  --dataset.repo_id=${HF_USER}/so101_pick_cube_20260604_201636 \
  --output_dir=outputs/train/act_so101_pick_cube \
  --job_name=act_so101_pick_cube \
  --policy.device=cuda \
  --batch_size=32 \
  --steps=50000
```

### 11.2 tmux 后台训练

创建会话：

```bash
tmux new -s lerobot
```

重新进入：

```bash
tmux attach -t lerobot
```

退出但不终止训练：

```text
Ctrl+b d
```

删除会话：

```bash
tmux kill-session -t lerobot
```

关闭全部 tmux：

```bash
tmux kill-server
```

## 12. 训练后部署 ACT 模型

### 12.1 关键结论

- `--policy.path` 必须指向真正包含 `config.json` 的目录
- 不能只指向训练输出根目录
- 典型正确目录是：

```bash
outputs/train/act_so101_pick_cube_0604/checkpoints/last/pretrained_model
```

### 12.2 评测数据集命名要求

当带 `--policy.path` 运行时，`dataset.repo_id` 最后一级名字必须以 `eval_` 开头。

正确示例：

```bash
${HF_USER}/eval_act_$(date +%Y%m%d_%H%M%S)
```

错误示例：

```bash
${HF_USER}/act_eval_$(date +%Y%m%d_%H%M%S)
```

### 12.3 ACT 部署/评测命令

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM1 \
  --robot.id=follower \
  --robot.cameras="{ front: {type: intelrealsense, serial_number_or_name: <realsense_serial>, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: '/dev/video6', width: 640, height: 480, fps: 30, fourcc: 'MJPG'}}" \
  --display_data=true \
  --display_compressed_images=true \
  --dataset.repo_id=${HF_USER}/eval_act_$(date +%Y%m%d_%H%M%S) \
  --dataset.single_task="Pick up the cube and place it in the target area." \
  --dataset.num_episodes=10 \
  --dataset.episode_time_s=60 \
  --dataset.reset_time_s=30 \
  --dataset.fps=30 \
  --dataset.streaming_encoding=true \
  --dataset.encoder_threads=2 \
  --dataset.push_to_hub=false \
  --policy.path=outputs/train/act_so101_pick_cube_0604/checkpoints/last/pretrained_model
```

## 13. “第 1 次能抓，后面抓不住”的最终判断

更像是：

- 数据分布太窄
- 泛化不足
- 过拟合某个起始状态或某个固定位置

优先建议：

- 重新采更有变化的数据
- 保持起始姿态一致
- 保证数据更干净
- 不要只靠加大训练步数解决

## 14. 训练服务器环境相关

### 14.1 已导出的环境文件

当前仓库中已有：

- `python312_env.yml`
- `python312_requirements.txt`

### 14.2 复制工程建议

直接复制大量小文件较慢，建议先打包：

```bash
tar --exclude='.git' --exclude='outputs' --exclude='.cache' -czf ~/lerobot.tar.gz -C /path/to/lerobot
```

### 14.3 训练机只做本地训练时的关键点

- 不需要依赖 Hugging Face 上传
- 训练命令里仍需写 `--policy.repo_id`
- 建议写 `--policy.push_to_hub=false`
- 如果使用本地数据集，`--dataset.root` 必须指向具体数据集目录，不是父目录

正确示例：

```bash
--dataset.root=/path/to/hf_cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_201636
```

## 15. 训练服务器上 ACT 的最终本地训练命令

```bash
lerobot-train \
  --policy.type=act \
  --policy.repo_id=${HF_USER}/act_so101_pick_cube \
  --policy.push_to_hub=false \
  --dataset.repo_id=${HF_USER}/so101_pick_cube_20260604_201636 \
  --dataset.root=/path/to/hf_cache/huggingface/lerobot/${HF_USER}/so101_pick_cube_20260604_201636 \
  --output_dir=outputs/train/act_so101_pick_cube \
  --job_name=act_so101_pick_cube \
  --policy.device=cuda \
  --batch_size=32 \
  --steps=500000
```

### 15.1 已确认的版本兼容状态

后来已恢复到：

- `torch==2.10.0+cu128`
- `torchvision==0.25.0+cu128`
- `torchcodec==0.10.0`

验证命令：

```bash
python -c "import torch, torchvision, torchcodec; print(torch.__version__); print(torchvision.__version__); print(torchcodec.__version__)"
```

### 15.2 FFmpeg 建议

训练机若出现 `torchcodec` 解码报错，可安装：

```bash
conda install -n python312 -c conda-forge ffmpeg -y
```

### 15.3 训练机内核警告

已见到警告：

```text
Detected kernel version 5.4.0, which is below the recommended minimum of 5.5.0
```

这是警告，不是当前训练失败的主因，但可能带来挂起风险。

## 16. 已踩过的典型坑

### 16.1 命令多行时漏掉反斜杠

例如：

- `--dataset.repo_id=...` 行末没写 `\`
- 后一行就会被 shell 当成新命令

### 16.2 把长路径从中间断开

例如 `--policy.path=.../outputs/` 后换行，下一行再写 `train/...`，会导致：

- 前半段传进程序
- 后半段被 bash 当成独立命令

### 16.3 把参数拆成多条独立命令

错误写法：

```bash
lerobot-train
--policy.type=act
--dataset.repo_id=...
```

这样第一行只会执行一个空参数的 `lerobot-train`，后面的每一行都会报：

- `command not found`
- `No such file or directory`

### 16.4 `--dataset.root` 指错层级

错误写法：

- 指到父目录
- 指到重复路径

正确思路：

- 指向具体数据集目录本身
- 目录下应直接能看到 `data/`、`meta/`、`videos/`

## 17. 当前最重要的最终结论

- 机械臂串口、相机映射、双相机采数方案已经确认
- 普通 USB 摄像头 `/dev/video6` 可用，但稳定性一般
- 采数、回放、ACT 训练、ACT 部署命令已全部打通
- `lerobot-replay` 用于轨迹重播，不用于模型部署
- 模型部署评测应使用 `lerobot-record --policy.path=...`
- 训练机本地训练时，`--dataset.root` 必须指向具体数据集目录
- 训练机环境里 `torch / torchvision / torchcodec` 版本需要保持兼容

