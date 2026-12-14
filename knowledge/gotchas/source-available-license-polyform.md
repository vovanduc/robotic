---
type: gotcha
title: Repo «miễn phí, xem được mã» chưa chắc là mã nguồn mở — kiểm giấy phép trước khi chép code vào repo robotic
description: Một số repo robotics và 3D dùng giấy phép source-available như PolyForm Shield. Dùng được, nhưng không được làm sản phẩm cạnh tranh, và phải giữ dòng Required Notice khi phân phối. Repo robotic là public, nên chép code vào là phân phối.
tags: [license, polyform, open-source, legal, design-os]
timestamp: 2026-12-14T10:30:00+07:00
when:
  - "Muốn chép script hoặc skill từ một repo GitHub vào repo robotic"
  - "README ghi FREE nhưng badge giấy phép không phải MIT, Apache hay GPL"
  - "Định làm sản phẩm robotics thương mại dùng tool của người khác"
---
# Cạm bẫy

`jangtrinh/design-os-3d-blender` ghi «FREE + source-available» và dùng PolyForm Shield 1.0.0 [S1]. GitHub hiện giấy phép là `NOASSERTION` vì không nhận diện được [S2]. Điều khoản cấm làm sản phẩm cạnh tranh với phần mềm hay với sản phẩm tác giả làm bằng nó, kể cả sản phẩm miễn phí hay khác nền tảng [S1].

Repo `vovanduc/robotic` để public. Chép file của repo đó vào đây là phân phối, nên phải kèm điều khoản và dòng `Required Notice` [S1].

# Làm thay

- Trước khi chép code, đọc file LICENSE. Với giấy phép `NOASSERTION` trên GitHub, đọc file thật, không đoán.
- Với design-os-3d-blender: clone hoặc cài ra ngoài repo (ví dụ `~/Code/tools/`), không chép vào `robotic`.
- Ghi giấy phép của mọi tool vào [danh mục tool](../reference/robotics-open-source-tools.md).
- Định làm sản phẩm thương mại có tính năng giống tool đó: hỏi ý kiến pháp lý trước (đề xuất, không phải tư vấn luật).

# Nguồn

- [S1] `LICENSE` và README của `jangtrinh/design-os-3d-blender` @ `94ecf8e`, mục Noncompete, Competition, Notices.
- [S2] `gh api repos/jangtrinh/design-os-3d-blender` chạy 14/12/2026: `license: NOASSERTION`.

# Liên quan

[design-os-3d-blender](../systems/design-os-3d-blender.md)
