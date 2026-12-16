---
type: system
title: Microduck — robot vịt hai chân mã nguồn mở của Pollen Robotics
description: Robot hai chân cao khoảng 25 cm, nặng khoảng 800 g, 15 servo Dynamixel XL330, đi bằng policy học tăng cường (RL) huấn luyện trong MuJoCo. Phần cứng, firmware và code huấn luyện đều công khai.
tags: [biped, reinforcement-learning, sim2real, mujoco, dynamixel, pollen-robotics, open-hardware]
timestamp: 2026-12-11T13:50:00+07:00
when:
  - "Muốn học robot hai chân đi bằng RL, cần một ví dụ mã nguồn mở hoàn chỉnh từ phần cứng đến policy"
  - "Thiết kế robot nhỏ dùng servo XL330, cần xem cách đi dây bus servo và chia board"
  - "Cân nhắc mua kit Microduck hay tự build lại từ file thiết kế HeyPCB"
---
# Microduck là gì

Microduck là robot vịt hai chân nhỏ do Pollen Robotics làm; trang sản phẩm ghi thương hiệu «Pollen Robotics × Hugging Face» [S3]. Robot cao khoảng 25 cm, nặng khoảng 800 g. Nó đi, ngồi, đứng dậy khi ngã, nhặt đồ bằng mỏ, đá bóng và trượt patin. Mọi chuyển động đến từ policy mạng nơ-ron huấn luyện bằng RL trong mô phỏng, rồi chạy thẳng trên robot thật (sim2real) [S1][S2].

Robot bán dạng đặt trước giá 399 USD chưa gồm thuế và phí ship; đặt trước mở từ 27/08/2026 [S3].

# Ba phần của hệ thống

| Phần | Nằm ở đâu | Nội dung chính |
|---|---|---|
| Phần mềm chạy trên robot | repo `pollen-robotics/microduck` (Rust) | Vòng điều khiển 50 Hz trên chip Rockchip RK3566, nạp policy ONNX, điều khiển 15 servo [S1] |
| Huấn luyện policy | repo `pollen-robotics/microduck_rl` (Python, mjlab trên MuJoCo Warp, PPO) | Môi trường huấn luyện, công thức sim2real, xuất ONNX [S2] |
| Phần cứng | file thiết kế công khai; bản dựng lại trên HeyPCB | 4 board mạch, 15 servo, 74 chi tiết, 21 cáp, 30 bước lắp [S4] |

## Phần mềm trên robot

Phần mềm viết bằng Rust, một workspace, không dùng framework. Mỗi chức năng là một daemon riêng [S1]:

- `robotd`: vòng điều khiển và bus motor.
- `updaterd`: cài bản phát hành có chữ ký, tự quay lại bản cũ khi robot khởi động không khỏe.
- `configd` (wifi, định danh), `btd` (Bluetooth cho điện thoại), `padd` (gamepad), `autod` (tự hành), `mediad` (camera qua WebRTC), `tofd` (cảm biến khoảng cách).

Các daemon nói chuyện qua một hợp đồng JSON-RPC trên Unix socket. App, console, gamepad và script đều gửi cùng một bộ lệnh [S1]. Repo có chế độ mô phỏng: `scripts/duck-sim` chạy daemon thật với thân robot trong MuJoCo, nên học được phần mềm mà chưa cần robot [S1].

## Huấn luyện policy

Policy huấn luyện ở 50 Hz bằng PPO trên mjlab (MuJoCo Warp), rồi xuất ONNX cho robot [S2]. Công thức sim2real gồm mô hình vật lý actuator BAM (của Rhoban), domain randomization (ngẫu nhiên hóa tham số mô phỏng) và mô phỏng độ rơ bánh răng (backlash) [S2]. Bài học thiết kế reward được tóm trong `AGENTS.md` của repo đó [S2].

