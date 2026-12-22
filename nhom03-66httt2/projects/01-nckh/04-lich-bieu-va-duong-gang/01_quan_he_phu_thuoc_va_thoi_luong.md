# 01. QUAN HỆ PHỤ THUỘC PDM VÀ QUY ĐỔI THỜI LƯỢNG (EFFORT -> DURATION)


- **Nhóm thực hiện:** `nhom03-66httt2` (Nhóm 03 — Lớp `66HTTT2`)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*, Loại B — AI/ML Prototype)
- **Đầu vào tham chiếu:** Task 01 (`01-pham-vi-du-an/`), Task 02 (`02-github-projects/`, Issues `#22`–`#42`), Task 03 (`03-uoc-luong-nguon-luc/`)
- **Người phụ trách tài liệu (Task 04):** Ngô Vân Anh (`vananh1412006` — PM)

---

## 1. Quy ước lịch làm việc và công thức quy đổi Effort -> Duration

1. **Khung thời gian dự án (Schedule Window):**
   - **Ngày bắt đầu (`Ngày 0`):** `2026-12-07` (`ES = 0`).
   - **Hạn chót mục tiêu (`T_mục tiêu`):** `2027-01-10` — tổng **`35 ngày lịch`** (`5.0 tuần`, từ `2026-12-07` đến hết `2027-01-10`), khớp với kế hoạch Resource Leveling đã chốt tại Task 03 (`01_co_cau_va_nang_luc_nguon_luc.md`, mục 1).
   - **Quy ước ngày lịch:** Tính liên tục 7 ngày/tuần trên lịch sinh viên (`Ngày bắt đầu = 2026-12-07 + ES ngày`, `Ngày kết thúc = 2026-12-07 + EF - 1 ngày`).
2. **Ảnh hưởng của lịch học, lịch thi và nghỉ lễ cuối năm:**
   - Theo `01_co_cau_va_nang_luc_nguon_luc.md` (mục 3), quỹ giờ khả dụng trung bình (`Focus Factor = 0.75`) của 4 thành viên ở tuần bình thường là:
     - `vananh1412006` (PM): `15.00 giờ/tuần` (`20h rảnh × 0.75`)
     - `mthuan07` (BA): `15.00 giờ/tuần` (`20h rảnh × 0.75`)
     - `phuoc15` (Dev): `19.50 giờ/tuần` (`26h rảnh × 0.75`)
     - `khangdo9906` (QA): `16.50 giờ/tuần` (`22h rảnh × 0.75`)
   - **Tuần cao điểm ôn thi & nghỉ lễ (`2026-12-28` – `2027-01-03`, ngày lịch 21–27):** Quỹ giờ khả dụng thực tế giảm khoảng `25%–35%` đối với các gói thực thi trọng tâm trong tuần này (`#31`, `#32`, `#33`, `#34`, `#35`, `#38`, `#39`: `khangdo9906` giảm xuống `12.00 h/w`, `vananh1412006` & `mthuan07` xuống `11.00 h/w`), khiến Duration của các gói trùng tuần thi được giãn dài tương ứng thay vì giữ cứng công suất tuần thường.
3. **Công thức quy đổi chuẩn (không chia cho `8 giờ/ngày` toàn thời gian):**
   $$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum \text{Quỹ khả dụng/tuần của thành viên tham gia gói}}$$
   $$\text{Duration (ngày lịch)} = \left\lceil \text{Duration (tuần)} \times 7 \right\rceil$$
   $$\sigma_{D,i} \text{ (ngày)} = \frac{\sigma_{\text{effort},i} \times 7}{\text{Quỹ khả dụng/tuần}}$$

---

## 2. Bảng ánh xạ 100% gói WBS Cấp 3 (`#22`–`#42`), Quy đổi Duration & Quan hệ phụ thuộc PDM

> Toàn bộ **21 gói In-Scope (`REQ-01`–`REQ-21`)** từ Task 01–03 đều có mặt; tuyệt đối không đưa Out-of-Scope (`REQ-22`–`REQ-24`) vào bảng. Mạng PDM là đồ thị có hướng không chu trình (DAG), không có vòng lặp và không có nút mồ côi (trừ `1.1.1` là nút khởi đầu và `5.1.2` là nút kết thúc).

