---
type: convention
title: Quy tắc thiết kế chi tiết robot in FDM — hướng in, bù lỗ, bắt vít, infill, vật liệu, dung sai chung
description: Lỗ quay trơn cộng 0,2–0,3 mm, lỗ lắp vít cộng 0,1 mm; xoay chi tiết để lực không kéo ngang qua lớp in; bắt vít bằng insert ép nhiệt hoặc đai ốc kẹp, không vặn vít máy vào nhựa; infill không quá 60%; dung sai mặc định DIN ISO 2768-mK. Lấy từ môn ROB 311.
tags: [3d-printing, fdm, dfm, tolerance, fastener, design-rule, iso-2768]
timestamp: 2026-12-16T10:00:00+07:00
when:
  - "Thiết kế lỗ trục hoặc lỗ bắt vít cho chi tiết in 3D, sợ in ra bị nhỏ không lắp được"
  - "Chi tiết in 3D của robot bị gãy tách lớp khi chịu lực"
  - "Không biết bắt vít vào chi tiết nhựa in thế nào cho chắc"
---
# Quy tắc

- **Hướng in:** chi tiết FDM khỏe trong mặt phẳng in, yếu theo trục Z vì các lớp tách nhau. Xoay chi tiết sao cho lực không kéo ngang qua lớp. Giảm thể tích support và làm support dễ gỡ [S1].
- **Bù lỗ:** FDM làm lỗ nhỏ lại. Lỗ cho trục quay trơn: cộng 0,2–0,3 mm vào đường kính. Lỗ lắp lỏng cho vít: cộng 0,1 mm [S1].
- **Bắt vít:** ưu tiên insert đồng ép nhiệt. Ballbot của ROB 311 dùng đai ốc lục giác kẹp trong chi tiết. Tránh vặn vít máy thẳng vào nhựa FDM vì ren nông. Vít tự ren thì được. Chi tiết in SLA thì taro được [S1].
- **Infill:** infill là phần chịu lực, tải lớn thì infill dày hơn, nhưng không cần quá 60% [S1]. SOP máy in của môn gợi ý: thử nghiệm 10–20%, thông dụng 20–40%, chịu lực 40–80% với kiểu cubic hoặc gyroid [S2].
- **Vật liệu:** PLA dễ in. ABS chịu nhiệt và va đập tốt hơn, đánh bóng được bằng acetone. Nylon khỏe nhưng không đều theo hướng [S3]. Bài tập 2 yêu cầu chọn ABS thay PLA cho chi tiết chịu va đập [S4].
- **Dung sai chung:** mặc định DIN ISO 2768-mK. Kích thước dài cấp m: ±0,1 mm đến 6 mm; ±0,2 đến 30 mm; ±0,3 đến 120 mm; ±0,5 đến 400 mm; ±0,8 đến 1.000 mm [S5].

# Vì sao

Môn ROB 311 đưa ra các quy tắc này cho sinh viên in giá motor và chi tiết ballbot trên máy Creality Ender-3 [S1][S2]. Các con số là kinh nghiệm cho máy FDM thông dụng. Máy khác, đầu phun khác thì nên in thử một mẫu dung sai trước (đề xuất).

Kiểm chi tiết bằng số trước khi in: [cổng kiểm in của design-os-3d-blender](../runbooks/blender-print-gate.md). Cổng đó kiểm đường kính lỗ theo bảng vít ISO.

# Nguồn

Đường dẫn tính từ gốc repo `vovanduc/rob311` @ `6861e24`, đọc 16/12/2026.

- [S1] `Lectures/ROB 311 - Lecture 08.pdf` p.8, 16–18.
- [S2] `Labs/Lab 04 - 3D Printing Instructions/SOP_ Ender 3 V.2.pdf`.
- [S3] `Lectures/ROB 311 - Lecture 07.pdf` p.20–21.
- [S4] `HWs/HW 2/` (đề bài tập 2).
- [S5] `Resources/ROB 311 - General Tolerances - DIN ISO 2768.pdf`.

# Liên quan

[Tham chiếu môn ROB 311](../reference/rob311-course.md) · [design-os-3d-blender](../systems/design-os-3d-blender.md)
