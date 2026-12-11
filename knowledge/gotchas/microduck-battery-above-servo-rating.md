---
type: gotcha
title: Pin Microduck cấp 6,6–8,4 V trong khi servo XL330 định mức 6 V
description: Theo HeyPCB, pin nối thẳng vào mọi servo qua battery board, điện áp 6,6 V khi cạn đến 8,4 V khi đầy, cao hơn định mức 6 V của servo, và Pollen thiết kế như vậy có chủ ý. Khi tự build hoặc đổi pin, đừng coi đây là lỗi để "sửa", nhưng cũng đừng mặc định dây và đầu nối chịu được dòng.
tags: [microduck, power, servo, xl330, battery, hardware]
timestamp: 2026-12-11T13:50:00+07:00
when:
  - "Tự build Microduck hoặc đổi pin, thấy điện áp pin cao hơn định mức servo XL330"
  - "Chọn dây, đầu nối JST EH cho bus servo của robot nhỏ dùng pin 2S"
---
# Cạm bẫy

HeyPCB ghi: pin nằm trên hai chân banana 2,5 mm của battery board và cấp điện cho mọi servo, «6.6 V empty to 8.4 V full, above the 6 V each is rated for, by Pollen Robotics' design» [S1].

HeyPCB cũng ghi họ chưa kiểm 74 tiếp điểm và 36 dây giữa pin và servo có chịu được dòng hay không [S1].

# Làm thay

- Giữ điện áp theo thiết kế gốc nếu build lại y nguyên; đổi điện áp thì phải huấn luyện và kiểm lại, vì tốc độ và lực servo đổi theo điện áp (suy luận, chưa có nguồn).
- Khi tự chọn dây và đầu nối, tra dòng tối đa của servo trong datasheet ROBOTIS XL330 trước (chưa có nguồn trong repo này).

# Nguồn

- [S1] https://heypcb.ai/microduck, mục «How it connects» (đọc 11/12/2026). Bản dựng lại không chính thức, chưa build thật.

# Liên quan

[Microduck](../systems/microduck.md)
