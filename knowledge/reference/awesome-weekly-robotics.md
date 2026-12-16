---
type: reference
title: Awesome Weekly Robotics — 168 dự án và tài nguyên robotics mã nguồn mở, kèm số liệu GitHub đã kiểm và lựa chọn cho dự án
description: Bản chưng cất danh sách msadowski/awesome-weekly-robotics (bản tin Weekly Robotics) theo 20 nhóm chính, gồm robot mở (xe, cánh tay, robot 4 chân, robot 2 chân), thư viện SLAM và động lực học, mô phỏng, middleware, ROS, điều khiển motor, sách và khóa học. Mỗi repo có số sao, giấy phép, lần push cuối đọc bằng GitHub GraphQL ngày 16/12/2026; đánh dấu repo cũ, đổi tên và link chết.
tags: [awesome-list, open-source, robots, slam, simulator, middleware, ros, motor-control, dataset, course]
timestamp: 2026-12-16T12:00:00+07:00
when:
  - "Tìm một robot mở để build theo: xe tự hành, cánh tay, robot bốn chân, robot hai chân giá rẻ"
  - "Chọn thư viện SLAM, lập quỹ đạo, động lực học hay công cụ vẽ log cho robot"
  - "Cần driver motor BLDC mã nguồn mở hoặc middleware robot viết bằng Rust"
---
# Ý chính

