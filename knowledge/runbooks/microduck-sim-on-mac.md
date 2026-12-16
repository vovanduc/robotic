---
type: runbook
title: Chạy policy Microduck trong MuJoCo trên Mac và lái bằng bàn phím (đã chạy 14/12/2026)
description: Clone microduck_rl, uv sync, tải bộ policy chính thức ghim theo revision, chạy infer_policy.py qua mjpython. Phím mũi tên lên cho đi 0,3 m/s (đạt 0,15 m/s), phím cách dừng, q thoát. Kèm cách chạy không cửa sổ để đo bằng số.
tags: [microduck, mujoco, macos, mjpython, onnx, policy, runbook, sim]
timestamp: 2026-12-14T10:00:00+07:00
when:
  - "Muốn xem con vịt Microduck đi trong mô phỏng trên MacBook, chưa có robot thật"
  - "Chạy infer_policy.py của microduck_rl, cần lệnh và phím điều khiển"
  - "Cần đo policy đi được bao xa mà không mở cửa sổ MuJoCo"
---
# Kết quả

Trên Mac Apple Silicon, policy `velstand.onnx` chạy trên CPU gần thời gian thực: 8,7 giây mô phỏng trong 10 giây đồng hồ. Vịt đứng vững khi lệnh bằng 0 và đi khi nhấn mũi tên lên. Không cần GPU. Huấn luyện thì vẫn cần GPU, xem [gotcha CUDA](../gotchas/microduck-rl-needs-cuda.md).

# Các bước

Thư mục làm việc nằm ngoài repo `robotic`: `~/Code/tools/`.

```bash
mkdir -p ~/Code/tools && cd ~/Code/tools
git clone https://github.com/pollen-robotics/microduck_rl.git   # đã chạy ở develop @ 5cb94ac
cd microduck_rl && uv sync                                       # khoảng 11 giây khi có cache

# Bộ policy chính thức, ghim revision Hub 236d183 (velstand = bản v7, phát hành lại là v9)
REV=236d1835b03ac7b45d962efbf2fe3a6940206112
mkdir -p ~/Code/tools/microduck-policies && cd ~/Code/tools/microduck-policies
for f in velstand.onnx alpha_sitstand.onnx roulade.onnx alpha_ground_pick.onnx manifest.json; do
  curl -fsSL -o $f https://huggingface.co/pollen-robotics/microduck-policies/resolve/$REV/$f; done

# Chạy trong TERMINAL của mình (bàn phím đọc từ terminal, không đọc từ cửa sổ MuJoCo)
cd ~/Code/tools/microduck_rl
uv run mjpython scripts/infer_policy.py \
  --walking ~/Code/tools/microduck-policies/velstand.onnx --new-cmd-obs
```

sha256 của `velstand.onnx` đã tải: `ce894d30b3343036d499bfac1102bdaa58d59a21c1b58401ecb70fb6a2f63e0a`.

# Phím điều khiển (chế độ vận tốc)

| Phím | Tác dụng | Đã thử |
|---|---|---|
| Mũi tên lên / xuống | Lệnh tiến 0,3 m/s / lùi | Lên: có |
| Mũi tên trái / phải | Đi ngang | Chưa |
| A / E | Quay trái / phải | Chưa (đã đo quay bằng cờ `--ang-vel-z 1.0`) |
| Phím cách | Lệnh về 0, vịt đứng yên | Có |
| P | Đẩy ngẫu nhiên thân 1,0 m/s | Chưa |
| H | Chế độ điều khiển đầu | Chưa |
| B | Chế độ nghiêng thân | Chưa |
| T | Tạm dừng hoặc chạy lại policy | Chưa |
| Q | Thoát | Có |

Danh sách đầy đủ in ra terminal khi script khởi động, và nằm trong `scripts/infer_policy.py` dòng 1657–1775.

# Số đo đã quan sát (14/12/2026)

| Cách chạy | Lệnh | Đạt được | Ghi chú |
|---|---|---|---|
| Cửa sổ thật, gõ phím qua pseudo-terminal | 0 → lên → cách → q | 0,00 → 0,15 → 0,00 m/s, thoát mã 0 | Thân cao 113–120 mm khi đi, 115,6 mm khi đứng |
| Không cửa sổ | `--lin-vel-x 0.3` | 0,15 m/s, đi 1,22 m trong 8,7 s | Không ngã (thân thấp nhất 111 mm) |
| Không cửa sổ | `--lin-vel-x 0.4` | 0,20 m/s, đi 1,51 m | |
| Không cửa sổ | `--ang-vel-z 1.0` | 0,48 rad/s | |
| Không cửa sổ | `--lin-vel-x 0.15` | 0,00 m/s | Nằm trong vùng chết, xem [gotcha](../gotchas/microduck-velstand-command-dead-zone.md) |

# Chạy không cửa sổ để đo bằng số

`infer_policy.py` không có cờ chạy không cửa sổ. Cách đã dùng: một script nhỏ thay `mujoco.viewer.launch_passive` bằng một viewer giả có `is_running()` (trả False sau N giây), `sync()` (ghi `data.qpos[0:3]` là vị trí thân) và `user_scn`, rồi gọi `runpy.run_path("scripts/infer_policy.py", run_name="__main__")`. Bản thân script in vận tốc trung bình mỗi giây so với lệnh (`[vel 1s avg] achieved/cmd ...`), nên chỉ cần đọc các dòng đó.

Khi ghi output ra file, đặt `PYTHONUNBUFFERED=1`. Nếu không, Python đệm output và `timeout` dừng tiến trình trước khi xả, nên file trống.

# Video và bench trong môi trường huấn luyện (chạy được trên CPU, chậm)

```bash
uv run scripts/render_policy.py velstand ~/Code/tools/microduck-policies/velstand.onnx out.mp4 --device cpu
# 1.050 khung hình, 21 giây video, khoảng 82 giây trên Mac
uv run scripts/velstand_bench.py ~/Code/tools/microduck-policies/velstand.onnx --only probe --envs-per-group 4 --device cpu
# khoảng 3,5 phút
```

Hai script này mặc định `--device cuda:0`. Trên Mac phải thêm `--device cpu`, nếu không sẽ lỗi `Torch not compiled with CUDA enabled`.

# Nguồn

- Các lệnh trên chạy ngày 14/12/2026 trên máy chủ dự án; output nằm trong phiên làm việc feat-003.
- `scripts/infer_policy.py`, `scripts/render_policy.py`, `scripts/velstand_bench.py` của `pollen-robotics/microduck_rl` @ `5cb94ac`.
- `manifest.json` của Hub `pollen-robotics/microduck-policies` @ `236d183`; `docs/velstand_policy.md` (velstand v9 là bản v7 phát hành lại).

# Liên quan

[Microduck](../systems/microduck.md) · [Vùng chết của lệnh](../gotchas/microduck-velstand-command-dead-zone.md) · [Huấn luyện cần CUDA](../gotchas/microduck-rl-needs-cuda.md)
