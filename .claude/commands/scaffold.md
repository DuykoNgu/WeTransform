---
description: Scaffold một project khởi động cho ý tưởng đã chốt (interactive)
argument-hint: [mô tả ngắn ý tưởng / stack nếu đã biết]
---
Team vừa chốt ý tưởng. Hãy scaffold một starter chạy được ngay để bắt đầu build.

Ý tưởng / gợi ý: $ARGUMENTS

Làm theo thứ tự:
1. Nếu chưa rõ, hỏi GỌN (1 lần, dùng AskUserQuestion) 2 điều: (a) stack — Next.js+Tailwind / FastAPI+React / Streamlit-Gradio; (b) app có cần DB không. Có default hợp lý thì tự chọn, đừng hỏi nhiều.
2. Tạo project TRONG repo WeTransform (thư mục con hợp lý, vd `app/`). Cài dependency tối thiểu.
3. Dựng sẵn: 1 trang/endpoint "hello" chạy được + 1 route gọi Claude API mẫu (đọc `ANTHROPIC_API_KEY` từ `.env`, dùng model theo `CLAUDE_MODEL`). **Load skill `claude-api` trước khi viết code gọi API.**
4. Cập nhật `.env.example`, `README.md` (cách chạy), `docs/PLAN.md` (phạm vi).
5. Chạy thật bằng skill `run`/`verify` để chứng minh nó khởi động. Báo URL local + lệnh chạy.
Giữ mọi thứ tối giản — chỉ đủ để bắt đầu iterate nhanh.
