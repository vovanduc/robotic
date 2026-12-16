---
type: domain
title: Chọn motor DC và hộp số cho robot — đi từ chuyển động cần có, qua hộp số, tới dòng, áp và nhiệt
description: Quy trình của môn ROB 311 để chọn motor và tỉ số truyền N. Bắt đầu từ quỹ đạo mong muốn, tính mô-men và tốc độ tải, đổi qua hộp số, rồi tính dòng, áp và nhiệt độ cuộn dây. Kèm phương trình motor DC, quán tính quy đổi qua N², bảng Pololu 37D và mô hình nhiệt.
tags: [motor, gearbox, dc-motor, sizing, thermal, transmission, actuator, design]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Chọn motor và tỉ số hộp số cho khớp robot, không biết bắt đầu từ thông số nào"
  - "Motor nóng hoặc không đủ lực khi chạy robot, cần kiểm lại dòng và nhiệt"
  - "Đọc datasheet motor DC, cần biết mô-men kẹt, tốc độ không tải dùng để làm gì"
---
# Quy trình

Bắt đầu từ việc robot phải làm, không bắt đầu từ linh kiện [S1]:

1. Viết quỹ đạo chuyển động hoặc lực mà tải cần (ví dụ ballbot: tăng tốc bóng từ 0 lên 1 m/s trong khoảng 3,5 giây, thân nghiêng tối đa khoảng 4°) [S2].
2. Tính mô-men và tốc độ ở tải theo thời gian.
3. Đổi qua hộp số tỉ số N, hiệu suất η.
4. Tính mô-men, tốc độ motor, rồi dòng và điện áp.
5. Tính nhiệt độ cuộn dây. Nếu vượt giới hạn thì đổi N hoặc đổi motor, rồi lặp lại.

N là biến thiết kế: nó đổi tốc độ, mô-men và quán tính quy đổi, nên đổi cả bố trí cơ khí [S1].

# Hộp số

Quy ước của môn: tải bên trái, motor bên phải, N > 1 là giảm tốc [S3].

$$\omega_{motor} = N\,\omega_{load}, \qquad T_{motor} = \frac{T_{load}}{N\eta}$$

Tổn hao xuất hiện thành mô-men motor phải tăng thêm, không làm giảm tốc độ [S3]. Nhiều cấp nối tiếp thì N và η nhân với nhau [S4].

Quán tính, độ cứng và hệ số cản của tải đều quy về motor chia cho N² [S5]:

$$J_{seen} = J_m + \frac{J_L}{N^2}$$

Cẩn thận: bài giảng 11 định nghĩa tỉ số truyền cho cặp bánh răng theo chiều khác. Kiểm xem bên nào là motor trước khi dùng công thức [S4].

# Motor DC có chổi than

$$v = iR + L\frac{di}{dt} + k_t\dot\psi, \qquad k_t i = J_m\ddot\psi + b_m\dot\psi + T_x$$

Đơn vị SI thì k_t = k_b = 1/k_v [S3]. Ở trạng thái ổn định, bỏ qua cản: $T = \frac{k_t}{R}v - \frac{k_t^2}{R}\omega$. Mô-men kẹt là $k_t v/R$ (ω = 0), tốc độ không tải là $v/k_t$ (T = 0). Điểm làm việc phải nằm dưới đường này [S3].

Khi có hộp số trong vòng [S2]:

$$i = \frac{T_x/(N\eta) + J N\ddot\psi + b N\dot\psi}{k_t}, \qquad v = iR + k_t N\dot\psi + L\frac{di}{dt}$$

Ví dụ trong slide: R = 0,2 Ω, k_t = 0,1 N·m/A, ω = 20 rad/s, T_x = 2 N·m, b_m = 0,02 → i = 24 A, v = 6,8 V [S3].

Giữ chiều dương của điện áp và tốc độ cùng một quy ước, nếu không số hạng sức phản điện động sẽ đổi dấu [S3].

# Nhiệt

Nhiệt sinh ra $q = i^2R$, đi từ cuộn dây sang vỏ rồi ra không khí. Mỗi chặng mô hình như điện trở nhiệt: $q = (T_1 - T_2)/R_{th}$ [S6]. Thông số cần có: η, R, L, k_t, J, b, điện trở nhiệt hoặc dòng liên tục cho phép, cùng N và điện áp đã chọn [S6]. Bài tập 2 dùng motor T-motor U8 với R_th cuộn–vỏ 0,5 K/W và vỏ–không khí 4,3 K/W, hằng số thời gian 12,9 s và 548,5 s [S7].

Hiệu suất pin và hệ số PID cũng đổi khi pin yếu: lúc tinh chỉnh nên vẽ đồ thị lực điều khiển [S8].

# Ví dụ: Pololu 37D, 12 V (motor của ballbot)

Dòng kẹt 5,5 A, dòng không tải 0,2 A với mọi tỉ số [S4]:

| Tỉ số | Không tải (vòng/phút) | Mô-men kẹt (kg·cm) | Công suất max (W) |
|---|---|---|---|
| 19:1 | 530 | 8,5 | 12 |
| 30:1 | 330 | 14 | 12 |
| 50:1 | 200 | 21 | 10 |
| **70:1 (ballbot)** | **150** | **27** | **10** |
| 100:1 | 100 | 34 | 8 |
| 131:1 | 76 | 45 | 6 |

Datasheet dặn không để motor kẹt; giữ mô-men liên tục dưới 100 kg·mm và dòng dưới khoảng 25% dòng kẹt [S9].

Ước lượng mô-men theo mô hình một bánh trên một mặt phẳng cho số lớn hơn mức robot 3 motor thật sự cần. Dùng nó làm ước lượng an toàn [S10].

# Nguồn

Đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`, đọc 16/12/2026.

- [S1] `Lectures/ROB 311 - Lecture 01.pdf` p.5–9.
- [S2] `Lectures/ROB 311 - Lecture 03.pdf` p.17–20.
- [S3] `Lectures/ROB 311 - Lecture 02.pdf` p.5–15.
- [S4] `Lectures/ROB 311 - Lecture 11.pdf` p.15–16, 27.
- [S5] `Lectures/ROB 311 - Lecture 03.pdf` p.4–5; `Lecture 06.pdf` p.2.
- [S6] `Lectures/ROB 311 - Lecture 06.pdf` p.11–20.
- [S7] `HWs/HW 2/` (đề bài tập 2).
- [S8] `Lectures/ROB 311 - Lecture 22.pdf` p.2–3.
- [S9] `Lecture Files/Lecture 16 - Encoder + LED datasheets/Polulu 37D Gearmotors Datasheet.pdf` p.1.
- [S10] `Lectures/ROB 311 - Lecture 05.pdf` p.3.

# Liên quan

[ROB 311 ballbot](../systems/rob311-ballbot.md) · [Tham chiếu môn ROB 311](../reference/rob311-course.md)
