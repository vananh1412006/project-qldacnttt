# BẢNG ƯỚC LƯỢNG PERT (BOTTOM-UP) & DỰ TOÁN NGUỒN LỰC

## 1. Quy ước tính toán PERT & đơn giá thị trường IT Việt Nam
- Công thức: $E = \frac{O + 4M + P}{6}$, $\sigma = \frac{P - O}{6}$ (đơn vị: giờ công, giữ 2 chữ số thập phân).
- Phạm vi: 21 gói In-Scope (`REQ-01`–`REQ-21`, Issues `#22`–`#42`), không đưa Out-of-Scope (`REQ-22`–`REQ-24`).
- **Đơn giá nhân công quy đổi (tham chiếu ITviec/TopDev — Fresher/Junior):**
  - PM (`vananh1412006`): `80.000 VNĐ/h`
  - BA (`mthuan07`): `75.000 VNĐ/h`
  - Dev (`phuoc15`): `95.000 VNĐ/h` (AI/ML & hệ thống)
  - QA (`khangdo9906`): `65.000 VNĐ/h`

## 2. Bảng ước lượng nhân lực theo gói WBS Cấp 3 (`#22`–`#42`)

| WBS | Issue | Tên gói công việc | O | M | P | E | sigma | Người phụ trách | Basis of Estimates |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `WBS-1.1.1` (`REQ-01`) | `#22` | Chọn bộ dữ liệu chuẩn & chuẩn hóa nhãn cảm xúc | 6.00 | 9.00 | 12.00 | **9.00** | **1.00** | `vananh1412006` | Đối chiếu 4 dataset, bảng nhãn 4–7 lớp & cấu trúc thư mục |
| `WBS-1.1.2` (`REQ-02`) | `#23` | Chia tập Train / Validation / Test hợp lệ | 6.00 | 9.00 | 15.00 | **9.50** | **1.50** | `khangdo9906` | Script speaker-independent split & kiểm tra phân bố lớp |
| `WBS-1.1.3` (`REQ-05`) | `#24` | Phân tích khám phá dữ liệu (EDA) | 7.00 | 10.50 | 14.00 | **10.50** | **1.17** | `mthuan07` | Thống kê độ dài, file lỗi, biểu đồ phân bố & báo cáo EDA |
| `WBS-1.2.1` (`REQ-03`) | `#25` | Pipeline tiền xử lý audio (mono, 16 kHz, cắt lặng, chuẩn độ dài) | 10.00 | 15.00 | 23.00 | **15.50** | **2.17** | `phuoc15` | Chuẩn hóa 16 kHz/mono, trim silence, pad/crop & test batch |
| `WBS-1.2.2` (`REQ-04`) | `#26` | Tăng cường dữ liệu âm thanh (Data Augmentation) | 7.00 | 10.50 | 17.00 | **11.00** | **1.67** | `phuoc15` | Noise, pitch/time stretch nhẹ & kiểm định chất lượng mẫu |
| `WBS-2.1.1` (`REQ-06`) | `#27` | Trích xuất đặc trưng âm học (MFCC / Log-Mel Spectrogram) | 8.00 | 12.00 | 19.00 | **12.50** | **1.83** | `phuoc15` | Trích xuất MFCC/Log-Mel, cache tensor & kiểm shape |
| `WBS-2.2.1` (`REQ-07`) | `#28` | Xây dựng & huấn luyện mô hình học sâu nền tảng (CNN) | 14.00 | 20.00 | 32.00 | **21.00** | **3.00** | `phuoc15` | CNN baseline, huấn luyện nhiều seed/epoch & log metric |
| `WBS-2.2.2` (`REQ-09`) | `#29` | Tinh chỉnh siêu tham số cơ bản & lưu checkpoint tốt nhất | 8.00 | 11.00 | 17.00 | **11.50** | **1.50** | `phuoc15` | Tuning LR/batch/dropout, early stopping & lưu best checkpoint |
| `WBS-2.2.3` (`REQ-08`) | `#30` | Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2) để so sánh | 16.00 | 24.00 | 38.00 | **25.00** | **3.67** | `phuoc15` | Fine-tune/train model đối chiếu (kèm giờ học bù gap) |
| `WBS-2.2.4` (`REQ-10`) | `#31` | Tối ưu suy luận mô hình nhẹ (ONNX / lượng tử hóa) | 6.00 | 9.00 | 15.00 | **9.50** | **1.50** | `phuoc15` | Export ONNX/quantization & đo latency/kích thước |
| `WBS-3.1.1` (`REQ-11`) | `#32` | Đánh giá định lượng (Accuracy, F1-score, Confusion Matrix) | 7.00 | 10.00 | 16.00 | **10.50** | **1.50** | `khangdo9906` | Accuracy, Precision, Recall, Macro F1 & Confusion Matrix |
| `WBS-3.1.2` (`REQ-12`) | `#33` | Bảng đối chiếu hiệu năng giữa nhiều kiến trúc & đặc trưng | 5.00 | 7.50 | 11.50 | **7.75** | **1.08** | `khangdo9906` | Ma trận so sánh mô hình/feature & biểu đồ tổng hợp |
| `WBS-3.1.3` (`REQ-13`) | `#34` | Phân tích lỗi (Error Analysis) các cặp cảm xúc dễ nhầm | 6.00 | 9.00 | 15.00 | **9.50** | **1.50** | `khangdo9906` | Phân tích top cặp nhầm lẫn, nghe lại mẫu lỗi & ghi nhận xét |
| `WBS-3.1.4` (`REQ-14`) | `#35` | Kiểm thử chéo với giọng nói thu thực tế ngoài bộ dữ liệu | 8.00 | 12.00 | 19.00 | **12.50** | **1.83** | `khangdo9906` | Thu 20+ mẫu thực tế, chạy đánh giá & báo cáo độ sụt giảm |
| `WBS-4.1.1` (`REQ-15`) | `#36` | Xây dựng Inference API nhận audio & trả về cảm xúc | 10.00 | 14.00 | 21.00 | **14.50** | **1.83** | `phuoc15` | FastAPI endpoint, validate audio, inference & test Postman |
| `WBS-4.2.1` (`REQ-16`) | `#37` | Giao diện Web Demo tải lên file .wav/.mp3 để dự đoán | 9.00 | 13.00 | 20.00 | **13.50** | **1.83** | `phuoc15` | UI upload file, gọi API, xử lý lỗi & hiển thị kết quả |
| `WBS-4.2.2` (`REQ-17`) | `#38` | Hiển thị biểu đồ xác suất từng cảm xúc & trình phát lại audio | 6.00 | 8.50 | 12.50 | **8.75** | **1.08** | `mthuan07` | Bar chart xác suất + audio player đồng bộ trạng thái |
| `WBS-4.2.3` (`REQ-18`) | `#39` | Ghi âm trực tiếp trên trình duyệt bằng micro | 7.00 | 10.50 | 17.00 | **11.00** | **1.67** | `phuoc15` | MediaRecorder API, xử lý quyền micro & gửi audio lên API |
| `WBS-4.2.4` (`REQ-19`) | `#40` | Lưu lịch sử phân tích & vẽ biểu đồ Waveform / Mel-Spectrogram | 7.00 | 10.50 | 15.50 | **10.75** | **1.42** | `mthuan07` | Lưu lịch sử phiên + vẽ Waveform & Log-Mel Spectrogram |
| `WBS-5.1.1` (`REQ-20`) | `#41` | Đóng gói mã nguồn sạch & README.md hướng dẫn chạy | 6.00 | 9.00 | 13.50 | **9.25** | **1.25** | `phuoc15` | Cấu trúc repo, `requirements.txt`, hướng dẫn chạy & smoke test |
| `WBS-5.1.2` (`REQ-21`) | `#42` | Báo cáo tổng kết thực nghiệm & slide bảo vệ đề tài | 16.00 | 23.00 | 33.00 | **23.50** | **2.83** | `vananh1412006` | Báo cáo thực nghiệm (~18–25 trang), slide & kịch bản demo |