| Mã WBS (`Req`) | Issue | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | $\sigma_E$ (h) | Quỹ khả dụng/tuần (h/w) | Duration `D` (ngày) | $\sigma_D$ (ngày) | Predecessors & Loại PDM (`FS/SS/FF, Lag`) | Lý do phụ thuộc kỹ thuật |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- | :--- |
| `WBS-1.1.1` (`REQ-01`) | `#22` | Chọn bộ dữ liệu chuẩn & chuẩn hóa nhãn cảm xúc | `vananh1412006` | 10.50 | 1.50 | 15.00 | **5** | 0.70 | — *(Khởi đầu)* | Khởi đầu dự án: phải chốt danh mục dataset & bảng ánh xạ 4–7 nhãn trước khi chia tập hoặc EDA |
| `WBS-1.1.2` (`REQ-02`) | `#23` | Chia tập Train / Validation / Test hợp lệ | `khangdo9906` | 9.50 | 1.50 | 16.50 | **5** | 0.64 | `1.1.1 (SS + 2d)` | Sau khi `1.1.1` chốt danh sách dataset đầu tiên (ngày 2), `QA` bắt đầu viết script `speaker-independent` split |
| `WBS-1.1.3` (`REQ-05`) | `#24` | Phân tích khám phá dữ liệu (EDA) | `mthuan07` | 11.50 | 1.50 | 15.00 | **6** | 0.70 | `1.1.1 (SS + 2d)` | Sau 2 ngày chốt dataset & nhãn chuẩn ở `1.1.1`, `BA` song song thống kê phân bố nhãn và độ dài audio |
| `WBS-1.2.1` (`REQ-03`) | `#25` | Pipeline tiền xử lý audio (mono, 16 kHz, cắt lặng, chuẩn độ dài) | `phuoc15` | 15.17 | 2.50 | 19.50 | **6** | 0.90 | `1.1.2 (FS - 1d)` | Cần danh sách split `Train/Val/Test` (`1.1.2`) để xử lý đúng tập, cho phép gối đầu 1 ngày khi schema manifest đã xong |
| `WBS-1.2.2` (`REQ-04`) | `#26` | Tăng cường dữ liệu âm thanh (Data Augmentation) | `mthuan07` | 10.50 | 1.50 | 15.00 | **5** | 0.70 | `1.2.1 (SS + 2d)` | Sau khi pipeline chuẩn `16 kHz mono` (`1.2.1`) chạy qua giai đoạn khung (ngày 2), bắt đầu viết hàm thêm nhiễu/pitch/time stretch |
| `WBS-2.1.1` (`REQ-06`) | `#27` | Trích xuất đặc trưng âm học (MFCC / Log-Mel Spectrogram) | `phuoc15` | 12.00 | 2.00 | 19.50 | **5** | 0.72 | `1.2.1 (SS + 3d)`, `1.2.2 (FF + 0d)` | Cần module tiền xử lý ổn định để trích xuất tensor và chỉ hoàn tất cache đặc trưng khi tập dữ liệu tăng cường (`1.2.2`) kết thúc |
| `WBS-2.2.1` (`REQ-07`) | `#28` | Xây dựng & huấn luyện mô hình học sâu nền tảng (CNN) | `phuoc15` | 21.50 | 3.50 | 19.50 | **8** | 1.26 | `2.1.1 (FS - 2d)` | Có thể dựng khung kiến trúc `2D-CNN` và chạy thử 2 ngày trước khi toàn bộ cache đặc trưng `2.1.1` hoàn tất |
| `WBS-2.2.2` (`REQ-09`) | `#29` | Tinh chỉnh siêu tham số cơ bản & lưu checkpoint tốt nhất | `khangdo9906` | 12.00 | 2.00 | 16.50 | **6** | 0.85 | `2.2.1 (SS + 3d)` | Sau 3 ngày `2.2.1` chạy ổn định baseline CNN, `QA` bắt đầu chạy các kịch bản tinh chỉnh LR/dropout/class_weight trên Validation |
| `WBS-2.2.3` (`REQ-08`) | `#30` | Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2) để so sánh | `phuoc15` | 24.67 | 4.00 | 19.50 | **9** | 1.44 | `2.1.1 (FS + 0d)`, `2.2.1 (SS + 4d)` | Phải có tensor đầu vào hoàn chỉnh từ `2.1.1` và kết quả đối chiếu sơ bộ của `CNN` (`2.2.1` ngày 4) mới fine-tune model thứ 2 |
| `WBS-2.2.4` (`REQ-10`) | `#31` | Tối ưu suy luận mô hình nhẹ (ONNX / lượng tử hóa) | `khangdo9906` | 10.50 | 1.50 | 12.00 *(tuần thi)* | **7** | 0.88 | `2.2.2 (FS + 0d)`, `2.2.3 (FS - 2d)` | Chờ best checkpoint từ `2.2.2` và khung trọng số `2.2.3` ổn định (gối đầu 2 ngày cuối); trùng tuần thi nên quỹ còn `12.00 h/w` |
| `WBS-3.1.1` (`REQ-11`) | `#32` | Đánh giá định lượng (Accuracy, F1-score, Confusion Matrix) | `khangdo9906` | 11.50 | 1.50 | 12.00 *(tuần thi)* | **7** | 0.88 | `2.2.2 (FS + 0d)`, `2.2.3 (FS - 2d)` | Cần checkpoint chuẩn của cả 2 mô hình (`2.2.2`, `2.2.3`) để chạy script đánh giá đồng bộ trên tập Test; trùng tuần thi (`12.00 h/w`) |
| `WBS-3.1.2` (`REQ-12`) | `#33` | Bảng đối chiếu hiệu năng giữa nhiều kiến trúc & đặc trưng | `vananh1412006` | 8.83 | 1.50 | 11.00 *(tuần thi)* | **6** | 0.95 | `1.1.3 (FS + 0d)`, `3.1.1 (SS + 2d)` | Tổng hợp số liệu định lượng ngay khi `3.1.1` xuất bảng metric đầu tiên, kết hợp biểu đồ EDA (`1.1.3`); trùng tuần thi (`11.00 h/w`) |
| `WBS-3.1.3` (`REQ-13`) | `#34` | Phân tích lỗi (Error Analysis) các cặp cảm xúc dễ nhầm | `khangdo9906` | 10.50 | 1.50 | 12.00 *(tuần thi)* | **7** | 0.88 | `3.1.1 (SS + 2d)` | Ngay khi `3.1.1` tạo xong Confusion Matrix sơ bộ (ngày 2), `QA` bắt đầu nghe rà 30 mẫu lỗi phân loại nhầm; trùng tuần thi (`12.00 h/w`) |
| `WBS-3.1.4` (`REQ-14`) | `#35` | Kiểm thử chéo với giọng nói thu thực tế ngoài bộ dữ liệu | `khangdo9906` | 13.00 | 2.00 | 12.00 *(tuần thi)* | **8** | 1.17 | `3.1.1 (SS + 2d)`, `4.1.1 (SS + 3d)` | Cần kết quả đánh giá chuẩn (`3.1.1`) và API dự đoán (`4.1.1` chạy được từ ngày 3) để test mẫu giọng micro thật; trùng tuần thi (`12.00 h/w`) |
| `WBS-4.1.1` (`REQ-15`) | `#36` | Xây dựng Inference API nhận audio & trả về cảm xúc | `phuoc15` | 15.83 | 2.50 | 19.50 | **6** | 0.90 | `2.2.2 (SS + 3d)` | Sau 3 ngày `2.2.2` ổn định định dạng checkpoint và `features.py`, `Dev` dựng FastAPI `/predict` & test Postman |
| `WBS-4.2.1` (`REQ-16`) | `#37` | Giao diện Web Demo tải lên file `.wav`/`.mp3` để dự đoán | `mthuan07` | 13.67 | 2.00 | 15.00 | **7** | 0.93 | `4.1.1 (SS + 1d)` | Sau ngày đầu chốt JSON contract của FastAPI (`4.1.1`), `BA` phát triển giao diện upload & gọi API song song |
| `WBS-4.2.2` (`REQ-17`) | `#38` | Hiển thị biểu đồ xác suất từng cảm xúc & trình phát lại audio | `mthuan07` | 9.50 | 1.50 | 11.00 *(tuần thi)* | **7** | 0.95 | `4.2.1 (SS + 1d)` | Tích hợp Bar chart & HTML5 `<audio>` ngay trên khung trang upload (`4.2.1`) từ ngày 1; trùng tuần thi (`11.00 h/w`) |
| `WBS-4.2.3` (`REQ-18`) | `#39` | Ghi âm trực tiếp trên trình duyệt bằng micro | `mthuan07` | 11.50 | 1.50 | 11.00 *(tuần thi)* | **8** | 0.95 | `4.2.1 (FS - 2d)` | Hoàn thiện upload file cốt lõi (`4.2.1`) trước khi tích hợp `MediaRecorder API` (gối đầu 2 ngày); trùng tuần thi (`11.00 h/w`) |
| `WBS-4.2.4` (`REQ-19`) | `#40` | Lưu lịch sử phân tích & vẽ biểu đồ Waveform / Mel-Spectrogram | `mthuan07` | 11.50 | 1.50 | 15.00 | **6** | 0.70 | `4.2.2 (FS - 1d)` | Mở rộng từ trình phát audio (`4.2.2`) để lưu lịch sử phiên và vẽ phổ Waveform/Spectrogram |
| `WBS-5.1.1` (`REQ-20`) | `#41` | Đóng gói mã nguồn sạch & `README.md` hướng dẫn chạy | `vananh1412006` | 11.50 | 1.50 | 15.00 | **6** | 0.70 | `2.2.4 (FF + 1d)`, `3.1.3 (FS - 3d)`, `3.1.4 (FF + 1d)`, `4.2.3 (FF + 1d)`, `4.2.4 (FF + 1d)` | Chỉ chốt đóng gói và smoke test cài đặt sạch sau khi phần tối ưu (`2.2.4`), phân tích lỗi (`3.1.3`), test thực tế (`3.1.4`) và Web Demo (`4.2.3`–`4.2.4`) cùng hoàn tất |
| `WBS-5.1.2` (`REQ-21`) | `#42` | Báo cáo tổng kết thực nghiệm & slide bảo vệ đề tài | `vananh1412006` | 25.83 | 3.50 | 15.00 | **13** | 1.63 | `3.1.1 (SS + 0d)`, `3.1.2 (FF + 2d)`, `5.1.1 (FF + 1d)` | Viết khung báo cáo song song ngay khi bắt đầu đánh giá (`3.1.1`) và hoàn tất nghiệm thu slide/báo cáo 1 ngày sau khi `5.1.1` đóng gói mã nguồn |
