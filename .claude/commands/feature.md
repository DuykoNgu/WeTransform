---
description: Build một tính năng (thường có AI) end-to-end, chạy được và demo được
argument-hint: <mô tả tính năng>
---
Build tính năng sau end-to-end, theo tinh thần hackathon (vertical slice chạy được trước, đẹp sau):

Tính năng: $ARGUMENTS

1. Phác 3–5 bước nhỏ nhất để nó CHẠY end-to-end (UI → API → model/logic → kết quả hiện ra). Đừng over-engineer.
2. Nếu có gọi Claude/Anthropic API → **load skill `claude-api` trước**. Chọn model theo `CLAUDE_MODEL` trong `.env`; cân nhắc structured output (JSON schema) và prompt caching.
3. Implement. Thiếu data thì mock/seed và đánh dấu `// TODO: real data`.
4. Xử lý case rỗng/lỗi cơ bản để demo không vỡ.
5. Chạy thật bằng skill `run`/`verify` và báo cách bấm để thấy nó hoạt động.
6. Commit slice này (message ngắn). Ghi 1 dòng còn gì làm tiếp.
