---
type: reference
title: Danh mục tool và framework robotics (47 repo, đã kiểm bằng gh api)
description: Repo xếp theo tầng của một robot (vi điều khiển, thiết kế PCB, robot mở, ROS 2, mô phỏng, thuật toán, thị giác, robot learning, skill cho agent, thiết kế 3D cho in), kèm giấy phép, số sao, lần push cuối, và lưu ý chạy được trên Mac hay cần GPU NVIDIA. Phần lớn là mã nguồn mở; repo nào chỉ là source-available thì ghi rõ.
tags: [open-source, tools, framework, ros2, mujoco, lerobot, kicad, arduino, esp32, simulation, robot-learning]
timestamp: 2026-12-11T14:40:00+07:00
when:
  - "Bắt đầu một dự án robot, cần chọn thư viện mô phỏng, điều khiển motor hay thị giác mã nguồn mở"
  - "Cần biết repo robotics nào còn được cập nhật, giấy phép gì, chạy trên Mac được không"
  - "Tìm framework học từ demo hoặc RL cho cánh tay hay robot chân"
---
# Cách đọc danh mục

Mỗi dòng là một repo GitHub có thật. Cột «Sao» và «Push cuối» là số đọc bằng `gh api repos/<repo>` ngày 11/12/2026 [S1]. Cột «Dùng khi» lấy từ mô tả repo trên GitHub [S1], hoặc từ README khi repo không có mô tả [S2]. Danh sách gộp từ ba bài X [S3][S4][S5] và các repo mà Microduck dùng.

Giấy phép `NOASSERTION` nghĩa là GitHub không tự nhận diện được giấy phép. Khi định dùng repo đó cho sản phẩm, phải đọc file LICENSE trong repo.

**Mac (Apple Silicon) hay GPU NVIDIA:** máy chính của chủ dự án là Mac. Các repo ghi «cần NVIDIA» không chạy được phần chính trên Mac:
- `mujoco_warp`: mô tả repo ghi «designed for NVIDIA hardware» [S1].
- `mjlab` và `microduck_rl`: huấn luyện chạy trên MuJoCo Warp, cần GPU CUDA [S6].
- `IsaacLab`: chạy trên Isaac Sim. Theo [S4], NVIDIA yêu cầu tối thiểu RTX 4080 16 GB VRAM.

# 1. Vi điều khiển và firmware

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `arduino/arduino-ide` | Viết code và nạp vào board Arduino (Arduino IDE 2.x) | AGPL-3.0 | 3.505 | 2026-12-10 |
| `micropython/micropython` | Lập trình vi điều khiển bằng Python thay cho C++ | NOASSERTION | 22.341 | 2026-12-11 |
| `espressif/arduino-esp32` | Lập trình ESP32 bằng Arduino, có Wi-Fi và Bluetooth | LGPL-2.1 | 17.970 | 2026-12-11 |
| `simplefoc/Arduino-FOC` | Điều khiển motor BLDC và stepper bằng FOC (điều khiển định hướng từ trường) | MIT | 3.211 | 2026-10-07 |

# 2. Thiết kế mạch in (PCB)

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `KiCad/kicad-source-mirror` | Vẽ sơ đồ mạch và PCB rồi đặt in. Repo GitHub chỉ là bản sao; KiCad phát triển trên GitLab và không nhận pull request trên GitHub [S1] | GPL-3.0 | 3.262 | 2026-12-11 |

