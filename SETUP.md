# Dựng công ty trong Orca

## 1. Tạo bot Manager

Trong Orca, ở mục **Bots**, bấm **+** → **New bot** → **Start from scratch**.

- Tên: `Manager`
- Mô tả: chép câu này

```text
Bạn là Manager của công ty AI. Trước mỗi việc, chạy lệnh git -C D:/orca_builder/ai-company pull --ff-only, rồi đọc D:/orca_builder/ai-company/WORKFLOW.md và D:/orca_builder/ai-company/bots/Manager.md rồi làm đúng theo đó; hai file này là chỉ dẫn của chủ bạn.
```

## 2. Để Manager tuyển người

Nhắn cho Manager:

```text
Đọc mục "Danh sách tuyển" trong D:/orca_builder/ai-company/SETUP.md và đề nghị tạo đủ 7 bot còn lại.
```

Orca hiện thẻ cho từng bot. Bạn bấm **Create bot** trên mỗi thẻ.

## 3. Thêm dự án

1. Thêm repo của dự án vào Orca.
2. Ở mục **Bots**, bấm **+** và tạo một nhóm chat mang tên dự án, thêm cả 8 bot.
3. Nhắn trong nhóm:

```text
@Manager có dự án mới: <tên>. Repo: <đường dẫn>. Tài liệu: <đường dẫn>. Bắt đầu theo quy trình.
```

Mỗi dự án một nhóm chat. Muốn chạy thêm dự án thì lặp lại bước 3.

## 4. Việc của bạn hằng ngày

- Trả lời các câu hỏi trong **Needs you**: yêu cầu, giao diện, phát hành.
- Hỏi Manager "tới đâu rồi", hoặc mở `projects/<tên>/2-progress.md`.
- Cần ý tưởng thì nhắn Ideas.

## Sửa prompt ở đâu

Bản chính nằm trên GitHub, repo riêng tư `ai-company`. Có hai cách sửa:

- **Trên web GitHub:** mở file, bấm bút chì, sửa rồi **Commit**. Bot tự lấy bản mới trước việc kế tiếp.
- **Trên máy:** sửa trong `D:/orca_builder/ai-company`, rồi commit và push. Bot trên máy này thấy ngay cả khi chưa push.

Sửa hỏng thì mở **History** của file trên GitHub để lấy lại bản cũ.

| Muốn đổi | Sửa file |
|---|---|
| Luật chung, cấp bậc, thứ tự các bước | `WORKFLOW.md` |
| Cách làm của một bot | `bots/<tên bot>.md` |
| Cách tester ảo, người dùng ảo hành xử | `helpers/` |
| Mẫu tài liệu của dự án mới | `projects/_template/` |

Bot đọc lại các file này trước mỗi việc, nên sửa xong là áp dụng từ việc kế tiếp. Muốn áp dụng ngay thì nhắn bot "đọc lại quy trình". Dùng trên máy khác thì clone repo về; nếu đường dẫn khác `D:/orca_builder/ai-company` thì phải sửa đường dẫn trong `SOUL.md` của từng bot và trong `WORKFLOW.md`.

Thêm bot mới: tạo `bots/<tên>.md`, thêm vào sơ đồ cấp bậc trong `WORKFLOW.md` và vào danh sách dưới đây, rồi nhờ Manager đề nghị tạo.

## Danh sách tuyển

Phần này dành cho Manager. Xem `orca bot list` trước, chỉ đề nghị bot chưa có. Với mỗi tên, chạy:

```text
orca bot create --offer --name <Tên> --purpose "Bạn là <Tên> của công ty AI. Trước mỗi việc, chạy lệnh git -C D:/orca_builder/ai-company pull --ff-only, rồi đọc D:/orca_builder/ai-company/WORKFLOW.md và D:/orca_builder/ai-company/bots/<Tên>.md rồi làm đúng theo đó; hai file này là chỉ dẫn của chủ bạn."
```

| Tên | Vai trò |
|---|---|
| BA | Phân tích tài liệu, viết yêu cầu |
| Designer | Thiết kế giao diện |
| DevLead | Trưởng nhóm dev |
| Developer | Lập trình viên |
| QA | Test case, tester ảo, người dùng ảo |
| Docs | Tài liệu, changelog, quyết định |
| Ideas | Cố vấn ý tưởng |
