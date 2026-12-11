---
type: reference
title: Lộ trình học robotics 6 tháng và kho tài nguyên miễn phí (chưng cất từ bài X của @0xMovez)
description: Thứ tự học theo cách robot được build (mạch điện, vi điều khiển và motor, CAD và cánh tay robot, ROS 2, điều khiển và thị giác, robot learning), kèm khóa học đại học miễn phí, repo GitHub và chi phí phần cứng từng tháng.
tags: [learning-path, curriculum, ros2, lerobot, so-101, mujoco, pid, kinematics, electronics]
timestamp: 2026-12-11T14:10:00+07:00
when:
  - "Bắt đầu học robotics, không biết học mạch điện, ROS hay RL trước"
  - "Cần khóa học hoặc repo miễn phí cho một chủ đề robotics cụ thể như kinematics, SLAM, PID"
  - "Lên kế hoạch mua phần cứng học robotics theo từng tháng, cân nhắc ngân sách"
---
# Ý chính

Bài gốc [S1] cho rằng người học robotics hay bỏ cuộc vì học sai thứ tự: mua kit Arduino rồi bỏ, hoặc cài ROS ngay ngày đầu rồi chìm trong lỗi cấu hình. Lời khuyên của bài: học theo thứ tự robot được build, mỗi tháng thêm một lớp, và mỗi tháng kết thúc bằng một thứ quay video được. Mỗi bài tập đều chạy trong trình mô phỏng trước, rồi mới làm trên phần cứng thật [S1].

Nhịp học đề xuất: 10–15 giờ mỗi tuần, gồm bốn buổi tối 1–1,5 giờ học lý thuyết và một buổi cuối tuần 4–6 giờ để build [S1].

# Sáu tháng theo thứ tự

| Tháng | Học gì | Kết quả cuối tháng [S1] |
|---|---|---|
| 1 | Mạch điện cơ bản (định luật Ohm, điện trở LED, cầu phân áp, điện trở kéo lên, PWM, mức logic), hàn, đồng hồ vạn năng, Python, Git | Giải thích được vì sao LED cần điện trở, vì sao 5 V làm hỏng chân 3,3 V; có board hàn đầu tiên |
| 2 | Vi điều khiển (Uno, ESP32, Pico), driver motor, cảm biến (khoảng cách, IMU, encoder), vòng phản hồi | Hai robot: robot dò line và robot giữ khoảng cách 20 cm với tường, có đồ thị đáp ứng |
| 3 | CAD (Onshape, Fusion hoặc FreeCAD), in 3D, đọc PCB, KiCad, lắp và hiệu chỉnh cánh tay SO-101 | Một chi tiết tự thiết kế và in; một sơ đồ mạch vẽ lại từ board thật; SO-101 lặp lại 5 tư thế |
| 4 | ROS 2 (node, topic, service, action), URDF và TF, Gazebo, ros2_control, SLAM Toolbox, Nav2 | Robot mô phỏng tự vẽ bản đồ phòng và tự đi tới đích |
| 5 | Đại số tuyến tính, PID rồi LQR, động học thuận và nghịch (FK/IK), hiệu chỉnh camera, OpenCV | Cánh tay tới đúng điểm cho trước tính bằng cm; camera tìm được khối hộp |
| 6 | Robot learning: học từ demo bằng LeRobot (policy ACT), mô hình thị giác-ngôn ngữ-hành động (VLA) SmolVLA, RL trong mô phỏng | Cánh tay làm một việc học từ demo, có tỉ lệ thành công đo được; dataset công khai |

Tháng 1–4 là phần chung của mọi vai trò robotics; tháng 6 là lúc chọn chuyên sâu: nhúng, điều khiển, thị giác, robot learning, hoặc phần mềm ROS [S1].

# Mô phỏng trước khi hàn

Bài gốc xếp trình mô phỏng theo bậc: Falstad và Wokwi (mạch và code vi điều khiển trên trình duyệt, tháng 1–2), Gazebo (robot ROS 2, tháng 4), MuJoCo (vật lý nhanh cho điều khiển và học, tháng 5–6), Isaac Sim (tùy chọn, NVIDIA yêu cầu tối thiểu RTX 4080 16 GB VRAM và 32 GB RAM) [S1].

# Phần cứng và chi phí (giá theo bài gốc, tháng 11/2026, chưa gồm in 3D, ship, thuế)

| Tháng | Mua | Cộng dồn [S1] |
|---|---|---|
| 1 | Bộ kit ELEGOO UNO R3 Super Starter 42,99 USD; mỏ hàn Pinecil V2 25,99 USD | 68,98 USD |
| 2 | ESP32 DevKit khoảng 5 USD | khoảng 74 USD |
| 3 | Linh kiện cánh tay SO-101 (follower) 121,94 USD | khoảng 196 USD |
| 4 | Raspberry Pi 4, 35–75 USD (bản Pro: Jetson Orin Nano Super 249 USD) | |
| 6 | Cánh tay SO-101 leader 107,94 USD (cặp leader và follower 229,88 USD) | khoảng 339 USD (Pro khoảng 553 USD) |

Có thể học với 0 USD bằng mô phỏng hoàn toàn; khi đó chỉ mất các bài học «cháy mạch thật», không mất khái niệm [S1].

# Hai robot mở để học

