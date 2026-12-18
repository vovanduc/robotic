# Progress

## Current State

**Last Updated:** 2026-12-18
**Feature đang làm:** không có. feat-007 (đánh giá TideSense) xong và đã push; việc kế chờ chủ dự án chọn hướng.

Repo vừa dựng xong. Mục tiêu dự án: học và phát triển robotics, đi tới tự build và làm sản phẩm. Chủ dự án là developer hơn 10 năm kinh nghiệm phần mềm, mới vào robotics.

### Đã xong

- feat-001 (dựng harness): nhánh mặc định `main`, đã xóa `master`; state files; `AGENTS.md`; bundle `knowledge/`; `init.sh` chạy `kb.py validate --links`.
- feat-002 (tìm hiểu Microduck và tri thức nền): concept [Microduck](knowledge/systems/microduck.md), hai gotcha, [lộ trình học 6 tháng](knowledge/reference/robotics-learning-map.md), [danh mục 41 tool mã nguồn mở](knowledge/reference/robotics-open-source-tools.md), [mẫu prompt và lệnh cài đặt](knowledge/reference/robotics-ai-prompts.md). Nguồn: bài HeyPCB, README repo Pollen, trang Pollen, ba bài X (@noisyb0y1, hai bài @0xMovez), `gh api` cho từng repo.
- Cài global skill `twitter-reader` (daymade/claude-code-skills): đọc post và X Article qua api.fxtwitter.com, không cần đăng nhập.
- feat-004 (phân tích design-os-3d-blender): bài [design-os-3d-blender](knowledge/systems/design-os-3d-blender.md), [runbook cổng kiểm in](knowledge/runbooks/blender-print-gate.md) đã chạy trên Blender 5.3.0 của máy, hai gotcha (đơn vị quán tính, giấy phép PolyForm Shield), danh mục tool thêm mục thiết kế 3D (tổng 44 repo). Kết luận: dùng như công cụ cài ngoài repo, không chép code vào vì repo `robotic` public và giấy phép không phải mã nguồn mở.
- feat-003 (chạy policy Microduck trong MuJoCo trên Mac): [runbook](knowledge/runbooks/microduck-sim-on-mac.md). `microduck_rl` clone ở `~/Code/tools/microduck_rl` (develop @ `5cb94ac`), policy ở `~/Code/tools/microduck-policies` (Hub @ `236d183`). Viewer mở qua `mjpython`; gõ phím thật qua pseudo-terminal: mũi tên lên cho đi 0,15 m/s, phím cách dừng, q thoát. Gặp cạm bẫy vùng chết: lệnh dưới khoảng 0,3 m/s thì vịt đứng yên ([gotcha](knowledge/gotchas/microduck-velstand-command-dead-zone.md)).
- feat-005 (nạp môn ROB 311 của Michigan): [ballbot](knowledge/systems/rob311-ballbot.md), [tham chiếu môn](knowledge/reference/rob311-course.md), [chọn motor và hộp số](knowledge/domain/motor-gearbox-sizing.md), [đổi mô-men ballbot](knowledge/domain/ballbot-omniwheel-torque-map.md) (đã kiểm bằng số), [quy tắc in FDM](knowledge/conventions/fdm-print-design-rules.md), hai gotcha (thông số lệch, phụ thuộc thiếu). Fork `vovanduc/rob311` clone ở `~/Code/tools/rob311`, không chép vào repo.
- feat-007 (đánh giá TideSense): [bài hệ thống](knowledge/systems/tidesense.md) và [gotcha giấy phép](knowledge/gotchas/tidesense-license-noncommercial.md). Kết luận: chưa cần mua; hữu ích khi tới SLAM/Nav2 hoặc khi robot thật cần đo vị trí; phần cứng cấm thương mại, phần mềm không có giấy phép nên không chép code.
- feat-006 (nạp Awesome Weekly Robotics): [bài tham chiếu](knowledge/reference/awesome-weekly-robotics.md) giữ đủ 168 mục với số liệu GitHub đã kiểm, đánh dấu 32 repo cũ, 9 đổi tên, 4 link chết, kèm mục lựa chọn cho dự án. AGENTS.md có luật ngoại lệ cho danh sách tổng hợp lớn.

### Next Session (việc kế)

1. Chủ dự án chọn hướng: theo lộ trình 6 tháng (bắt đầu từ mạch điện), theo môn ROB 311 (có video, build ballbot), hay đi sâu Microduck (kiến trúc phần mềm `microduck`, các policy ngồi, lộn vòng, nhặt đồ).
2. design-os-3d-blender: chủ dự án chốt không cài thường trực; dùng khi cần theo runbook `knowledge/runbooks/blender-print-gate.md`.

### Blockers và rủi ro

- Không có blocker.
- Huấn luyện policy Microduck cần GPU CUDA; Mac chỉ chạy được policy đã huấn luyện. Xem `knowledge/gotchas/microduck-rl-needs-cuda.md`.
- Bản Microduck trên HeyPCB là bản dựng lại không chính thức, chưa build thật.

### Files chính

- `AGENTS.md`: luật làm việc cho agent. `knowledge/`: tri thức robotics. `init.sh`: lệnh kiểm repo.

### Evidence

- `./init.sh` xanh ngày 2026-12-11 (kb.py validate --links: 0 lỗi).
- `gh repo view vovanduc/robotic`: nhánh mặc định `main`; `git ls-remote`: chỉ có `refs/heads/main`.
