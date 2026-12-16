---
type: gotcha
title: Policy velstand của Microduck đứng yên với lệnh nhỏ; lệnh tiến phải từ khoảng 0,3 m/s
description: velstand gộp đi và đứng trong một mạng. Lệnh tiến 0,15–0,2 m/s hay quay 0,3–0,6 rad/s gần như bị bỏ qua, vịt đứng yên dù vòng điều khiển vẫn chạy. Lệnh 0,3 m/s đạt khoảng 0,15 m/s. Trông giống lỗi cài đặt nhưng không phải.
tags: [microduck, velstand, policy, command, mujoco, debugging]
timestamp: 2026-12-14T10:00:00+07:00
when:
  - "Chạy infer_policy.py với --lin-vel-x nhỏ, con vịt đứng yên không bước"
  - "Policy Microduck giữ thăng bằng tốt nhưng vận tốc đạt được bằng 0 so với lệnh"
  - "Nghi mô hình servo BAM, bánh răng hay MJCF sai vì vịt không đi trong mô phỏng"
---
# Cạm bẫy

Ngày 14/12/2026, `infer_policy.py --lin-vel-x 0.15` chạy 10 giây: vịt đứng vững nhưng vận tốc đạt 0,00 m/s. Ba giả thuyết đã thử và đều sai: đổi sang servo bánh răng nhựa (`--plastic-gears`), bỏ mô hình servo BAM (`--no-bam`), và chạy ở commit cũ trước khi đổi MJCF. Policy đi thuần `alpha_walking.onnx` cũng đứng yên ở lệnh này.

Bench của repo chạy trong chính môi trường huấn luyện cho kết quả cùng chiều [S1]:

| Lệnh | Đạt được |
|---|---|
| tiến 0,2 m/s | 0,08 m/s |
| tiến 0,3 m/s | 0,15 m/s |
| tiến 0,4 m/s | 0,20 m/s |
| quay tại chỗ 0,3 / 0,6 rad/s | 0,00 / 0,01 rad/s |
| quay tại chỗ 1,0 rad/s | 0,70 rad/s |

Vậy đây là hành vi của policy: lệnh nhỏ rơi vào vùng chết, và vận tốc đạt được chỉ khoảng một nửa lệnh. Vì sao policy học ra như vậy thì chưa có nguồn. Có thể vì velstand được huấn luyện để đứng yên khi lệnh bằng 0 (suy luận).

# Làm thay

- Dùng phím mũi tên lên: script đặt lệnh 0,3 m/s, vượt vùng chết. Khi chạy bằng cờ, dùng `--lin-vel-x 0.3` trở lên và `--ang-vel-z 1.0`.
- Trước khi nghi phần cài đặt, chạy bench của repo: `uv run scripts/velstand_bench.py <onnx> --only probe --envs-per-group 4 --device cpu`. Nếu bench cũng cho số thấp thì đó là hành vi của policy.
- Khi lọc output của bench, đừng lọc các dòng bắt đầu bằng `|`, vì bảng kết quả nằm ở đó.

# Nguồn

- [S1] `scripts/velstand_bench.py` của `pollen-robotics/microduck_rl` @ `5cb94ac`, `--only probe --envs-per-group 4 --device cpu`, chạy 14/12/2026 trên `velstand.onnx` (Hub `pollen-robotics/microduck-policies` @ `236d183`).

# Liên quan

[Runbook chạy Microduck trên Mac](../runbooks/microduck-sim-on-mac.md) · [Microduck](../systems/microduck.md)
