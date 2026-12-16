## 1. Thông tin chung
- **Nhóm:** `nhom03-66httt2` (Nhóm 03 — Lớp `66HTTT2`).
- **Đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*)
- **Giai đoạn lập kế hoạch & thực thi bám sát lịch:** `2026-12-14` đến `2026-12-31` (tương đương **2.5 tuần** làm việc tập trung, quy đổi theo tuần làm việc chuẩn cho tính toán quỹ giờ)[cite: 16]
- **Quy tắc làm tròn ước lượng PERT:** Giữ **2 chữ số thập phân** trong bảng tính (`E` và `sigma`); khi đưa `Estimate` lên GitHub Issue/Project có thể làm tròn lên **bội số 0.5 giờ** (hoặc số nguyên gần nhất) và ghi rõ trong tài liệu[cite: 16].

## 2. Cơ cấu phân rã nguồn lực (RBS — 4 nhóm)
1. **Nhân lực:** 4 thành viên (`PM`, `BA`, `Dev`, `QA`), kèm mức kỹ năng (`1–5`), giờ rảnh/tuần sau khi trừ lịch học/thi và `Focus Factor` (`0.70–0.80`)[cite: 16].
2. **Hạ tầng, thiết bị:** Laptop cá nhân của thành viên, GPU miễn phí trên Google Colab / Kaggle, bộ nhớ lưu trữ Google Drive / cục bộ cho dataset và checkpoint mô hình[cite: 16].
3. **Phần mềm, API, dữ liệu:** Python, PyTorch, `librosa`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, FastAPI, giao diện web demo, Git/GitHub và các tập dữ liệu giọng nói cảm xúc chuẩn (RAVDESS, CREMA-D, TESS, SAVEE hoặc dữ liệu tiếng Việt chọn lọc)[cite: 16].
4. **Ngân sách, dự phòng:** Chi phí quy đổi tài nguyên tính toán/lưu trữ/nhân lực giả định thống nhất bằng **VNĐ**, cộng **Contingency Reserve = 15%** (nằm trong khoảng chuẩn `10%–20%`)[cite: 16].

## 3. Bảng RBS nhân sự & Quỹ giờ khả dụng (`Available Hours`)
Áp dụng công thức: `Available Hours = Số tuần × Giờ rảnh/tuần × Focus Factor` (với `Focus Factor` nằm trong `0.70–0.80`, tính theo giai đoạn nước rút cuối kỳ `2026-12-14` – `2026-12-31`, quy ước `2.5 tuần` tương đương quỹ giờ dồn lực thực tế của từng người)[cite: 16].

| Thành viên (GitHub) | Vai trò | Giờ rảnh/tuần | Focus Factor | Số tuần (quy đổi) | Available Hours |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | PM | 14 | 0.75 | 2.5 | **26.25** |
| Nguyễn Minh Thuận (`mthuan07`) | BA | 14 | 0.75 | 2.5 | **26.25** |
| Nguyễn Cao Phước (`phuoc15`) | Dev | 20 | 0.75 | 2.5 | **37.50** |
| Đỗ Gia Khang (`khangdo9906`) | QA | 16 | 0.75 | 2.5 | **30.00** |
| **Tổng quỹ giờ nhân lực** | — | — | — | — | **120.00 giờ** |

## 4. Bảng Skill Matrix (thang 1–5) & Nhận diện Skill Gap / SPOF
Thang điểm: `1` = chưa biết / cần hướng dẫn nhiều; `3` = làm được cơ bản độc lập; `5` = chuyên gia / hỗ trợ được người khác[cite: 16].

| Thành viên | Python / ML | Xử lý dữ liệu & Audio | Hệ thống / API / Web | BA / Tài liệu & Trình bày | QA / Đánh giá & Thử nghiệm |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | 3 | 3 | 2 | 5 | 3 |
| Nguyễn Minh Thuận (`mthuan07`) | 3 | 4 | 3 | 4 | 3 |
| Nguyễn Cao Phước (`phuoc15`) | 4 | 4 | 4 | 3 | 3 |
| Đỗ Gia Khang (`khangdo9906`) | 3 | 3 | 3 | 3 | 4 |

