---
description: Kiểm tra sẵn sàng demo — chạy app thật, soi lỗi trước khi lên sân khấu
---
Đóng vai giám khảo khó tính. Kiểm tra prototype đã sẵn sàng demo chưa. Thực sự CHẠY, đừng chỉ đọc code.

Checklist (báo PASS/FAIL từng mục + cách fix nhanh nếu FAIL):
1. **Clean start:** cài dependency từ đầu (như vừa clone) và khởi động app — có lỗi không?
2. **Luồng chính:** dùng skill `run`/`verify` đi qua đúng kịch bản demo end-to-end. Có crash / lỗi console / state kẹt không?
3. **AI hoạt động:** phần gọi model trả kết quả thật, xử lý được input tiếng Việt và input rỗng/lỗi.
4. **Data demo:** có seed/sample để demo mượt, không phụ thuộc mạng chập chờn.
5. **Secrets:** `.env` không bị commit; `.env.example` đủ biến để người khác chạy.
6. **UI:** không lỗi hiển thị rõ ràng; responsive tối thiểu. (Cần polish thì gợi ý dùng skill `impeccable`/`taste-skill`.)
7. **README:** có cách chạy trong ≤3 lệnh.

Cuối cùng: liệt kê **top 3 việc phải fix trước demo** theo thứ tự ưu tiên, và 1 "rủi ro demo" cần né.
