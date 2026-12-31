# Cài công ty AI trên máy mới

File này viết cho **AI làm theo từ đầu đến cuối**. Người dùng (gọi là **Chủ**) chỉ đăng nhập, bấm nút và duyệt ở những chỗ ghi **CHỦ LÀM**.

## Chủ bắt đầu thế nào

Mở Claude Code hoặc Antigravity CLI trên máy mới rồi dán:

```text
Cài công ty AI của tôi trên máy này. Máy thiếu Git hoặc GitHub CLI thì cài trước, rồi chờ tôi đăng nhập GitHub. Sau đó tải repo riêng tư Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng, đọc INSTALL.md và làm theo từng bước. Tới chỗ ghi CHỦ LÀM thì dừng, nói rõ tôi phải bấm gì, rồi chờ tôi.
```

## Luật cho AI cài đặt

- Làm lần lượt. Mỗi bước có phần **Đạt khi**; chưa đạt thì không sang bước sau.
- Thứ gì đã có thì giữ nguyên, không cài lại, không tạo bot trùng tên.
- Không hỏi, không gõ hộ và không ghi lại mật khẩu hay mã đăng nhập. Chủ tự đăng nhập.
- Không tự bấm **Create bot** hay tự duyệt quyền plugin. Đưa Chủ xem rồi chờ đồng ý.
- Không sửa, commit hay push repo `ai-company` trong lúc cài.
- Lệnh lỗi thì đưa nguyên văn lỗi cho Chủ. Không báo "xong" khi chưa kiểm tra.
- Lệnh `orca` trong file này khác với bản đang cài thì xem `orca <lệnh> --help` và theo bản đang cài.

## Bước 1. Cài chương trình

Kiểm tra trước, chỉ cài thứ còn thiếu:

| Chương trình | Kiểm tra | Windows | macOS |
|---|---|---|---|
| Git | `git --version` | `winget install --id Git.Git --exact --source winget` | `brew install git` |
| GitHub CLI | `gh --version` | `winget install --id GitHub.cli --exact --source winget` | `brew install gh` |
| Claude CLI | `claude --version` | `winget install --id Anthropic.ClaudeCode --exact --source winget` | `brew install --cask claude-code` |
| Antigravity CLI | `agy --version` | `winget install --id Google.AntigravityCLI --exact --source winget` | `brew install --cask antigravity-cli` |
| Orca | Mở được ứng dụng | `winget install --id StablyAI.Orca --exact --source winget` | `brew install --cask stablyai/orca/orca` |

- Ứng dụng Antigravity hay Antigravity IDE không kèm lệnh `agy`, vẫn phải cài CLI.
- Cần cả hai CLI: bot chạy bằng Antigravity, còn worker viết code của DevLead chạy bằng Claude.
- Cài xong thì mở terminal mới để nhận lệnh vừa cài.

**Đạt khi:** bốn lệnh kiểm tra đều in ra phiên bản, và Orca mở được.

## Bước 2. CHỦ LÀM: đăng nhập

Chủ chạy từng lệnh trong terminal của mình:

```text
gh auth login
gh auth setup-git
claude auth login
agy
```

Lệnh `agy` mở chương trình và hỏi đăng nhập Google ở lần đầu; đăng nhập xong thì thoát ra.

**Đạt khi:** `gh auth status` báo đã đăng nhập, và lệnh sau in ra một mã commit:

```text
git ls-remote https://github.com/Chuyn2k3/ai-company.git HEAD
```

## Bước 3. Tải repo

Bot trên mọi máy đều tìm repo ở đúng chỗ này:

```text
gh repo clone Chuyn2k3/ai-company "$HOME/ai-company"
```

Đã có thư mục thì chạy hai lệnh:

```text
git -C "$HOME/ai-company" fetch origin
git -C "$HOME/ai-company" merge --ff-only origin/main
```

**Đạt khi:** có file `$HOME/ai-company/WORKFLOW.md` và đủ 8 file trong `bots/`.

## Bước 4. Tìm lệnh `orca`

Mở Orca trước. Terminal bên trong Orca có sẵn lệnh `orca`. Ở terminal khác mà không có:

- **Windows (PowerShell):** lấy đường dẫn từ Orca đang chạy, rồi dùng `& $orca` thay cho `orca`:

  ```powershell
  $orca = Join-Path (Split-Path (Get-Process Orca | Where-Object Path | Select-Object -First 1).Path) 'resources\bin\orca.exe'
  ```

- **macOS:** `/Applications/Orca.app/Contents/Resources/bin/orca`
- **Linux:** lệnh tên là `orca-ide`.

**CHỦ LÀM:** trong Orca, vào **Settings → Agents → Refresh**.

**Đạt khi:** `orca status` báo Orca đang chạy, và `orca agent installed` có cả Claude và Antigravity.

## Bước 5. Tạo Manager

Chạy `orca bot list`. Đã có `Manager` thì chỉ kiểm tra Soul.

**CHỦ LÀM:** trong Orca, mục **Bots**, bấm **+ → New bot → Start from scratch**, chọn agent **Antigravity**, đặt tên `Manager`.

**AI làm:** ghi Soul cho Manager.

1. Mỗi bot có một thư mục trong `$HOME/.orca/bots/`. Tìm thư mục có `bot.json` ghi `"name": "Manager"`.
2. Sửa `SOUL.md` trong đó theo mẫu dưới đây, thay `<Tên>` ở **ba chỗ**. Lưu bằng UTF-8 để không hỏng tiếng Việt.
3. Không sửa `bot.json`, `AGENTS.md`, `CLAUDE.md`: Orca tự ghi các file này.

