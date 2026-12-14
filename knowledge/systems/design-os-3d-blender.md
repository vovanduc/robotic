---
type: system
title: design-os-3d-blender — agent AI điều khiển Blender dựng chi tiết cơ khí và kiểm điều kiện in 3D
description: MCP server, skill và quy trình để agent viết script bpy, chạy Blender không giao diện, rồi kiểm chi tiết theo một spec tính bằng mm (kín khối, kích thước, độ dày thành, lỗ bắt vít theo chuẩn ISO). Giấy phép PolyForm Shield, mã nguồn xem được nhưng không phải mã nguồn mở. Đã chạy cổng kiểm in trên Blender 5.3 của máy này.
tags: [blender, bpy, cad, 3d-printing, mcp, agent, print-gate, stl, polyform]
timestamp: 2026-12-14T10:30:00+07:00
when:
  - "Cần agent AI thiết kế chi tiết in 3D cho robot như giá đỡ servo, vỏ, bánh răng bằng Blender"
  - "Muốn kiểm một file STL hoặc blend có kín khối, đúng kích thước, đủ dày thành trước khi in"
  - "Cân nhắc chép code của repo design-os-3d-blender vào dự án robotic"
---
# Ý chính

`jangtrinh/design-os-3d-blender` là bộ công cụ cho agent AI làm việc với Blender 5.2. Agent viết spec chi tiết bằng mm, viết script Python cho Blender (bpy), chạy Blender không giao diện, rồi đọc dòng cuối cùng của output: `AGENT_OK` hoặc `AGENT_FAIL` [S1][S2]. Tác giả là Jang Trịnh. Repo có 145 sao và 30 fork, lần push cuối là 11/12/2026 [S3].

Giá trị chính nằm ở **cổng kiểm in** (`scripts/production-gate.py`) và bộ tri thức về CAD, cơ khí, robot. MCP server phát hành thì khá mỏng: một file khoảng 390 dòng, 4 tool [S4].

