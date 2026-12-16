---
type: gotcha
title: Code ROB 311 không chạy được chỉ với repo — thiếu firmware Pico, thư viện MBot và bộ lọc FIR
description: Các script Python của ballbot import MBot (giao thức serial Pi–Pico), FIR, rtplot; firmware Pico và board điều khiển tự làm cũng không có trong repo. Muốn build lại phải tìm các repo của lab Neurobionics hoặc tự viết phần thay thế.
tags: [rob311, ballbot, dependencies, firmware, pico, raspberry-pi]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Chạy script ROB 311 trên Raspberry Pi thì lỗi ModuleNotFoundError MBot hoặc FIR"
  - "Định build lại ballbot ROB 311, cần biết phần nào phải tự làm"
---
# Cạm bẫy

Script trong repo import các module không có trong repo [S1][S2]:

| Thiếu | Dùng để | Tìm ở đâu (theo tài liệu lab) |
|---|---|---|
| `MBot` (`Messages.message_defs`, `SerialProtocol`) | Gói tin Pi–Pico (topic 101 và 121) | Ảnh đĩa của khóa học; chưa thấy repo công khai |
| Firmware Pico `mbot-omni-firmware`, công cụ `picoload` | Đọc IMU, encoder, xuất PWM | `~/rob311/mbot-omni-firmware` trên ảnh đĩa của khóa |
| `FIR`, `_FIR.so` | Bộ lọc FIR trong code lái | `github.com/neurobionics/rob311_filtering_lab` |
| `rtplot` | Vẽ đồ thị thời gian thực | `github.com/jmontp/rtplot` (thay `server.py` bằng bản của khóa) |
| Script Lab 7 `00_loop_execution.py`, `01_torque_conversion.py` | Bài lab Python | `github.com/neurobionics/rob311` |
| `pycomms` | Driver `mpu6050.py` | Không có trong repo |
| Board điều khiển (Pico + MPU-9250 + 3 × DRV8874 + hạ áp) | Phần cứng chính | Board tự làm, không có file thiết kế mạch trong repo |

Thư viện công khai thì cài được: `numpy`, `scipy`, `simple_pid`, `pyPS4Controller`, `adafruit_dotstar` [S2]. MATLAB: ví dụ PID dùng hàm cũ `cloop`, có thể đã bị bỏ [S3].

Lớp `SoftRealtimeLoop` (giữ nhịp vòng lặp) thì có sẵn trong code demo, gốc từ `UM-LoCoLab/NeuroLocoMiddleware` [S2].

# Làm thay

- Tận dụng tri thức (mô hình, công thức, quy trình chọn motor, cấu trúc điều khiển), đừng kỳ vọng chạy lại nguyên code.
- Nếu build ballbot, cần tự viết: firmware đọc IMU và encoder, xuất PWM (ví dụ trên Pico hoặc ESP32), và giao thức serial thay cho `MBot`. Kiểm sự tồn tại của các repo Neurobionics trước khi dựa vào chúng (chưa kiểm ngày 16/12/2026).

# Nguồn

- [S1] `Lecture Files/Lecture 24 - Steering Control/ROB311_steering_demo.py` dòng 1–19 (import), `vovanduc/rob311` @ `6861e24`.
- [S2] Báo cáo đọc toàn bộ `Labs/`, `Lecture Files/` ngày 16/12/2026: `Labs/Lab 07`, `Lab 12`, `Lab 13`, `Lecture Files/Lecture 15`, `Lecture 22/test_dmp.c`.
- [S3] `Lecture Files/Lecture 20 - PID Tuning/ROB311_PID_examples.m`.

# Liên quan

[ROB 311 ballbot](../systems/rob311-ballbot.md)