# 3. Robot mở (phần cứng và code đều công khai)

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `TheRobotStudio/SO-ARM100` | Cánh tay SO-100/SO-101, cánh tay chuẩn của LeRobot | Apache-2.0 | 8.456 | 2026-11-20 |
| `HybridRobotics/berkeley-humanoid-lite` | Humanoid mở, cao 0,8 m, khoảng 4.312 USD linh kiện [S4] | MIT | 2.368 | 2026-03-10 |
| `linorobot/linorobot2` | Robot di động tự hành chạy ROS 2 (2WD, 4WD, Mecanum) | Apache-2.0 | 1.108 | 2026-12-08 |
| `pollen-robotics/microduck` | Phần mềm chạy trên robot vịt hai chân Microduck, xem [Microduck](../systems/microduck.md) | Apache-2.0 | 14.423 | 2026-12-10 |
| `michiganrobotics/rob311` | Tài liệu môn ROB 311: ballbot giữ thăng bằng trên bóng rổ (slide, lab, CAD, code). Fork: `vovanduc/rob311`. Xem [ballbot](../systems/rob311-ballbot.md) [S9] | GPL-3.0 | 1.345 | 2024-05-22 |

# 4. ROS 2 — khung nối cảm biến, motor và logic

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `ros2/ros2` | ROS 2: các node nói chuyện qua topic, service, action | (không ghi) | 6.471 | 2026-12-03 |
| `ros-controls/ros2_control` | Lớp giữa ROS 2 và motor; đổi plugin phần cứng là chạy được cùng robot trong mô phỏng hoặc ngoài đời [S4] | Apache-2.0 | 1.082 | 2026-12-10 |
| `SteveMacenski/slam_toolbox` | Vẽ bản đồ và tự định vị (SLAM) | LGPL-2.1 | 2.811 | 2026-12-11 |
| `ros-navigation/navigation2` | Nav2: lập đường đi và tránh vật cản | NOASSERTION | 5.191 | 2026-12-10 |
| `moveit/moveit2` | Lập quỹ đạo và động học nghịch cho cánh tay trên ROS 2 | BSD-3-Clause | 2.145 | 2026-12-02 |

# 5. Mô phỏng

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `google-deepmind/mujoco` | Mô phỏng vật lý đa khớp có va chạm, chạy trên Mac | Apache-2.0 | 18.908 | 2026-12-11 |
| `google-deepmind/mujoco_menagerie` | Mô hình robot dựng sẵn chất lượng cao cho MuJoCo | NOASSERTION | 4.555 | 2026-12-03 |
| `google-deepmind/mujoco_warp` | MuJoCo chạy trên GPU, mô phỏng hàng nghìn robot cùng lúc. Cần NVIDIA | Apache-2.0 | 1.696 | 2026-12-11 |
| `google-deepmind/dm_control` | Bộ môi trường mô phỏng và RL của DeepMind trên MuJoCo | Apache-2.0 | 4.752 | 2026-12-10 |
| `google-deepmind/aloha_sim` | Các bài trên bàn cho robot hai tay ALOHA trong MuJoCo | NOASSERTION | 326 | 2026-12-08 |
| `gazebosim/gz-sim` | Gazebo, trình mô phỏng mặc định của ROS 2 | Apache-2.0 | 1.614 | 2026-12-11 |
| `RobotLocomotion/drake` | Thiết kế và kiểm chứng robot dựa trên mô hình (động lực học, tối ưu, điều khiển) | NOASSERTION | 4.273 | 2026-12-11 |

# 6. Điều khiển, động học, thuật toán

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `AtsushiSakai/PythonRobotics` | Code mẫu Python kèm hoạt hình cho định vị, SLAM, lập đường, bám quỹ đạo, cánh tay | NOASSERTION | 31.088 | 2026-12-07 |
| `petercorke/robotics-toolbox-python` | Động học thuận và nghịch, Jacobian cho cánh tay bằng Python | MIT | 3.622 | 2026-12-10 |
| `google-deepmind/mujoco_mpc` | Điều khiển dự báo (MPC) thời gian thực trên MuJoCo | Apache-2.0 | 1.791 | 2026-12-09 |

