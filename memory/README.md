# 🧠 Bộ nhớ chung team WeTransform (cross-session)

Đây là "bộ não chung" để **nhiều session Claude Code + nhiều thành viên** làm việc song song mà vẫn nắm được nhau. File nằm trong git → `git pull` là đồng bộ.

## Luật vàng
1. **Mở session mới → đọc trước:** `INDEX.md`, `status.md`, `decisions.md`, cộng file mảng liên quan tới việc sắp làm. (Có sẵn lệnh `/catchup`.)
2. **Có thay đổi/quyết định QUAN TRỌNG → ghi ngay** vào đúng file mảng. (Có sẵn lệnh `/mem <nội dung>`.) Đừng để trong đầu.
3. **Newest on top.** Mỗi entry ngắn, có ngày. Đừng viết dài dòng.
4. **`git pull` trước khi sửa nhiều**, tránh conflict giữa các máy. Ghi memory xong nên commit sớm.
5. Không rõ thuộc mảng nào → xem bảng dưới, hoặc bỏ vào `decisions.md`.

## Ghi vào file nào?
| File | Cho cái gì (mảng) |
|---|---|
| `vision.md` | **Tư tưởng / định hướng** — triết lý sản phẩm, positioning, cái KHÔNG làm (non-goals), "tại sao" cốt lõi |
| `product.md` | **Sản phẩm** — bài toán, người dùng, tính năng, phạm vi MUST/NICE, user flow |
| `ui-ux.md` | **UI/UX** — quyết định thiết kế, component convention, màu/typography, design system |
| `backend.md` | **Backend** — API contract, data model, business logic, thư viện chính |
| `server.md` | **Server / hạ tầng** — deploy, URL live, env var, port, service, ops, sự cố |
| `ai-ml.md` | **AI / model** — model dùng, prompt quan trọng, RAG, eval/số liệu, chi phí |
| `decisions.md` | **Nhật ký quyết định lớn** (cross-cutting) — chốt gì, ngày, tại sao, ai |
| `status.md` | **Trạng thái hiện tại** — ai đang làm gì, đang kẹt gì, việc tiếp theo (ghi ĐÈ, luôn mới) |

## Format 1 entry (dán vào file mảng, mới nhất lên trên)
```
## 2026-07-17 — tiêu đề ngắn
- Cái gì: ...
- Tại sao: ...
- Ảnh hưởng: file / endpoint / component nào
```
`status.md` thì ghi đè (không append) vì nó là ảnh chụp hiện tại.
