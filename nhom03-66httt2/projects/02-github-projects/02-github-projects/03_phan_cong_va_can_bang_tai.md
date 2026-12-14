````markdown
# PHÂN CÔNG CÔNG VIỆC, CÂN BẰNG TẢI & MÔ PHỎNG CHANGE REQUEST (`[CR-01]`)

## 1. Phân công theo thành viên (21 gói In-Scope)
- **Ngô Vân Anh (`PM`):** `REQ-01` (`#22`), `REQ-21` (`#42`) — phụ trách định hướng dữ liệu chuẩn, điều phối tiến độ và báo cáo/slide nghiệm thu.
- **Nguyễn Minh Thuận (`BA`):** `REQ-05` (`#24`), `REQ-17` (`#38`), `REQ-19` (`#40`) — phụ trách EDA dữ liệu, trực quan hóa xác suất/audio player và lịch sử + biểu đồ phổ/waveform.
- **Nguyễn Cao Phước (`Dev`):** `REQ-03` (`#25`), `REQ-04` (`#26`), `REQ-06` (`#27`), `REQ-07` (`#28`), `REQ-09` (`#29`), `REQ-08` (`#30`), `REQ-10` (`#31`), `REQ-15` (`#36`), `REQ-16` (`#37`), `REQ-18` (`#39`), `REQ-20` (`#41`) — phụ trách tiền xử lý âm thanh, trích xuất đặc trưng, mô hình học sâu, API/Web demo và đóng gói mã nguồn.
- **Đỗ Gia Khang (`QA`):** `REQ-02` (`#23`), `REQ-11` (`#32`), `REQ-12` (`#33`), `REQ-13` (`#34`), `REQ-14` (`#35`) — phụ trách chia tập dữ liệu, đánh giá định lượng, so sánh mô hình, phân tích lỗi và kiểm thử thực tế.

## 2. Đánh giá & cân bằng tải công việc
- Các gói `Must have` được ưu tiên lịch chạy từ `2026-12-14` đến `2026-12-31`, các gói `Should have` và `Could have` bố trí xen kẽ hoặc cuối giai đoạn từng mốc để tránh dồn nghẽn một ngày.
- Phần việc mô hình/API/demo của `Dev` có số lượng đầu việc nhiều nhất nên các thành viên khác hỗ trợ sớm ở khâu chuẩn bị dữ liệu (`REQ-01`, `REQ-02`, `REQ-05`), kiểm thử (`REQ-11`–`REQ-14`) và giao diện trực quan (`REQ-17`, `REQ-19`) để giảm áp lực tích hợp cuối kỳ.

## 3. Mô phỏng xử lý Change Request `[CR-01]`
- **Tình huống yêu cầu thay đổi (`[CR-01]`):** Đề xuất bổ sung nhận diện cảm xúc hội thoại thời gian thực đa người nói (Streaming / Speaker Diarization — tương ứng hạng mục `REQ-22` thuộc nhóm `Won't have` / Out-of-Scope).
- **Đánh giá tác động:** Làm phát sinh thêm bài toán tách người nói, xử lý streaming độ trễ thấp và hạ tầng tính toán lớn, vượt ngoài phạm vi đoạn thoại ngắn 2–10s và thời hạn `2026-12-31`.
- **Quyết định:** **Từ chối đưa vào phiên bản hiện tại (Defer to Phase 2)**, giữ nguyên phạm vi 21 yêu cầu In-Scope để đảm bảo chất lượng mô hình và demo đúng hạn.
````[cite: 1, 11, 12, 14]
