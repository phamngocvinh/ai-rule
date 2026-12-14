---
trigger: model_decision
description: Bắt buộc đọc trước khi tạo/sửa ảnh (luôn cung cấp câu prompt hoàn chỉnh cho Gemini Nano Banana với các aspect ratio hỗ trợ, không hỏi xác nhận) và trước khi xử lý ảnh raw tải từ Gemini (xóa watermark).
---

# Image Generation (Nano Banana)

## 1. Luôn cung cấp Prompt cho Gemini Nano Banana
- Mỗi khi cần tạo mới hoặc chỉnh sửa hình ảnh, **không cần hỏi xác nhận gọi subagent `image-generator`** (trừ khi người dùng yêu cầu trực tiếp).
- **Luôn cung cấp câu prompt hoàn chỉnh, sẵn sàng copy-paste** để người dùng tự tạo/chỉnh sửa ảnh bằng **Gemini Nano Banana**.
- Prompt cần bao gồm đầy đủ: mô tả chủ thể, phong cách nghệ thuật (art style), bố cục/tỷ lệ khung hình (aspect ratio), ánh sáng/màu sắc và các ràng buộc quan trọng (tuân theo skill/rule về art style của dự án hiện tại nếu có).

## 2. Ràng buộc Aspect Ratio của Nano Banana
- Gemini Nano Banana **chỉ hỗ trợ** các aspect ratio sau: `1:1`, `9:16`, `3:4`, `4:3`, `16:9`.
- Mọi prompt được tạo ra **chỉ được sử dụng một trong các aspect ratio nêu trên** (chọn tỷ lệ phù hợp nhất với ngữ cảnh/quy định của dự án).

## 3. Xử lý ảnh raw tải từ Gemini
- Khi xử lý ảnh raw do người dùng tự tạo qua Gemini Nano Banana, **bắt buộc kiểm tra và xóa watermark Gemini ở góc phải dưới của ảnh** trước khi đưa vào sử dụng trong dự án (ưu tiên dùng script/quy trình xử lý có sẵn của dự án nếu có, hoặc xử lý gọn góc phải dưới mà không làm hỏng chủ thể/bố cục chính).
