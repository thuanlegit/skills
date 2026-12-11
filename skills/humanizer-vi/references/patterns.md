# Nhóm pattern của humanizer-vi

Catalog chuẩn nằm trong `patterns/humanizer.yml`. Các nhóm chính:

- **Translationese (dịch ngầm từ tiếng Anh):** cụm `một cách + tính từ`, bị động `được/bị + V + bởi`, chủ ngữ giả (`thật quan trọng để...`), lạm dụng `có khả năng + V`.
- **Lexical:** cụm trừu tượng dài, lặp nghĩa Hán-Việt + thuần Việt (`nguyên nhân lý do`, `tiến hành thực hiện`, `kết quả cuối cùng`), lời khẳng định rỗng, giọng quảng cáo không có căn cứ.
- **Structural:** danh hóa nặng (`việc`, `sự`, `tính`, `quá trình`), nhiều câu cùng mở đầu, nhịp đều, danh sách ba ý lặp thành khuôn, câu nhồi định ngữ dài trước động từ chính.
- **Discourse & Cohesion:** mở bài thông báo sáo, kết luận tiếng vọng, rải từ nối cứng đầu câu (`Tuy nhiên`, `Hơn nữa`, `Bên cạnh đó`, `Do đó`), dẫn nguồn mơ hồ.
- **Pragmatic & Conversational:** đại từ ép đồng thuận, đồng cảm quá mức, trộn register, rò rỉ giọng trợ lý, rải tiểu từ tình thái (`nhé!`, `nha!`, `ạ!`) máy móc.

Pattern là gợi ý review, không phải danh sách từ cấm. Chỉ sửa `VI-HUM-L01` (hoặc `nominalization_heavy`) khi cấu trúc "đóng vai trò... trong việc" che mất hành động. `VI-HUM-S04` về độ dài câu chỉ có độ tin cậy thấp. Trong văn bản hành chính hay học thuật, cấu trúc đều và danh hóa có thể hợp lệ.

Lời dẫn "trong bối cảnh ... phát triển" có thể đủ để tạo một finding khi chính câu đó không nêu thay đổi cụ thể. Không ghép "trong bối cảnh" ở một câu với "không ngừng phát triển" ở câu sau.

Khi hai pattern cùng đánh vào một câu, sửa một lần ở cấp cấu trúc rồi đánh giá lại. Không thay lần lượt từng cụm vì dễ tạo văn bản vá víu.

Các cấu trúc cần đọc nghĩa như đối lập dựng sẵn, câu tự bình, kết đoạn lặp ý và giọng trợ lý chen vào bài có hướng dẫn riêng trong [sửa lối viết theo khuôn](formulaic-prose.md). Chưa đưa chúng thành regex hoặc pattern ID mới: cùng một cấu trúc có thể rất phù hợp trong ngữ cảnh khác.
