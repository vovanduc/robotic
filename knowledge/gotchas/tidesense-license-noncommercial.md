---
type: gotcha
title: TideSense «mở phần cứng» nhưng cấm thương mại, còn phần mềm không có giấy phép
description: Thiết kế phần cứng TideSense dùng CC BY-NC-SA 4.0, nên không được bán sản phẩm làm từ thiết kế đó. Repo phần mềm không có file LICENSE ở gốc (GitHub trả license null), nên mặc định không có quyền chép code. TideConfigurator là repo GPLv3 riêng.
tags: [license, cc-by-nc-sa, open-hardware, tidesense, vio]
timestamp: 2026-12-18T10:00:00+07:00
when:
  - "Muốn chép code hoặc mạch của TideSense vào repo robotic hay vào sản phẩm"
  - "Định làm sản phẩm robot bán ra có module VIO dựa trên TideSense"
  - "README ghi open-source hardware nhưng chưa rõ giấy phép phần mềm"
---
# Cạm bẫy

Bảng phần cứng trong README ghi cả hai thiết kế TideSense và TideSense Nano dùng giấy phép CC BY-NC-SA 4.0 [S1]. Chữ NC (NonCommercial) nghĩa là không được dùng cho mục đích thương mại.

`gh api repos/HumpbackLab/tidesense` trả `license: null` [S2]. Cây file ở nhánh `master` không có file LICENSE ở gốc. Chỉ có giấy phép riêng của vài phần lấy từ dự án khác: `LICENSE.PX4`, `LICENSE.PX4-SC7U22`, và giấy phép FAST và OpenCV trong một thư mục thử nghiệm [S2]. Repo không có giấy phép thì người khác mặc định không có quyền sao chép hay phân phối code. Đây là quy tắc bản quyền chung, không lấy từ repo. `tide_configurator/` là một dự án GPLv3 riêng [S1].

# Làm thay

- Mua bo hoặc build để học và thử nghiệm thì được. Không chép code hay mạch vào repo `robotic` (repo public, chép vào là phân phối).
- Sản phẩm thương mại cần VIO: dùng module có giấy phép thương mại rõ ràng, hoặc tự thiết kế từ thư viện có giấy phép mở như OpenVINS. Kiểm giấy phép của thư viện đó trước khi dùng; repo này chưa kiểm (chưa có nguồn).
- Cần dùng code: hỏi tác giả thêm giấy phép, hoặc đợi họ thêm file LICENSE rồi kiểm lại bằng `gh api`.

# Nguồn

- [S1] `README.en.md` của `HumpbackLab/tidesense` @ `bd2c0aa`, bảng Hardware và mục Build.
- [S2] `gh api repos/HumpbackLab/tidesense` và `gh api repos/HumpbackLab/tidesense/git/trees/master?recursive=1` chạy 18/12/2026.

# Liên quan

[TideSense](../systems/tidesense.md) · [Giấy phép source-available](source-available-license-polyform.md)
