---
description: Commit sạch, push lên origin, và deploy nếu đã cấu hình
argument-hint: [ghi chú commit tuỳ chọn]
---
Đưa trạng thái hiện tại lên "shippable". Các bước:

1. `git status` + `git diff` xem có gì thay đổi. TUYỆT ĐỐI không stage `.env` hay file secret (kiểm tra trước).
2. Nếu có thay đổi chưa lưu: stage hợp lý và commit với message ngắn rõ nghĩa (mô tả gì + tại sao). Ghi chú thêm: $ARGUMENTS
3. `git push` lên `origin` nhánh hiện tại. Không `--force` lên `main`.
4. Nếu repo có cấu hình deploy (Vercel/Netlify/Railway/HF Spaces): deploy và trả về **URL live**. Nếu chưa có, gợi ý cách deploy nhanh nhất cho stack hiện tại (1–2 câu), đừng tự thêm hạ tầng phức tạp.
5. Tóm tắt 2–3 dòng: đã commit gì, URL repo/live, còn gì dở dang.
