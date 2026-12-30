# new-feature: thêm chức năng, chạy qua đủ các phòng

**Cần biết:** chức năng gì, ai dùng, thế nào là xong. Thiếu hai điều sau thì BA đề xuất, không cần hỏi trước.

Các phòng tự chuyển bước cho nhau. Chỉ hỏi Chủ ở những chỗ ghi **DỪNG**. Với việc này, thứ tự dưới đây thay cho mục "Đường đi của một dự án"; luật an toàn và "Vòng của một việc" trong `WORKFLOW.md` vẫn giữ nguyên.

## Các bước

1. **Ý tưởng và phân tích.** Manager giao BA, đồng thời hỏi Ideas. Hai bên trao đổi tối đa ba lượt. BA viết yêu cầu kèm 2-3 phương án; mỗi phương án có ưu, nhược, độ khó, phần nào của sản phẩm bị ảnh hưởng, và BA nói rõ nên chọn cái nào.
2. **DỪNG (cổng ①).** Manager đưa tài liệu và các phương án cho Chủ chọn ở Needs you.
3. **DevLead đọc lại.** DevLead đọc bản đã duyệt và hỏi BA chỗ chưa rõ, tối đa ba lượt. Phải đổi điều Chủ đã duyệt thì quay lại bước 2.
4. **Giao diện**, nếu có màn hình mới hoặc đổi màn hình. Designer làm mockup. **DỪNG (cổng ②)** cho Chủ duyệt. Không đụng giao diện thì bỏ qua bước này.
5. **Chia việc.** DevLead chia việc nhỏ. QA viết test case từ yêu cầu, không nhìn code.
6. **Code.** DevLead và Developer làm qua worker, mỗi việc một worktree riêng, rồi review chéo.
7. **Test.** QA chạy test case và cho người dùng ảo dùng thử. Hỏng thì trả lại DevLead; hỏng lần thứ ba thì **DỪNG** và hỏi Chủ.
8. **DỪNG (cổng ③).** Manager báo: đã làm gì, kết quả test, phần nào chưa thử, nhánh nào chứa code.

## Giới hạn

- Chủ duyệt cổng ③ ở mẫu này là duyệt **gộp code**. Đẩy lên GitHub và deploy là hai câu hỏi riêng.
- QA không mở được app vì thiếu môi trường thử thì ghi "chưa thử" và báo Chủ cần gì. Không dùng `.env` thật hay máy chủ thật để thay thế.
