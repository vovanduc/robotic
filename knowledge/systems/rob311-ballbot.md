---
type: system
title: ROB 311 ballbot (Đại học Michigan) — robot giữ thăng bằng trên quả bóng rổ bằng 3 bánh omni
description: Robot tự build của môn ROB 311 (mùa thu 2022). Raspberry Pi 4 chạy vòng điều khiển Python 200 Hz, Raspberry Pi Pico đọc IMU và encoder rồi xuất PWM cho 3 motor Pololu 37D 70:1. Hai vòng PID lồng nhau trên mỗi mặt phẳng — giữ thăng bằng và lái theo vận tốc bóng. Có danh sách linh kiện, file CAD và code, nhưng thiếu firmware và thư viện giao tiếp.
tags: [ballbot, balance, omni-wheel, pid, raspberry-pi, pico, imu, encoder, umich, rob311]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Muốn tự build một robot tự giữ thăng bằng, cần ví dụ hoàn chỉnh từ linh kiện đến code điều khiển"
  - "Cần số liệu thật của một ballbot: kích thước, motor, tốc độ vòng lặp, hệ số PID"
  - "Chạy code ROB 311 trên Raspberry Pi, cần biết Pi và Pico chia việc thế nào"
---
# Ý chính

Ballbot là robot đứng trên một quả bóng rổ cỡ 7 và tự giữ thăng bằng, giống con lắc ngược. Ba bánh omni đặt cách nhau 120° đẩy quả bóng. Robot không đứng được nếu không có cảm biến và điều khiển [S1]. Đây là dự án xuyên suốt môn ROB 311, môn đại học về thiết kế cơ khí, truyền động, cảm biến và điều khiển của Đại học Michigan [S2].

Repo là tài liệu môn học (GPL-3.0), không phải sản phẩm. Nó thiếu firmware của Pico và thư viện giao tiếp `MBot`, nên code Python không chạy được nếu chỉ có repo này. Xem [gotcha phụ thuộc thiếu](../gotchas/rob311-missing-dependencies.md).

# Phần cứng

