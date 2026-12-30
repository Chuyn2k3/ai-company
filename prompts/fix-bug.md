# fix-bug: sửa lỗi

**Cần biết:** lỗi xảy ra ở đâu, các bước làm lại, mong đợi gì, thực tế ra sao. Chủ chỉ mô tả ngắn thì QA thử làm lại lỗi trước rồi mới hỏi.

## Các bước

1. QA làm lại lỗi và ghi các bước chắc chắn. Không làm lại được thì báo Chủ đã thử những gì, chưa sửa đoán.
2. DevLead tìm nguyên nhân gốc, kèm file và dòng. Cách sửa làm đổi yêu cầu cũ thì hỏi Chủ trước.
3. Viết test bắt được lỗi này, thấy test hỏng, rồi mới sửa.
4. Sửa trong worktree riêng, review chéo.
5. QA chạy lại đúng các bước ở bước 1, và thử những chỗ liên quan.
6. **DỪNG.** Manager báo Chủ: nguyên nhân, đã sửa gì, kết quả test, và hỏi có gộp không.

## Giới hạn

- Chỉ sửa lỗi này. Thấy lỗi khác thì ghi lại và báo, không sửa kèm.
