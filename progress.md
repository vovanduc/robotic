# Progress

## Current State

**Last Updated:** 2026-12-11
**Feature đang làm:** không có. Việc kế: feat-003 (chạy policy Microduck trong MuJoCo trên Mac).

Repo vừa dựng xong. Mục tiêu dự án: học và phát triển robotics, đi tới tự build và làm sản phẩm. Chủ dự án là developer hơn 10 năm kinh nghiệm phần mềm, mới vào robotics.

### Đã xong

- feat-001 (dựng harness): nhánh mặc định `main`, đã xóa `master`; state files; `AGENTS.md`; bundle `knowledge/`; `init.sh` chạy `kb.py validate --links`.
- feat-002 (tìm hiểu Microduck và tri thức nền): concept [Microduck](knowledge/systems/microduck.md), hai gotcha, [lộ trình học 6 tháng](knowledge/reference/robotics-learning-map.md), [danh mục 41 tool mã nguồn mở](knowledge/reference/robotics-open-source-tools.md), [mẫu prompt và lệnh cài đặt](knowledge/reference/robotics-ai-prompts.md). Nguồn: bài HeyPCB, README repo Pollen, trang Pollen, ba bài X (@noisyb0y1, hai bài @0xMovez), `gh api` cho từng repo.
- Cài global skill `twitter-reader` (daymade/claude-code-skills): đọc post và X Article qua api.fxtwitter.com, không cần đăng nhập.

### Next Session (việc kế)

1. feat-003: chạy policy có sẵn của Microduck trong MuJoCo trên Mac (không cần GPU, không cần phần cứng).
2. Chủ dự án chọn hướng: theo lộ trình 6 tháng (bắt đầu từ mạch điện) hay đi sâu Microduck trước. Lộ trình đề xuất bỏ phần Python và Git của tháng 1.

### Blockers và rủi ro

- Không có blocker.
- Huấn luyện policy Microduck cần GPU CUDA; Mac chỉ chạy được policy đã huấn luyện. Xem `knowledge/gotchas/microduck-rl-needs-cuda.md`.
- Bản Microduck trên HeyPCB là bản dựng lại không chính thức, chưa build thật.

### Files chính

- `AGENTS.md`: luật làm việc cho agent. `knowledge/`: tri thức robotics. `init.sh`: lệnh kiểm repo.

### Evidence

- `./init.sh` xanh ngày 2026-12-11 (kb.py validate --links: 0 lỗi).
- `gh repo view vovanduc/robotic`: nhánh mặc định `main`; `git ls-remote`: chỉ có `refs/heads/main`.
