---
type: reference
title: Môn ROB 311 (Đại học Michigan, 2022) — "How to Build Robots and Make Them Move", chưng cất từng bài giảng, lab và bài tập
description: 25 bài giảng, 14 lab, 5 bài tập xoay quanh việc build một ballbot. Gồm chọn motor và nhiệt, chế tạo (in 3D, cắt laser, gia công, dung sai ISO 2768), bánh răng và cơ cấu, mô hình và động học ballbot, cảm biến IMU và encoder, giao tiếp I2C/SPI/UART, PID rời rạc, lọc tín hiệu, điều khiển lái. Có link video YouTube từng bài.
tags: [course, rob311, umich, ballbot, curriculum, pid, sensors, manufacturing, dfm, motor]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Muốn học robotics bài bản theo một môn đại học có video, slide và robot thật để build"
  - "Cần quy tắc thiết kế cho in 3D FDM, cắt laser hay dung sai chung khi làm chi tiết robot"
  - "Tinh chỉnh PID cho robot giữ thăng bằng, cần quy trình và cách viết PID rời rạc"
---
# Ý chính

ROB 311 dạy cách build robot từ đầu tới cuối qua một dự án duy nhất: ballbot, robot giữ thăng bằng trên bóng rổ. Môn học có 25 bài giảng (đều có video trên YouTube), 14 lab và 5 bài tập. Nhóm 2 sinh viên làm chung một robot [S1][S2]. Tài liệu tham khảo môn học nêu: luận văn ETH «Modeling and Control of a Ballbot» và sách Åström & Murray «Feedback Systems» [S1].

Thứ tự kiến thức: chọn motor theo nhiệm vụ → chế tạo → mô hình động học → cảm biến và giao tiếp → điều khiển → lọc tín hiệu → lái. Đây cũng là một lộ trình học hợp lý cho người làm phần mềm, vì mỗi bước có robot thật để thử.

Bài riêng đã tách ra: [robot ballbot](../systems/rob311-ballbot.md), [chọn motor và hộp số](../domain/motor-gearbox-sizing.md), [đổi mô-men ballbot](../domain/ballbot-omniwheel-torque-map.md).

Giới hạn khi đọc: PDF được đọc bằng trích xuất văn bản. Số nằm trong ảnh slide chỉ ghi khi đọc rõ. Thứ tự file PDF không khớp hoàn toàn với bảng chủ đề trong README [S3].

# Bài giảng

