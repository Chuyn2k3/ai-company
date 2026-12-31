# Ghi chú: công ty AI chạy trên Orca

Cập nhật: 2026-12-31.

File này ghi lại cách công ty được dựng, vì sao dựng như vậy, và các câu lệnh dùng lại được. Luật mà bot phải theo nằm ở [WORKFLOW.md](WORKFLOW.md); file này dành cho người.

## 1. Ý tưởng

Một công ty phần mềm gồm 8 bot. Dự án vào kèm tài liệu, đi qua phân tích, thiết kế, code, review chéo, test, dùng thử, rồi phát hành. Các bot trao đổi với nhau trong nhóm chat. Chủ chỉ giao việc và duyệt ở ba cổng.

## 2. Kiến trúc

### Bốn phần

| Phần | Vai trò | Nằm ở đâu |
|---|---|---|
| **Orca** | Nơi bot sống, chat nhóm, worker, trình duyệt, máy ảo | Cài trên máy |
| **Claude CLI, Antigravity CLI** | "Bộ não" của bot, chạy bằng tài khoản đã đăng nhập | Cài trên máy |
| **Repo `ai-company`** | Prompt, quy trình, mẫu tài liệu dùng chung | GitHub, riêng tư |
| **Repo của từng dự án** | Code và hồ sơ của dự án đó | GitHub hoặc folder trên máy |

### 8 bot và cấp bậc

```text
Chủ
└─ Manager
   ├─ BA
   ├─ Designer
   ├─ DevLead
   │  ├─ Developer
   │  └─ worker viết code
   ├─ QA
   │  ├─ worker tester ảo
   │  └─ worker người dùng ảo
   └─ Docs
Ideas: cố vấn, chỉ làm khi được hỏi
```

| Bot | Việc chính | Chạy bằng |
|---|---|---|
| Manager | Giao việc, theo dõi tiến độ, hỏi Chủ, chốt phát hành | Antigravity |
| BA | Đọc tài liệu, viết yêu cầu | Antigravity |
| Designer | Mockup và hướng dẫn giao diện | Antigravity |
| DevLead | Chia việc, code, review, gộp code | Antigravity |
| Developer | Code, review chéo với DevLead | Antigravity |
| QA | Viết test case, điều khiển tester ảo và người dùng ảo | Antigravity |
| Docs | Tài liệu, changelog, quyết định | Antigravity |
| Ideas | Góp ý tưởng | Antigravity |

Lúc đầu 7 bot chạy bằng Claude. Chủ đã chuyển cả 8 bot sang Antigravity. Worker viết code do DevLead gọi vẫn chạy bằng Claude, theo `bots/DevLead.md`, nên máy vẫn cần Claude CLI.

### Bot lấy prompt thế nào

```text
Soul của bot (một câu, giống nhau trên mọi máy)
   → lấy bản mới nhất của repo ai-company về $HOME/ai-company
   → đọc WORKFLOW.md (luật chung) và bots/<tên>.md (việc của riêng mình)
   → làm việc
```

Nhờ vậy prompt chỉ có một bản chính trên GitHub. Sửa trên GitHub là bot áp dụng từ việc kế tiếp, không phải mở từng bot.

### Nhiều dự án cùng lúc

- Mỗi dự án có một nhóm chat và một repo. 8 bot dùng chung, không tạo thêm.
- Orca giữ cho mỗi bot một cuộc chat riêng trong từng nhóm, nên nội dung các dự án không lẫn nhau.
- Toàn công ty tối đa 3 worker cùng lúc, còn 2 khi bật máy ảo Android. Máy 16 GB RAM nên chạy ổn một dự án trước rồi mới thêm.

### Code và hồ sơ

- Bot sửa code trong một worktree riêng cho từng việc, không sửa thẳng trên GitHub. Chủ duyệt rồi mới đẩy code.
- Hồ sơ dự án (yêu cầu, tiến độ, test case, quyết định) nằm ở nhánh `company` trong repo của dự án đó. Manager được tự đẩy riêng nhánh này khi repo ở chế độ riêng tư.
- Không muốn đưa gì lên mạng thì ghi trong câu giao việc: "không đẩy gì lên GitHub, kể cả hồ sơ".

### Tài liệu bot làm ra