[Awesome Weekly Robotics](https://github.com/msadowski/awesome-weekly-robotics) là danh sách dự án đã hoặc sẽ xuất hiện trong bản tin [Weekly Robotics](https://weeklyrobotics.com/) [S1]. Danh sách có 168 mục chia 20 nhóm chính; 100 mục là repo GitHub [S2]. Repo danh sách có 1.147 sao, lần push cuối 31/05/2026, và không có file giấy phép [S1].

Bài này giữ toàn bộ danh sách để tra khi cần, cộng phần lựa chọn cho dự án ở đầu. Danh mục tool chính ([robotics-open-source-tools](robotics-open-source-tools.md)) chỉ giữ những tool đã chọn hoặc đã dùng.

Tình trạng ngày 16/12/2026 [S2]:

- 0 repo đã lưu trữ.
- 32 repo hơn 2 năm không push (trước 16/12/2024). Còn đọc được để học, nhưng dùng cho dự án mới thì cân nhắc.
- 9 repo đã đổi tên hoặc đổi chủ; link trong bảng đã trỏ sang tên mới.
- 4 link không truy cập được: `opensourceleg.com`, `openrave.org`, form dataset FLIR (404), repo `fkromer/awesome-ros2` (404).

Cột «Giấy phép» lấy từ GitHub. Khi GitHub không nhận diện được hoặc mục không phải repo GitHub thì lấy theo chữ danh sách ghi, có đánh dấu «(danh sách ghi)». Cột «Mô tả» là câu đầu trong danh sách, giữ nguyên tiếng Anh.

# Lựa chọn cho dự án

Đề xuất của agent, chưa chốt với chủ dự án. Lý do dựa trên tri thức đã có trong repo này.

**Robot để build hoặc học theo**

- [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini) (4.898 sao, push 2026-01-31, Apache-2.0): robot hai chân nhỏ mô phỏng droid BDX của Disney. Chủ repo là tài khoản `apirrone`, cũng là tài khoản đăng policy velstand của Microduck lên Hugging Face [S3]. Đọc cùng [Microduck](../systems/microduck.md).
- [Sesame Robot](https://github.com/dorianborian/sesame-robot) (5.342 sao, push 2026-12-09, Apache-2.0): robot bốn chân giá rẻ chạy ESP32.
- [Stanford Quadruped (Pupper)](https://github.com/stanfordroboticsclub/StanfordQuadruped) (1.839 sao, push 2024-10-24, MIT): robot bốn chân, linh kiện khoảng 600–900 USD theo danh sách. Hơn 2 năm không push.
- [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) (8.524 sao, push 2026-11-20, Apache-2.0) và [LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi) (1.555 sao, push 2026-08-05, Apache-2.0): cánh tay chuẩn của LeRobot, và xe đa hướng gắn cánh tay đó. Đã có trong [lộ trình học](robotics-learning-map.md) tháng 3 và tháng 6.
- [OpenArm](https://openarm.dev/) (Apache 2.0 (danh sách ghi)): cặp cánh tay 7 bậc tự do, khoảng 6.500 USD linh kiện theo danh sách.
- [Maker's Pet](https://github.com/makerspet/makerspet_loki) (70 sao, push 2025-10-04, Apache-2.0): robot ROS 2 giá khoảng 100 USD, micro-ROS trên ESP32, dùng lidar cũ của robot hút bụi Xiaomi.

**Công cụ phần mềm hợp với người làm phần mềm**

- [Rerun](https://github.com/rerun-io/rerun) (12.004 sao, push 2026-12-16, Apache-2.0): ghi log và xem dữ liệu robot theo thời gian (ảnh, đám mây điểm, chuỗi số).
- [PlotJuggler](https://github.com/PlotJuggler/PlotJuggler) (6.392 sao, push 2026-12-11, MPL-2.0): vẽ chuỗi thời gian kéo-thả, thay cho cách tự viết server vẽ như ROB 311.
- [BehaviourTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) (4.339 sao, push 2026-12-14, MIT): cây hành vi (behavior tree) cho logic robot.
- [DORA](https://github.com/dora-rs/dora) (4.134 sao, push 2026-12-16, Apache-2.0) và [Copper](https://github.com/copper-project/copper-rs) (1.575 sao, push 2026-12-15, Apache-2.0): middleware robot viết bằng Rust. Phần mềm trên Microduck cũng viết bằng Rust (xem [Microduck](../systems/microduck.md)).

**Toán, động lực học, ước lượng**

- [pinocchio](https://github.com/stack-of-tasks/pinocchio) (3.910 sao, push 2026-12-15, BSD-2-Clause) và [Crocoddyl](https://github.com/loco-3d/crocoddyl) (1.348 sao, push 2026-12-14, BSD-3-Clause): động lực học vật rắn và điều khiển tối ưu khi có tiếp xúc.
- [Open Motion Planning Library](https://github.com/ompl/ompl) (2.230 sao, push 2026-12-16, BSD-3 Clause (danh sách ghi)): thuật toán lập quỹ đạo dạng lấy mẫu.
- [FusionCore](https://github.com/manankharwar/fusioncore) (390 sao, push 2026-11-19, Apache-2.0): lọc Kalman không mùi (UKF) cho IMU, encoder, GPS trên ROS 2.
- [Allan Variance ROS](https://github.com/ori-drs/allan_variance_ros) (704 sao, push 2025-01-23, BSD-3-Clause): tính tham số nhiễu IMU từ log. Hữu ích khi gặp trôi gyro như bài giảng 15 của [ROB 311](rob311-course.md).

**Motor và điện**

- [ODrive](https://odriverobotics.com/) (MIT (Hardware, Software) (danh sách ghi)), [VESC](https://vesc-project.com/) (—), [SimpleFOC](https://simplefoc.com/) (MIT (danh sách ghi)), [mjbots quad A0](https://github.com/mjbots/moteus) (1.419 sao, push 2026-12-04, Apache-2.0) (repo `moteus`): driver và bộ điều khiển motor BLDC. So với [chọn motor và hộp số](../domain/motor-gearbox-sizing.md).
- [bam](https://github.com/Rhoban/bam) (665 sao, push 2026-12-10, Apache-2.0): mô hình ma sát servo, Microduck dùng cho sim2real.
- [Cycloidal Reduction Drive Generator](https://github.com/mawildoer/cycloidal_generator) (123 sao, push 2020-12-15, Unlicense): script Fusion 360 sinh hộp số cycloid. Hơn 2 năm không push.
- [WireViz](https://github.com/wireviz/WireViz) (5.373 sao, push 2026-10-25, GPL-3.0): viết sơ đồ dây và đầu nối bằng YAML.

**Học**

- [Robotics 501: Mathematics for Robotics](https://github.com/michiganrobotics/rob501) (3.081 sao, push 2022-03-21, GPL-3.0): môn toán cho robotics của Michigan, cùng trường với [ROB 311](rob311-course.md).
- [Foundations of Robotics](https://foundations-of-robotics.org/) (—): sách mở cho người mới.
- [Calibration Desk Reference](https://www.tangramvision.com/resources/calibration-desk-reference) (—): tài liệu 80 trang về hiệu chuẩn cảm biến của Tangram Vision.
- [Control Challenges](http://janismac.github.io/ControlChallenges/) (—): bài tập điều khiển giải bằng JavaScript ngay trên trình duyệt.
- [Webots](https://cyberbotics.com/) (Apache 2.0 (danh sách ghi)): trình mô phỏng miễn phí, có nhiều mô hình robot sẵn.

# Toàn bộ danh sách

## Open Source Robots

### Rovers and Cars

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [TurtleBot](https://www.turtlebot.com/) | A popular, low-cost, personal robot kit with open-source software, created at Willow Garage | The preferred license for TurtleBot hardware documentation is the… (danh sách ghi) | — | — |  |
| [NASA Open Source Rover](https://github.com/nasa-jpl/open-source-rover) | A build-it-yourself, 6-wheel rover based on the rovers on Mars | Apache-2.0 | 9.854 | 2026-12-09 |  |
| [Sawppy Rover](https://github.com/Roger-random/Sawppy_Rover) | A 3D printed motorized model of Mars rovers Curiosity and Mars 2020 that can be built on $500 budget | MIT | 526 | 2025-09-21 |  |
| [DonkeyCar](https://github.com/autorope/donkeycar) | DIY self-driving platform for small scale cars | MIT | 3.558 | 2026-12-15 |  |
| [MORPH: Modular Open Robotics Platform for Hackers](https://github.com/roaldlemmens/morph) | An affordable modular differential drive platform for open robotics development for hackers | GPL-3.0 | 52 | 2019-03-29 | >2 năm không push |
| [Linorobot](https://github.com/linorobot/linorobot) | ROS Compatible ground robots (2WD, 4WD, Ackermann Steering, Mecanum Drive) | BSD-2-Clause | 1.118 | 2023-05-10 | >2 năm không push |
| [MuSHR](https://github.com/prl-mushr/mushr) | An open-source robotic hardware and software platform for learning and researching AI in a the setting of autonomous vehicles and mobile robotics | BSD-3-Clause | 191 | 2026-08-14 |  |
| [SCUTTLE](https://github.com/scuttlerobot/SCUTTLE) | Open source differential-drive robot designed to support teaching within Multidisciplinary Engineering Technology (MXET) at Texas A&M. The bot is a payload-capable… | CC-BY-SA-4.0 | 92 | 2026-08-03 |  |
| [Mars-Rover](https://github.com/jakkra/Mars-Rover) | Curiosity/Perseverance inspired Rover with open source hardware and software (C++) | MIT | 604 | 2022-10-29 | >2 năm không push |
| [OpenRobot](https://github.com/ob-f/OpenBot) | $50 robot car that interfaces with smartphone for high level control | MIT | 3.944 | 2026-12-07 | đổi thành `ob-f/OpenBot` |
| [OpenMower](https://github.com/ClemensElflein/OpenMower) | an open-source, RTK-GPS enabled mower project | CC BY-NC-SA 4.0 (danh sách ghi) | 6.786 | 2026-09-03 |  |
| [Maker's Pet](https://github.com/makerspet/makerspet_loki) | a $100 open-source ROS2 home pet robot | Apache-2.0 | 70 | 2025-10-04 |  |
| [LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi) | small omnidirectional robot with an [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) attached to it | Apache-2.0 | 1.555 | 2026-08-05 |  |

### Robot Arms

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Dexter](https://github.com/HaddingtonDynamics/Dexter) | Open Source industrial robotics arm project | GPL-3.0 | 438 | 2024-06-17 | >2 năm không push |
| [Reachy 2019](https://github.com/pollen-robotics/reachy-2019) | A 7-DOF prosthesis robotic arm developed by Pollen Robotics | — | 157 | 2022-06-22 | >2 năm không push; đổi thành `pollen-robotics/reachy-2019` |
| [Faze4](https://github.com/Source-Robotics/Faze4-Robotic-arm) | Faze4 is small fully 3d printable Open source 6 axis robotic arm | CERN-OHL-S-2.0 | 938 | 2026-11-10 | đổi thành `Source-Robotics/Faze4-Robotic-arm` |
| [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) | Open Source 3D printable low-cost robot arm for accessible end-to-end learning | Apache-2.0 | 8.524 | 2026-11-20 |  |
| [Pedro](https://github.com/almtzr/Pedro3DFiles) | A small, 3D-printed robotic manupulator with 3 Degress of Freedom | Apache-2.0 | 160 | 2026-12-07 | đổi thành `almtzr/Pedro3DFiles` |
| [OpenArm](https://openarm.dev/) | A bimanual manipulator setup with a BOM cost of around $6,500 and 7 DoF and 6kg payload per arm | Apache 2.0 (danh sách ghi) | — | — |  |

### Quadrupeds

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Stanford Doggo](https://github.com/Nate711/StanfordDoggoProject) | Stanford Doggo is a highly agile robot designed to provide an accessible platform for legged robot research | MIT | 2.589 | 2024-07-08 | >2 năm không push |
| [mjbots quad A0](https://github.com/mjbots/moteus) | The mjbots quad A0 is a small dynamic quadruped, like the MIT mini-Cheetah, but fully open source | Apache-2.0 | 1.419 | 2026-12-04 |  |
| [Stanford Quadruped (Pupper)](https://github.com/stanfordroboticsclub/StanfordQuadruped) | A low cost quadruped robot with the BoM coming to around $600-900 depending on what components you already have | MIT | 1.839 | 2024-10-24 | >2 năm không push |
| [Open Dynamic Robot Initiative](https://open-dynamic-robot-initiative.github.io/) | An Open Torque-Controlled Modular Robot Architecture for Legged Locomotion Research | BSD-3 (danh sách ghi) | — | — |  |
| [Sesame Robot](https://github.com/dorianborian/sesame-robot) | ESP32-based low-cost quadruped robot | Apache-2.0 | 5.342 | 2026-12-09 |  |

### Bipedals

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini) | A miniaturized version of Disney's BDX droid | Apache-2.0 | 4.898 | 2026-01-31 |  |
| [Poppy Humanoid](https://github.com/poppy-project/poppy-humanoid) | An open-source and 3D printed humanoid robot | Hardware CC BY-SA, Software: GPL v3 (danh sách ghi) | 1.116 | 2026-12-03 |  |

## Actuators

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [bam](https://github.com/Rhoban/bam) | A handy tool for characterizing actuator friction for better modeling for simulations | Apache-2.0 | 665 | 2026-12-10 |  |

## Open Source Sensors

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [OpenMV](https://openmv.io/) | The OpenMV project is about creating low-cost, extensible, Python powered, machine vision modules and aims at becoming the “Arduino of Machine Vision“. Hardware | CC BY-SA 3.0, Software Licence: MIT (danh sách ghi) | — | — |  |

## Bionics

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Open-Source Leg](https://opensourceleg.com/) | Open-source actuated leg prosthetics with a total cost of approx | CC BY 3.0 (danh sách ghi) | — | — | link không truy cập được |

## Graphical User Interfaces

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Open MCT](https://github.com/nasa/openmct) | Open MCT (Open Mission Control Technologies) is a next-generation mission control framework for visualization of data on desktop and mobile devices | Apache 2.0 (danh sách ghi) | 13.248 | 2026-12-10 |  |

## Soft Robotics

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [soft robotics toolkit](https://softroboticstoolkit.com/) | The Soft Robotics Toolkit is a collection of shared resources to support the design, fabrication, modeling, characterization, and control of soft robotic devices | Open for research purposes, need to contact the organization for… (danh sách ghi) | — | — |  |
| [Punyo](https://punyo.tech/) | Soft Bubble Grippers for Robust and Perceptive Manipulation from Toyota Research Institute | CC BY-NC 4.0 (danh sách ghi) | — | — |  |

## Machining and 3D Printing

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Cycloidal Reduction Drive Generator](https://github.com/mawildoer/cycloidal_generator) | A cycloidal reduction drive generator script for Autodesk Fusion360 | Unlicense | 123 | 2020-12-15 | >2 năm không push |
| [Pointcloudprinter](https://github.com/marian42/pointcloudprinter) | Prepare pointclouds from aerial LIDAR scans for 3D printing | MIT | 164 | 2021-01-17 | >2 năm không push |
| [LinuxCNC](http://linuxcnc.org/) | Open Source software that can drive milling machines, lathes, 3d printers, laser cutters, plasma cutters, robot arms, hexapods, and more | GPLv2 (danh sách ghi) | — | — |  |
| [Freeloader](https://www.creativemachineslab.com/freeloader.html) | A low cost, desktop size, open source, universal testing machine, designed for inexpensive high-throughput material testing | BSD (according to the paper) (danh sách ghi) | — | — |  |
| [DIY-CNC-machine](https://github.com/maxvfischer/DIY-CNC-machine) | A very thorough DIY build of a CNC machine based on a Makita router with a very permissive licence | — | 2.067 | 2022-02-04 | >2 năm không push |

## Datasets

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [KITTI Vision Benchmark Suite](http://www.cvlibs.net/datasets/kitti/) | Vision benchmark captured in Karlsruhe, contains data fro LiDAR, GPS and stereo cameras | CC BY-NC-SA 3.0 (danh sách ghi) | — | — |  |
| [FLIR Thermal Dataset](https://www.flir.com/oem/adas/adas-dataset-form/) | Synced annotated thermal imagery and non-annotated RGB imagery for reference for ADAS research | — | — | — | link không truy cập được |
| [nuScenes dataset](https://www.nuscenes.org/overview) | Autonomous vehicle dataset that includes approximately 1.4M camera images, 390k LIDAR sweeps, 1.4M RADAR sweeps and 1.4M object bounding boxes in 40k keyframes | — | — | — |  |
| [UZH-FPV Drone Racing Dataset](http://rpg.ifi.uzh.ch/uzh-fpv.html) | Quadrotor racing dataset that contains information from even camera, RGB camera and groundtruth from Leica Nova MS60 laser tracker | CC BY-NC-SA 3.0 (danh sách ghi) | — | — |  |
| [PartNet](https://cs.stanford.edu/~kaichun/partnet/) | A consistent, large-scale dataset of 3D objects annotated with fine-grained, instance-level, and hierarchical 3D part information | MIT (danh sách ghi) | — | — |  |
| [UTBM Robocar dataset](https://epan-utbm.github.io/utbm_robocar_dataset/) | A dataset containing a robotic car sensor data | CC BY-NC-SA 4.0 (danh sách ghi) | — | — |  |
| [UrbanLoco](https://github.com/weisongwen/UrbanLoco) | Another robotic car dataset providing sensor information as a ROS bag | CC BY-NC-SA 4.0 (danh sách ghi) | 485 | 2025-11-27 |  |
| [LIBRE-dataset](https://sites.google.com/g.sp.m.is.nagoya-u.ac.jp/libre-dataset/%E3%83%9B%E3%83%BC%E3%83%A0?authuser=0) | LiDAR Benchmark Reference dataset comparing 12 LiDAR models across various scenarios and conditions for self-driving cars | — | — | — |  |
| [USTC FLICAR Dataset](https://ustc-flicar.github.io/) | a heavy-duty VTOL dataset captured by a robotic bucket truck | — | — | — |  |
| [Open X-Embodiment Dataset](https://robotics-transformer-x.github.io/) | A large open-source real robot dataset | — | — | — |  |
| [L2D Dataset](https://huggingface.co/datasets/yaak-ai/L2D) | A huge dataset captured by driving schools in Germany | — | — | — |  |

## Drones

### Autopilots

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [ArduPilot](http://ardupilot.org/) | Open Source autopilot for multirotors, fixed wings, rovers, boats and submarines | GPLv3 (danh sách ghi) | — | — |  |
| [PX4](https://px4.io/) | PX4 is an open source flight control software for drones and other unmanned vehicles | BSD (danh sách ghi) | — | — |  |
| [Paparazzi](http://wiki.paparazziuav.org/wiki/Main_Page) | Open-source drone hardware and software project encompassing autopilot systems and ground station software for multicopters/multirotors, fixed-wing, helicopters and… | GPLv2 (danh sách ghi) | — | — |  |

## Libraries and Frameworks

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Rerun](https://github.com/rerun-io/rerun) | An SDK for logging computer vision and robotics data paired with a visualizer for exploring that data over time | Apache-2.0 | 12.004 | 2026-12-16 |  |
| [GTSAM](https://github.com/borglab/gtsam) | a BSD-licensed C++ library that implements sensor fusion for robotics and computer vision applications, including SLAM (Simultaneous Localization and Mapping), VO… | BSD (danh sách ghi) | 3.832 | 2026-12-16 |  |
| [Ceres Solver](https://github.com/ceres-solver/ceres-solver) | An open source C++ library for modeling and solving large, complicated optimization problems, used by many organizations for bundle adjustment, SLAM, camera… | BSD-3 Clause (danh sách ghi) | 4.624 | 2026-12-14 |  |
| [Visual Servoing Platform](http://visp.inria.fr/#) | This project is a cross-platform library (Linux, Windows, Mac) that allows prototyping and developing applications using visual tracking and visual servoing technics | GPLv2 (danh sách ghi) | — | — |  |
| [Point Cloud Library](http://pointclouds.org/) | Standalone, large scale, open project for 2D/3D image and point cloud processing | BSD (danh sách ghi) | — | — |  |
| [OpenCV](https://opencv.org/) | Open Source computer vision library | BSD-3 Clause (danh sách ghi) | — | — |  |
| [videoflow](https://github.com/videoflow/videoflow) | Python framework that facilitates the quick development of complex video analysis applications and other series-processing based applications in a multiprocessing… | MIT | 1.043 | 2026-12-07 |  |
| [Robotics Library](https://github.com/roboticslibrary/rl) | Self-contained C++ library for rigid body kinematics and dynamics, motion planning, and control | BSD-2-Clause | 1.221 | 2025-04-15 |  |
| [openpose](https://github.com/CMU-Perceptual-Computing-Lab/openpose) | Real-time multi-person keypoint detection library for body, face, hands, and foot estimation | permissible for non-profits and research organizations, commercial… (danh sách ghi) | 34.664 | 2024-08-03 | >2 năm không push |
| [Raisim](https://raisim.com/) | A physics for rigid-body dynamics simulation | Free for non-commercial use (danh sách ghi) | — | — |  |
| [Open Motion Planning Library](https://github.com/ompl/ompl) | OMPL consists of many state-of-the-art sampling-based motion planning algorithms | BSD-3 Clause (danh sách ghi) | 2.230 | 2026-12-16 |  |
| [evo](https://michaelgrupp.github.io/evo/) | A Python package for the evaluation of odometry and SLAM | GPL-3.0 (danh sách ghi) | — | — |  |
| [MRPT](https://www.mrpt.org/) | Mobile Robot Programming Toolkit provides developers with portable and well-tested applications and libraries covering data structures and algorithms employed in… | BSD (danh sách ghi) | — | — |  |
| [MOOS](http://www.robots.ox.ac.uk/~mobile/MOOS/wiki/pmwiki.php) | a C++ cross platform middle ware for robotics research | — | — | — |  |
| [pinocchio](https://github.com/stack-of-tasks/pinocchio) | a fast and flexible implementation of Rigid Body Dynamics algorithms and their analytical derivatives | BSD-2-Clause | 3.910 | 2026-12-15 |  |
| [OpenSHC](https://github.com/csiro-robotics/syropod_highlevel_controller) | a versatile multilegged robot controller capable of generating body poses and gaits for quasi-static multilegged robots | CSIRO Open Source Software Licence (variation of BSD / MIT) (danh sách ghi) | 187 | 2021-06-17 | >2 năm không push |
| [EXOTica](https://github.com/ipab-slmc/exotica) | a general Optimisation Toolset for Robotics platforms, written in C++ with bindings for Python | BSD-3-Clause | 165 | 2026-10-14 |  |
| [Crocoddyl](https://github.com/loco-3d/crocoddyl) | an optimal control library for robot control under contact sequence | BSD-3-Clause | 1.348 | 2026-12-14 |  |
| [Open3D](https://github.com/isl-org/Open3D) | an open-source library that supports rapid development of software that deals with 3D data | MIT (danh sách ghi) | 14.344 | 2026-12-13 |  |
| [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python) | this toolbox brings robotics-specific functionality to Python, and leverages Python's advantages of portability, ubiquity and support, and the capability of the… | MIT | 3.629 | 2026-12-16 |  |
| [Fields2Cover](https://github.com/Fields2Cover/Fields2Cover) | A modular and extensible Coverage Path Planning library | BSD-3-Clause | 948 | 2026-12-11 |  |
| [Segment Anything](https://github.com/facebookresearch/segment-anything) | The Segment Anything Model (SAM) produces high quality object masks from input prompts such as points or boxes, and it can be used to generate masks for all objects… | Apache-2.0 | 55.252 | 2024-09-18 | >2 năm không push |
| [LeRobot](https://github.com/huggingface/lerobot) | Developped by Hugging Face, LeRobot provides models, datasets and tools for real-world robotics in PyTorch | Apache-2.0 | 29.501 | 2026-12-15 |  |
| [LiveKit](https://github.com/livekit/livekit) | LiveKit is an open-source WebRTC SFU & SDKs to enable low-latency realtime streaming of video, audio, & data | Apache-2.0 | 22.707 | 2026-12-16 |  |

### SLAM

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Cartographer](https://github.com/cartographer-project/cartographer) | 2D and 3D SLAM library, supports multiple platforms and sensor configurations | Apache-2.0 | 8.036 | 2024-01-05 | >2 năm không push; đổi thành `cartographer-project/cartographer` |
| [GMapping](https://openslam-org.github.io/gmapping.html) | GMapping is a highly efficient Rao-Blackwellized particle filer to learn grid maps from laser range data | BSD-3-Clause (danh sách ghi) | — | — |  |
| [hector_slam](https://github.com/tu-darmstadt-ros-pkg/hector_slam) | hector_slam contains ROS packages related to performing SLAM in unstructured environments like those encountered in the Urban Search and Rescue (USAR) scenarios of… | BSD (danh sách ghi) | 745 | 2026-11-25 |  |
| [TinySLAM](http://wiki.ros.org/tiny_slam) | This package provides ROS implentation of the [tinySLAM](https://openslam.org/tinyslam.html) that is one of the most simpliest and lightweight SLAM methods | MIT (danh sách ghi) | — | — |  |
| [xivo](https://github.com/ucla-vision/xivo) | A library for visual-inertial odometry and mapping | — | 890 | 2023-02-24 | >2 năm không push |
| [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) | A ROS package for 2D lifelong mapping and localization in potentially massive maps | LGPL-2.1 | 2.819 | 2026-12-14 |  |
| [Kimera](https://github.com/MIT-SPARK/Kimera) | C++ library for real-time metric-semantic simultaneous localization and mapping | BSD-2-Clause | 2.153 | 2021-01-30 | >2 năm không push |
| [LaMA](https://github.com/iris-ua/iris_lama) | A  lightweight Localization and Mapping library | BSD-3-Clause | 354 | 2024-03-11 | >2 năm không push |
| [RTAB-Map](https://introlab.github.io/rtabmap/) | RTAB-Map (Real-Time Appearance-Based Mapping) is a RGB-D, Stereo and Lidar Graph-Based SLAM approach based on an incremental appearance-based loop closure detector | depends on the build type and usage, please see website for more… (danh sách ghi) | — | — |  |
| [Basalt](https://gitlab.com/VladyslavUsenko/basalt) | Library for visual-inertial odometry and mapping | BSD-3 Clause (danh sách ghi) | — | — |  |
| [LIO-SAM](https://github.com/TixiaoShan/LIO-SAM) | A real-time lidar-inertial odometry package with very promising results for multi-beam LiDARS | BSD-3-Clause | 4.999 | 2026-11-27 |  |

## Simulators

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [v-rep](http://www.coppeliarobotics.com/) | A robot simulator with integrated development environment | — | — | — |  |
| [ARGoS](https://www.argos-sim.info/) | ARGoS is a multi-physics robot simulator | MIT (danh sách ghi) | — | — |  |
| [Gazebo](http://gazebosim.org/) | Open Source simulator that plays nicely with ROS developed by OSRF. Supports 4 physics engines | Apache 2.0 (danh sách ghi) | — | — |  |
| [Webots](https://cyberbotics.com/) | Free and open source simulator that includes a large collection of robots, sensors, actuators and objects model.s | Apache 2.0 (danh sách ghi) | — | — |  |
| [CARLA](http://carla.org/) | Open-source simulator for autonomous driving research | MIT (danh sách ghi) | — | — |  |
| [AirSim](https://github.com/microsoft/AirSim) | A simulator for drones, cars and more, built on Unreal Engine and made by Microsoft | MIT (danh sách ghi) | 18.684 | 2026-09-15 |  |
| [OpenRAVE](http://openrave.org/docs/latest_stable/) | OpenRAVE provides an environment for testing, developing, and deploying motion planning algorithms in real-world robotics applications | LGPL v.3.0 (danh sách ghi) | — | — | link không truy cập được |
| [Flightmare](https://github.com/uzh-rpg/flightmare) | An Open Flexible Quadrotor Simulator | MIT (danh sách ghi) | 1.469 | 2024-06-14 | >2 năm không push |
| [pyrobosim](https://github.com/sea-bass/pyrobosim) | ROS2 enabled 2D mobile robot simulator for behavior prototyping | MIT | 393 | 2026-12-07 |  |
| [mvsim](https://github.com/MRPT/mvsim) | lightweight, dnyamical simulator for 2D vehicles and robots | BSD-3-Clause | 422 | 2026-12-15 |  |
| [Isaac Sim](https://developer.nvidia.com/isaac/sim) | Proprietary simulator from NVIDIA with advanced physics, AI-based features, and GPU-accelerated capabilities | — | — | — |  |

## Middleware

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [ROS](https://www.ros.org/) | The Robot Operating System (ROS) is a set of software libraries and tools that help you build robot applications | — | — | — |  |
| [MOOS-IvP](https://oceanai.mit.edu/moos-ivp/pmwiki/pmwiki.php?n=Main.HomePage) | MOOS-IvP is a set of open source C++ modules for providing autonomy on robotic platforms, in particular autonomous marine vehicles | — | — | — |  |
| [YARP](https://github.com/robotology/yarp) | Yet Another Robot Platform middleware for robotics | — | 608 | 2026-12-16 |  |
| [Viam](https://www.viam.com/) | Viam is an open source software platform that's modular, pluggable, and designed to work with any hardware with sensing, compute, and actuation | — | — | — |  |
| [DORA](https://github.com/dora-rs/dora) | middleware designed to streamline and simplify the creation of AI-based robotic applications | Apache-2.0 | 4.134 | 2026-12-16 |  |
| [Copper](https://github.com/copper-project/copper-rs) | Copper is a user-friendly runtime engine for creating fast and reliable robots | Apache-2.0 | 1.575 | 2026-12-15 |  |

## ROS

### Libraries and Packages

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [towr](http://wiki.ros.org/towr) | A light-weight, Eigen-based C++ library for trajectory optimization for legged robots | BSD 3-Clause (danh sách ghi) | — | — |  |
| [BehaviourTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) | Behavior Trees Library in C++ | MIT | 4.339 | 2026-12-14 |  |
| [PlotJuggler](https://github.com/PlotJuggler/PlotJuggler) | QT5 based application to display time series in plots, using an intuitive "drag and drop" interface | MPL-2.0 | 6.392 | 2026-12-11 | đổi thành `PlotJuggler/PlotJuggler` |
| [rosshow](https://github.com/dheera/rosshow) | Visualize ROS topics inside a terminal with Unicode/ASCII art | BSD-3-Clause | 1.155 | 2025-12-29 |  |
| [Astrobee Robot Software](https://github.com/nasa/astrobee) | NASA Astrobee Robot Software | Apache-2.0 | 1.442 | 2025-12-02 |  |
| [vector_ros](https://github.com/betab0t/vector_ros) | ROS package for Anki Vector home robot | GPL-3.0 | 84 | 2019-06-19 | >2 năm không push |
| [SMACC](https://github.com/robosoft-ai/SMACC) | an event-driven, asynchronous, behavioral state machine library for real-time ROS (Robotic Operating System) applications written in C++ | BSD-3-Clause | 329 | 2023-04-24 | >2 năm không push; đổi thành `robosoft-ai/SMACC` |
| [Robot-Runner](https://github.com/S2-group/robot-runner) | Robot Runner (RR) is a tool to automatically execute measurement-based experiments on robotics software | MIT | 28 | 2024-07-18 | >2 năm không push |
| [Allan Variance ROS](https://github.com/ori-drs/allan_variance_ros) | ROS package which loads a rosbag of IMU data and computes Allan Variance parameters | BSD-3-Clause | 704 | 2025-01-23 |  |
| [Voxgraph](https://github.com/ethz-asl/voxgraph) | Globally consistent volumetric mapping framework | BSD-2-Clause | 557 | 2022-05-06 | >2 năm không push |
| [Wavemap](https://github.com/ethz-asl/wavemap) | Fast, efficient and accurate multi-resolution, multi-sensor 3D occupancy mapping | BSD-3-Clause | 586 | 2024-12-30 |  |
| [jupyetlab-urdf](https://github.com/IsabelParedes/jupyterlab-urdf) | An extension to display URDF in JupyterLab | BSD-3-Clause | 2 | 2026-08-18 | đổi thành `IsabelParedes/jupyterlab-urdf` |
| [Quad-SDK](https://github.com/robomechanics/quad-sdk) | ROS-based framework for agile quadrupedal locomotion | MIT | 977 | 2026-12-08 |  |
| [Aerostack2](https://github.com/aerostack2/aerostack2) | framework that helps developers design and build the control architecture of aerial robotic systems | BSD-3-Clause | 423 | 2026-12-02 |  |
| [race_stack](https://github.com/ForzaETH/race_stack) | full stack for F1TENTH autonomous scaled cars based on ROS 1 | MIT | 187 | 2026-12-15 |  |
| [ROS 2 Benchmark Container](https://github.com/irobot-ros/ros2-benchmark-container) | A Dockerized performance benchmarking suite for ROS 2 that automates testing, comparative analysis, and report generation across multiple RMW implementations and… | BSD-3-Clause | 42 | 2026-11-16 |  |
| [ros2_medkit](https://github.com/selfpatch/ros2_medkit) | Structured fault management for ROS 2 — persistent fault lifecycle, REST/SSE API, root cause correlation, and automatic rosbag capture on fault | Apache-2.0 | 294 | 2026-12-15 |  |
| [FusionCore](https://github.com/manankharwar/fusioncore) | ROS 2 UKF sensor fusion for IMU, wheel encoders and GPS. 22-state filter with ECEF-native GPS handling, automatic IMU bias estimation, adaptive noise covariance and… | Apache-2.0 | 390 | 2026-11-19 |  |

### Drones

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [ROSflight](http://rosflight.org/) | ROSflight is an autopilot system designed from the ground up with researchers in mind, and for easy integration with ROS | BSD 3-Clause (danh sách ghi) | — | — |  |
| [rpg_quadrotor_control](https://github.com/uzh-rpg/rpg_quadrotor_control) | A complete framework for flying quadrotors based on control algorithms developed by the [Robotics and Perception Group](https://www.ifi.uzh.ch/en/rpg.html) at… | — | 735 | 2021-09-20 | >2 năm không push |

### ROS web tools/frameworks

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [roslibjs](https://github.com/RobotWebTools/roslibjs) | A standard ROS JavaScript library | BSD (danh sách ghi) | 833 | 2026-12-14 |  |
| [web_video_server](https://github.com/RobotWebTools/web_video_server) | HTTP Streaming of ROS Image Topics in Multiple Formats | BSD-3-Clause | 389 | 2026-10-29 |  |
| [Webviz](https://github.com/cruise-automation/webviz) | A web based application for playback and visualization of ROS bag files made by Cruise Automation | Apache-2.0 | 2.343 | 2022-12-17 | >2 năm không push |
| [Transitive](https://github.com/transitiverobotics/transitive) | A full-stack framework for robotic capabilities that connect robot, cloud, and web | Apache-2.0 | 155 | 2026-12-15 |  |
| [transAct](https://github.com/transitiverobotics/transact) | An open-source robot fleet management dashboard | Apache-2.0 | 139 | 2026-12-10 |  |

### Interest groups

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Autoware](https://www.autoware.org/) | The Autoware Foundation is a non-profit organization supporting open-source projects enabling self-driving mobility | — | — | — |  |
| [ROS-Industrial](https://rosindustrial.org/) | ROS-Industrial is an open-source project that extends the advanced capabilities of ROS software to industrial relevant hardware and applications | — | — | — |  |

## Motor Control

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [VESC](https://vesc-project.com/) | An open source ESC project | — | — | — |  |
| [ODrive](https://odriverobotics.com/) | "A hobby motor for robotics". Can control two motors at the same time | MIT (Hardware, Software) (danh sách ghi) | — | — |  |
| [STMBL](https://github.com/rene-dev/stmbl) | AC Servo Driver for STM32F4 | GPL-3.0 | 992 | 2023-08-23 | >2 năm không push |
| [SimpleFOC](https://simplefoc.com/) | Arduino Compatible Open Source Field Oriented Control (FOC) project | MIT (danh sách ghi) | — | — |  |

## Electronics

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [WireViz](https://github.com/wireviz/WireViz) | A tool for documenting cables, wiring harnesses and connector pinouts by describing them in YAML format | GPL-3.0 | 5.373 | 2026-10-25 | đổi thành `wireviz/WireViz` |

## Books and Courses

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) | Python sample codes for robotics algorithms | MIT (danh sách ghi) | 31.127 | 2026-12-14 |  |
| [Kalman and Bayesian Filters in Python](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) | Kalman Filter book using Jupyter Notebook | CC (danh sách ghi) | 19.552 | 2024-08-07 | >2 năm không push |
| [SLAM for Dummies](https://dspace.mit.edu/bitstream/handle/1721.1/119149/16-412j-spring-2005/contents/projects/1aslam_blas_repo.pdf) | Introductory document to SLAM and Extended Kalman Filter | — | — | — |  |
| [Practical Deep Learning for Coders](https://course.fast.ai/index.html) | Free course on neural networks from [fast.ai](https://www.fast.ai/) | — | — | — |  |
| [A Machine Learning Course with Python](https://github.com/instillai/machine-learning-course) | Freely available Machine Learning course using Python developed by [Machine Learning Mindset](https://www.machinelearningmindset.com/blog/) | — | 7.040 | 2024-11-27 | >2 năm không push |
| [Robotics 501: Mathematics for Robotics](https://github.com/michiganrobotics/rob501) | ROB 501: Mathematics for Robotics, is a graduate-level course at the University of Michigan that introduces applied mathematics for robotics engineers | GPL-3.0 | 3.081 | 2022-03-21 | >2 năm không push |
| [Calibration Desk Reference](https://www.tangramvision.com/resources/calibration-desk-reference) | an 80 page long document on sensor calibration from Tangram Vision with a direct download link on the website | — | — | — |  |
| [Elements of Robotics](https://link.springer.com/book/10.1007/978-3-319-62533-1) | Open access book on robotics, directed towards beginners | — | — | — |  |
| [Foundations of Robotics](https://foundations-of-robotics.org/) | an Open-access book on robotics, rather for beginners | — | — | — |  |

## Tutorials

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Flying planes with JavaScript](https://pomax.github.io/are-we-flying/) | a tutorials on integrating with Microsoft Flight Simulator 2020 API that ends with developing some autopilot-like functionality | — | — | — |  |
| [Interactive PCL Tutorial](https://limhyungtae.github.io/pcl_tutorial) | Interactive tutorials for the Point Cloud Library covering filters, normal estimation, segmentation, clustering, ICP, and more | — | — | — |  |

## Other

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Examples of AI Gaming the Rules](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vRPiprOaC3HsCf5Tuum8bRfzYUiKLRqJmbOoC-32JorNdfyTiRRsR7Ea5eWtvsWzuxo8bjOxCG84dAg/pubhtml) | Sometimes it's convenient for the algorithm to pause the simulation to get the highest score | — | — | — |  |
| [OSRTOS](https://www.osrtos.com/) | A list of open source Real Time Operating Systems (RTOS) | CC BY-SA 3.0 (danh sách ghi) | — | — |  |
| [Haptipedia](https://haptipedia.org/) | An online, open-source, visualization of a growing database of 105+ haptic devices invented since 1992 | — | — | — |  |
| [Board-DB](https://www.hackerboards.com) | A searchable database of single board computers | — | — | — |  |
| [A fast introduction to Robotics (v 2.0)](https://medium.com/@harshmaithani09/a-fast-introduction-to-robotics-v-2-0-6d07516e053f) | A hand-picked selection of Robotics resources covering robotics from various angles | — | — | — |  |
| [ContinuumRobotExamples](https://github.com/JohnDTill/ContinuumRobotExamples) | Continuum robots have elastic links which are capable of large-scale continuous deformations | MIT | 197 | 2026-05-15 |  |
| [AI Incident Database](https://incidentdatabase.ai/summaries/incidents) | a well documented database of AI incidents | — | — | — |  |
| [ROS Robotics Companies](https://github.com/vmayoral/ros-robotics-companies) | a list of companies using ROS 1 or ROS 2 | — | 1.899 | 2026-09-02 |  |
| [Control Challenges](http://janismac.github.io/ControlChallenges/) | a set of control challanges that you can solve in the browser using Javascript | — | — | — |  |
| [Robotics Conferences and School List](https://torydebra.github.io/AwesomeRoboticsConferencesAndSchoolsList/) | lists of robotics-related conferences and summer/winter schools | — | — | — |  |
| [Arduino Library](https://thearduinolibrary.com/) | A library of thousands of Arduino libraries that contains a powerful search capabilities | — | — | — |  |

## Documentaries

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [Pulling Power from the Sky: The Story of Makani](https://youtu.be/qd_hEja6bzE) | A documentary on Makani, a company that was producing energy from wind using kites | — | — | — |  |
| [How to Start a Robot Revolution](https://www.youtube.com/watch?v=ErHAhRiUaY0) | a Red Hat documentary on ROS | — | — | — |  |

## Awesome Robotics Lists

| Mục | Mô tả (trích danh sách) | Giấy phép | Sao | Push cuối | Ghi chú |
|---|---|---|---|---|---|
| [kiloreux](https://github.com/kiloreux/awesome-robotics) |  | — | 7.362 | 2024-09-22 | >2 năm không push |
| [ahundt](https://github.com/ahundt/awesome-robotics) |  | — | 1.542 | 2024-01-10 | >2 năm không push |
| [jslee02](https://github.com/jslee02/awesome-robotics-libraries) |  | CC0-1.0 | 3.142 | 2026-12-15 |  |
| [Awesome ROS 2](https://github.com/fkromer/awesome-ros2#readme) |  | — | — | — | repo không còn (404) |
| [Awesome Robotic Tooling](https://github.com/Ly0n/awesome-robotic-tooling) |  | CC0-1.0 | 3.948 | 2023-11-20 | >2 năm không push |
| [Awesome Cloud Robotics](https://github.com/Airbotics/awesome-cloud-robotics) |  | — | 138 | 2023-10-24 | >2 năm không push |
| [Awesome Robotics Projects](https://github.com/mjyc/awesome-robotics-projects) |  | CC0-1.0 | 1.866 | 2026-02-13 |  |
| [Awesome-LLM-Robotics](https://github.com/GT-RIPL/Awesome-LLM-Robotics) |  | BSD-3-Clause | 4.515 | 2026-10-29 |  |
| [Best of Robot Simulators](https://github.com/knmcguire/best-of-robot-simulators) |  | CC-BY-SA-4.0 | 1.512 | 2026-12-10 |  |

# Nguồn

- [S1] README `msadowski/awesome-weekly-robotics` @ `b2d09f0` (31/05/2026); `gh api repos/msadowski/awesome-weekly-robotics` chạy 16/12/2026.
- [S2] Script phân tích README, truy vấn GitHub GraphQL cho 100 repo và kiểm HTTP cho 68 link ngoài GitHub, chạy 16/12/2026. Link trả 403, 406, 429, 503 được coi là còn sống vì đó là chặn bot; `px4.io` và `haptipedia.org` kiểm lại bằng curl trả 200.
- [S3] `docs/velstand_policy.md` của `pollen-robotics/microduck_rl` @ `5cb94ac`: Hub `apirrone/velstand_v7_yaw_remap`.

# Liên quan

[Danh mục tool đã chọn](robotics-open-source-tools.md) · [Lộ trình học 6 tháng](robotics-learning-map.md) · [Môn ROB 311](rob311-course.md)
