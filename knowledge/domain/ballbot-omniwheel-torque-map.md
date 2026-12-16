---
type: domain
title: Ballbot 3 bánh omni — mô hình phẳng, ràng buộc lăn không trượt và công thức đổi mô-men bóng sang 3 motor
description: Công thức từ môn ROB 311 (dựa theo luận văn ETH 2010) để đổi mô-men ảo trên bóng (Tx, Ty, Tz) sang mô-men 3 motor và ngược lại, với góc tiếp xúc α và góc đặt bánh β bất kỳ; kèm ràng buộc vận tốc bánh–bóng–thân. Đã kiểm bằng số: đổi xuôi rồi ngược khớp tới 1e-15.
tags: [ballbot, omni-wheel, kinematics, torque, inverse-kinematics, balance, formula]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Viết code đổi lệnh mô-men giữ thăng bằng thành lệnh cho 3 motor của robot đi trên bóng"
  - "Tính vận tốc quay bóng từ vận tốc 3 bánh omni đọc bằng encoder"
  - "Thiết kế robot 3 bánh omni, chọn góc nghiêng bánh và kích thước bánh, bóng"
---
# Mô hình phẳng

Ballbot được tách thành hai mặt phẳng giống nhau (x–z và y–z), cộng chuyển động quay quanh trục đứng z [S1]. Mỗi mặt phẳng có 4 tọa độ: vị trí bóng x_k, góc nghiêng thân θ, góc quay bóng φ, góc quay bánh ψ. Lăn không trượt với sàn và với bánh bỏ đi 2 tọa độ, còn lại 2 tọa độ tự do: θ và φ [S1][S2].

Ràng buộc lăn không trượt [S2]:

$$x_k = R_k\varphi, \qquad \dot\psi = \frac{R_k}{R_w}\,\dot\varphi - \frac{R_k + R_w}{R_w}\,\dot\theta$$

Luận văn ETH 2010 mà môn học dựa vào nhận xét: mô hình phẳng bỏ qua liên kết giữa hai mặt phẳng; bản đầy đủ dùng mô hình 3D, LQR và gain scheduling [S5].

# Đổi mô-men bóng sang 3 motor

α là góc từ trục đứng tới điểm tiếp xúc bánh–bóng (ROB 311 chọn 45°). β là góc đặt bánh 1 (ROB 311 chọn 90°, bánh 1 nằm trên trục +y). Ba bánh cách nhau 120° [S2][S3].

$$T_1 = \tfrac13\Big[T_z + \tfrac{2}{\cos\alpha}\,(T_x\cos\beta - T_y\sin\beta)\Big]$$
$$T_2 = \tfrac13\Big[T_z + \tfrac{1}{\cos\alpha}\big(\sin\beta\,(-\sqrt3 T_x + T_y) - \cos\beta\,(T_x + \sqrt3 T_y)\big)\Big]$$
$$T_3 = \tfrac13\Big[T_z + \tfrac{1}{\cos\alpha}\big(\sin\beta\,(\sqrt3 T_x + T_y) + \cos\beta\,(-T_x + \sqrt3 T_y)\big)\Big]$$

Chiều ngược lại [S3]:

$$T_x = \cos\alpha\,[T_1\cos\beta - T_2\sin(\beta+\tfrac{\pi}{6}) + T_3\sin(\beta-\tfrac{\pi}{6})]$$
$$T_y = \cos\alpha\,[-T_1\sin\beta - T_2\cos(\beta+\tfrac{\pi}{6}) + T_3\cos(\beta-\tfrac{\pi}{6})]$$
$$T_z = T_1 + T_2 + T_3$$

Kiểm ngày 16/12/2026 bằng Python, α = 45°, β = 90°, 1.000 bộ mô-men ngẫu nhiên: đổi xuôi rồi đổi ngược cho sai số lớn nhất 2,7 × 10⁻¹⁵. Tổng ba mô-men motor bằng T_z, không bằng T_x + T_y + T_z.

Với α = 45°, β = 90°, các hệ số trở thành 2/cos α = 2,8284 và 1/cos α = 1,4142. Code của khóa học dùng đúng các hệ số này nhưng khác quy ước dấu, xem [gotcha thông số lệch](../gotchas/rob311-parameter-mismatch.md).

# Hình học tiếp xúc

Vị trí điểm tiếp xúc của 3 bánh trên bóng, khi bánh 1 nằm trên trục y [S2]:

$$r_{W1} = R_k[0,\ \sin\alpha,\ \cos\alpha],\quad r_{W2} = R_k[-\tfrac{\sqrt3}{2}\sin\alpha,\ -\tfrac12\sin\alpha,\ \cos\alpha],\quad r_{W3} = R_k[\tfrac{\sqrt3}{2}\sin\alpha,\ -\tfrac12\sin\alpha,\ \cos\alpha]$$

Bán kính vòng tiếp xúc là R_k sin α, tức 84,3 mm với bóng rổ cỡ 7 (R_k = 119,25 mm) [S2].

Ba thông số tự chọn là α, bán kính bóng và bán kính bánh. Khi đã chọn ba thông số này, hình học giá motor là duy nhất. α lớn hơn làm lực hướng tâm và ma sát lớn hơn, nhưng cho thân nghiêng được nhiều hơn [S2].

# Đổi vận tốc bánh sang vận tốc bóng (trong code)

`transform_w2b` trong code lái của khóa học, cho bánh 96 mm và bóng 242 mm [S4]:

```text
phi_x = 0.323899*m2 - 0.323899*m3
phi_y = -0.374007*m1 + 0.187003*m2 + 0.187003*m3
phi_z = 0.187003*(m1 + m2 + m3)
```

`m1..m3` là góc (hoặc vận tốc góc) của 3 bánh. Hệ số phụ thuộc R_w/R_k và α. Đổi kích thước thì phải tính lại hệ số.

# Nguồn

Đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`.

- [S1] `Lectures/ROB 311 - Lecture 03.pdf` p.15–16.
- [S2] `Lectures/ROB 311 - Lecture 12.pdf` p.18, 25–27; `Lecture 13.pdf` p.21; `Lecture 14.pdf` p.9–11. Công thức đọc qua trích xuất văn bản và ảnh slide, rồi kiểm bằng số như trên.
- [S3] `Lectures/ROB 311 - Lecture 13.pdf` p.16, dẫn Fankhauser và Gwerder 2010.
- [S4] `Lecture Files/Lecture 24 - Steering Control/ROB311_steering_demo.py` dòng 366–375.
- [S5] `Resources/ETH_Ballbot_Thesis.pdf` (Fankhauser, Gwerder, ETH ASL 2010), phần tóm tắt.

# Liên quan

[ROB 311 ballbot](../systems/rob311-ballbot.md) · [Gotcha thông số lệch](../gotchas/rob311-parameter-mismatch.md)
