---
type: log
title: Knowledge change log
---
# Knowledge change log

<!-- YYYY-MM-DD — <type>/<concept> — thêm|sửa: mô tả -->
- 2026-12-11 — systems/microduck — thêm: tổng quan Microduck (phần mềm Rust, huấn luyện RL, 4 board, 15 servo), nguồn README repo Pollen, trang Pollen, trang HeyPCB.
- 2026-12-11 — gotchas/microduck-rl-needs-cuda — thêm: huấn luyện cần GPU CUDA, Mac chỉ chạy policy qua mjpython.
- 2026-12-11 — gotchas/microduck-battery-above-servo-rating — thêm: pin 6,6–8,4 V cho servo 6 V, theo HeyPCB.
- 2026-12-11 — feedback.csv F-0001 — thêm: cách đọc bài X và khi nào nhờ chủ dự án.
- 2026-12-11 — reference/robotics-learning-map — thêm: lộ trình học 6 tháng, khóa học, repo (đã kiểm sao bằng gh api), chi phí; nguồn X Article của @0xMovez, bỏ phần quảng cáo của post @noisyb0y1.
- 2026-12-11 — feedback.csv F-0002 — thêm: lọc bài X trước khi nạp.
- 2026-12-11 — reference/robotics-open-source-tools — thêm: danh mục 41 repo mã nguồn mở (kiểm bằng gh api), gộp từ post @0xMovez 2130802864549187874, @noisyb0y1 và bài 6 tháng; bỏ câu «kỹ sư DeepMind chia sẻ» vì không có nguồn.
- 2026-12-11 — reference/robotics-ai-prompts — thêm: 8 mẫu prompt và lệnh LeRobot SO-101, ROS 2 Lyrical, lấy từ khối code của bài 6 tháng (lần đọc trước bỏ sót).
- 2026-12-11 — reference/robotics-learning-map — sửa: bảng repo chuyển sang danh mục tool để mỗi repo chỉ ghi một chỗ.
- 2026-12-11 — Knowledge Flush cuối phiên — đã rà checklist 4b: không còn tri thức mới ngoài các mục trên.
- 2026-12-14 — systems/design-os-3d-blender — thêm: phân tích toàn repo jangtrinh/design-os-3d-blender @ 94ecf8e (MCP server, cổng kiểm in, tri thức CAD robot, bản build mẫu, giấy phép PolyForm Shield).
- 2026-12-14 — runbooks/blender-print-gate — thêm: lệnh chạy cổng kiểm in, đã chạy trên Blender 5.3 (1 chi tiết đạt, 4 chi tiết sai bị bắt đúng).
- 2026-12-14 — gotchas/blender-mesh-inertia-units, gotchas/source-available-license-polyform — thêm.
- 2026-12-14 — reference/robotics-open-source-tools — sửa: thêm mục 11 «Thiết kế 3D và kiểm in» (Blender, mcp-for-blender, design-os-3d-blender), tổng 44 repo.
- 2026-12-14 — feedback.csv F-0003 — thêm: không cài design-os-3d-blender thường trực, dùng khi cần.
- 2026-12-14 — Knowledge Flush cuối phiên — đã rà checklist 4b: không còn tri thức mới ngoài các mục trên.
- 2026-12-14 — runbooks/microduck-sim-on-mac — thêm: chạy velstand trong MuJoCo trên Mac, lái bằng phím (đã gõ phím thật qua pseudo-terminal), số đo vận tốc.
- 2026-12-14 — gotchas/microduck-velstand-command-dead-zone — thêm: lệnh nhỏ bị bỏ qua, có số bench trong môi trường huấn luyện.
- 2026-12-14 — gotchas/microduck-rl-needs-cuda, systems/microduck — sửa: render và bench chạy được trên CPU với --device cpu; bước đầu đã kiểm.
- 2026-12-16 — systems/rob311-ballbot, reference/rob311-course — thêm: chưng cất toàn repo vovanduc/rob311 (fork của michiganrobotics/rob311) @ 6861e24: 25 bài giảng, 14 lab, 5 bài tập, code, BOM.
- 2026-12-16 — domain/motor-gearbox-sizing, domain/ballbot-omniwheel-torque-map — thêm: hai bài phương pháp dùng lại được ngoài ballbot; công thức đổi mô-men đã kiểm bằng số.
- 2026-12-16 — gotchas/rob311-parameter-mismatch, gotchas/rob311-missing-dependencies — thêm.
- 2026-12-16 — reference/robotics-open-source-tools, reference/robotics-learning-map — sửa: thêm rob311 (45 repo); thêm ROB 311 vào danh sách khóa học.
- 2026-12-16 — conventions/fdm-print-design-rules — thêm: tách quy tắc in FDM và dung sai từ reference/rob311-course thành bài quy ước.
- 2026-12-16 — reference/awesome-weekly-robotics — thêm: chưng cất msadowski/awesome-weekly-robotics @ b2d09f0 (168 mục, 100 repo kiểm bằng GraphQL, 68 link ngoài kiểm HTTP), đánh dấu 32 repo cũ, 9 đổi tên, 4 link chết; mục lựa chọn cho dự án.
- 2026-12-16 — reference/robotics-open-source-tools, AGENTS.md — sửa: thêm dòng trỏ awesome-weekly-robotics (46 repo); luật ngoại lệ cho danh sách tổng hợp lớn.
- 2026-12-16 — Knowledge Flush cuối phiên — đã rà checklist 4b: không còn tri thức mới ngoài các mục trên. Chủ dự án sẽ tối ưu và lọc lại tri thức sau.
- 2026-12-18 — systems/tidesense, gotchas/tidesense-license-noncommercial — thêm: đánh giá HumpbackLab/tidesense @ bd2c0aa (bo VIO camera + IMU) và video giới thiệu TideSense Nano; ứng dụng cho robot di động, drone, robot chân, ballbot.
- 2026-12-18 — reference/robotics-open-source-tools — sửa: thêm tidesense vào mục thị giác (47 repo).
- 2026-12-18 — Knowledge Flush cuối phiên — đã rà checklist 4b: không còn tri thức mới ngoài các mục trên.
