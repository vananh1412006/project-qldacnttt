````markdown
# BẢNG ƯỚC LƯỢNG PERT (BOTTOM-UP) & DỰ TOÁN NGUỒN LỰC

## 1. Quy ước tính toán PERT
- Công thức kỳ vọng: $E = \frac{O + 4M + P}{6}$[cite: 16]
- Công thức độ bất định: $\sigma = \frac{P - O}{6}$[cite: 16]
- Ràng buộc: $O \le M \le P$ (đơn vị: **giờ công**); hiển thị **2 chữ số thập phân**[cite: 16].
- Phạm vi: Chỉ ước lượng **21 hạng mục In-Scope (`REQ-01` → `REQ-21`)** ánh xạ 1-1 với các GitHub Issues `#22`–`#42` (không đưa `REQ-22`–`REQ-24` Out-of-Scope vào ước lượng)[cite: 16].


## 2. Bảng ước lượng nhân lực theo từng gói WBS Cấp 3 (`#22`–`#42`)

| WBS | Issue | Tên gói công việc | O | M | P | E | sigma | Người phụ trách | Basis of Estimates |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `WBS-1.1.1` (`REQ-01`) | `#22` | Chọn bộ dữ liệu chuẩn & chuẩn hóa nhãn cảm xúc | 2.00 | 3.00 | 4.00 | **3.00** | **0.33** | `vananh1412006` | Rà soát 3–4 dataset chuẩn; quy ước bảng 4–7 nhãn cảm xúc & cấu trúc thư mục |
| `WBS-1.1.2` (`REQ-02`) | `#23` | Chia tập Train / Validation / Test hợp lệ | 2.50 | 4.00 | 5.50 | **4.00** | **0.50** | `khangdo9906` | Viết script chia tách theo speaker/nhãn (tránh rò rỉ dữ liệu) & kiểm đếm số mẫu |
| `WBS-1.1.3` (`REQ-05`) | `#24` | Phân tích khám phá dữ liệu (EDA) | 3.00 | 4.50 | 6.00 | **4.50** | **0.50** | `mthuan07` | Thống kê phân bố nhãn, độ dài file audio, kiểm tra file lỗi & vẽ biểu đồ tổng quan |
| `WBS-1.2.1` (`REQ-03`) | `#25` | Pipeline tiền xử lý audio (mono, 16 kHz, cắt lặng, chuẩn độ dài) | 4.00 | 6.00 | 8.00 | **6.00** | **0.67** | `phuoc15` | Xử lý chuẩn hóa sample rate 16 kHz, mono, trim silence, pad/crop cho toàn bộ mẫu |
| `WBS-1.2.2` (`REQ-04`) | `#26` | Tăng cường dữ liệu âm thanh (Data Augmentation) | 3.00 | 4.50 | 6.00 | **4.50** | **0.50** | `phuoc15` | Áp dụng 2–3 phép biến đổi (noise, pitch/time stretch nhẹ) trên tập train & kiểm mẫu |
| `WBS-2.1.1` (`REQ-06`) | `#27` | Trích xuất đặc trưng âm học (MFCC / Log-Mel Spectrogram) | 3.50 | 5.00 | 8.00 | **5.25** | **0.75** | `phuoc15` | Trích xuất MFCC & Log-Mel Spectrogram, lưu tensor/npy & kiểm tra kích thước đầu vào |
| `WBS-2.2.1` (`REQ-07`) | `#28` | Xây dựng & huấn luyện mô hình học sâu nền tảng (CNN) | 5.00 | 7.00 | 10.50 | **7.25** | **0.92** | `phuoc15` | Thiết kế CNN baseline, train trên Colab/GPU, theo dõi loss/accuracy qua các epoch |
| `WBS-2.2.2` (`REQ-09`) | `#29` | Tinh chỉnh siêu tham số cơ bản & lưu checkpoint tốt nhất | 3.00 | 4.00 | 6.50 | **4.25** | **0.58** | `phuoc15` | Thử nghiệm learning rate/batch size/dropout cơ bản & lưu best checkpoint theo val metric |
| `WBS-2.2.3` (`REQ-08`) | `#30` | Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2) để so sánh | 5.00 | 7.50 | 11.50 | **7.75** | **1.08** | `phuoc15` | Huấn luyện kiến trúc thứ 2 (kèm trích thêm giờ học/thử nghiệm model so sánh) |
| `WBS-2.2.4` (`REQ-10`) | `#31` | Tối ưu suy luận mô hình nhẹ (ONNX / lượng tử hóa) | 2.00 | 3.50 | 5.00 | **3.50** | **0.50** | `phuoc15` | Xuất model sang ONNX / dynamic quantization & đo tốc độ suy luận so với bản gốc |
| `WBS-3.1.1` (`REQ-11`) | `#32` | Đánh giá định lượng (Accuracy, F1-score, Confusion Matrix) | 3.00 | 4.50 | 6.00 | **4.50** | **0.50** | `khangdo9906` | Tính Accuracy, Precision, Recall, Macro F1-score & xuất Confusion Matrix trên tập Test |
| `WBS-3.1.2` (`REQ-12`) | `#33` | Bảng đối chiếu hiệu năng giữa nhiều kiến trúc & đặc trưng | 2.00 | 3.00 | 4.00 | **3.00** | **0.33** | `khangdo9906` | Tổng hợp bảng & biểu đồ so sánh các mô hình/đặc trưng trên cùng bộ tiêu chí |
| `WBS-3.1.3` (`REQ-13`) | `#34` | Phân tích lỗi (Error Analysis) các cặp cảm xúc dễ nhầm | 2.50 | 4.00 | 5.50 | **4.00** | **0.50** | `khangdo9906` | Lấy các mẫu dự đoán sai tiêu biểu, phân tích nguyên nhân nhầm cảm xúc & ghi nhận xét |
| `WBS-3.1.4` (`REQ-14`) | `#35` | Kiểm thử chéo với giọng nói thu thực tế ngoài bộ dữ liệu | 3.00 | 4.50 | 7.50 | **4.75** | **0.75** | `khangdo9906` | Thu/tổng hợp khoảng 15–20 mẫu giọng nói thực tế ngoài dataset & chạy kiểm thử |
| `WBS-4.1.1` (`REQ-15`) | `#36` | Xây dựng Inference API nhận audio & trả về cảm xúc | 4.00 | 6.00 | 8.00 | **6.00** | **0.67** | `phuoc15` | Xây dựng endpoint nhận file audio, tiền xử lý + suy luận & trả về JSON nhãn/xác suất |
| `WBS-4.2.1` (`REQ-16`) | `#37` | Giao diện Web Demo tải lên file .wav/.mp3 để dự đoán | 3.50 | 5.00 | 8.00 | **5.25** | **0.75** | `phuoc15` | Trang giao diện upload `.wav`/`.mp3`, gọi API dự đoán & hiển thị kết quả cảm xúc |
| `WBS-4.2.2` (`REQ-17`) | `#38` | Hiển thị biểu đồ xác suất từng cảm xúc & trình phát lại audio | 2.50 | 3.50 | 4.50 | **3.50** | **0.33** | `mthuan07` | Vẽ bar chart xác suất các lớp cảm xúc & gắn audio player nghe lại file đầu vào |
| `WBS-4.2.3` (`REQ-18`) | `#39` | Ghi âm trực tiếp trên trình duyệt bằng micro | 3.00 | 4.50 | 7.50 | **4.75** | **0.75** | `phuoc15` | Tích hợp thu âm qua microphone trên trình duyệt & gửi dữ liệu audio lên API dự đoán |
| `WBS-4.2.4` (`REQ-19`) | `#40` | Lưu lịch sử phân tích & vẽ biểu đồ Waveform / Mel-Spectrogram | 3.00 | 4.50 | 6.00 | **4.50** | **0.50** | `mthuan07` | Lưu danh sách các lần dự đoán trong phiên & hiển thị biểu đồ Waveform / Mel-Spectrogram |
| `WBS-5.1.1` (`REQ-20`) | `#41` | Đóng gói mã nguồn sạch & README.md hướng dẫn chạy | 2.50 | 4.00 | 5.50 | **4.00** | **0.50** | `phuoc15` | Dọn cấu trúc repo, viết `requirements.txt`/`README.md` hướng dẫn cài đặt & chạy demo |
| `WBS-5.1.2` (`REQ-21`) | `#42` | Báo cáo tổng kết thực nghiệm & slide bảo vệ đề tài | 6.00 | 8.50 | 12.50 | **8.75** | **1.08** | `vananh1412006` | Biên soạn báo cáo tổng kết thực nghiệm (~15–20 trang) & slide bảo vệ kèm kịch bản |

