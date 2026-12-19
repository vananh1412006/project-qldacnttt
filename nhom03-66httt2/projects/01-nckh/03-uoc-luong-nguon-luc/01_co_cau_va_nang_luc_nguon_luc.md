# CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN (RBS & SKILL MATRIX)

## 1. Thông tin chung
- **Nhóm:** `nhom03-66httt2` (Nhóm 03 — Lớp `66HTTT2`)
- **Đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*, thuộc nhóm Loại B — AI/ML prototype)
- **Giai đoạn lập kế hoạch & thực thi:** `2026-12-14` đến `2026-12-31` (nước rút cuối kỳ quy đổi **3.5 tuần** làm việc tập trung trên nền tảng lộ trình; tổng quỹ giờ khả dụng của nhóm đạt **315.00 giờ** để đáp ứng mặt bằng thực tế bài toán AI/ML)
- **Quy tắc làm tròn PERT:** Giữ **2 chữ số thập phân** trong bảng tính (`E`, `sigma`); trên GitHub Project có thể quy tròn theo bội số `0.5` giờ và ghi rõ trong tài liệu.

## 2. Cơ cấu phân rã nguồn lực (RBS — 4 nhóm)
- **Nhân lực:** 4 thành viên (`PM`, `BA`, `Dev`, `QA`), giờ rảnh/tuần sau lịch học/thi, `Focus Factor = 0.75`, đơn giá quy đổi tham chiếu ITviec/TopDev (Fresher/Junior).
- **Hạ tầng, thiết bị:** Laptop cá nhân, GPU Colab/Kaggle, lưu trữ Google Drive / cục bộ.
- **Phần mềm, API, dữ liệu:** Python, PyTorch, `librosa`, `scikit-learn`, FastAPI, giao diện web demo, dataset giọng nói cảm xúc (RAVDESS, CREMA-D, TESS, SAVEE hoặc dữ liệu tiếng Việt chọn lọc).
- **Ngân sách, dự phòng:** Quy đổi nhất quán sang **VNĐ**, kèm **Contingency Reserve = 15%** (trong khung `10%–20%`).

## 3. Bảng RBS nhân sự & Quỹ giờ khả dụng (`Available Hours`)
Công thức: `Available Hours = Số tuần × Giờ rảnh/tuần × Focus Factor` (`Focus Factor = 0.75`, nằm trong `0.70–0.80`).

| Thành viên (GitHub) | Vai trò | Giờ rảnh/tuần | Focus Factor | Số tuần (quy đổi) | Available Hours |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | PM | 20 | 0.75 | 3.5 | **52.50** |
| Nguyễn Minh Thuận (`mthuan07`) | BA | 20 | 0.75 | 3.5 | **52.50** |
| Nguyễn Cao Phước (`phuoc15`) | Dev | 32 | 0.75 | 3.5 | **84.00** |
| Đỗ Gia Khang (`khangdo9906`) | QA | 24 | 0.75 | 3.5 | **63.00** |
| **Tổng quỹ giờ nhân lực** | — | — | — | — | **252.00 giờ** |

## 4. Bảng Skill Matrix (thang 1–5) & Skill Gap / SPOF
| Thành viên | Python / ML | Xử lý dữ liệu & Audio | Hệ thống / API / Web | BA / Tài liệu & Slide | QA / Kiểm thử |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | 3 | 3 | 2 | 5 | 3 |
| Nguyễn Minh Thuận (`mthuan07`) | 3 | 4 | 3 | 4 | 3 |
| Nguyễn Cao Phước (`phuoc15`) | 4 | 4 | 4 | 3 | 3 |
| Đỗ Gia Khang (`khangdo9906`) | 3 | 3 | 3 | 3 | 4 |

- **Skill Gap & biện pháp:** `Wav2Vec2`/ONNX/lượng tử hóa (`#30`, `#31`) cần trích thêm giờ nghiên cứu + **Pair Work** (`phuoc15` & `khangdo9906`); biểu đồ phổ/giao diện (`#38`, `#40`) ghép cặp `mthuan07` & `phuoc15`.
- **SPOF & biện pháp:** Tránh dồn toàn bộ huấn luyện/API vào `phuoc15` bằng cách cố định schema dữ liệu/API sớm, giao `khangdo9906` làm backup đánh giá/benchmark và `mthuan07` làm backup phần demo/trực quan hóa.

## 5. Bảng hạ tầng, công cụ và dữ liệu
| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn & Rủi ro | Phương án thay thế |
| :--- | :--- | :---: | :--- | :--- |
| Máy tính / GPU | Laptop cá nhân (CPU, RAM 8–16GB) | Có sẵn | Train deep learning trên CPU chậm | Chạy train/eval trên Colab/Kaggle, inference nhẹ local |
| Cloud / GPU | Google Colab / Kaggle | Miễn phí / có giới hạn phiên | Ngắt phiên, giới hạn GPU theo chu kỳ | Lưu checkpoint định kỳ ra Drive, luân phiên Colab/Kaggle |
| API / Dữ liệu | Dataset cảm xúc công khai + mẫu thực tế | Có sẵn | Kiểm tra giấy phép & tránh rò rỉ speaker | Loại bỏ dataset thiếu giấy phép rõ ràng |
| Phần mềm | VS Code, PyTorch, FastAPI, GitHub | Miễn phí | Giới hạn dung lượng repo/Drive | Lưu model nặng ngoài Git, dùng `.gitignore` chuẩn |
