---
trigger: model_decision
description: Bắt buộc đọc khi dùng /plan hoặc tạo/đồng bộ plan (quy ước đặt tên đánh số thứ tự tăng dần plans/<N>_<ten_plan>.md).
---

# Plan Lifecycle & Cleanup

## 1. Tạo Plan khi dùng Mode `/plan`
- Khi sử dụng mode `/plan`, luôn tạo (hoặc đồng bộ) file planning `.md` vào thư mục `plans/` ở gốc dự án, bên cạnh artifact nếu hệ thống yêu cầu.
- **Quy ước đặt tên tăng dần:** Mọi file plan mới tạo phải được gắn số thứ tự tăng dần ở đầu tên file theo định dạng `plans/<N>_<ten_plan>.md` (ví dụ: `1_aaa.md`, `2_bbb.md`).
  - Trước khi tạo file mới, kiểm tra các file hiện có trong `plans/`, lấy số thứ tự lớn nhất hiện tại (ở tiền tố `<số>_*.md`) cộng thêm `1` (`max + 1`). Nếu chưa có file nào được đánh số thì bắt đầu từ `1`.
  - Nếu chỉ cập nhật/đồng bộ một plan đã tồn tại, giữ nguyên tên và số thứ tự hiện có của file đó.