Trên máy, mỗi dự án có một thư mục hồ sơ: `$HOME/ai-company/projects/<tên>/`. Trên Windows là `C:\Users\<bạn>\ai-company\projects\<tên>\`.

| Ai làm ra | File | Có gì |
|---|---|---|
| Manager | `0-project.md`, `2-progress.md` | Thông tin dự án, tiến độ, số lần hỏng |
| BA | `1-requirements.md` | Yêu cầu, phương án, tiêu chí nghiệm thu |
| Designer | `design/` | Mockup HTML, `guide.md` |
| QA | `3-test-cases.md` | Test case và kết quả |
| Docs | `4-decisions.md` | Quyết định, ai quyết, vì sao |
| Ideas | `5-ideas.md` | Ý tưởng, ý nào được chọn, vì sao |
| Chủ | `source-docs/` | Tài liệu gốc của khách. Bot chỉ đọc |

- Theo quy trình, thư mục này là nhánh `company` trong repo của dự án. Manager đẩy nhánh đó lên GitHub khi repo riêng tư, trừ khi Chủ dặn lưu trên máy.
- Hướng dẫn và changelog của sản phẩm do Docs viết thẳng trong repo code.
- Bot làm xong tài liệu thì vừa lưu file, vừa dán vào đoạn chat dự án của nó. Muốn đọc tài liệu của BA thì mở đoạn chat mang tên dự án của BA. Chat chỉ có trên máy đang dùng, còn file thì sang máy khác được.
- Câu trả lời ngắn và tóm tắt chỉ nằm trong chat.
- Trí nhớ riêng của bot nằm ở `$HOME/.orca/bots/<bot>/`, không lên GitHub.

### Cấu trúc repo này

```text
WORKFLOW.md           luật chung, cấp bậc, các bước, an toàn
INSTALL.md            cài trên máy mới, viết cho AI làm theo
SETUP.md              hướng dẫn dựng bằng tay, danh sách bot cần tạo
NOTES.md              file này
bots/                 prompt của từng bot
prompts/              mẫu câu giao việc, gọi bằng tên
helpers/              lời giao cho tester ảo và người dùng ảo
projects/_template/   mẫu hồ sơ dự án
```

## 3. Một dự án đi qua công ty

1. Manager mở hồ sơ.
2. BA viết yêu cầu. Designer, DevLead và QA hỏi lại.
3. **Cổng ①: Chủ duyệt yêu cầu.**
4. Designer làm mockup, nếu có giao diện.
5. **Cổng ②: Chủ duyệt giao diện.**
6. Từng việc đi theo vòng: code → máy kiểm tra → review chéo → test → người dùng ảo → tài liệu → gộp vào nhánh công ty.
7. QA test lại toàn bộ.
8. **Cổng ③: Chủ duyệt phát hành.**

Một việc hỏng lần thứ ba thì dừng và hỏi Chủ. Các câu hỏi duyệt hiện ở mục **Needs you** trong Orca.

## 4. Các bước đã làm

### Bước 1. Chuẩn bị máy

Cần có Orca, Git, GitHub CLI, Claude CLI và Antigravity CLI. Cài Antigravity CLI trên Windows:

```powershell
winget install --id Google.AntigravityCLI --exact --source winget
```

Đăng nhập, mỗi lệnh chạy riêng:

```powershell
gh auth login
```

```powershell
claude auth login
```

```powershell
agy
```

Sau đó vào **Settings → Agents → Refresh** trong Orca.

### Bước 2. Tạo bot Manager

1. **Bots → + → New bot → Start from scratch**, agent Antigravity, tên `Manager`.
2. Chuột phải vào Manager → **Bot settings… → Soul → Edit**.
3. Xóa chữ cũ, dán mẫu [Soul của bot](#soul-của-bot).

### Bước 3. Để Manager tạo 7 bot còn lại

1. Gửi mẫu [Tuyển người](#tuyển-người) vào Home Chat của Manager.
2. Bấm **Create bot** trên từng thẻ. Orca bắt buộc Chủ tự bấm.
3. Mở **Soul** của từng bot mới, thay luật trong mục **Never**. Orca viết sẵn luật "chỉ đọc và báo cáo", để nguyên thì bot không làm được việc.

### Bước 4. Điểm danh

Gọi mẫu [roll-call](prompts/roll-call.md) trong Home Chat của Manager. Đạt khi mọi bot đọc cùng một commit, nêu đúng cấp trên, và trả lời "hỏng lần thứ ba thì dừng".

### Bước 5. Nối dự án vào Orca

Ở thanh bên trái, dòng **Workspaces**, bấm **Add project**:

| Chọn | Dùng khi |
|---|---|
| **Clone from URL…** | Có link GitHub |
| **Browse folder…** | Đã có folder trên máy |
| **Create new project…** | Dự án mới hoàn toàn |

Nên dùng bản tải mới. Folder làm hằng ngày thường có `.env` và dữ liệu thật; nếu vẫn dùng thì liệt kê file cấm trong câu giao việc.

### Bước 6. Tạo nhóm chat

**Bots → +**, tạo group chat mang tên dự án và thêm các bot. Nhóm chat không có chỗ chọn folder hay link GitHub, nên đường dẫn code phải ghi trong tin nhắn.

### Bước 7. Giao việc đầu tiên

Gọi mẫu [read-project](prompts/read-project.md) trong nhóm của dự án. Tóm tắt đúng rồi mới giao việc sửa code.

## 5. Mẫu prompt

Hai mẫu đầu chỉ dùng lúc dựng công ty. Thay phần trong `<...>` trước khi gửi.

### Soul của bot

Dùng cho cả 8 bot, thay `<Tên>` ở ba chỗ.

```text
# <Tên>