### Phân tích Skill Gap & Single Point of Failure (SPOF)
- **Skill Gap 1 — Huấn luyện mô hình thứ 2 (`CNN-BiLSTM` / `Wav2Vec2`) & tối ưu suy luận (`REQ-08`, `REQ-10`):** Các thành viên không chuyên sâu về fine-tune pretrained speech model (`Wav2Vec2`) hoặc xuất ONNX/lượng tử hóa ở mức `3/5` so với mức yêu cầu `4/5` nếu làm độc lập nhanh[cite: 16].
  - *Biện pháp khắc phục:* Trích thêm **4.00 giờ** nghiên cứu/thử nghiệm trong PERT cho `REQ-08` và `REQ-10`; ghép cặp **Pair Work** giữa `phuoc15` (chính) và `khangdo9906` (hỗ trợ kiểm thử đầu ra mô hình)[cite: 16].
- **Skill Gap 2 — Vẽ trực quan phổ âm thanh & tích hợp biểu đồ giao diện (`REQ-17`, `REQ-19`):** `mthuan07` có nền tảng phân tích dữ liệu (`4/5`) nhưng kỹ năng tích hợp frontend/biểu đồ ở mức `3/5`[cite: 16].
  - *Biện pháp khắc phục:* Trích **2.50 giờ** chuẩn bị template/thư viện biểu đồ; **Pair Work** ngắn giữa `mthuan07` và `phuoc15` khi nối API trả về xác suất và phổ (`Waveform` / `Mel-Spectrogram`)[cite: 16].
- **SPOF (Single Point of Failure) — Pipeline tiền xử lý, mô hình học sâu & FastAPI (`REQ-03`, `REQ-04`, `REQ-06`–`REQ-10`, `REQ-15`, `REQ-16`):** Tập trung nhiều vào `phuoc15` (`Dev`)[cite: 16].
  - *Biện pháp khắc phục:* Cố định cấu trúc thư mục, định dạng audio chuẩn (`mono`, `16 kHz`) và schema JSON của API ngay từ đầu; phân công `mthuan07` làm backup/phụ trách trực quan hóa (`#38`, `#40`) và `khangdo9906` làm backup kiểm thử/đối chiếu kết quả (`#32`–`#35`) để không bị đứng hình nếu một người bận đột xuất[cite: 16].

## 5. Bảng hạ tầng, công cụ và dữ liệu
| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn & Rủi ro | Phương án thay thế khi hết hạn mức |
| :--- | :--- | :---: | :--- | :--- |
| Máy tính / GPU | Laptop cá nhân thành viên (CPU đa nhân, RAM 8–16GB, lưu trữ cục bộ) | Có sẵn | Huấn luyện deep learning trên CPU chậm; dung lượng ổ đĩa có giới hạn | Dùng Google Colab / Kaggle cho train & eval; chạy inference nhẹ trên máy cá nhân[cite: 16] |
| Cloud / GPU | Google Colab / Kaggle Notebooks | Có sẵn (miễn phí) | Giới hạn thời lượng phiên liên tục và hạn mức GPU theo ngày/tuần; có thể ngắt phiên nếu idle | Chuyển đổi qua lại giữa Colab và Kaggle; lưu checkpoint định kỳ ra Google Drive[cite: 16] |
| API / Dữ liệu | Tập dữ liệu giọng nói cảm xúc chuẩn (RAVDESS, CREMA-D, TESS, SAVEE hoặc dữ liệu tiếng Việt chọn lọc) + file mẫu thực tế | Có sẵn / tải công khai | Cần kiểm tra điều khoản học thuật/nghiên cứu của từng dataset; tránh rò rỉ speaker giữa train/test[cite: 16] | Chỉ dùng các bộ dữ liệu có nguồn công khai rõ ràng và giấy phép phù hợp mục đích học tập/NCKH; nếu bộ nào thiếu giấy phép rõ thì loại khỏi thí nghiệm[cite: 16] |
| Phần mềm | VS Code, Python (`PyTorch`, `librosa`, `FastAPI`), Git/GitHub, Google Drive | Có sẵn (miễn phí) | Giới hạn dung lượng lưu trữ miễn phí trên tài khoản cá nhân; giới hạn kích thước file lớn trên Git | Lưu file model nặng (`.pt`/`.onnx`) trên Drive/release riêng, chỉ đẩy mã nguồn & tài liệu gọn lên Git[cite: 16] |
````[cite: 16]
