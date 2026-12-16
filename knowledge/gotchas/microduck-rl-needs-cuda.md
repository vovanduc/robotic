---
type: gotcha
title: Huấn luyện policy Microduck cần GPU CUDA; Mac chỉ chạy được policy đã huấn luyện
description: microduck_rl huấn luyện qua MuJoCo Warp nên cần GPU CUDA. Trên Mac, chạy policy ONNX bằng MuJoCo CPU, viewer phải chạy qua mjpython. Không có GPU thì thêm --hf-jobs để huấn luyện trên Hugging Face Jobs.
tags: [microduck, mujoco, macos, gpu, training]
timestamp: 2026-12-11T13:50:00+07:00
when:
  - "Chạy uv run train của microduck_rl trên MacBook thì lỗi hoặc không thấy GPU"
  - "Mở viewer MuJoCo để xem policy vịt đi trên macOS nhưng cửa sổ không lên"
  - "Không có máy NVIDIA mà vẫn muốn huấn luyện policy đi cho robot hai chân"
---
# Cạm bẫy

README của `microduck_rl` ghi: huấn luyện cần GPU CUDA vì chạy qua MuJoCo Warp [S1]. MacBook không có CUDA, nên `uv run train ...` không phải lối đi trên Mac.

# Làm thay

- Xem và lái policy đã xuất trên Mac: `uv run mjpython scripts/infer_policy.py --walking <policy.onnx> --new-cmd-obs`. Trên macOS, viewer MuJoCo phải chạy dưới `mjpython`, có sẵn trong venv [S1]. Đã chạy được ngày 14/12/2026, xem [runbook](../runbooks/microduck-sim-on-mac.md).
- `scripts/render_policy.py` và `scripts/velstand_bench.py` dùng môi trường huấn luyện nhưng chạy được trên CPU của Mac với cờ `--device cpu`; mặc định là `cuda:0` và sẽ lỗi `Torch not compiled with CUDA enabled`. Đã chạy ngày 14/12/2026: video 21 giây mất khoảng 82 giây, bench `probe` mất khoảng 3,5 phút.
- Huấn luyện mà không có GPU: thêm `--hf-jobs` vào lệnh train để chạy trên Hugging Face Jobs [S1]. Chưa chạy thử.
- Máy ARM có CUDA (DGX Spark, Jetson): đặt `UV_HTTP_TIMEOUT=600` cho lần `uv sync` đầu, vì phải tải khoảng 2 GB wheel CUDA [S1]. Chưa chạy thử.

# Nguồn

- [S1] README `pollen-robotics/microduck_rl` nhánh `develop` @ `5cb94ac`, mục Quickstart (đọc 11/12/2026).

# Liên quan

[Microduck](../systems/microduck.md) · [Runbook chạy Microduck trên Mac](../runbooks/microduck-sim-on-mac.md)
