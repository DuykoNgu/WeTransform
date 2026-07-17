---
description: Đọc bộ nhớ chung để nắm nhanh tình hình khi mở session mới
argument-hint: [mảng sắp làm, tuỳ chọn]
---
Bắt đầu một session mới cho team WeTransform. Nắm tình hình trước khi làm.

Việc sắp làm (nếu có): $ARGUMENTS

Các bước:
1. Nếu là git repo có remote: gợi ý `git pull` để lấy memory mới nhất từ teammate.
2. Đọc `memory/INDEX.md`, `memory/status.md`, `memory/decisions.md`.
3. Đọc file mảng liên quan tới việc sắp làm (vd làm UI → `memory/ui-ux.md`; làm API → `memory/backend.md`; AI → `memory/ai-ml.md`). Chưa rõ thì đọc `product.md` + `vision.md`.
4. Tóm tắt **5–8 gạch đầu dòng**: đang ở đâu, quyết định chốt gần nhất, ai đang làm gì, đang kẹt gì, việc nên làm tiếp.
5. Kết thúc bằng đề xuất 1 việc cụ thể để bắt tay vào.
