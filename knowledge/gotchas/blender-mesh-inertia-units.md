---
type: gotcha
title: Tính quán tính từ mesh Blender cho URDF hay MuJoCo phải để mesh ở mét và đã apply scale
description: compute-mesh-inertia.py của design-os-3d-blender dùng tọa độ đỉnh như hiện có, bỏ qua scale của object và scale_length của scene. Mesh vẽ theo mm hoặc chưa apply scale sẽ ra khối lượng và tensor quán tính sai nhiều bậc.
tags: [inertia, urdf, mjcf, mujoco, blender, units, simulation]
timestamp: 2026-12-14T10:30:00+07:00
when:
  - "Xuất chi tiết robot từ Blender sang URDF hoặc MJCF, cần khối lượng và tensor quán tính"
  - "Robot trong mô phỏng MuJoCo bay lung tung hoặc quá nặng sau khi dán inertial tính từ Blender"
---
# Cạm bẫy

Catalog của repo ghi về `scripts/compute-mesh-inertia.py`: «Local coordinates: ignores object scale and scene scale_length; identity-cube test only» [S1]. Script tự kiểm bằng một khối lập phương cạnh 2 coi như mét, và không đổi mm sang m [S2].

Khối lượng tỉ lệ với thể tích, nên mesh vẽ bằng mm mà coi là m thì thể tích sai 10⁹ lần. Tensor quán tính còn nhân thêm bình phương chiều dài, nên sai 10¹⁵ lần (suy luận từ công thức, chưa chạy thử).

# Làm thay

- Apply scale trước khi tính (Blender: Object > Apply > Scale), và để 1 đơn vị Blender bằng 1 m.
- Kiểm lại bằng tay một chi tiết đơn giản: khối hộp đặc có tensor quán tính theo công thức, ví dụ $I_{xx} = \frac{m}{12}(y^2 + z^2)$.
- Repo không có bộ xuất MJCF; đoạn `<inertial>` in ra là định dạng URDF [S2].

# Nguồn

- [S1] `knowledge/catalog-config.json` dòng 139–145 của `jangtrinh/design-os-3d-blender` @ `94ecf8e`.
- [S2] `scripts/compute-mesh-inertia.py` @ `94ecf8e`, dòng 32–46, 186–196, 241–247 (báo cáo trinh sát, đã đối chiếu dòng catalog).

# Liên quan

[design-os-3d-blender](../systems/design-os-3d-blender.md) · [Microduck](../systems/microduck.md)
