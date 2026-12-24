# AGENTS.md — repo robotic

Repo học và phát triển robotics. Chủ dự án là developer hơn 10 năm kinh nghiệm phần mềm, mới vào robotics. Giải thích khái niệm phần cứng, điện tử, điều khiển và học tăng cường (RL) từ gốc, nhưng không giải thích lại kiến thức phần mềm phổ thông.

Repo theo skill `dcnet-workflow`. Chỉ ghi con trỏ ở đây; luật đầy đủ nằm trong skill.

## Startup Workflow (đầu phiên)

1. Đọc `feature_list.json` (feature `in-progress`), `progress.md`, rồi `knowledge/index.md`.
2. Chạy `./init.sh`. Đỏ thì sửa trước.
3. Bắt đầu một việc cụ thể: `python3 ~/.agents/skills/dcnet-workflow/scripts/kb.py search "<tình huống>"`.

## One feature at a time, Stay in scope

- Một feature `in-progress` tại một thời điểm. Mỗi feature có `done_when` kiểm được trước khi bắt đầu.
- Không làm ngoài phạm vi feature đang mở. Ý tưởng mới thì thêm feature `not-started`.
- Specs vào `docs/specs/`, plans vào `docs/plans/`.

## Definition of Done

Feature chỉ `done` khi `done_when` đạt, đã chạy kiểm thật trong phiên đó (`./init.sh` và test của feature), `evidence` đã ghi, và repo vẫn restart được từ `./init.sh`.

## Cách viết

- Viết cho người đọc ít ngữ cảnh: ý chính ở đầu, câu trọn vẹn đủ chủ ngữ và động từ, không dùng nhãn tự đặt mà không giải nghĩa. Áp cho progress, evidence, commit, spec, plan, knowledge.
- Grounding: mọi nhận định về robot, linh kiện, thông số, giá phải có nguồn (URL, `repo@sha`, trang). Không có nguồn thì ghi «chưa có nguồn», không lấp bằng trí nhớ model.

## Nạp tài liệu robotics vào tri thức

- Bài X (x.com): đọc bằng skill `twitter-reader` (fxtwitter, không cần đăng nhập). Nội dung cần đăng nhập X thì báo chủ dự án (có tài khoản X Premium), không tự đăng nhập.
- Repo GitHub: ghim nguồn theo commit SHA, vì repo robotics đổi nhanh.
- Mỗi robot hoặc hệ thống là một concept trong `knowledge/systems/`; cạm bẫy vào `knowledge/gotchas/` (bắt buộc có `when:`). Ghi thêm một dòng vào `knowledge/log.md`.
- Tool hoặc framework mã nguồn mở gặp trong tài liệu: thêm vào `knowledge/reference/robotics-open-source-tools.md` đúng tầng, kèm giấy phép, sao, push cuối đọc bằng `gh api`, và lưu ý chạy trên Mac hay cần NVIDIA. Mỗi repo chỉ ghi ở danh mục này; bài khác link tới.
- Ngoại lệ: một danh sách tổng hợp lớn bên ngoài (awesome list) được chưng cất thành một bài riêng trong `knowledge/reference/`, kèm số liệu GitHub và mục «Lựa chọn cho dự án». Danh mục chính chỉ thêm một dòng trỏ tới bài đó; repo trong danh sách chỉ vào danh mục chính khi được chọn dùng.
- Đọc hết bài được trích dẫn và các khối code trong X Article (`tweet.article.content.entityMap`, loại `MARKDOWN`), không chỉ phần chữ.

## End of Session (cuối phiên)

Cập nhật `progress.md` và `feature_list.json`, rà tri thức mới vào `knowledge/` (hoặc ghi «no new knowledge» vào `knowledge/log.md`), chạy `./init.sh`.