Quyết định của chủ dự án (14/12/2026, `feedback.csv` F-0003): chưa cài repo làm MCP server. Repo là công cụ tra và dùng khi cần về sau; khi cần thì clone ra ngoài repo theo [runbook](../runbooks/blender-print-gate.md). Không chép code vào repo `robotic`, xem mục [Giấy phép](#giấy-phép).

# Các phần của repo

| Phần | Làm gì | Nguồn |
|---|---|---|
| MCP server | 4 tool: `blender_runtime_status` (tìm Blender), `query_blender_knowledge` (tra tri thức), `validate_part_spec` (kiểm spec có đủ trường), `execute_blender_pass` (chạy script, đọc `AGENT_OK`) | [S4] |
| Cổng kiểm in | Chạy Blender trên file `.blend` và spec, ghi báo cáo JSON; thoát 0 khi đạt | [S5] |
| Thư viện chạy pass | `scripts/agent_runtime.py`: `emit_ok`, `emit_fail`, `run_file`; `scripts/headless-run.sh` lấy mã thoát từ dòng `AGENT_OK`/`AGENT_FAIL` cuối cùng, vì mã thoát của Blender không tin được | [S6] |
| Bộ tri thức | `knowledge/`: 61 bài, chia 9 thư mục; thư mục `70-cad-precision-robotics` có 21 bài | [S7] |
| Bài nghiên cứu | `research/robotics-precision-cad/`: 12 bài, gồm mô phỏng URDF/MJCF, bánh răng, dung sai, khớp mềm | [S7] |
| Quy trình agent | `AGENTS.md`: hợp đồng (spec) trước khi dựng chi tiết, mỗi pass một file khoảng 80 dòng, kiểm số trước rồi mới kiểm bằng ảnh | [S2] |
| Bản build mẫu | Cánh tay robot 38 chi tiết in, robot để bàn DC-01, bàn phím CK-001 | [S8] |

## Cổng kiểm in kiểm gì

Cổng đọc một spec JSON. Spec bắt buộc có `units: "mm"` và danh sách `parts`; mỗi part bắt buộc có `id`, `object`, `target_dims_mm`, `tol_mm` [S5]. Các mục kiểm [S5]:

- Hình học: cạnh không kín (non-manifold), cạnh rời, mặt diện tích 0, mặt tự cắt nhau, số khối, thể tích dương.
- Kích thước: hộp bao so với `target_dims_mm` ± `tol_mm`; scale đã apply; đơn vị scene.
- Bàn in: chi tiết có vừa bàn in không. Có preset cho Bambu Lab H3C (330 × 320 × 325 mm).
- Độ dày thành: dò bằng tia từ tâm mặt, so với `min_wall_mm`. Đây là phép dò nhanh, không phải phép đo tối thiểu đầy đủ.
- Phần nhô (overhang): chỉ là thông tin, trừ khi spec khai `max_overhang_area_pct`.
- Lỗ và trụ đã khai: đường kính ± dung sai, so với bảng chuẩn ISO 273, ISO 4762 hoặc lỗ cấy đai ốc nhiệt (heat-set).
- Xuất STL (khi có `--export-dir`): đọc lại STL và kiểm lại hình học.

README của cổng ghi rõ một lần đạt **không** chứng minh chịu lực, in thành công (không chạy slicer), lắp vừa với chi tiết khác, hay vít có vặn vào được [S5].

## Tri thức có ích cho robot

Thư mục `knowledge/70-cad-precision-robotics/` có bài về: mô hình chính xác và dung sai lắp ghép ISO 286, bánh răng thân khai và hộp số cycloid, vít và ổ bi, quy tắc thiết kế cho in FDM/SLA/SLS, xếp chi tiết lên bàn in, chọn motor và điều khiển FOC, khung khớp và quán tính trong URDF, ros2_control, bus CAN-FD/RS-485 [S7]. Mỗi bài có nguồn và ngày chụp nguồn 13/10/2026. Bài URDF tự ghi `trust_tier: draft` [S7].

Repo **không** có bộ xuất MJCF (MuJoCo) hay URDF hoàn chỉnh. `scripts/compute-mesh-inertia.py` tính khối lượng, tâm khối và tensor quán tính, rồi in ra một đoạn `<inertial>` của URDF; xem [gotcha về đơn vị](../gotchas/blender-mesh-inertia-units.md) [S7][S8].

## Bản build mẫu: chưa in thật

- Cánh tay robot: 5 khớp và một kẹp, dùng servo Feetech (SM105BL-C001 ở vai và khuỷu, ST-3215-C018 ở các khớp còn lại), 38 chi tiết in (32 PETG, 6 TPU) trên 5 bàn in. README ghi chưa được phép chạy có tải 250 g hay sản xuất [S8].
- DC-01: robot để bàn dùng XIAO ESP32-S3 và màn ST7789, không có khớp nào chạy bằng motor. README ghi số mẫu đã làm thật là 0 [S8].

# Giấy phép

Repo dùng **PolyForm Shield 1.0.0**, không phải giấy phép mã nguồn mở [S9]:

- Được dùng, sửa và phân phối cho mọi mục đích, kể cả việc có thu tiền.
- Không được làm sản phẩm cạnh tranh với phần mềm này hay với sản phẩm tác giả làm bằng nó. Điều khoản ghi rõ cạnh tranh vẫn tính khi sản phẩm miễn phí hoặc khác nền tảng [S9].
- Ai nhận bản sao từ mình phải nhận kèm điều khoản và dòng `Required Notice: Copyright (c) 2026 Jang Trinh` [S9].

Dùng repo để thiết kế chi tiết cho robot của mình thì không phải cạnh tranh (suy luận theo điều khoản, chưa hỏi luật sư). Xem [gotcha về giấy phép](../gotchas/source-available-license-polyform.md).

# Chạy trên máy này

Đã chạy cổng kiểm in trên Blender 5.3.0 ngày 14/12/2026; xem [runbook](../runbooks/blender-print-gate.md). Repo nhắm Blender 5.2 và CI ghim 5.2.0, nhưng code không chặn 5.3 [S4][S8].

Hai phần không mang sang máy khác được nếu không sửa:
- Chế độ dựng tương tác cần addon `blender-mcp` (nay là repo `ahujasid/mcp-for-blender`, GPL-3.0) chạy trong Blender đang mở [S2][S3].
- 11 file Python trong `scripts/` gắn cứng đường dẫn `/Users/jang`, ví dụ `scripts/run-qremeshify.py`. Cổng kiểm in và `agent_runtime.py` không nằm trong số này [S10].

# Nguồn

- [S1] README `jangtrinh/design-os-3d-blender` @ `94ecf8e` (đọc 14/12/2026): https://github.com/jangtrinh/design-os-3d-blender
- [S2] `AGENTS.md` và `.project-agent.md` của repo @ `94ecf8e`.
- [S3] `gh api repos/jangtrinh/design-os-3d-blender` và `gh api repos/ahujasid/blender-mcp` (chuyển tới `ahujasid/mcp-for-blender`), chạy 14/12/2026.
- [S4] `src/design_os_3d_blender_mcp/server.py` @ `94ecf8e`: tool ở dòng 82–312, tìm Blender ở dòng 55–75, không chặn phiên bản.
- [S5] `specs/README.md`, `specs/build-spec.schema.json`, `scripts/production_gate/` @ `94ecf8e`.
- [S6] `scripts/agent_runtime.py` (dòng 65–188) và `scripts/headless-run.sh` @ `94ecf8e`.
- [S7] `knowledge/INDEX.md`, `knowledge/catalog.json`, `knowledge/catalog-config.json`, `knowledge/70-cad-precision-robotics/` @ `94ecf8e`.
- [S8] `builds/robot-arm-print-assembly/README.md`, `docs/reviews/dc-01/r03/README.md`, `.github/workflows/ci.yml` dòng 16 @ `94ecf8e`.
- [S9] `LICENSE` @ `94ecf8e`, mục Noncompete, Competition, Notices.
- [S10] `grep -rl '/Users/jang' --include=*.py scripts src` chạy 14/12/2026: 11 file.

# Liên quan

[Runbook cổng kiểm in](../runbooks/blender-print-gate.md) · [Gotcha đơn vị quán tính](../gotchas/blender-mesh-inertia-units.md) · [Gotcha giấy phép](../gotchas/source-available-license-polyform.md) · [Danh mục tool](../reference/robotics-open-source-tools.md)
