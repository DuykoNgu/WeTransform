# WeTransform — VAIC 2026

> File này là "bộ não" chung của team cho Claude Code. Đọc mỗi phiên. Giữ ngắn, cập nhật khi đổi hướng.

## 1. Bối cảnh cuộc thi
- **VAIC 2026** = Vietnam AI Innovation Challenge 2026 — hackathon **AI-native** quy mô quốc gia.
- **Format:** 48 giờ build prototype AI từ bài toán thực tế, có mentor. Chấm điểm trên prototype demo được.
- **Domain mục tiêu:** finance, healthcare, education, agriculture, logistics, public services, business ops, **NLP tiếng Việt**.
- **Đơn vị tổ chức:** NIC, Meta, AI for Vietnam, FPT, ĐH Duy Tân. Diễn ra 17–19/07/2026 tại FPT (Hà Nội).
- **Tiêu chí ăn điểm (hackathon chuẩn):** bài toán thật + tính khả thi → **demo chạy được** > slide đẹp → điểm AI (dùng model đúng chỗ) → business/impact → chất lượng trình bày.

## 2. Team & repo
- **Team:** WeTransform. **Repo:** https://github.com/DuykoNgu/WeTransform
- Code sống trong repo này. Teammate clone repo là có luôn config Claude (`.claude/`, `CLAUDE.md`).

## ⭐ Bộ nhớ chung team (cross-session) — LUẬT BẮT BUỘC
Team chạy **nhiều session Claude Code song song + nhiều máy**. Bộ não chung là thư mục **`memory/`** (git-shared). Claude, trong repo này:
- **Đầu mỗi session:** đọc `memory/INDEX.md`, `memory/status.md`, `memory/decisions.md` (và file mảng liên quan việc sắp làm) để nắm bối cảnh. Nhanh gọn: lệnh `/catchup`.
- **Mỗi khi có thay đổi/quyết định QUAN TRỌNG → GHI NGAY** vào đúng file mảng trong `memory/`. Nhanh gọn: lệnh `/mem <nội dung>`. Cái gì tính là "quan trọng":
  - Chốt/đổi ý tưởng, phạm vi, định hướng → `memory/product.md`, `memory/vision.md`, `memory/decisions.md`
  - Thêm/đổi API, data model, logic lớn → `memory/backend.md`
  - Quyết định UI/UX, design system → `memory/ui-ux.md`
  - Deploy, URL live, env mới, sự cố hạ tầng → `memory/server.md`
  - Chọn/đổi model, prompt quan trọng, kết quả eval → `memory/ai-ml.md`
  - Đang kẹt gì / việc tiếp theo / ai làm gì → cập nhật `memory/status.md`
- **Format & phân loại:** theo `memory/README.md`. Entry ngắn, có ngày, mới nhất lên trên. Không ghi giá trị secret vào memory.
- **Đồng bộ:** `git pull` trước khi sửa nhiều; commit memory sớm để session/máy khác thấy.

## 3. Nguyên tắc làm việc trong hackathon (QUAN TRỌNG NHẤT)
Claude, khi làm việc trong repo này:
1. **Tốc độ > hoàn hảo.** Ship vertical slice chạy end-to-end trước, tối ưu sau. Không gold-plating, không refactor sớm.
2. **Demo-first.** Mỗi tính năng phải *thấy được* trên UI/CLI. Sau thay đổi runtime, dùng skill `verify` / `run` để chạy thật, đừng chỉ nói "xong".
3. **Nhỏ & thường xuyên.** Commit từng slice hoạt động. Không để 1 commit khổng lồ.
4. **Không hỏi vặt.** Có default hợp lý thì cứ làm, nói 1 dòng đã chọn gì. Chỉ hỏi khi rẽ hướng lớn (đổi ý tưởng, đổi stack, quyết định business).
5. **Fake data sớm.** Chưa có data thật thì mock/seed để demo chạy; đánh dấu `// TODO: real data`.
6. **Đừng tự bịa số liệu.** Kết quả model/eval phải là số thật đo được. Test fail thì nói fail.

## 4. Quy ước code (chung mọi stack)
- **Secrets:** chỉ đọc từ env var / `.env` (đã gitignore). KHÔNG hardcode key, KHÔNG commit `.env`. Thêm biến mới → cập nhật `.env.example`.
- **Cấu trúc rõ:** tách `frontend/`, `backend/` (hoặc `api/`), `ml/`, `data/`, `docs/` khi cần. Một app một thư mục.
- **Đặt tên rõ nghĩa**, khớp style xung quanh. Không comment thừa.
- **TS:** dùng TypeScript strict; format bằng prettier/eslint nếu có. **Python:** `venv`/`uv`, type hint chỗ quan trọng, `ruff`/`black` nếu có.
- **Log để debug,** đừng `print` bừa trong prod path.
- **README/PLAN** cập nhật khi phạm vi đổi (xem `docs/PLAN.md`).

## 5. AI / LLM
- **Trước khi viết bất kỳ code gọi Claude/Anthropic API → load skill `claude-api`** (có model id, pricing, tool use, caching, streaming chuẩn). Đừng nhớ từ đầu.
- **Model ID mới nhất:** reasoning khó → `claude-opus-4-8`; mặc định app (nhanh+thông minh) → `claude-sonnet-5`; volume cao/rẻ → `claude-haiku-4-5-20251001`.
- **Tiếng Việt / regional NLP:** Claude xử lý tiếng Việt rất tốt — ưu tiên cho extraction, phân loại, tóm tắt, chatbot.
- **Kỹ thuật hay dùng:** prompt caching (giảm cost/latency khi prompt lặp), tool use (agent), structured output (JSON schema), RAG (embeddings + vector store).
- **Provider:** cấu hình trong `.env` (xem `.env.example`) — hỗ trợ Anthropic + fallback khác, chốt khi vào việc.

## 6. Skill nào dùng khi nào (tận dụng tối đa)
| Việc | Skill / lệnh |
|---|---|
| Code gọi Claude API / chọn model / pricing | `claude-api` (bắt buộc load trước) |
| UI/UX đẹp, polish, redesign, animation | `impeccable`, `emil-design-eng`, các `taste-skill:*` (`soft`, `minimalist`, `redesign`, `taste-skill`) |
| Chart / dashboard / data viz | `dataviz` (đọc TRƯỚC khi vẽ chart) |
| Sơ đồ kiến trúc / graph / flow | `graphify` |
| Nghiên cứu sâu 1 chủ đề (nhiều nguồn, có trích dẫn) | `deep-research` |
| Ảnh brand / logo / slide identity | `taste-skill:brandkit` |
| Chạy app thật để kiểm chứng | `run`, `verify` |
| Review code trước khi nộp | `code-review`, `security-review` |
| Ảnh reference cho web/mobile để code theo | `taste-skill:imagegen-frontend-web`, `imagegen-frontend-mobile` |

## 7. Git workflow
- Nhánh chính `main`. Feature lớn → nhánh riêng rồi merge.
- Commit message ngắn, mô tả "cái gì + tại sao".
- Chỉ push khi được yêu cầu (hoặc dùng `/ship`). Không `push --force` lên `main`.

## 8. Trước khi demo (checklist nhanh)
Dùng `/demo-check`. Tối thiểu: app khởi động sạch từ clone mới → luồng chính chạy không lỗi → có seed/data demo → `.env.example` đủ biến → README có cách chạy → chuẩn bị kịch bản demo 3–5 phút.