## 3. Tổng hợp Bottom-Up & Dự phòng
- Công thức gộp độ bất định: $\sigma_{\text{nhóm}} = \sqrt{\sum \sigma_i^2}$ (giả định độc lập tương đối).
- **Contingency Reserve:** `15%` trên tổng `E`.

| Milestone / Hạng mục | Tổng E (giờ) | $\sigma_{\text{gộp}}$ | Nhận xét rủi ro |
| :--- | :---: | :---: | :--- |
| M1 — Dữ liệu & Tiền xử lý | **55.50** | **3.79** | Rủi ro ở `#25` ($\sigma = 2.17$) |
| M2 — Đặc trưng & Mô hình | **69.50** | **5.45** | Rủi ro cao nhất ở `#30` ($\sigma = 3.67$) & `#28` ($\sigma = 3.00$) |
| M3 — Đánh giá & Kiểm thử | **40.25** | **2.99** | Rủi ro ở `#35` ($\sigma = 1.83$) |
| M4 — API & Giao diện Demo | **59.50** | **3.86** | Rủi ro tích hợp & quyền micro ở `#36`, `#37`, `#39` |
| M5 — Đóng gói & Nghiệm thu | **32.75** | **3.10** | Rủi ro dồn lịch báo cáo/slide `#42` ($\sigma = 2.83$) |
| **Tổng trước dự phòng** | **257.50** | **8.79** | Nằm trong vùng hợp lý Loại B (`280–550h` khi tính dự phòng) |
| **Contingency Reserve (15%)** | **38.63** | — | Dự phòng fix bug tích hợp, re-train & rà soát cuối kỳ |
| **Tổng kế hoạch** | **296.13** | — | Đạt ngưỡng sát thực tế prototype AI/ML sinh viên |

## 4. Ước lượng phi nhân lực & ngân sách (VNĐ)
| Nhóm | Hạng mục | Số lượng | Đơn vị | Đơn giá (VNĐ) | Tổng (VNĐ) | Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Compute | GPU Colab/Kaggle dự phòng + VPS demo ngắn hạn | 1 | đợt | 300.000 | **300.000** | Chạy local/ngrok khi hết hạn mức |
| Data | Dataset công khai & mẫu thu âm kiểm thử | 5 | GB | 0 | **0** | Dùng bộ dữ liệu thay thế cùng giấy phép |
| API | API dự phòng / logging (nếu dùng) | 1 | gói | 150.000 | **150.000** | Suy luận cục bộ qua FastAPI |
| Tooling | Lưu trữ Drive mở rộng / công cụ trình bày | 1 | đợt | 0 | **0** | Tận dụng tài khoản học thuật/miễn phí |
| **Tổng thực chi hạ tầng/API** | — | — | — | — | **450.000** | Mức thực chi sát khung `130k–380k+` của báo cáo |
