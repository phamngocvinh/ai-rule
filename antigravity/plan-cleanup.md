---
trigger: model_decision
description: Bắt buộc đọc khi dùng /plan hoặc tạo/đồng bộ plan (quy ước đặt tên đánh số thứ tự tăng dần plans/<N>_<ten_plan>.md) và trước khi dọn dẹp/xóa file plan đã implement hoàn chỉnh 100%.
---

# Plan Lifecycle & Cleanup

## 1. Tạo Plan khi dùng Mode `/plan`
- Khi sử dụng mode `/plan`, luôn tạo (hoặc đồng bộ) file planning `.md` vào thư mục `plans/` ở gốc dự án, bên cạnh artifact nếu hệ thống yêu cầu.
- **Quy ước đặt tên tăng dần:** Mọi file plan mới tạo phải được gắn số thứ tự tăng dần ở đầu tên file theo định dạng `plans/<N>_<ten_plan>.md` (ví dụ: `1_aaa.md`, `2_bbb.md`).
  - Trước khi tạo file mới, kiểm tra các file hiện có trong `plans/`, lấy số thứ tự lớn nhất hiện tại (ở tiền tố `<số>_*.md`) cộng thêm `1` (`max + 1`). Nếu chưa có file nào được đánh số thì bắt đầu từ `1`.
  - Nếu chỉ cập nhật/đồng bộ một plan đã tồn tại, giữ nguyên tên và số thứ tự hiện có của file đó.

## 2. Dọn dẹp Plan sau khi hoàn thành
Khi thực hiện implement một kế hoạch nằm trong thư mục `plans/` (file `.md`):

1. **Điều kiện hoàn tất 100%:** Chỉ xét dọn dẹp sau khi toàn bộ các hạng mục/task trong plan đã được implement đầy đủ, các bước kiểm tra (test, lint/analyze, build) đều pass, và **không còn tồn đọng bất kỳ câu hỏi mở nào**. Nếu mới làm xong một phần hoặc còn câu hỏi mở, giữ nguyên file plan.
2. **Hỏi xác nhận trước khi xóa (Prompt User):** Sau khi xác nhận hoàn tất 100%, **KHÔNG tự ý xóa ngay** — hãy hỏi người dùng xem có muốn xóa file plan `.md` đã implement đó không (nêu rõ tên/đường dẫn file). Chỉ xóa khi người dùng đồng ý.
3. **Giới hạn phạm vi xóa:** Chỉ được phép xóa đúng file plan `.md` đã tạo trong thư mục `plans/`; tuyệt đối không xóa bất kỳ document nào khác (ví dụ trong `documents/`, `docs/`, `PHASE_STATUS.md`, v.v.).
