# run-local: cho phép chạy app trên máy

**Cần biết:** chạy phần nào (backend, web, app) và `.env` đang trỏ tới cơ sở dữ liệu nào.

## Các bước

1. Manager hỏi Chủ xác nhận `.env` trỏ tới **cơ sở dữ liệu thử**. Chưa có câu trả lời thì không chạy.
2. App được tự dùng `.env` khi chạy. Bot không mở, in ra hay chép nội dung file đó. Muốn biết có những biến nào thì xem `.env.example`.
3. Chạy xong thì tắt những gì đã bật và báo kết quả.

## Giới hạn

- Lời cho phép này chỉ dùng cho việc đang làm, không áp dụng cho việc sau.
- Nhật ký chạy có mật khẩu hoặc dữ liệu người thật thì không chép vào chat hay hồ sơ.
