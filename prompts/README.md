# Kho mẫu giao việc

Nhắn trong nhóm chat của dự án:

```text
@Manager dùng mẫu <tên>: <mô tả ngắn>
```

Manager mở mẫu, tự điền phần đã biết và hỏi bạn phần còn thiếu.

| Mẫu | Dùng khi | Ví dụ |
|---|---|---|
| [read-project](read-project.md) | Lần đầu đưa dự án vào, chỉ đọc | `@Manager dùng mẫu read-project: D:/du-an, nhánh develop, lưu trên máy` |
| [new-project](new-project.md) | Dự án mới từ tài liệu | `@Manager dùng mẫu new-project: app đặt lịch, tài liệu ở D:/tai-lieu` |
| [new-feature](new-feature.md) | Thêm chức năng, chạy qua đủ các phòng | `@Manager dùng mẫu new-feature: nhắc lịch tái khám cho bệnh nhân` |
| [fix-bug](fix-bug.md) | Sửa lỗi | `@Manager dùng mẫu fix-bug: đăng nhập xong bị trắng màn hình` |
| [ideas](ideas.md) | Cần ý tưởng, chưa làm gì | `@Manager dùng mẫu ideas: giúp người mới dùng app dễ hơn` |
| [user-trial](user-trial.md) | Cho người dùng ảo dùng thử | `@Manager dùng mẫu user-trial: người 65 tuổi đặt lịch khám` |
| [run-local](run-local.md) | Cho phép chạy app trên máy | `@Manager dùng mẫu run-local` |
| [status](status.md) | Hỏi tiến độ | `@Manager dùng mẫu status` |
| [stop](stop.md) | Dừng việc đang chạy | `@Manager dùng mẫu stop` |
| [reload](reload.md) | Vừa sửa prompt, muốn áp dụng ngay | `@Manager dùng mẫu reload` |
| [roll-call](roll-call.md) | Kiểm tra cả công ty còn hoạt động đúng | `@Manager dùng mẫu roll-call` |

## Thêm hoặc sửa mẫu

- **Sửa:** mở file trên GitHub, bấm bút chì, sửa rồi Commit. Manager dùng bản mới từ việc kế tiếp.
- **Thêm:** tạo file `prompts/<tên>.md`, tên tiếng Anh, viết thường, nối bằng gạch ngang. Chép bố cục của `fix-bug.md`, rồi thêm một dòng vào bảng trên.
- Chỉ lưu câu bạn đã dùng từ hai lần trở lên.
- Không ghi mật khẩu, khóa hay dữ liệu người thật vào mẫu.
