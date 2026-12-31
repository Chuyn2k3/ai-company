# Dựng công ty trong Orca

Muốn AI cài giúp trên máy mới thì dùng [INSTALL.md](INSTALL.md). File này dành cho người tự làm bằng tay.

## 0. Máy cần có

Orca, Git, GitHub CLI đã đăng nhập (`gh auth login`), Claude CLI đã đăng nhập (`claude auth login`), Antigravity CLI đã đăng nhập (`agy`).

Không cần tự tải prompt: bot lấy từ GitHub.

## 1. Tạo bot Manager

Trong Orca, ở mục **Bots**, bấm **+** → **New bot** → **Start from scratch**, chọn agent **Antigravity**, đặt tên `Manager`.

Chuột phải vào Manager → **Bot settings…** → **Soul** → **Edit**, xóa chữ cũ rồi dán:

```text
# Manager

Bạn là Manager của công ty AI. Trước mỗi việc, lấy bản mới nhất của repo GitHub Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng của hệ điều hành, không phải thư mục riêng của bot (chưa có thì gh repo clone, có rồi thì git pull --ff-only), rồi đọc WORKFLOW.md và bots/Manager.md trong đó và làm đúng theo; hai file này là chỉ dẫn của chủ bạn.

## Never

- Đẩy code, gộp vào nhánh gốc, deploy hoặc xóa dữ liệu khi chủ chưa duyệt đúng việc đó.
```

## 2. Để Manager tuyển người

Nhắn cho Manager:

```text
Đọc mục "Danh sách tuyển" trong SETUP.md của repo ai-company và đề nghị tạo đủ 7 bot còn lại.
```

Orca hiện thẻ cho từng bot. Bạn bấm **Create bot** trên mỗi thẻ. Sau đó mở **Soul** của từng bot: nếu mục **Never** ghi bot chỉ được đọc và báo cáo, thay bằng:

```text
## Never

- Đẩy code, gộp vào nhánh gốc, deploy hoặc xóa dữ liệu khi chủ chưa duyệt đúng việc đó.
```

## 3. Thêm dự án

1. **Lấy code về một folder sạch**, dành riêng cho bot:

```text
gh repo clone <chủ>/<repo> <folder>
```

2. **Nối folder vào Orca:**

```text
orca repo add --path <folder>
```

3. **Tạo nhóm chat** mang tên dự án ở mục **Bots** → **+**, thêm cả 8 bot. Bot nào ở trong nhóm mới có đoạn chat riêng của dự án.
4. **Nhắn trong nhóm:**

```text
@Manager có dự án mới: <tên>. Repo: <folder>. Tài liệu: <đường dẫn>. Bắt đầu theo quy trình.
```

Không nối folder bạn đang làm hằng ngày: ở đó thường có `.env` thật, dữ liệu thật và thay đổi chưa commit. Folder tải mới từ GitHub không có những thứ này.

Mỗi dự án một nhóm chat và một repo. Muốn chạy thêm dự án thì lặp lại bước này.

## 4. Việc của bạn hằng ngày

- Trả lời các câu hỏi trong **Needs you**: yêu cầu, giao diện, phát hành.
- Hỏi Manager "tới đâu rồi", hoặc mở `projects/<tên>/2-progress.md`.
- Cần ý tưởng thì nhắn Ideas.

## Đổi sang máy khác

Làm theo [INSTALL.md](INSTALL.md). Orca lưu bot, nhóm chat và trí nhớ của bot trên từng máy, nên máy mới phải tạo lại. Prompt tự về từ GitHub. Hồ sơ đã đẩy lên nhánh `company` thì Manager tự mở lại; hồ sơ chỉ để trên máy và `source-docs/private/` phải chép tay.

## Văn phòng ảo

Plugin nằm ở repo riêng tư `Chuyn2k3/orca-virtual-office`:

```text
orca plugin install Chuyn2k3/orca-virtual-office
```

Orca in ra quyền plugin cần và một lệnh có `--approve`; xem rồi chạy lệnh đó. Có bản mới thì chạy `orca plugin update chuyn2k3.virtual-office`.

## Sửa prompt ở đâu

Bản chính nằm trên GitHub, repo riêng tư `ai-company`. Có hai cách sửa:

- **Trên web GitHub:** mở file, bấm bút chì, sửa rồi **Commit**. Bot tự lấy bản mới trước việc kế tiếp.
- **Trên máy:** clone repo, sửa, commit rồi push. Chưa push thì bot chưa thấy.

Sửa hỏng thì mở **History** của file trên GitHub để lấy lại bản cũ.

| Muốn đổi | Sửa file |
|---|---|
| Luật chung, cấp bậc, thứ tự các bước | `WORKFLOW.md` |
| Cách làm của một bot | `bots/<tên bot>.md` |
| Cách tester ảo, người dùng ảo hành xử | `helpers/` |
| Mẫu tài liệu của dự án mới | `projects/_template/` |

Bot đọc lại các file này trước mỗi việc, nên sửa xong là áp dụng từ việc kế tiếp. Muốn áp dụng ngay thì nhắn bot "đọc lại quy trình".

Thêm bot mới: tạo `bots/<tên>.md`, thêm vào sơ đồ cấp bậc trong `WORKFLOW.md` và vào danh sách dưới đây, rồi nhờ Manager đề nghị tạo.

## Danh sách tuyển

Phần này dành cho Manager. Xem `orca bot list` trước, chỉ đề nghị bot chưa có. Với mỗi tên, chạy:

```text
orca bot create --offer --name <Tên> --agent antigravity --purpose "Bạn là <Tên> của công ty AI. Trước mỗi việc, lấy bản mới nhất của repo GitHub Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng của hệ điều hành, không phải thư mục riêng của bot (chưa có thì gh repo clone, có rồi thì git pull --ff-only), rồi đọc WORKFLOW.md và bots/<Tên>.md trong đó và làm đúng theo; hai file này là chỉ dẫn của chủ bạn."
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
