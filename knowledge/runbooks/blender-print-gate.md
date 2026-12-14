---
type: runbook
title: Chạy cổng kiểm in 3D của design-os-3d-blender trên Mac (đã chạy trên Blender 5.3)
description: Lệnh clone, tạo chi tiết mẫu và chạy production-gate.py trên một file blend theo spec mm. Chi tiết đúng thoát 0; chi tiết sai thoát 1 và báo đúng mục hỏng.
tags: [blender, 3d-printing, print-gate, runbook, macos]
timestamp: 2026-12-14T10:30:00+07:00
when:
  - "Vừa thiết kế xong chi tiết in 3D trong Blender, muốn kiểm kích thước và độ dày thành trước khi in"
  - "Dựng lại môi trường kiểm in trên máy mới, chưa biết lệnh chạy production-gate"
  - "Cổng kiểm in báo fail, cần biết mục nào hỏng trong báo cáo JSON"
---
# Điều kiện

- Blender cài ở `/Applications/Blender.app`. Máy này có Blender 5.3.0 (Homebrew cask), repo nhắm 5.2 nhưng 5.3 chạy được phần dưới đây.
- Python 3.10 trở lên. Cổng kiểm in không cần cài gói nào trên Python của máy; nó gọi Blender.

# Các bước (đã chạy ngày 14/12/2026, repo @ `94ecf8e`)

```bash
git clone --depth 1 https://github.com/jangtrinh/design-os-3d-blender.git /tmp/dos3d
cd /tmp/dos3d
python3 scripts/self_check.py
# -> ok: design-os-3d-blender self-check passed (design-os-3d-blender)

# Tạo 9 chi tiết mẫu từ khối cơ bản (khoảng 3 giây)
B=/Applications/Blender.app/Contents/MacOS/Blender
mkdir -p /tmp/dos3d-fx
"$B" --factory-startup -b --python-exit-code 3 \
  --python tests/production-gate/make_fixtures.py -- --out /tmp/dos3d-fx
# -> FIXTURES_OK positive.blend;nonmanifold.blend;wrongdim.blend;thinwall.blend;...

# Kiểm một chi tiết theo spec
python3 scripts/production-gate.py \
  --scene /tmp/dos3d-fx/positive.blend \
  --spec specs/examples/bracket-m3.spec.json \
  --report /tmp/dos3d-fx/positive.json --blender "$B"
```

Thêm `--export-dir <thư mục>` để xuất STL và kiểm lại STL sau khi xuất.

# Kết quả đã quan sát

| Chi tiết mẫu | Mã thoát | Mục hỏng trong báo cáo |
|---|---|---|
| `positive` (giá đỡ M3 đúng spec) | 0 | không có |
| `thinwall` | 1 | `wall_thickness_screen` |
| `missinghole` | 1 | `feature_clear_b_bore_clear`, `feature_clear_b_diameter_mm` |
| `wrongdim` | 1 | `bbox_dims_mm` |
| `nonmanifold` | 1 | `non_manifold_edges` |

Mục hỏng nằm trong `parts[].checks[]` có `status` là `FAIL`. Khóa cấp cao của báo cáo: `inputs`, `checker`, `parts`, `failed`, `required_checks_missing`, `waivers`, `exclusions`, `coverage`.

# Lưu ý

- Đạt cổng chỉ là bằng chứng số. Cổng không chạy slicer, không kiểm chịu lực, không kiểm lắp ghép giữa hai chi tiết. Xem [design-os-3d-blender](../systems/design-os-3d-blender.md).
- Tên `object` trong spec phải trùng tên object trong Blender.
- Chưa chạy bộ test `pytest` của repo trên máy này.

# Liên quan

[design-os-3d-blender](../systems/design-os-3d-blender.md)