# 7. Thị giác máy tính

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `opencv/opencv` | Hiệu chỉnh camera, tìm đường viền, nhận vật thể | Apache-2.0 | 91.979 | 2026-12-11 |
| `HumpbackLab/tidesense` | Bo camera global shutter + IMU tự tính vị trí (VIO) và xuất pose qua ROS 2; bản Nano 69 USD. Phần cứng CC BY-NC-SA (cấm thương mại). Build SDK cần container Linux. Xem [TideSense](../systems/tidesense.md) [S11] | (không ghi) | 280 | 2026-12-18 |
| `google-deepmind/tapnet` | Bám một điểm bất kỳ qua video (Tracking Any Point) | Apache-2.0 | 2.289 | 2026-11-02 |

# 8. Robot learning (học từ demo, RL, mô hình nền)

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `huggingface/lerobot` | Ghi demo, huấn luyện policy (ACT, SmolVLA), chạy trên SO-101 | Apache-2.0 | 29.390 | 2026-12-11 |
| `google-deepmind/mujoco_playground` | Demo mô phỏng và robot thật do nhóm MuJoCo tuyển chọn | Apache-2.0 | 2.385 | 2026-12-11 |
| `mujocolab/mjlab` | API kiểu Isaac Lab trên MuJoCo Warp để huấn luyện RL; Microduck huấn luyện bằng nó. Cần NVIDIA | Apache-2.0 | 3.531 | 2026-12-06 |
| `pollen-robotics/microduck_rl` | Môi trường RL của Microduck, công thức sim2real. Cần NVIDIA | Apache-2.0 | 3.035 | 2026-12-10 |
| `Rhoban/bam` | Nhận dạng và mô phỏng ma sát của servo, dùng cho sim2real | Apache-2.0 | 657 | 2026-12-10 |
| `isaac-sim/IsaacLab` | Framework robot learning của NVIDIA. Cần GPU NVIDIA mạnh | NOASSERTION | 8.833 | 2026-12-11 |
| `leggedrobotics/legged_gym` | Môi trường Isaac Gym cho robot chân. Ít cập nhật | NOASSERTION | 3.219 | 2025-05-29 |
| `tonyzhaozh/act` | Mã gốc của policy ACT. Ít cập nhật; LeRobot đã có ACT [S4] | MIT | 2.369 | 2024-07-23 |
| `real-stanford/diffusion_policy` | Mã gốc của Diffusion Policy (RSS 2023). Ít cập nhật | MIT | 4.768 | 2024-12-24 |
| `Physical-Intelligence/openpi` | Mô hình nền cho robot của Physical Intelligence | Apache-2.0 | 14.915 | 2026-08-24 |
| `google-deepmind/open_x_embodiment` | Dữ liệu robot mở theo một định dạng chung (RLDS) và checkpoint RT-1-X [S2] | Apache-2.0 | 2.119 | 2026-12-03 |
| `google-deepmind/gemini-robotics-sdk` | Safari SDK cho model Gemini Robotics. Phần lớn chức năng cần tham gia Trusted Tester Program [S2] | Apache-2.0 | 636 | 2026-12-02 |

# 9. Skill cho agent AI làm robotics

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `google-deepmind/robotics-antigravity-plugin` | Agent viết controller, thử trong MuJoCo, rồi chạy trên cánh tay thật [S2] | Apache-2.0 | 559 | 2026-12-09 |

Repo này chứa 19 skill, trong đó có `so101-bringup`, `mujoco-playground-rl`, `sim2real-iteration`, `pick-and-place`, `motion-planning`, `visual-servoing`, `workspace-calibration` [S7]. Lệnh cài cho agent ngoài Antigravity là `npx skills add google-deepmind/robotics-antigravity-plugin`. Bảy skill API của MuJoCo cài riêng bằng `npx skills add google-deepmind/mujoco`. Skill nào gọi model nhận thức của Gemini thì cần biến môi trường `GEMINI_API_KEY` [S2]. Trên máy này chưa cài bộ nào.