Video: playlist [ROB 311 Fall 2022](https://www.youtube.com/watch?v=aZ-mrETfKmE&list=PLdPQZLMHRjDIWDJDjiBKjFe7ETD_rssB9) [S2].

| Bài | Nội dung chính |
|---|---|
| 1 | Phát triển robot gồm 4 hệ con: chuyển động, kết cấu, điện tử, điều khiển. Chọn thông số bắt đầu từ nhiệm vụ. |
| 2–3 | Motor DC, hộp số, driver; quán tính quy đổi qua N²; mô hình phẳng ballbot và ràng buộc lăn không trượt. Xem [chọn motor](../domain/motor-gearbox-sizing.md). |
| 4–5 | Linux trên Pi; ví dụ chọn motor cho máy bắn đá; bố trí khung ballbot (pin 12 V 6 Ah, lỗ tấm đế > 75 mm). |
| 6 | Mô hình nhiệt motor: cuộn dây → vỏ → không khí, q = i²R. |
| 7–8 | Chế tạo cộng thêm: FDM, SLA, PolyJet; quy tắc thiết kế cho in 3D (mục dưới). |
| 9–10 | Cắt laser CO₂ 75 W (công suất, tốc độ, PPI); SolidWorks → DXF → Inkscape; bản lề sống cắt bằng laser; chọn giữa in, cắt laser và cắt tia nước. |
| 11 | Bánh răng (diametral pitch P = n/d), bánh răng nhiều cấp, vít me (τ = F·l/(2πη)), cơ cấu 4 khâu (tỉ số thay đổi theo vị trí). |
| 12–13 | Hình học tiếp xúc và công thức đổi mô-men 3 bánh omni. Xem [đổi mô-men](../domain/ballbot-omniwheel-torque-map.md). |
| 14 | Đổi động học bánh ↔ bóng; ADC: ΔV = dải/(2^bit − 1); Nyquist: lấy mẫu ít nhất gấp đôi tần số cần quan sát. |
| 15 | IMU MPU-6050: tích phân gyro thì sai số gốc thành trôi tuyến tính (0,1°/s là 6°/phút); gia tốc kế vẫn thấy trọng lực. Encoder tương đối, cần 2 kênh vuông pha để biết chiều. |
| 16 | I²C (2 dây, có địa chỉ, khoảng 400 kHz), SPI (song công, mỗi thiết bị một chân chọn), UART (bất đồng bộ, hai đầu cùng baud). Pico gửi trạng thái, Pi tính luật điều khiển. |
| 17 | Bánh omni và bánh mecanum; quả bóng cần ít nhất 3 bánh omni. Sơ đồ dây encoder Pololu. |
| 18–19 | Kiểm Lab 9 (ra lệnh mô-men vòng hở theo 8–10 hướng); ôn giữa kỳ. |
| 20 | PID: P như lò xo ảo, D như giảm chấn ảo, I khử sai số tĩnh. Không dùng I hay D một mình. Luật thăng bằng đầu tiên: T = −Kp·θ. |
| 21 | Vòng lặp 200 Hz theo 4 bước: đọc cảm biến → tính luật → gửi lệnh → lưu biến cho vòng sau. PID rời rạc, PWM, chống tích phân bão hòa. |
| 22 | Hiệu chuẩn IMU bằng DMP trên Pico (gyro: để yên; gia tốc kế: 6 hướng). Hệ số PID thay đổi khi pin yếu. |
| 23 | Lọc: dùng FFT để thấy cần cắt tần số nào; Butterworth; `filtfilt` không trễ pha nhưng chỉ dùng offline; trung bình động 2–5 mẫu. |
| 24 | Lái: vòng ngoài theo vận tốc bóng, cộng với vòng trong giữ thăng bằng. Vòng lái giới hạn 0,4, vòng thăng bằng 0,6; tắt vòng lái khi nghiêng quá 4°. |
| 25 | Cuộc thi cuối khóa: giữ thăng bằng, quay nhanh, sàn rung, lái hình vuông. |

Nguồn bảng: `Lectures/ROB 311 - Lecture NN.pdf` tương ứng [S3].

# Quy tắc in FDM và dung sai chung (bài 7–8)

Đã tách thành bài quy ước riêng: [quy tắc thiết kế chi tiết in FDM](../conventions/fdm-print-design-rules.md) (hướng in, bù lỗ, bắt vít, infill, vật liệu, DIN ISO 2768-mK).

# PID rời rạc (bài 20–21)

$$u_p[k] = K_p e[k],\quad u_i[k] = K_i\,\Delta t\sum e,\quad u_d[k] = K_d\,\frac{e[k]-e[k-1]}{\Delta t}$$

- Quy trình tinh chỉnh: tăng P tới khi bám được điểm đặt với vọt lố chấp nhận được; thêm D tới khi hết dao động mà chưa ì; thêm I sau cùng, chỉ để khử sai số còn lại. «Không có công thức, phải lặp» [S4].
- Chống tích phân bão hòa: kẹp phần tích phân, bắt đầu ở khoảng 50% lực tối đa rồi chỉnh [S5].
- Tín hiệu IMU khá sạch, nên dùng trực tiếp cho D; vị trí encoder bị lượng tử hóa, lọc thì thêm trễ [S5].
- PWM: điện áp ra = V_pin × duty; duty 100% là giới hạn cứng [S5].

# Lab: lộ trình build

| Lab | Làm ra |
|---|---|
| 1 (không có trong repo) | Hàn mạch |
| 2 | Raspberry Pi chạy và kết nối được mạng |
| 3 | Thiết kế tấm đế và giá motor từ file khung trong SolidWorks |
| 4 | In 3D theo SOP máy Ender-3 v2 + Cura |
| 6 | Lắp ráp, đi dây motor đúng thứ tự trục |
| 7 | Git và Python; script vòng lặp và đổi mô-men |
| 8 | Nạp firmware Pico, đọc và vẽ góc nghiêng 200 Hz |
| 9 | Lật ngược robot, ra lệnh mô-men vòng hở, kiểm động học |
| 10 | Vòng thăng bằng chỉ có P |
| 11 | Ghép tay cầm PS4, bắt đầu vòng lái |
| 12 | Môi trường ảo Python, vẽ đồ thị thời gian thực bằng rtplot |
| 13 | Lọc dữ liệu: FIR, IIR, trung bình động có trọng số |
| 14 | Hoàn thiện, thử nhiễu trên sàn rung, thi |

Nguồn: thư mục `Labs/` [S6]. Lab 5 bị bỏ.

# Bài tập (phần nội dung)

- Bài 1: hộp số lý tưởng đổi tốc độ lấy mô-men ở công suất không đổi; chọn N cho con lắc ngược dao động 1 Hz biên độ 4°.
- Bài 2: giới hạn nhiệt motor T-motor U8; in móc dây xích cho robot, chọn ABS thay PLA.
- Bài 3: khớp mềm dạng lưới cắt tia nước; bánh răng; ảnh hưởng của α tới vòng tiếp xúc.
- Bài 4: tổn hao Joule theo hướng đi; nghịch đảo công thức mô-men; cảm biến lực FSR qua cầu phân áp; Nyquist; đo quan hệ duty và tốc độ quay.
- Bài 5: robot bánh mecanum; đồ thị Bode; quán tính và khả năng lật.

Nguồn: thư mục `HWs/` [S6].

# Nguồn

Đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`, đọc 16/12/2026.

- [S1] `ROB311_Syllabus.pdf` p.1–2.
- [S2] `README.md`.
- [S3] `Lectures/ROB 311 - Lecture 01.pdf` … `Lecture 25.pdf`.
- [S4] `Lectures/ROB 311 - Lecture 20.pdf` p.6–15.
- [S5] `Lectures/ROB 311 - Lecture 21.pdf` p.17–21.
- [S6] `Labs/`, `HWs/` (PDF, pptx, file .py và .m trong từng thư mục).

# Liên quan

[ROB 311 ballbot](../systems/rob311-ballbot.md) · [Chọn motor và hộp số](../domain/motor-gearbox-sizing.md) · [Đổi mô-men ballbot](../domain/ballbot-omniwheel-torque-map.md) · [Lộ trình học 6 tháng](robotics-learning-map.md)