Các bài huấn luyện có sẵn: đi theo lệnh vận tốc (bài chính), đi kèm tự đứng dậy, đứng dậy từ tư thế ngã, ngồi và đứng, cúi nhặt đồ bằng mỏ, đá bóng, lộn vòng, trượt patin [S2]. Một policy đi dùng được cần khoảng 1–2 giờ trên GPU với 4096 môi trường song song [S2]. Policy đã huấn luyện và trình mô phỏng chạy trên web có trên Hugging Face [S4].

## Phần cứng

- Máy tính: Radxa ZERO 3W; camera Arducam B0390; loa; cảm biến khoảng cách nối qua cổng Qwiic [S4].
- 15 servo ROBOTIS XL330-M288-T: mỗi chân 5 (hông xoay, hông nghiêng, hông gập, gối, cổ chân), đầu và cổ 5 (gập cổ, gập đầu, xoay đầu, nghiêng đầu, mỏ) [S4].
- 4 board mạch [S4]:
  - Robot HAT: board gắn lên máy tính, 4 lớp đồng, 116 linh kiện, có codec âm thanh, ampli, IMU LSM6DSV16X, nguồn hạ áp AP63205 (giấy phép Apache-2.0).
  - Battery board: nhận điện từ pin cỡ NP-F550.
  - Servo hub: 4 cổng servo JST EH, mỗi cổng là một chuỗi servo nối tiếp.
  - IMU bridge: vi điều khiển GD32F303, IMU thứ hai, bộ đệm bus servo (74LVC1G125/126).
- Mỗi servo có một ID trên bus: chân phải 10–14, chân trái 20–24, cổ và đầu 30–34, IMU bridge 200 [S4].
- Giấy phép: cơ khí CC BY-NC-SA 4.0 (không dùng thương mại); board Apache-2.0 hoặc CERN-OHL-P-2.0; mô hình MuJoCo Apache-2.0 [S4].

# Nên bắt đầu học từ đâu

Bước đầu không cần phần cứng: chạy policy có sẵn trong MuJoCo trên Mac và lái bằng bàn phím. Đã chạy được ngày 14/12/2026, xem [runbook](../runbooks/microduck-sim-on-mac.md). Lệnh tiến nhỏ hơn khoảng 0,3 m/s thì vịt đứng yên, xem [gotcha vùng chết](../gotchas/microduck-velstand-command-dead-zone.md). Bước kế (đề xuất): đọc `docs/design/architecture.md` của `microduck`. Huấn luyện policy mới cần GPU CUDA, xem [gotcha về GPU](../gotchas/microduck-rl-needs-cuda.md).

# Nguồn

- [S1] README `pollen-robotics/microduck` @ `f18bcba` (đọc 11/12/2026): https://github.com/pollen-robotics/microduck
- [S2] README `pollen-robotics/microduck_rl` nhánh `develop` @ `5cb94ac` (đọc 11/12/2026): https://github.com/pollen-robotics/microduck_rl
- [S3] Trang sản phẩm Pollen (đọc 11/12/2026): https://pollen-robotics.com/microduck/
- [S4] Bản dựng lại của HeyPCB, trang https://heypcb.ai/microduck (đọc 11/12/2026). HeyPCB ghi rõ đây là bản dựng lại không chính thức, theo bản phát triển, chưa build thật và chưa kiểm đầy đủ. Nguồn HeyPCB dùng: `microduck@4024f6e`, `microduck_rl@0daab16`, `elec_RPI_Robot_HAT@6de8628`. Bài giới thiệu trên X: https://x.com/heypcbai/status/2130799717336612886

# Liên quan

[Runbook chạy trên Mac](../runbooks/microduck-sim-on-mac.md) · [Gotcha: vùng chết của lệnh](../gotchas/microduck-velstand-command-dead-zone.md) · [Gotcha: huấn luyện cần GPU CUDA](../gotchas/microduck-rl-needs-cuda.md) · [Gotcha: điện áp pin cao hơn định mức servo](../gotchas/microduck-battery-above-servo-rating.md)
