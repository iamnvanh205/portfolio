# PORTFOLIO

<!-- Claude đọc file này đầu mỗi phiên. Giữ ngắn: chỉ ghi điều không đọc ra được từ code. -->

Dự án này dùng đội agent INOVA. Đường dẫn repo, vault và worktree nằm trong `inova.json` (riêng từng máy, không commit); luật làm việc chung do plugin `inova` đưa vào đầu phiên, không chép lại ở đây.

@AGENTS.md

## Dự án làm gì

Website portfolio cá nhân, tĩnh. Nội dung hiển thị lấy từ các file trong `js/data/`.

## Lệnh

| Repo | Cài | Chạy | Test | Build |
|---|---|---|---|---|
| portfolio | không cần | `python -m http.server 5500` rồi mở `http://localhost:5500` | `node --test tests/*.mjs` | không có |

## Cần biết trước khi sửa

- Quy ước của repo nằm ở `AGENTS.md`. Riêng đường dẫn Knowledge Base và nơi ghi ADR trong đó đã cũ: quyết định kỹ thuật ghi vào `decisions/` của dự án trong vault INOVA.
