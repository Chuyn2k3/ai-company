# Ghi chú: công ty AI chạy trên Orca

Cập nhật: 2026-12-30.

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
| Manager | Giao việc, theo dõi tiến độ, hỏi Chủ, chốt phát hành | Claude |
| BA | Đọc tài liệu, viết yêu cầu | Claude |
| Designer | Mockup và hướng dẫn giao diện | Claude |
| DevLead | Chia việc, code, review, gộp code | Claude |
| Developer | Code, review chéo với DevLead | Antigravity |
| QA | Viết test case, điều khiển tester ảo và người dùng ảo | Claude |
| Docs | Tài liệu, changelog, quyết định | Claude |
| Ideas | Góp ý tưởng | Claude |

DevLead và Developer dùng hai AI khác nhau để dễ bắt lỗi của nhau khi review.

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

### Cấu trúc repo này

```text
WORKFLOW.md           luật chung, cấp bậc, các bước, an toàn
SETUP.md              hướng dẫn dựng, danh sách bot cần tạo
NOTES.md              file này
bots/                 prompt của từng bot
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

1. **Bots → + → New bot → Start from scratch**, agent Claude, tên `Manager`.
2. Chuột phải vào Manager → **Bot settings… → Soul → Edit**.
3. Xóa chữ cũ, dán mẫu [Soul của bot](#soul-của-bot).

### Bước 3. Để Manager tạo 7 bot còn lại

1. Gửi mẫu [Tuyển người](#tuyển-người) vào Home Chat của Manager.
2. Bấm **Create bot** trên từng thẻ. Orca bắt buộc Chủ tự bấm.
3. Mở **Soul** của từng bot mới, thay luật trong mục **Never**. Orca viết sẵn luật "chỉ đọc và báo cáo", để nguyên thì bot không làm được việc.

### Bước 4. Điểm danh

Gửi mẫu [Điểm danh](#điểm-danh) cho Manager. Đạt khi mọi bot đọc cùng một commit, nêu đúng cấp trên, và trả lời "hỏng lần thứ ba thì dừng".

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

Gửi mẫu [Làm quen dự án, chỉ đọc](#làm-quen-dự-án-chỉ-đọc). Tóm tắt đúng rồi mới giao việc sửa code.

## 5. Mẫu prompt

Thay phần trong `<...>` trước khi gửi.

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

### Điểm danh

```text
Điểm danh cả công ty, chỉ đọc, không sửa gì. Hỏi 7 bot còn lại, mỗi bot trả lời: mã commit đang đọc của repo ai-company, cấp trên trực tiếp là ai, hỏng lần thứ mấy thì dừng và hỏi Chủ, có bước nào bị lỗi không. Gom lại thành một bảng cho tôi.
```

### Làm quen dự án, chỉ đọc

```text
@Manager đây là dự án <tên>. Code: <folder>, nhánh <nhánh>.

Lần này chỉ đọc, không sửa file nào, không đẩy gì lên GitHub, kể cả hồ sơ.

Cấm mở, tìm kiếm trong, hoặc chép nội dung: mọi file .env (trừ .env.example), <file dữ liệu thật>, <thư mục log>. Không kết nối máy chủ thật. Nhắc lại các điều cấm này mỗi khi giao việc cho bot khác hoặc worker.

Việc cần làm: đọc <README, CLAUDE.md, tài liệu tiến độ>, rồi cùng BA và DevLead tóm tắt cho tôi: dự án đang ở đâu, việc gì đang chờ, 3 việc nên làm trước.
```

### Dự án mới từ tài liệu

```text
@Manager có dự án mới: <tên>. Repo: <folder>. Tài liệu: <đường dẫn>. Mục tiêu: <một câu>. Bắt đầu theo quy trình, dừng ở cổng ① chờ tôi duyệt.
```

### Thêm tính năng

```text
@Manager thêm tính năng cho <tên dự án>: <mô tả>. Người dùng: <ai>. Xong nghĩa là: <điều nhìn thấy được>. Không được đụng tới: <phần nào>. Đi đủ quy trình.
```

### Sửa lỗi

```text
@Manager sửa lỗi ở <tên dự án>. Cách làm lại lỗi: <các bước>. Mong đợi: <...>. Thực tế: <...>. QA làm lại được lỗi trước, DevLead tìm nguyên nhân rồi mới sửa, và thêm test cho lỗi này.
```

### Cho người dùng ảo dùng thử

```text
@Manager cho người dùng ảo dùng thử <web hoặc app> của <tên dự án>. Nhân vật: <tuổi, hoàn cảnh, không biết gì>. Mục tiêu: <họ muốn làm được gì>. Chọn một chỗ khó dùng nhất và đề xuất cách sửa, chưa sửa vội.
```

### Cho chạy app trên máy

```text
Được chạy app bằng file .env dùng cho máy local, nhưng không mở, in ra hay chép nội dung của nó. Trước khi chạy, hỏi tôi xác nhận .env đang trỏ tới cơ sở dữ liệu thử.
```

### Hỏi tiến độ

```text
Tới đâu rồi? Liệt kê từng dự án: xong gì, đang làm gì, vướng gì, cần tôi quyết gì.
```

### Xin ý tưởng

Gửi trong Home Chat của Ideas.

```text
Tôi muốn <mục tiêu> cho <ai>. Đưa 3 ý tưởng khác hẳn nhau, nói rủi ro lớn nhất và cách thử rẻ nhất của từng ý, rồi chọn một.
```

### Áp dụng prompt vừa sửa

```text
Tôi vừa sửa prompt trên GitHub. Lấy bản mới nhất, đọc lại WORKFLOW.md và file của bạn, rồi nói ngắn gọn điều gì đã đổi.
```

### Dừng việc

```text
@Manager dừng mọi việc của dự án <tên>. Dừng các worker đang chạy, không xóa gì, báo tôi từng việc đang dở ở đâu.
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

**Chưa kiểm tra:** chưa có việc nào đi trọn quy trình từ yêu cầu tới phát hành. Review chéo, người dùng ảo, nhánh hồ sơ `company` và chạy nhiều dự án cùng lúc mới có trong prompt.

**Việc tiếp theo:**

1. Cho Dr Mayday chạy việc chỉ đọc đầu tiên.
2. Chạy trọn vòng một việc nhỏ, rồi sửa prompt theo những gì thấy được.
3. Đo RAM, sau đó thử dự án thứ hai.
4. Làm plugin văn phòng ảo: mỗi dự án một phòng, mỗi bot một bàn, chỉ xem chứ không điều khiển bot.

## 10. Đổi sang máy khác

1. Làm lại bước 1 ở trên.
2. Tạo lại 8 bot theo bước 2 và 3, vì Orca lưu bot theo từng máy. Prompt tự về từ GitHub.
3. Nối lại dự án và tạo lại nhóm chat.
4. Hồ sơ đã đẩy lên nhánh `company` thì Manager tự mở lại. Hồ sơ để trên máy và `source-docs/private/` phải chép tay.
