---
type: system
title: TideSense — bo camera + IMU tự tính vị trí (VIO) chạy ngay trên bo, xuất pose qua ROS 2
description: HumpbackLab làm hai bo VIO mở phần cứng. TideSense có hai camera và tính thêm được độ sâu. TideSense Nano có một camera, giá 69 USD. Cả hai chạy Linux và thuật toán VIO (OpenVINS, SchurVINS) ngay trên bo, rồi xuất vị trí và hướng của robot qua ROS 2. Thiết kế phần cứng dùng CC BY-NC-SA (cấm dùng thương mại). Phần mềm không có file giấy phép.
tags: [vio, slam, odometry, imu, camera, global-shutter, openvins, ros2, sensor-sync, humpbacklab]
timestamp: 2026-12-18T10:00:00+07:00
when:
  - "Robot di động, drone hoặc robot chân cần biết mình đang ở đâu khi không có GPS và không tin được encoder bánh"
  - "Cần đo vận tốc thân thật của robot ngoài đời để so với lệnh (ví dụ policy Microduck)"
  - "Muốn học VIO hoặc SLAM bằng phần cứng thật, hoặc tự thu dataset camera + IMU"
  - "Thiết kế đồng bộ thời gian giữa camera và IMU"
---
# Ý chính

VIO (visual-inertial odometry) là kỹ thuật ước lượng vị trí và hướng của một vật dựa trên ảnh camera kết hợp IMU. IMU gồm gia tốc kế và con quay hồi chuyển. Có thể hiểu IMU đo nhanh nhưng sai số cộng dồn theo thời gian, còn camera đo chậm hơn nhưng nhìn cảnh vật nên kéo sai số đó về lại. Đây là giải thích khái niệm nền, không lấy từ repo.

TideSense đóng gói cả hai cảm biến và máy tính chạy VIO vào một bo nhỏ. Robot chỉ việc đọc topic ROS 2 `/tidesense/pose` (kiểu `geometry_msgs/msg/PoseStamped`, là pose của IMU so với khung `odom`) [S3]. Repo `HumpbackLab/tidesense` có 280 sao, tạo ngày 23/9/2026 và có push ngày 18/12/2026 [S2].

**Kết luận cho repo này** (phân tích, không phải nhận định của tác giả repo): TideSense chưa cần cho các việc đang làm. Microduck và ballbot chạy trong mô phỏng hoặc chỉ cần IMU để giữ thăng bằng. Nó có ích ở tháng 4 của [lộ trình học](../reference/robotics-learning-map.md), khi làm SLAM và Nav2, hoặc khi đưa robot ra đời thật mà cần đo robot đã đi được bao xa. Học đồng bộ cảm biến thì đọc repo là đủ, không cần mua bo. Không chép code và không làm sản phẩm thương mại từ thiết kế này, xem [gotcha giấy phép](../gotchas/tidesense-license-noncommercial.md).

# Hai phiên bản

| Mục | TideSense (hai camera) | TideSense Nano (một camera) | Nguồn |
|---|---|---|---|
| Chip | SG2002, Arm Cortex-A53 (có TPU) | Hi3516CV610, Arm Cortex-A7 | [S1][S5] |
| Camera | 2 × OV9281 màn trập toàn cục (global shutter), cách nhau 50 mm | 1 × OV9281 global shutter, 1280×800 hoặc 640×400 | [S1] |
| IMU | SC7U22 (200 Hz) hoặc LSM6DSO (208 Hz) qua SPI | LSM6DSO (208 Hz) qua SPI | [S1] |
| Đồng bộ | Cứ 10 ngắt IMU thì kích một lần chụp (khoảng 20 Hz) | Cứ 10 ngắt con quay thì kích một lần chụp (20,8 Hz) | [S1] |
| Đồng bộ ngoài | chưa có nguồn | Vào xung PPS, ra tín hiệu STROBE mỗi lần phơi sáng | [S8][S9] |
| VIO | SchurVINS (mặc định) và OpenVINS | OpenVINS | [S1] |
| Thêm | Ảnh độ sâu (mm), camera USB (UVC), giả lập camera sự kiện 50 fps | — | [S1] |
| Kết nối | USB RNDIS `192.168.123.99` | USB-C RNDIS `192.168.123.98` | [S1][S9] |
| Giá | chưa có nguồn | 69 USD, giao trong 15 ngày | [S9] |

Global shutter nghĩa là cả ảnh được chụp cùng một lúc. Camera điện thoại thường dùng rolling shutter: chụp từng hàng, nên ảnh bị méo khi vật thể chuyển động nhanh. Méo như vậy làm VIO tính sai.

# Kỹ thuật đáng học

- **Đồng bộ phần cứng giữa camera và IMU.** Không dùng đồng hồ phần mềm. Chân ngắt của IMU kích camera chụp (tín hiệu FSIN), nên mỗi ảnh khớp đúng với một mẫu IMU [S1]. VIO rất nhạy với lệch thời gian giữa hai cảm biến. Bản Nano còn nhận PPS (xung mỗi giây từ GPS hoặc đồng hồ ngoài) và xuất STROBE để thiết bị khác biết lúc nào camera phơi sáng [S8].
- **Hai tần số pose.** SchurVINS sửa pose bằng ảnh ở khoảng 20 Hz. Bật `SCHUR_PREDICTION=1` thì nó xuất pose dự đoán theo nhịp IMU [S3]. README ghi 200 Hz [S1].
- **Hiệu chỉnh (calibration) từng bo.** Thông số đi kèm chỉ đúng với bo thử của tác giả. Mỗi bo phải chạy hiệu chỉnh camera và IMU bằng Kalibr với bảng AprilGrid in khổ A4 [S1][S3]. TideConfigurator làm việc này qua giao diện web [S1].
- **Thu dataset.** Bo ghi ảnh và IMU rồi xuất ra định dạng EuRoC hoặc ROS bag, là định dạng các thuật toán VIO và SLAM mở thường đọc [S1].
- **Ép VIO chạy trên chip yếu.** Thư mục `scripts/vio-compare/` so VINS-Mono, VINS-Fusion, OpenVINS và SchurVINS trên A53, kèm số đo tối ưu. Ví dụ: tính một phần bộ lọc EKF bằng FP32 thì thời gian xử lý mỗi khung giảm từ 51,15 xuống 47,30 ms, còn vị trí cuối chỉ lệch 0,012 mm. Đổi toàn bộ sang FP32 thì nhanh hơn, nhưng phần mềm dừng vì ma trận hiệp phương sai mất ổn định khi chuyển động mạnh [S6].