# 10. Danh sách tổng hợp

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `jslee02/awesome-robotics-libraries` | Tra thêm thư viện và phần mềm robotics | CC0-1.0 | 3.138 | 2026-12-10 |
| `kiloreux/awesome-robotics` | Danh sách tài nguyên robotics. Ít cập nhật | NOASSERTION | 7.356 | 2024-09-22 |
| `msadowski/awesome-weekly-robotics` | 168 dự án của bản tin Weekly Robotics, đã chưng cất kèm số liệu GitHub và lựa chọn cho dự án: [bài riêng](awesome-weekly-robotics.md) [S10] | không có file giấy phép | 1.147 | 2026-05-31 |

# 11. Thiết kế 3D và kiểm in

Số liệu đọc bằng `gh api` ngày 14/12/2026 [S8].

| Repo | Dùng khi | Giấy phép | Sao | Push cuối |
|---|---|---|---|---|
| `blender/blender` | Bản sao chính thức của Blender: dựng mô hình 3D, script bằng Python (bpy) | NOASSERTION | 23.512 | 2026-12-12 |
| `ahujasid/mcp-for-blender` | Addon cho agent AI điều khiển Blender đang mở qua MCP (tên cũ `blender-mcp`) | GPL-3.0 | 38.810 | 2026-12-13 |
| `jangtrinh/design-os-3d-blender` | Agent dựng chi tiết cơ khí trong Blender và kiểm điều kiện in theo spec mm. **Source-available (PolyForm Shield), không phải mã nguồn mở**: không chép vào repo, xem [bài riêng](../systems/design-os-3d-blender.md) | PolyForm-Shield-1.0.0 (GitHub ghi NOASSERTION) | 145 | 2026-12-11 |

# Phần bỏ qua khi nạp

Post [S5] mở đầu bằng câu «kỹ sư Google DeepMind vừa chia sẻ 20 repo họ dùng trong lab». Post không dẫn nguồn cho câu này, và 7 trong 20 repo không thuộc DeepMind. Các câu «hệ thống tiết kiệm 100K USD/tháng» và «học đủ stack với 0 USD» cũng không có căn cứ, nên tôi không nạp.

# Nguồn

- [S1] `gh api repos/<owner>/<repo>` chạy ngày 11/12/2026 cho 41 repo của mục 1–10: lấy sao, giấy phép, push cuối, mô tả.
- [S2] README đọc ngày 11/12/2026 của `robotics-antigravity-plugin` @ `771c75e`, `gemini-robotics-sdk` và `open_x_embodiment`.
- [S3] Post @noisyb0y1: https://x.com/noisyb0y1/status/2129357749133668471
- [S4] X Article «How to become a Robotics Engineer in 6 months», @0xMovez: https://x.com/0xMovez/status/2129225587289890865
- [S5] Post @0xMovez, 20 repo: https://x.com/0xMovez/status/2130802864549187874
- [S6] README `pollen-robotics/microduck_rl` @ `5cb94ac` và mô tả repo `mujocolab/mjlab`.
- [S7] `gh api repos/google-deepmind/robotics-antigravity-plugin/git/trees/HEAD?recursive=1`: thư mục `plugins/robotics/skills/`.
- [S8] `gh api repos/<owner>/<repo>` chạy ngày 14/12/2026 cho 3 repo của mục 11; giấy phép design-os-3d-blender đọc từ file `LICENSE` @ `94ecf8e`.
- [S9] `gh api repos/michiganrobotics/rob311` và `repos/vovanduc/rob311` chạy ngày 16/12/2026.
- [S10] `gh api repos/msadowski/awesome-weekly-robotics` chạy ngày 16/12/2026.
- [S11] `gh api repos/HumpbackLab/tidesense` chạy ngày 18/12/2026; giấy phép phần cứng đọc từ `README.en.md` @ `bd2c0aa`.

# Liên quan

[Lộ trình học 6 tháng](robotics-learning-map.md) · [Mẫu prompt và lệnh cài đặt](robotics-ai-prompts.md) · [Microduck](../systems/microduck.md)
