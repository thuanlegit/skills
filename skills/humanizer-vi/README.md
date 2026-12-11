# humanizer-vi

Skill soạn thảo và biên tập văn bản tiếng Việt tự nhiên, rõ ý, đúng giọng và hợp độc giả. Skill giúp mọi agent khử lối viết dịch ngầm từ tiếng Anh (translationese), câu chữ khuôn mẫu, danh hóa nặng, đều nhịp hoặc lệch register; đồng thời bảo toàn tuyệt đối dữ kiện và có thể giữ nguyên văn bản khi đã ổn.

Ví dụ yêu cầu:

- Biên tập: `Hãy dùng humanizer-vi để biên tập email này, giữ giọng chuyên nghiệp và mọi mốc thời gian.`
- Viết mới: `Hãy dùng humanizer-vi để viết thông báo bảo trì hệ thống từ 22:00 đến 23:30 ngày 15/12, giọng điềm tĩnh, xưng "chúng tôi – quý khách".`

Cấu trúc tài liệu:

- `SKILL.md`: Quy trình lõi, 5 nguyên tắc tiếng Việt tự nhiên và luật bảo toàn (nạp mặc định).
- `references/`: Tài liệu chuyên sâu chỉ nạp theo ngữ cảnh và loại văn bản.
- `patterns/humanizer.yml`: Catalog tín hiệu máy đọc (khử mùi dịch, khuôn mẫu, danh hóa, từ nối).
- `examples/examples.jsonl`: Bộ ví dụ đối chiếu theo từng miền và quyết định biên tập.
