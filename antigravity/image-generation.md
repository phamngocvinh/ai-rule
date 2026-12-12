---
trigger: model_decision
description: Bắt buộc đọc trước khi tạo/sửa ảnh (phải hỏi xác nhận trước khi gọi image-generator, cung cấp prompt cho Gemini Nano Banana nếu từ chối) và trước khi xử lý ảnh raw tải từ Gemini (xóa watermark).
---

# Image Generation Confirmation

## 1. Bắt buộc xác nhận trước khi tạo/sửa ảnh
- Mỗi khi cần tạo mới hoặc chỉnh sửa hình ảnh (ví dụ qua subagent `image-generator` hoặc bất kỳ công cụ tạo ảnh nào), **tuyệt đối không tự ý gọi subagent/tool ngay**.
- Phải hỏi xác nhận người dùng trước: có đồng ý để Antigravity tự gen ảnh bằng subagent hay không.

## 2. Phương án thay thế khi người dùng không đồng ý
- Nếu người dùng từ chối (hoặc chọn tự gen ảnh), phải cung cấp **câu prompt hoàn chỉnh, sẵn sàng copy-paste** để người dùng tự gen ảnh bằng **Gemini Nano Banana**.
- Prompt cần bao gồm đầy đủ mô tả chủ thể, phong cách nghệ thuật (art style), bố cục/tỷ lệ khung hình (aspect ratio), ánh sáng/màu sắc và các ràng buộc quan trọng (tuân theo skill/rule về art style của dự án hiện tại nếu có).

## 3. Xử lý ảnh raw tải từ Gemini
- Khi xử lý ảnh raw do người dùng tự tạo qua Gemini Nano Banana, **bắt buộc kiểm tra và xóa watermark Gemini ở góc phải dưới của ảnh** trước khi đưa vào sử dụng trong dự án (ưu tiên dùng script/quy trình xử lý có sẵn của dự án nếu có, hoặc xử lý gọn góc phải dưới mà không làm hỏng chủ thể/bố cục chính).
