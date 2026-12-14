````markdown
# BẢNG ÁNH XẠ 1-1: WBS / YÊU CẦU IN-SCOPE ↔ GITHUB ISSUES

Danh sách dưới đây ánh xạ **21 hạng mục In-Scope (`REQ-01` → `REQ-21`)** sang các GitHub Issues trên kho `project-qldacnttt`. Các hạng mục Out-of-Scope / `Won't have` (`REQ-22`, `REQ-23`, `REQ-24`) không tạo Issue thực thi.

| STT | Mã WBS / Req | Issue | Tên gói công việc | MoSCoW | Người phụ trách (R) | Milestone | Start Date | Target Date |
| :-: | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| 1 | `WBS-1.1.1` (`REQ-01`) | `#22` | Chọn bộ dữ liệu chuẩn & chuẩn hóa nhãn cảm xúc | Must have | Ngô Vân Anh (`vananh1412006`) | M1 | `2026-12-14` | `2026-12-14` |
| 2 | `WBS-1.1.2` (`REQ-02`) | `#23` | Chia tập Train / Validation / Test hợp lệ | Must have | Đỗ Gia Khang (`khangdo9906`) | M1 | `2026-12-14` | `2026-12-15` |
| 3 | `WBS-1.1.3` (`REQ-05`) | `#24` | Phân tích khám phá dữ liệu (EDA) | Should have | Nguyễn Minh Thuận (`mthuan07`) | M1 | `2026-12-14` | `2026-12-15` |
| 4 | `WBS-1.2.1` (`REQ-03`) | `#25` | Pipeline tiền xử lý audio (mono, 16 kHz, cắt lặng, chuẩn độ dài) | Must have | Nguyễn Cao Phước (`phuoc15`) | M1 | `2026-12-14` | `2026-12-16` |
| 5 | `WBS-1.2.2` (`REQ-04`) | `#26` | Tăng cường dữ liệu âm thanh (Data Augmentation) | Should have | Nguyễn Cao Phước (`phuoc15`) | M1 | `2026-12-15` | `2026-12-16` |
| 6 | `WBS-2.1.1` (`REQ-06`) | `#27` | Trích xuất đặc trưng âm học (MFCC / Log-Mel Spectrogram) | Must have | Nguyễn Cao Phước (`phuoc15`) | M2 | `2026-12-16` | `2026-12-17` |
| 7 | `WBS-2.2.1` (`REQ-07`) | `#28` | Xây dựng & huấn luyện mô hình học sâu nền tảng (CNN) | Must have | Nguyễn Cao Phước (`phuoc15`) | M2 | `2026-12-17` | `2026-12-20` |
| 8 | `WBS-2.2.2` (`REQ-09`) | `#29` | Tinh chỉnh siêu tham số cơ bản & lưu checkpoint tốt nhất | Must have | Nguyễn Cao Phước (`phuoc15`) | M2 | `2026-12-20` | `2026-12-21` |
| 9 | `WBS-2.2.3` (`REQ-08`) | `#30` | Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2) để so sánh | Should have | Nguyễn Cao Phước (`phuoc15`) | M2 | `2026-12-20` | `2026-12-22` |
| 10 | `WBS-2.2.4` (`REQ-10`) | `#31` | Tối ưu suy luận mô hình nhẹ (ONNX / lượng tử hóa) | Could have | Nguyễn Cao Phước (`phuoc15`) | M2 | `2026-12-27` | `2026-12-28` |
| 11 | `WBS-3.1.1` (`REQ-11`) | `#32` | Đánh giá định lượng (Accuracy, F1-score, Confusion Matrix) | Must have | Đỗ Gia Khang (`khangdo9906`) | M3 | `2026-12-21` | `2026-12-22` |
| 12 | `WBS-3.1.2` (`REQ-12`) | `#33` | Bảng đối chiếu hiệu năng giữa nhiều kiến trúc & đặc trưng | Should have | Đỗ Gia Khang (`khangdo9906`) | M3 | `2026-12-22` | `2026-12-23` |
| 13 | `WBS-3.1.3` (`REQ-13`) | `#34` | Phân tích lỗi (Error Analysis) các cặp cảm xúc dễ nhầm | Should have | Đỗ Gia Khang (`khangdo9906`) | M3 | `2026-12-22` | `2026-12-24` |
| 14 | `WBS-3.1.4` (`REQ-14`) | `#35` | Kiểm thử chéo với giọng nói thu thực tế ngoài bộ dữ liệu | Should have | Đỗ Gia Khang (`khangdo9906`) | M3 | `2026-12-24` | `2026-12-26` |
| 15 | `WBS-4.1.1` (`REQ-15`) | `#36` | Xây dựng Inference API nhận audio & trả về cảm xúc | Must have | Nguyễn Cao Phước (`phuoc15`) | M4 | `2026-12-21` | `2026-12-23` |
| 16 | `WBS-4.2.1` (`REQ-16`) | `#37` | Giao diện Web Demo tải lên file .wav/.mp3 để dự đoán | Must have | Nguyễn Cao Phước (`phuoc15`) | M4 | `2026-12-23` | `2026-12-25` |
| 17 | `WBS-4.2.2` (`REQ-17`) | `#38` | Hiển thị biểu đồ xác suất từng cảm xúc & trình phát lại audio | Should have | Nguyễn Minh Thuận (`mthuan07`) | M4 | `2026-12-25` | `2026-12-26` |
| 18 | `WBS-4.2.3` (`REQ-18`) | `#39` | Ghi âm trực tiếp trên trình duyệt bằng micro | Could have | Nguyễn Cao Phước (`phuoc15`) | M4 | `2026-12-26` | `2026-12-27` |
| 19 | `WBS-4.2.4` (`REQ-19`) | `#40` | Lưu lịch sử phân tích & vẽ biểu đồ Waveform / Mel-Spectrogram | Could have | Nguyễn Minh Thuận (`mthuan07`) | M4 | `2026-12-27` | `2026-12-28` |
| 20 | `WBS-5.1.1` (`REQ-20`) | `#41` | Đóng gói mã nguồn sạch & README.md hướng dẫn chạy | Must have | Nguyễn Cao Phước (`phuoc15`) | M5 | `2026-12-28` | `2026-12-29` |
| 21 | `WBS-5.1.2` (`REQ-21`) | `#42` | Báo cáo tổng kết thực nghiệm & slide bảo vệ đề tài | Must have | Ngô Vân Anh (`vananh1412006`) | M5 | `2026-12-29` | `2026-12-31` |
````[cite: 1, 11, 12]