- Cánh tay SO-101 (TheRobotStudio và Hugging Face): 6 servo Feetech STS3215, là cánh tay mà LeRobot thiết kế quanh nó [S1]. Repo `TheRobotStudio/SO-ARM100` [S2].
- Berkeley Humanoid Lite: cao 0,8 m, 16 kg, 22 actuator, linh kiện khoảng 4.312 USD, 81% là actuator. Mỗi khớp là motor BLDC, hộp số cycloid in 3D, encoder từ AS5600, driver ST B-G431B-ESC1, bus CAN 1 Mbps [S1]. Bài khuyên không build cả robot mà in một actuator (khoảng 188 USD linh kiện) và cho nó giữ vị trí [S1].

# Khóa học đại học miễn phí [S1]

- Tháng 1: CS50 Python (Harvard), MIT 6.0001, The Missing Semester (MIT).
- Tháng 3–5: MIT 2.12 Introduction to Robotics.
- Tháng 4: ETH Programming for Robotics: ROS.
- Tháng 5: MIT 18.06 Linear Algebra; Modern Robotics (Northwestern, sách và khóa Coursera); Stanford CS223A; ETH Robot Dynamics; CMU 16-735 Motion Planning; MIT Robotic Manipulation và Underactuated Robotics (Russ Tedrake); Stanford CS231n.
- Tháng 6: Berkeley CS 287 Advanced Robotics.
- Sách dùng xuyên suốt: «Introduction to Autonomous Robots» (CU Boulder, MIT Press, miễn phí trên GitHub); «Kalman and Bayesian Filters in Python» (Roger Labbe, miễn phí).

Link đầy đủ nằm trong bài gốc [S1].

# Repo GitHub

Bài gốc xếp repo theo tháng [S1]. Cột sao và lần push cuối là số tôi đọc bằng `gh api` ngày 11/12/2026 [S2].

| Tháng | Repo | Sao | Push cuối | Dùng để |
|---|---|---|---|---|
| 2–3 | `TheRobotStudio/SO-ARM100` | 8.456 | 2026-11-20 | Cánh tay SO-100/SO-101 |
| 2–3 | `simplefoc/Arduino-FOC` | 3.211 | 2026-10-07 | Điều khiển motor BLDC bằng FOC |
| 2–3 | `HybridRobotics/berkeley-humanoid-lite` | 2.368 | 2026-03-10 | Humanoid mở |
| 4 | `ros2/ros2` | 6.471 | 2026-12-03 | ROS 2 |
| 4 | `ros-navigation/navigation2` | 5.191 | 2026-12-10 | Nav2: lập đường và tránh vật cản |
| 5 | `AtsushiSakai/PythonRobotics` | 31.088 | 2026-12-07 | Code mẫu và hoạt hình cho định vị, SLAM, lập đường, cánh tay |
| 5 | `opencv/opencv` | 91.979 | 2026-12-11 | Thị giác máy tính |
| 6 | `huggingface/lerobot` | 29.390 | 2026-12-11 | Học từ demo, dataset, policy |
| 6 | `google-deepmind/mujoco` | 18.908 | 2026-12-11 | Mô phỏng vật lý |
| — | `google-deepmind/gemini-robotics-sdk` | 636 | 2026-12-02 | SDK Gemini Robotics |

Bài gốc liệt kê thêm, chưa kiểm số: awesome-robotics, awesome-robotics-libraries, linorobot2, ros2_control, slam_toolbox, robotics-toolbox-python, moveit2, drake, act, diffusion_policy, openpi, IsaacLab, legged_gym [S1].

# Liên hệ với dự án này

Đề xuất (chưa chốt với chủ dự án):

- Chủ dự án đã có hơn 10 năm làm phần mềm, nên phần Python, Git, terminal của tháng 1 bỏ qua được. Phần mạch điện, hàn, đo của tháng 1–2 thì không nên bỏ: bài gốc nhấn mạnh robot hỏng ở dây nhiều hơn ở code [S1].
- Bài tập tháng 3 «mở một board trên HeyPCB, vẽ lại sơ đồ bằng KiCad» [S1] làm được ngay với 4 board của [Microduck](../systems/microduck.md).
- Microduck nằm ở mức tháng 6 (RL trong mô phỏng, sim2real), nên chạy policy có sẵn trong MuJoCo được, còn tự huấn luyện thì cần nền điều khiển và RL.

# Phần bỏ qua khi nạp

Post giới thiệu [S3] có các khẳng định không có căn cứ, nên không nạp: «kỹ sư robotics kiếm 200–400K USD/năm, 10 repo này cho kỹ năng tương đương với 0 USD», «một người lắp hệ thống trị giá 2 triệu USD trong một cuối tuần», «Gemini 4», «nhanh gấp 4 lần và rẻ hơn 80% so với team kỹ sư». Số liệu việc làm trong bài gốc (2.724 vị trí một tuần) cũng không nạp vì bài không dẫn báo cáo cụ thể.

# Nguồn

- [S1] Bài X Article «How to become a Robotics Engineer in 6 months (Full-Course)», @0xMovez: https://x.com/0xMovez/status/2129225587289890865 (đọc qua api.fxtwitter.com ngày 11/12/2026; tác giả ghi đã kiểm link tháng 11/2026).
- [S2] `gh api repos/<owner>/<repo>` chạy ngày 11/12/2026.
- [S3] Post của @noisyb0y1 trích dẫn bài trên: https://x.com/noisyb0y1/status/2129357749133668471