## 3. Tổng hợp Bottom-Up theo Milestone / Nhóm công việc & Dự phòng
- Phương pháp tổng hợp độ bất định: Áp dụng **công thức hợp nhất căn bậc hai tổng bình phương** $\sigma_{\text{nhóm}} = \sqrt{\sum \sigma_i^2}$ với giả định các gói công việc có sai số độc lập tương đối; đồng thời nêu rõ gói có $\sigma$ lớn nhất trong từng mốc để cảnh báo rủi ro[cite: 16].
- **Contingency Reserve:** Chọn mức **15%** trên tổng giờ $E$ (nằm giữa khung `10%–20%`) để bù đắp rủi ro kỹ thuật, chỉnh sửa tích hợp và bug fixing phát sinh trong quá trình thực nghiệm[cite: 16].

| Milestone / Hạng mục tổng hợp | Các Issue thuộc nhóm | Tổng E (giờ) | $\sigma_{\text{gộp}} = \sqrt{\sum \sigma^2}$ | Nhận xét rủi ro |
| :--- | :--- | :---: | :---: | :--- |
| **M1 — Dữ liệu & Tiền xử lý âm thanh** | `#22`, `#23`, `#24`, `#25`, `#26` | **22.00** | **1.14** | Rủi ro lớn nhất ở `#25` ($\sigma = 0.67$) do lệch định dạng/độ dài audio đầu vào |
| **M2 — Đặc trưng & Mô hình học sâu** | `#27`, `#28`, `#29`, `#30`, `#31` | **28.00** | **1.80** | Gói `#30` ($\sigma = 1.08$) và `#28` ($\sigma = 0.92$) có độ bất định cao nhất do huấn luyện mô hình |
| **M3 — Đánh giá & Kiểm thử mô hình** | `#32`, `#33`, `#34`, `#35` | **16.25** | **1.08** | Gói `#35` ($\sigma = 0.75$) dễ biến động nếu giọng nói thực tế nhiều tạp âm môi trường |
| **M4 — Triển khai API & Giao diện Demo** | `#36`, `#37`, `#38`, `#39`, `#40` | **24.00** | **1.39** | Gói `#39` ($\sigma = 0.75$) và `#37` ($\sigma = 0.75$) cần chú ý quyền micro & tương thích trình duyệt |
| **M5 — Đóng gói, Báo cáo & Nghiệm thu** | `#41`, `#42` | **12.75** | **1.19** | Gói `#42` ($\sigma = 1.08$) cần hoàn thiện sớm để tránh dồn sát hạn chót `2026-12-31` |
| **Tổng trước dự phòng (21 gói In-Scope)** | `#22`–`#42` | **103.00** | **2.98** | Tổng $E$ thực tế `103.00` giờ so với tổng capacity `120.00` giờ của cả nhóm |
| **Contingency Reserve (15% × Tổng E)** | Dự phòng rủi ro | **15.45** | — | Dự phòng cho phát sinh fix bug tích hợp, tinh chỉnh thêm hoặc rà soát cuối kỳ |
| **Tổng kế hoạch (Tổng E + Dự phòng)** | Toàn dự án | **118.45** | — | Vẫn nằm trong ngưỡng tổng quỹ giờ khả dụng `120.00` giờ của nhóm |

## 4. Ước lượng phi nhân lực và ngân sách (quy đổi VNĐ)
| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí/đơn vị (VNĐ) | Tổng (VNĐ) | Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Compute | GPU Google Colab / Kaggle | 35 | giờ | 0 | **0** | Huấn luyện phân tán giữa Colab, Kaggle và máy tính cá nhân |
| Data | Dataset giọng nói cảm xúc công khai & mẫu kiểm thử | 5 | GB | 0 | **0** | Sử dụng các bộ dữ liệu công khai khác cùng chuẩn nhãn nếu cần |
| API | Dịch vụ API trả phí bên ngoài | 0 | request | 0 | **0** | Chạy mô hình học sâu cục bộ qua FastAPI, không phụ thuộc API trả phí |
| Tooling | Lưu trữ đám mây / hỗ trợ trình bày & quản lý | 1 | đợt | 0 | **0** | Sử dụng gói miễn phí của GitHub, Google Drive và công cụ mã nguồn mở |
| Contingency Reserve | Dự phòng chi phí phát sinh (15% ngân sách trực tiếp) | 1 | gói | 0 | **0** | Tận dụng tài nguyên miễn phí/cá nhân của nhóm để kiểm soát chi phí `0 VNĐ` |
````[cite: 16]
