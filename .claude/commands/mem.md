---
description: Ghi một thay đổi/quyết định quan trọng vào bộ nhớ chung, đúng mảng
argument-hint: <nội dung quan trọng cần lưu>
---
Lưu thông tin sau vào bộ nhớ chung của team tại `WeTransform/memory/`:

"$ARGUMENTS"

Các bước:
1. Phân loại vào ĐÚNG file mảng: `vision.md` (tư tưởng), `product.md` (sản phẩm), `ui-ux.md`, `backend.md`, `server.md`, `ai-ml.md`. Nếu là quyết định lớn / đổi hướng → thêm cả vào `decisions.md`.
2. Append một entry ngắn theo format (mới nhất lên TRÊN cùng), dùng ngày hôm nay:
   `## <ngày> — <tiêu đề>` + gạch đầu dòng: Cái gì / Tại sao / Ảnh hưởng (file/endpoint/component).
3. Nếu thay đổi ảnh hưởng "đang làm gì / kẹt gì / việc tiếp theo" → cập nhật `status.md` (ghi đè).
4. KHÔNG tự commit trừ khi được yêu cầu (nhưng gợi ý commit sớm để teammate `git pull` thấy).
5. Báo gọn: đã ghi vào (những) file nào.

Nếu nội dung mơ hồ chưa biết mảng, hỏi 1 câu ngắn rồi ghi.
