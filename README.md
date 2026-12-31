# AI Company

Prompt và quy trình của một công ty AI chạy bằng Bots trong Orca.

- [NOTES.md](NOTES.md): kiến trúc, các bước đã làm, lỗi đã gặp
- [INSTALL.md](INSTALL.md): cài trên máy mới, viết để AI làm theo từng bước
- [SETUP.md](SETUP.md): dựng công ty bằng tay, thêm dự án, sửa prompt
- [WORKFLOW.md](WORKFLOW.md): cấp bậc, cách giao việc, các cổng duyệt, luật an toàn
- [prompts/](prompts/): mẫu câu giao việc, gọi bằng tên
- [bots/](bots/): prompt của từng bot
- [helpers/](helpers/): lời giao cho tester ảo và người dùng ảo
- [projects/_template/](projects/_template/): mẫu hồ sơ dự án

## Cài trên máy mới

Mở Claude Code hoặc Antigravity CLI trên máy đó rồi dán:

```text
Cài công ty AI của tôi trên máy này. Máy thiếu Git hoặc GitHub CLI thì cài trước, rồi chờ tôi đăng nhập GitHub. Sau đó tải repo riêng tư Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng, đọc INSTALL.md và làm theo từng bước. Tới chỗ ghi CHỦ LÀM thì dừng, nói rõ tôi phải bấm gì, rồi chờ tôi.
```

## Tài liệu bot làm ra nằm ở đâu

Trên máy, hồ sơ mỗi dự án nằm ở `ai-company/projects/<tên>/` trong thư mục người dùng. Repo này chỉ giữ mẫu. Xem [NOTES.md, mục Tài liệu bot làm ra](NOTES.md#tài-liệu-bot-làm-ra).

Giữ repo này ở chế độ riêng tư: ai sửa được prompt là điều khiển được bot.