# Ứng dụng vào robotics

Phần này là phân tích cho dự án, không phải nhận định của repo.

| Ứng dụng | Vì sao hợp | Giới hạn |
|---|---|---|
| Robot di động trong nhà | `/tidesense/pose` thay hoặc bổ sung odometry từ encoder bánh cho Nav2 hoặc slam_toolbox. Bánh trượt không làm sai pose | Cần cảnh có hoa văn, đủ sáng; lúc khởi động phải để yên [S3] |
| Drone, FPV | Không cần GPS; nhẹ, có PPS để đồng bộ với flight controller | Video chỉ dùng dataset UZH-FPV xử lý offline; cảnh FPV trong video là hoạt hình minh họa [S8] |
| Robot chân (Microduck thật) | Đo vận tốc thân thật để so với lệnh, giống phép đo trong mô phỏng ở [gotcha vùng chết](../gotchas/microduck-velstand-command-dead-zone.md) | Bo phải gắn chắc lên thân; robot chân rung mạnh; chưa ai thử trên Microduck |
| Ballbot | Cho vị trí tuyệt đối để giữ robot đứng yên một chỗ, bổ sung cho encoder | Pose sửa bằng ảnh chỉ khoảng 20 Hz, vòng giữ thăng bằng chạy 200 Hz; chỉ hợp vòng vị trí bên ngoài |
| Tránh vật cản (bản hai camera) | Ảnh độ sâu 320×200 theo mm, kèm CameraInfo để dựng đám mây điểm [S4] | Độ sâu chỉ được kiểm bằng phép tính và hình học dựng sẵn, chưa đo sai số khoảng cách thật [S5] |
| Học VIO và SLAM | Phần cứng rẻ, đủ pipeline: hiệu chỉnh, ghi dữ liệu, chạy VIO, so thuật toán | Build SDK cần container Linux; môi trường kiểm của bản Nano là Ubuntu 22.04 x86_64 [S7]. Chưa thử trên Mac |

# Mức tin cậy của số liệu

- Chế độ VIO cộng độ sâu: tác giả ghi rõ chỉ chứng minh được xử lý khoảng 20 Hz, chưa chứng minh được 20 Hz pose hợp lệ cộng độ sâu liên tục. Họ cũng chưa có kết luận về độ chính xác quỹ đạo và độ ổn định khi chạy lâu [S5].
- Ở cảnh thử, VIO nhiều lần báo chất lượng `Insufficient` (không đủ để tính) [S5].
- Chưa có nguồn cho sai số trôi (drift) của Nano trên quãng đường thật.

# Lưu ý vận hành

- Bo mới flash có tài khoản `root`, mật khẩu `tidesense` [S1]. Đổi mật khẩu trước khi cắm vào mạng chung.
- Khi đổi bo phải hiệu chỉnh lại; dùng hiệu chỉnh của bo khác thì VIO sai [S1][S3].
- Mỗi lúc chỉ một chương trình được dùng camera và IMU. Phải dừng VIO trước khi chạy độ sâu, UVC hoặc ghi dữ liệu [S4][S5].

# Nguồn

- [S1] `README.en.md` của `HumpbackLab/tidesense` @ `bd2c0aa`.
- [S2] `gh api repos/HumpbackLab/tidesense` chạy 18/12/2026: 280 sao, `license: null`, tạo 2026-09-23, push 2026-12-18.
- [S3] `scripts/schurvins/README.md` @ `bd2c0aa`.
- [S4] `scripts/depth/README.md` @ `bd2c0aa`.
- [S5] `scripts/vio-depth/README.md` và `scripts/vio-depth/VALIDATION.md` @ `bd2c0aa`.
- [S6] `scripts/vio-compare/README.md` và `scripts/vio-compare/VALIDATION.md` @ `bd2c0aa`, mục EKF mixed-precision và FP32 backend.
- [S7] `scripts/nano/README.md` @ `bd2c0aa`, mục 主机环境.
- [S8] Video YouTube «TideSense Nano | An Open-Source VIO Camera for Robotics», kênh HumpbackLab, đăng 17/12/2026, dài 1:12: https://www.youtube.com/watch?v=zUBrcaip80c. Phụ đề chỉ có nhạc; dữ kiện lấy từ phần mô tả video.
- [S9] Trang bán https://shop.humpbacklab.com/products/tidesense-nano đọc ngày 18/12/2026.

# Liên quan

[Gotcha giấy phép TideSense](../gotchas/tidesense-license-noncommercial.md) · [Danh mục tool](../reference/robotics-open-source-tools.md) · [Lộ trình học](../reference/robotics-learning-map.md) · [Microduck](microduck.md) · [ballbot](rob311-ballbot.md)
