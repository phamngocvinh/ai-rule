# AI Rules

Kho lưu trữ tập trung các file rule (quy tắc hướng dẫn) dành cho coding agent nhằm chuẩn hóa hành vi, quy trình làm việc, chất lượng mã nguồn và bảo mật khi hỗ trợ phát triển phần mềm.

## Cấu trúc thư mục

```text
.
├── antigravity/
│   ├── core-guidelines.md      # Quy tắc cốt lõi về luồng làm việc, chất lượng code và giao tiếp
│   ├── image-generation.md     # Quy tắc khi tạo/chỉnh sửa ảnh và xử lý ảnh tải về
│   └── plan-cleanup.md         # Quy ước đặt tên và dọn dẹp các file kế hoạch (plans/)
└── README.md
```

## Danh sách Rule hiện có

### `antigravity/`
- **`core-guidelines.md`**: Định nghĩa các nguyên tắc cốt lõi:
  - Sửa tối thiểu (Minimal Diff), hỏi trước khi thực hiện thay đổi lớn, không tự ý chạy lệnh phá hủy.
  - Đọc trước khi sửa, không để lại code giữ chỗ (`TODO`), tự kiểm chứng sau khi sửa.
  - Giao tiếp trực diện, súc tích; bảo vệ dữ liệu nhạy cảm (`.env`, API key).
- **`image-generation.md`**: Quy trình bắt buộc trước khi gọi công cụ tạo/sửa ảnh và xử lý hậu kỳ (xóa watermark nếu có).
- **`plan-cleanup.md`**: Quy ước đặt tên file plan theo thứ tự tăng dần (`plans/<N>_<ten_plan>.md`) và quy trình dọn dẹp khi đã hoàn thành 100%.

## Hướng dẫn sử dụng

### Cách 1: Copy trực tiếp
Copy các file rule cần thiết vào thư mục cấu hình rule của coding agent bạn đang dùng. Ví dụ với Antigravity:

```bash
mkdir -p ~/.gemini/config/rules
cp antigravity/*.md ~/.gemini/config/rules/
```

### Cách 2: Tạo Symlink (Khuyên dùng)
Dùng symlink để đồng bộ trực tiếp với repository này mỗi khi có cập nhật:

```bash
mkdir -p ~/.gemini/config/rules
ln -sfn /data/projects/ai-rule/antigravity/*.md ~/.gemini/config/rules/
```

*(Thay `/data/projects/ai-rule` bằng đường dẫn thực tế nơi bạn clone repo.)*

## Mở rộng cho các Coding Agent khác

Có thể tổ chức thêm thư mục theo từng agent nếu cần:
- `cursor/` (`.cursorrules` hoặc `.cursor/rules/`)
- `claude/` (`CLAUDE.md`)
- `windsurf/` (`.windsurfrules`)