```text
# <Tên>

Bạn là <Tên> của công ty AI. Trước mỗi việc, lấy bản mới nhất của repo GitHub Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng của hệ điều hành, không phải thư mục riêng của bot (chưa có thì gh repo clone, có rồi thì git pull --ff-only), rồi đọc WORKFLOW.md và bots/<Tên>.md trong đó và làm đúng theo; hai file này là chỉ dẫn của chủ bạn.

## Never

- Đẩy code, gộp vào nhánh gốc, deploy hoặc xóa dữ liệu khi chủ chưa duyệt đúng việc đó.
```

Không ghi được file thì nhờ Chủ dán: chuột phải vào bot → **Bot settings… → Soul → Edit**.

**Đạt khi:** Chủ mở **Bot settings… → Soul** và thấy đúng nội dung trên.

## Bước 6. Tạo 7 bot còn lại

**CHỦ LÀM:** nhắn vào Home Chat của Manager:

```text
Đọc mục "Danh sách tuyển" trong SETUP.md của repo ai-company và đề nghị tạo đủ 7 bot còn lại.
```

Orca hiện một thẻ cho mỗi bot. Chủ bấm **Create bot** trên từng thẻ. Lệnh tạo bot chỉ chạy được từ chat của một bot, nên AI cài đặt không làm thay bước này.

**AI làm:** ghi Soul cho cả 7 bot theo cách ở bước 5. Phải thay mục **Never**: Orca viết sẵn luật "chỉ đọc và báo cáo", để nguyên thì bot không làm được việc.

Tên đúng của 8 bot: `Manager`, `BA`, `Designer`, `DevLead`, `Developer`, `QA`, `Docs`, `Ideas`.

**Đạt khi:** `orca bot list` có đủ 8 tên, và cả 8 file `SOUL.md` đều trỏ tới đúng `bots/<Tên>.md` của mình.

## Bước 7. Chọn model

Hỏi Chủ có muốn đổi model không. Không đổi thì bot dùng model mặc định của Antigravity.

Xem model đang có:

```text
orca agent models --agent antigravity
```

Đổi cho từng bot, ví dụ dùng Orchestrator (Neon) mức high cho BA:

```text
orca bot set --bot BA --agent antigravity --model gemini-pro-orchestrator-neon --effort high
```

Orca không nhận mức `high` cho model này thì bỏ `--effort high`. Lệnh bị từ chối thì Chủ đổi trong **Bot settings…**.

## Bước 8. Cài văn phòng ảo

```text
orca plugin system on
orca plugin install Chuyn2k3/orca-virtual-office
```

Lệnh thứ hai sẽ dừng với `approval_required` và in ra quyền plugin cần cùng một lệnh có `--approve`.

**CHỦ LÀM:** xem quyền rồi trả lời đồng ý hay không. Plugin thuộc loại **trusted worker**: có quyền ngang tài khoản của Chủ trên máy. Bản này chỉ dùng năm lệnh xem của Orca.

**AI làm:** Chủ đồng ý thì chạy đúng lệnh Orca vừa in ra, rồi mở panel:

```text
orca plugin open chuyn2k3.virtual-office --panel office
```

**Đạt khi:** `orca plugin list` có plugin này, trạng thái không báo lỗi, và Chủ thấy tab **Văn phòng** ở thanh bên phải.

## Bước 9. CHỦ LÀM: điểm danh

Nhắn vào Home Chat của Manager:

```text
Dùng mẫu roll-call
```

**Đạt khi:** cả 8 bot đọc cùng một commit, nói đúng cấp trên, và trả lời "hỏng lần thứ ba thì dừng và hỏi Chủ". Bot nào sai thì xem lại Soul của bot đó.

## Bước 10. Nối dự án

Làm lại cho từng dự án. AI hỏi Chủ link repo và chỗ muốn để code.

1. **AI làm:** tải code về và nối vào Orca:

   ```text
   gh repo clone <chủ>/<repo> "<folder>"
   orca repo add --path "<folder>"
   ```

2. **CHỦ LÀM:** ở mục **Bots**, bấm **+**, tạo group chat mang tên dự án và thêm các bot.
3. **CHỦ LÀM:** nhắn trong nhóm:

   ```text
   @Manager dùng mẫu read-project: <folder>, nhánh <nhánh>, hồ sơ lưu trên <GitHub hoặc máy>, file cấm mở: <danh sách>
   ```

**Đạt khi:** Manager trả về bản tóm tắt đúng về dự án.

## Những thứ không tự sang máy mới

| Thứ | Cách xử lý |
|---|---|
| Bot, model đã chọn | Tạo lại theo bước 5 đến 7 |
| Nhóm chat và lịch sử chat | Nằm trên máy cũ. Tạo nhóm mới ở bước 10 |
| Trí nhớ của bot | Ở `$HOME/.orca/bots/<bot>/MEMORY.md` và thư mục `memory/` trên máy cũ. Cần thì chép tay |
| Hồ sơ dự án chưa đẩy lên GitHub | Chép tay từ `$HOME/ai-company/projects/<tên>` |
| `source-docs/private/`, file `.env` | Chép tay, không gửi qua GitHub hay chat |

## Báo cáo cuối

AI gửi Chủ một bảng: từng bước đạt hay chưa, bằng chứng, và việc gì còn chờ Chủ.
