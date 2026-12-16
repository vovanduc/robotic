---
type: gotcha
title: Code và slide ROB 311 ghi lệch thông số ballbot — bán kính bánh, bán kính bóng, đơn vị góc bánh, dấu mô-men
description: Các file của ROB 311 không thống nhất. Lab 8–10 ghi bán kính bánh 0.0048 m (nhỏ 10 lần), mô hình bài 4 ghi đường kính vào biến bán kính, bóng khi 0.121 khi 0.11925 m. Lệnh gửi motor tên là duty nhưng giá trị là mô-men chưa hiệu chuẩn. Code lái đảo dấu và hoán đổi motor 2–3 so với công thức trên slide.
tags: [rob311, ballbot, parameters, units, sign-convention, debugging]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Chép code hoặc công thức từ repo ROB 311 sang robot của mình"
  - "Ballbot nghiêng về một phía rồi đổ, hoặc quay ngược hướng tay cầm"
  - "Vận tốc bóng tính từ encoder sai hàng chục lần so với thực tế"
---
# Các chỗ lệch

| Thông số | Giá trị theo file | Giá trị đúng theo bản vẽ |
|---|---|---|
| Bán kính bánh R_w | `0.0048` ở Lab 8, 9, 10 [S1]; `0.096` (là đường kính) ở mô hình bài 4 [S2]; `0.048` ở Lab 12 và code lái [S3]; `0.04778` ở MATLAB bài 13 [S4] | 47,8 mm [S5] |
| Bán kính bóng R_k | `0.1210` ở Python [S1][S3]; `0.11925` ở MATLAB [S4] | 119,25 mm [S5] |
| Đơn vị góc bánh `psi` | Lab 9 chia số đếm cho 713,0141 (4.480 số đếm mỗi vòng = 64 CPR × 70); Lab 10 trở đi coi `psi` đã là radian [S1] | Xem firmware Pico đang chạy (không có trong repo) |
| Lệnh motor | Trường `motor_*_duty`, nhưng code ghi giá trị mô-men vào đó; Pico đổi tiếp sang PWM [S3][S6] | Không có hệ số hiệu chuẩn mô-men → duty trong repo |

Dấu và đánh số motor: với cùng (Tx, Ty, Tz) = (1, 10, 0,5), công thức trên slide cho (T1, T2, T3) = (−9,261; 4,064; 5,697). Code lái cho (9,26; −5,697; −4,064) [S3][S5]. Code đảo dấu cả ba và hoán đổi motor 2 với motor 3. Nhiều khả năng đây là do quy ước nối dây và chiều dương của motor trong Lab 6 (suy luận, chưa kiểm trên robot thật).

Hệ số PID trong code (Kp = 9, Kd = 0,05) gắn với các quy ước trên và với đơn vị «duty». Đổi một quy ước thì hệ số không còn đúng.

# Làm thay

- Lấy kích thước từ bản vẽ (bài giảng 12) hoặc tự đo robot của mình, không lấy từ code lab.
- Trước khi bật vòng thăng bằng, làm bài kiểm của Lab 9: lật robot ngược, ra lệnh mô-men theo 8–10 hướng, so hướng bóng quay thật với hướng lệnh [S6]. Sai hướng thì sửa dấu hoặc thứ tự motor trong công thức.
- Kiểm đơn vị `psi` bằng cách quay tay một bánh đúng một vòng và đọc giá trị.
- Công thức tổng quát và phép kiểm bằng số: [bài đổi mô-men](../domain/ballbot-omniwheel-torque-map.md).

# Nguồn

Đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`.

- [S1] `grep` ngày 16/12/2026: `Labs/Lab 08 .../ROB311_sensor_read_demo.py:183`, `Labs/Lab 09 .../ROB311_ball_kinematics_demo.py:190,265`, `Labs/Lab 10 .../ROB311_stability_controller_kp_walkthrough.py:190`.
- [S2] `Lecture Files/Lecture 04 - Spec'ing/ROB311_1D_ballbot_example.m` dòng 16–17.
- [S3] `Lecture Files/Lecture 24 - Steering Control/ROB311_steering_demo.py` dòng 305–306, 564–571; `Labs/Lab 12 .../ROB311_rtplot_demo.py:193`.
- [S4] `Lecture Files/Lecture 13 - Torque conversion/ROB311_torque_conversion.m` dòng 14–15.
- [S5] `Lectures/ROB 311 - Lecture 12.pdf` p.18, 27; phép so bằng Python chạy 16/12/2026.
- [S6] `Lectures/ROB 311 - Lecture 18.pdf` p.3; `Lecture 21.pdf` p.26.

# Liên quan

[ROB 311 ballbot](../systems/rob311-ballbot.md) · [Đổi mô-men ballbot](../domain/ballbot-omniwheel-torque-map.md)
