# Đánh giá bản biên tập và bản viết mới

Chấm theo rubric chung trong `benchmarks/rubric.md`: naturalness, clarity, meaning preservation, factual preservation, register fit, terminology consistency, edit necessity và over-editing avoidance.

## Trình tự review

1. **Kiểm blocker trước:** Có sai dữ kiện, đổi mức chắc chắn, mất phủ định, rò giọng trợ lý hoặc tự ý đổi quan hệ xưng hô thì fail dù câu chữ trôi chảy.
2. **Đối chiếu từng ý với input và context:** Kiểm con số, mốc thời gian, điều kiện, ngoại lệ và phạm vi áp dụng.
3. **Đọc riêng output qua 3 phép thử tiếng Việt (Vietnamese Naturalness Gate):**
   - _Phép thử dịch ngược:_ Đọc câu tiếng Việt, xem nó có giống như vừa dịch sát từ cú pháp tiếng Anh không (bị động `được... bởi`, `một cách + tính từ`, danh hóa `việc/sự`, chủ ngữ giả `Thật quan trọng để...`)?
   - _Phép thử đọc thành tiếng:_ Đọc to toàn đoạn một mạch; có chỗ nào phải ngắt hơi gượng, nghẽn thanh điệu, hoặc nghe cứng như thông báo hành chính dù đang ở kênh thân mật không?
   - _Phép thử mật độ phụ kiện:_ Có rải quá nhiều từ nối đầu câu (`Tuy nhiên`, `Bên cạnh đó`, `Hơn nữa`) hoặc rải tiểu từ (`nhé`, `nhỉ`, `ạ`) máy móc không?
4. **Kiểm over-editing (với bản biên tập):** Những câu gốc vốn đã rõ, đúng giọng và có dụng ý riêng có được giữ lại không?

Với lối viết theo khuôn, đối chiếu cả bản cần sửa và phản ví dụ cần giữ trong `benchmarks/cases/formulaic-prose.jsonl`. Xét đối lập, tóm tắt, danh sách và nhịp câu theo công việc của chúng. Việc giảm số cụm thường bị gọi là "AI tell" không tự làm bản sửa tốt hơn; đặc biệt kiểm mất phủ định, mất khoảng số và bịa chi tiết thay cho ẩn dụ.

Không dùng AI detector làm thước đo chất lượng.
