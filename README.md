# WeTransform · VAIC 2026

Prototype AI cho **Vietnam AI Innovation Challenge 2026** (hackathon AI-native 48h).

> 🎯 Ý tưởng & phạm vi: xem [`docs/PLAN.md`](docs/PLAN.md) · Brief cuộc thi: [`docs/vaic-2026-brief.md`](docs/vaic-2026-brief.md)

## Chạy nhanh
```bash
# 1. Clone & vào repo
git clone https://github.com/DuykoNgu/WeTransform.git && cd WeTransform

# 2. Cấu hình secrets
cp .env.example .env      # rồi điền ANTHROPIC_API_KEY, ...

# 3. Cài & chạy  (điền lệnh thật sau khi /scaffold)
# ...
```

## Cấu trúc
```
WeTransform/
├─ CLAUDE.md            # quy ước & bối cảnh cho Claude Code (đọc mỗi phiên)
├─ .claude/
│  ├─ settings.json     # allowlist quyền (ít permission prompt hơn)
│  └─ commands/         # /scaffold /ship /demo-check /pitch /feature
├─ docs/                # brief cuộc thi + PLAN + PITCH
├─ .env.example         # template biến môi trường (nhiều provider)
└─ (app code sau khi /scaffold)
```

## Làm việc với Claude Code
- Mở Claude Code **trong thư mục này** để tự nạp `CLAUDE.md` + `.claude/`.
- Slash command hữu ích: `/scaffold` (khởi tạo), `/feature <mô tả>` (build tính năng), `/demo-check`, `/ship`, `/pitch`.
- Trước khi viết code gọi Claude API → nhờ Claude load skill `claude-api`.

## Team
WeTransform — VAIC 2026.
