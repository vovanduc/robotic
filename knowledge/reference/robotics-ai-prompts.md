---
type: reference
title: Mẫu prompt «trợ lý phòng lab AI» và lệnh cài đặt robotics (LeRobot SO-101, ROS 2 Lyrical)
description: 8 mẫu prompt để AI dò lỗi mạch, nguồn điện, cây TF của ROS, mô-men khớp, policy hỏng; kèm lệnh dựng cánh tay SO-101 bằng LeRobot và cài ROS 2 Lyrical trên Ubuntu 26.04. Chép nguyên văn từ X Article của @0xMovez.
tags: [prompt, ai-assistant, lerobot, so-101, ros2, debugging, wiring, torque]
timestamp: 2026-12-11T14:40:00+07:00
when:
  - "Board reset khi motor chạy, cần nhờ AI dò lỗi nguồn điện và dây mass"
  - "Dựng cánh tay SO-101 bằng LeRobot lần đầu: tìm cổng, đặt ID servo, hiệu chỉnh"
  - "Cây TF trong RViz sai, laser xoay theo robot, cần prompt để AI dò lỗi"
---
# Ý chính

Các khối dưới đây chép nguyên văn từ X Article [S1]. Phần chữ trong `< >` là chỗ điền thông tin của mình. Bài gốc khuyên dùng AI để đọc datasheet, kiểm dây trước khi cấp điện và đọc log serial, nhưng không dùng AI để bỏ qua phần tự build [S1].

Chưa kiểm trên máy này: các lệnh cài đặt chưa chạy thử. Flag và cổng của LeRobot nằm trong tài liệu chính thức https://huggingface.co/docs/lerobot/so101 [S1].

# Prompt hệ thống cho trợ lý phòng lab

```text
You are my robotics lab partner for a 26-week self-study course.
I am a beginner. Current month: <1-6>. My hardware: <list or "simulators only">.
Rules:
1. Before you explain, ask me what I think happens. Then correct me.
2. Every circuit answer names: the pin, the voltage level (3.3 V or 5 V),
   the current path back to GND, and what could burn.
3. If I paste code, explain it line by line in plain words, then give me
   ONE change to make so I can see what breaks.
4. Never skip safety: 5 V into 3.3 V pins, motors on logic pins,
   missing resistors, missing common ground, lithium batteries.
5. End every answer with a 10-minute practice task.
```

# Đo mạch: so số đo với lý thuyết

```text
I built this circuit: <describe or attach schematic>.
Supply: <V>. Parts: <list with values>.
My multimeter readings: <point: voltage, one per line>.
1. Compute what each reading SHOULD be, showing the Ohm's law step.
2. Mark every reading that is off by more than 10%.
3. For each one, give the two most likely physical causes
   (bad contact, wrong resistor, dead LED, meter in the wrong mode...)
   and the one measurement that tells them apart.
```

# Board bị reset khi motor chạy

```text
My robot: <board>, driver <model>, motors <type>, battery <V, type>.
Power wiring: <battery → ... → each part, one per line>.
Grounds connected: <list>.
Symptom: <e.g. board resets when both motors start>.
1. Draw the current path for the motors and for the logic as two lists.
2. Tell me if they share anything they shouldn't (supply, thin wire, no common GND).
3. Give me 3 multimeter measurements, in order, that will find the cause.
Do not suggest code changes until the power is proven good.
```

# Tính mô-men khớp trước khi mua servo

```text
Arm: <n> joints. For each link: length <cm>, mass <g>, servo mass <g>.
Payload at the gripper: <g>. Servo: <model, stall torque from datasheet>.
1. Compute the worst-case static torque on every joint (arm stretched out
   horizontally), showing each term.
2. Compare with the servo's torque and give the safety margin per joint.
3. Tell me which joint fails first and two ways to fix it
   (shorter link, lighter part, gearing, counterweight).
```

# Dò lỗi cây TF của ROS 2

```text
My robot: <diff drive / arm>. Frames I expect: map → odom → base_link →
<sensor frames>. Output of `ros2 run tf2_tools view_frames` and
`ros2 topic echo /tf_static --once`: <paste>.
Symptom: <e.g. laser scan rotates with the robot in RViz>.
1. Draw the actual tree as indented text and mark missing or duplicated links.
2. Name which node should publish each missing transform.
3. Give me the one command that proves the fix worked.
```

# Biến bài giảng thành thí nghiệm

```text
I just watched <course, lecture number, topic> (e.g. CS223A lecture 4, Jacobians).
My hardware: SO-101 arm, camera <model>, wall-keeper robot.
1. Summarise the lecture's one key idea in 4 sentences, no symbols.
2. Design a 45-minute experiment on MY hardware that shows that idea
   working AND failing. List the exact numbers I should log.
3. Give me the 3 questions from the lecture's problem set (or similar)
   that I should be able to answer after the experiment.
```

# Policy học từ demo bị hỏng

```text
Task: <e.g. cube to case>. Policy: <ACT / SmolVLA>. Demos: <n>, recorded at <Hz>.
Rollouts: <n>, success <k/n>. Inference rate on my machine: <Hz>.
For each failure, what I saw: <one line each, e.g. "grasped too high">.
1. Group the failures into at most 3 causes (data coverage, control rate,
   calibration, lighting/camera, task ambiguity).
2. For the biggest group, tell me exactly which 20 new demos to record
   (start positions, variations) or what to change instead.
3. Predict the new success rate and what would prove you wrong.
```

# Lệnh: dựng SO-101 bằng LeRobot

```bash
# SO-101 setup with LeRobot, in order (flags and ports: huggingface.co/docs/lerobot/so101)
pip install 'lerobot[core_scripts,feetech]'
lerobot-find-port        # 1. which USB port is the driver board?
lerobot-setup-motors     # 2. give each servo its ID and baud rate
# 3. assemble the arm joint by joint
lerobot-calibrate --robot.type=so101_follower ...
lerobot-calibrate --teleop.type=so101_leader ...
```

```bash
# record demos with the leader arm, train ACT, run it
lerobot-record --robot.type=so101_follower --teleop.type=so101_leader \
  --dataset.repo_id=${HF_USER}/cube-to-case
pip install 'lerobot[training]'
lerobot-train --policy.type=act --dataset.repo_id=${HF_USER}/cube-to-case
lerobot-rollout   # see the LeRobot policy docs for flags
```

# Lệnh: cài ROS 2 Lyrical trên Ubuntu 26.04

Bài gốc ghi lệnh này theo hướng dẫn cài đặt chính thức của bản Lyrical [S1]. ROS 2 không chạy trực tiếp trên macOS theo cách này; trên Mac cần máy ảo hoặc Docker Ubuntu (suy luận, chưa có nguồn trong repo này).

```bash
sudo apt install software-properties-common && sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update && sudo apt install ros-dev-tools ros-lyrical-desktop
# test in two terminals
source /opt/ros/lyrical/setup.bash && ros2 run demo_nodes_cpp talker
source /opt/ros/lyrical/setup.bash && ros2 run demo_nodes_py listener
```

# Nguồn

- [S1] X Article «How to become a Robotics Engineer in 6 months (Full-Course)», @0xMovez: https://x.com/0xMovez/status/2129225587289890865. Lấy các khối `MARKDOWN` trong `tweet.article.content.entityMap` qua api.fxtwitter.com ngày 11/12/2026.

# Liên quan

[Lộ trình học 6 tháng](robotics-learning-map.md) · [Danh mục tool mã nguồn mở](robotics-open-source-tools.md)