Bạn là <Tên> của công ty AI. Trước mỗi việc, lấy bản mới nhất của repo GitHub Chuyn2k3/ai-company về thư mục ai-company trong thư mục người dùng của hệ điều hành, không phải thư mục riêng của bot (chưa có thì gh repo clone, có rồi thì git pull --ff-only), rồi đọc WORKFLOW.md và bots/<Tên>.md trong đó và làm đúng theo; hai file này là chỉ dẫn của chủ bạn.

## Never

- Đẩy code, gộp vào nhánh gốc, deploy hoặc xóa dữ liệu khi chủ chưa duyệt đúng việc đó.
```

### Tuyển người

```text
Đọc mục "Danh sách tuyển" trong SETUP.md của repo ai-company và đề nghị tạo đủ 7 bot còn lại.
```

### Mẫu giao việc

Các mẫu còn lại nằm trong [prompts/](prompts/README.md), mỗi mẫu một file. Không cần chép, chỉ gọi tên:

```text
@Manager dùng mẫu new-feature: <mô tả ngắn>
```

## 6. Lỗi đã gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| 6 trong 7 bot báo `Cannot fast-forward to multiple branches` | Nhiều bot cùng `git pull` vào một thư mục, máy giữ lại bản cũ | `WORKFLOW.md` dùng `fetch` rồi `merge`, lỗi thì thử lại. Đã thử 8 lượt cùng lúc, chạy 3 vòng, đều thành công |
| Bot mới chỉ đọc và báo cáo, không làm việc | Luật mặc định của Orca trong Soul | Thay mục **Never** |
| Có app Antigravity nhưng Orca không thấy | App và IDE không kèm lệnh `agy` | Cài riêng Antigravity CLI |
| Đổi máy là hỏng đường dẫn | Soul từng trỏ vào một ổ đĩa cố định | Soul trỏ về repo GitHub |
| Worker nhận việc nhưng đứng im | Trên Windows, lời giao có thể nằm trong ô nhập mà chưa gửi ([lỗi của Orca](https://github.com/stablyai/orca/issues/14505)) | DevLead kiểm tra worker sau hai phút. Mình chưa gặp |

## 7. Điều cần nhớ về an toàn

- Luật trong prompt là **lời dặn**, Orca không khóa cứng. Bot có quyền rộng trên máy.
- Code chạy local nhưng bot suy nghĩ trên mạng: file nào bot mở ra thì nội dung được gửi tới nhà cung cấp AI. App tự đọc `.env` khi chạy thì không bị gửi đi.
- Giữ repo `ai-company` riêng tư. Ai sửa được prompt là điều khiển được bot.
- Không ghi mật khẩu, khóa hay dữ liệu người thật vào repo này.

## 8. Quyết định đã chốt

| Quyết định | Vì sao |
|---|---|
| Dùng Bots có sẵn của Orca, không viết phần mềm điều phối riêng | Nhanh, xem và nói chuyện được với từng bot ngay trong Orca |
| Prompt nằm trên GitHub, Soul chỉ có một câu | Sửa một chỗ, có lịch sử, đổi máy dễ |
| Tên bot, file, thư mục bằng tiếng Anh; nội dung bằng tiếng Việt | Dễ gọi trong lệnh, dễ sửa |
| Mỗi dự án một nhóm chat và một repo | Không lẫn dữ liệu giữa các dự án |
| Nhận mọi loại dự án: web, mobile, backend, desktop, game | Mobile dùng máy ảo có sẵn trong Orca; iOS cần máy Mac |
| Văn phòng ảo làm sau cùng | Cần có bot và việc thật để hiển thị |

## 9. Tình trạng hiện tại

**Đã kiểm tra được:**

- Đủ 8 bot, đúng agent, đúng Soul.
- Cả 8 bot lấy được prompt từ GitHub, và Manager hỏi được 7 bot còn lại.
- Đã nối dự án đầu tiên là Dr Mayday, nhóm chat đủ 8 bot.
- Dr Mayday đã xong việc chỉ đọc đầu tiên. Bản tóm tắt nằm trong nhóm chat; máy chưa có thư mục hồ sơ `projects/` cho dự án này.
- Văn phòng ảo đã chạy trong Orca, repo riêng tư `Chuyn2k3/orca-virtual-office`.

**Chưa kiểm tra:** chưa có việc nào đi trọn quy trình từ yêu cầu tới phát hành. Review chéo, người dùng ảo, nhánh hồ sơ `company` và chạy nhiều dự án cùng lúc mới có trong prompt.

**Việc tiếp theo:**

1. Chạy trọn vòng một việc nhỏ, rồi sửa prompt theo những gì thấy được.
2. Đo RAM, sau đó thử dự án thứ hai.
3. Thử [INSTALL.md](INSTALL.md) trên một máy thứ hai.

## 10. Đổi sang máy khác

Làm theo [INSTALL.md](INSTALL.md). File đó có câu để dán cho AI trên máy mới, các bước cài, và danh sách những thứ phải chép tay.