| Nhóm | Linh kiện chính | Nguồn |
|---|---|---|
| Truyền động | 3 motor Pololu 37D 70:1, 12 V, encoder 64 CPR (Pololu #4754); 3 bánh omni ServoCity 3604 đường kính 96 mm (6 nửa bánh); 3 hub 1309 | [S3][S4] |
| Điều khiển | Raspberry Pi 4 + thẻ microSD 16 GB; board tự làm gồm Raspberry Pi Pico, IMU MPU-9250/6500, 3 driver motor DRV8874, mạch hạ áp từ 12 V | [S3] |
| Khung | 2 tấm acrylic 12 × 12 × 3/16 in cắt laser; giá motor in FDM hoặc SLS; trụ đỡ, vít McMaster | [S3][S5] |
| Khác | Pin 12 V (slide ghi 6 Ah), tay cầm PS4, bóng rổ cỡ 7, đèn BlinkM | [S3][S6] |

Danh sách linh kiện (BOM) không ghi giá [S3]. Mã McMaster của vít và trụ đỡ lấy từ tên file STEP trong `Labs/Lab 03 - Design Files/` [S5].

Motor, theo datasheet Pololu, dòng 12 V tỉ số 70:1: không tải 150 vòng/phút, dòng kẹt 5,5 A, mô-men kẹt khoảng 27 kg·cm. Mô-men liên tục nên giữ dưới 100 kg·mm, và không cho motor kẹt [S4].

# Phần mềm

| Nơi chạy | Việc | Nguồn |
|---|---|---|
| Pico (firmware C, Pico SDK) | Đọc IMU qua I²C 400 kHz (DMP 200 Hz), đọc encoder 3 motor, xuất PWM cho DRV8874 | [S7] |
| Raspberry Pi 4 (Python) | Vòng điều khiển 200 Hz, nhận lệnh tay cầm PS4, ghi log, gửi dữ liệu vẽ đồ thị | [S7][S8] |
| Laptop | `server.py` (ZMQ + pyqtgraph) vẽ đồ thị thời gian thực từ Pi | [S9] |

Pi và Pico nói chuyện qua cổng USB serial (`/dev/ttyACM0`) [S10]. Tin nhắn là mảng NumPy có cấu trúc [S8]:

- Topic 101 (Pi gửi Pico): `kill`, `motor_1_duty`, `motor_2_duty`, `motor_3_duty`.
- Topic 121 (Pico gửi Pi): `timestep`, `theta_roll`, `theta_pitch`, `theta_yaw`, góc bánh `psi_1..3` và vận tốc bánh `dpsi_1..3`.

Vòng lặp dùng lớp `SoftRealtimeLoop` để giữ nhịp 200 Hz và thoát sạch khi nhấn Ctrl-C [S8]. Bài giảng dặn chạy vòng lặp qua SSH (PuTTY), không chạy trong terminal của VS Code, vì VS Code làm lệch nhịp vòng lặp [S10].

# Bộ điều khiển (bản hoàn chỉnh của khóa, `ROB311_steering_demo.py`)

Mỗi mặt phẳng nghiêng (x và y) có hai bộ PID chạy song song. Kết quả cộng lại rồi đổi thành 3 lệnh motor [S8][S10]:

| Vòng | Đo | Đặt | Hệ số | Giới hạn |
|---|---|---|---|---|
| Giữ thăng bằng (vòng trong) | Góc nghiêng thân θ từ IMU | 0 | Kp = 9, Ki = 0, Kd = 0,05 | ±0,6 duty |
| Lái theo vận tốc (vòng ngoài) | Vận tốc quay bóng φ̇ tính từ encoder | Từ tay cầm, tối đa 0,85 rad/s | Kp = 0,5, Ki = Kd = 0 | ±0,4 duty |
| Quay quanh trục đứng | (không đo) | Nút R1/L1, Tz = ±0,5 | — | — |

Ba luật an toàn trong code [S8]:

- Vòng lái chỉ bật khi |φ̇| > 0,5 rad/s hoặc khi có lệnh từ tay cầm. Đây là vùng chết để chống rung do độ rơ bánh răng.
- Khi góc nghiêng vượt 4°, vòng lái bị tắt hẳn, chỉ còn vòng giữ thăng bằng.
- Vòng lái yếu hơn vòng thăng bằng (0,4 so với 0,6), để vòng lái không kéo đổ robot [S10].

Bộ lọc: góc θ qua trung bình động có trọng số [20, 40, 60, 80]; vận tốc bóng φ̇ qua bộ lọc FIR thông thấp 0,8 Hz, 100 hệ số, tần số lấy mẫu 200 Hz [S8].

Công thức đổi mô-men từ ba bánh sang bóng và động học nằm ở [bài riêng](../domain/ballbot-omniwheel-torque-map.md).

# Kích thước dùng trong code

Theo bản vẽ thực tế: bán kính bóng R_k = 119,25 mm, bán kính bánh R_w = 47,8 mm, góc tiếp xúc α = 45° [S11]. Code lái dùng `RW = 0.048`, `RK = 0.1210`, khối lượng bóng `MK = 0.62369` kg, quán tính bóng `IK = 0.00365` kg·m² [S8]. Các file khác ghi lệch, xem [gotcha thông số lệch](../gotchas/rob311-parameter-mismatch.md).

# Cuộc thi cuối khóa (bộ điều khiển phải qua được cả bốn)

Giữ thăng bằng khoảng 10 phút; quay nhanh nhất có thể khoảng 2 phút; giữ thăng bằng trên sàn rung (robot hexapod của phòng lab) khoảng 2 phút; lái theo hình vuông 4 × 4 ft khoảng 4 phút [S12].

# Repo và bản fork

- Gốc: `michiganrobotics/rob311`, 1.345 sao, 256 fork, giấy phép GPL-3.0, lần push cuối 22/05/2024 [S2].
- Fork của chủ dự án: `vovanduc/rob311`, trùng gốc ở commit `6861e24`. Bản clone để đọc: `~/Code/tools/rob311` (424 MB, chủ yếu là PDF bài giảng và file CAD). Không chép vào repo `robotic`.
- Video bài giảng: [playlist YouTube ROB 311 Fall 2022](https://www.youtube.com/watch?v=aZ-mrETfKmE&list=PLdPQZLMHRjDIWDJDjiBKjFe7ETD_rssB9) [S2].
- Nội dung từng bài giảng, lab và bài tập: [tham chiếu môn ROB 311](../reference/rob311-course.md).

# Nguồn

Mọi đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`. PDF đọc bằng trích xuất văn bản ngày 16/12/2026; số liệu trên ảnh slide ghi rõ ở bài tham chiếu.

- [S1] `ROB311_Syllabus.pdf` p.1.
- [S2] `README.md`; `gh api repos/michiganrobotics/rob311` chạy 16/12/2026.
- [S3] `Resources/Ballbot Bill of Materials.pdf` p.1.
- [S4] `Lecture Files/Lecture 16 - Encoder + LED datasheets/Polulu 37D Gearmotors Datasheet.pdf` p.1; `Lectures/ROB 311 - Lecture 11.pdf` p.16.
- [S5] Tên file trong `Labs/Lab 03 - Design Files/STEP files for provided parts/`.
- [S6] `Lectures/ROB 311 - Lecture 05.pdf` p.11–12.
- [S7] `Labs/Lab 08 - Reading and plotting data/ROB 311 - Lab 8 - Flashing, reading, and plotting.pdf` p.2, 7, 16; `Lecture Files/Lecture 22 - IMU calibration/test_dmp.c`.
- [S8] `Lecture Files/Lecture 24 - Steering Control/ROB311_steering_demo.py`: hằng số dòng 300–355, đổi mô-men dòng 564–571, hàm `transform_w2b` dòng 366–375. Đã đọc trực tiếp.
- [S9] `Labs/Lab 12 - Virtual Envs and rtplot/server.py`.
- [S10] `Lectures/ROB 311 - Lecture 16.pdf` p.12; `Lecture 21.pdf` p.15–26; `Lecture 24.pdf` p.2, 19–25.
- [S11] `Lectures/ROB 311 - Lecture 12.pdf` p.18.
- [S12] `Lectures/ROB 311 - Lecture 25.pdf` p.3.

# Liên quan

[Đổi mô-men và động học ballbot](../domain/ballbot-omniwheel-torque-map.md) · [Chọn motor và hộp số](../domain/motor-gearbox-sizing.md) · [Tham chiếu môn ROB 311](../reference/rob311-course.md) · [Gotcha thông số lệch](../gotchas/rob311-parameter-mismatch.md) · [Gotcha phụ thuộc thiếu](../gotchas/rob311-missing-dependencies.md)
