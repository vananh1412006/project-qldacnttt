# DANH SÁCH THÀNH VIÊN NHÓM 03

## 1. Thông tin dự án

- **Tên nhóm:** `nhom03-66httt2`
- **Tên đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*)
- **Lớp học phần:** 66HTTT2
- **Nhóm:** 03
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường

## 2. Danh sách thành viên

| STT | Họ và tên | Mã sinh viên | Lớp sinh hoạt | Vai trò | Nhiệm vụ phân công | Đóng góp (%) | Email |
| :-: | :--- | :-: | :-: | :-: | :--- | :-: | :--- |
| 1 | Ngô Vân Anh | 2451160743 | 66HTTT2 | PM | Quản lý, điều phối, theo dõi tiến độ dự án; phụ trách `01_tong_quan_va_muc_tieu.md`, cập nhật `danhsachnhom.md`, chọn bộ dữ liệu chuẩn (`REQ-01`) và báo cáo/slide nghiệm thu (`REQ-21`) | 25% | vananhxinhlamaimai@gmail.com |
| 2 | Nguyễn Minh Thuận | 2451160833 | 66HTTT2 | BA | Phân tích yêu cầu, phạm vi và ưu tiên MoSCoW; phụ trách `02_tuyen_bo_pham_vi.md`, EDA (`REQ-05`), biểu đồ xác suất & audio player (`REQ-17`), lịch sử & phổ/waveform (`REQ-19`) | 25% | bettercallsauthien@gmail.com |
| 3 | Nguyễn Cao Phước | 2451160816 | 66HTTT2 | Dev | Thiết kế kiến trúc, phân rã kỹ thuật và phát triển chức năng hệ thống; phụ trách `03_wbs_phan_ra_cong_viec.md`, `REQ-03`, `REQ-04`, `REQ-06`–`REQ-10`, `REQ-15`, `REQ-16`, `REQ-18`, `REQ-20` | 25% | nguyenphuoc31206@gmail.com |
| 4 | Đỗ Gia Khang | 2451160795 | 66HTTT2 | QA | Kiểm thử, đánh giá mô hình, phân công trách nhiệm & kiểm soát thay đổi; phụ trách `04_raci_va_kiem_soat_pham_vi.md`, chia tập dữ liệu (`REQ-02`) và `REQ-11`–`REQ-14` | 25% | dogiakhanghanoi@gmail.com |

## 3. Cấu trúc thư mục và danh mục sản phẩm bàn giao

```text
nhom03-66httt2/
├── danhsachnhom.md
└── projects/
    └── 01-nckh/
        └── 01-pham-vi-du-an/
            ├── 01_tong_quan_va_muc_tieu.md
            ├── 02_tuyen_bo_pham_vi.md
            ├── 03_wbs_phan_ra_cong_viec.md
            └── 04_raci_va_kiem_soat_pham_vi.md
```

**Danh mục sản phẩm bàn giao dự kiến:**
- Hồ sơ xác định phạm vi và phân loại MoSCoW (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `danhsachnhom.md`).
- Bộ dữ liệu chuẩn hóa, tập `Train / Validation / Test` và pipeline tiền xử lý âm thanh (`mono`, `16 kHz`, cắt lặng, augmentation) + trích xuất đặc trưng (`MFCC`, `Log-Mel Spectrogram`).
- Các mô hình học sâu phân loại cảm xúc giọng nói (mô hình nền tảng `CNN`, mô hình đối chiếu `CNN-BiLSTM` / `Wav2Vec2`, checkpoint tốt nhất và tối ưu suy luận nếu có).
- Báo cáo đánh giá định lượng (`Accuracy`, `Precision`, `Recall`, `Macro F1-score`, `Confusion Matrix`), bảng so sánh mô hình, phân tích lỗi (`Error Analysis`) và kiểm thử thực tế.
- Dịch vụ Inference API (`FastAPI`/`Flask`) và giao diện Web Demo phân loại cảm xúc từ file `.wav`/`.mp3` (kèm biểu đồ xác suất, trình phát audio và các tính năng mở rộng trong phạm vi).
- Mã nguồn hoàn chỉnh, `README.md` hướng dẫn cài đặt/chạy, báo cáo tổng kết thực nghiệm và slide thuyết trình bảo vệ đề tài.

## 4. Hướng dẫn mở tài liệu và môi trường dự kiến

- **Tài liệu quản lý dự án:** Xem trực tiếp các tệp Markdown (`.md`) trên GitHub hoặc bằng trình soạn thảo hỗ trợ Markdown (VS Code).
- **Công cụ quản lý & thiết kế dự kiến:** Git / GitHub (Issues, Milestones, Projects board & Roadmap), Draw.io / Mermaid, Excel / Microsoft Project.
- **Môi trường phát triển sản phẩm dự kiến:** Python (PyTorch / TensorFlow, librosa, numpy, scikit-learn), Backend API (FastAPI / Flask), Giao diện Web Demo (HTML/CSS/JavaScript hoặc Streamlit/Gradio/React), Google Colab / Kaggle (GPU huấn luyện).
````[cite: 3]

Bác chỉ việc bôi đen toàn bộ nội dung bên trong khung trên, dán vào `danhsachnhom.md` rồi commit lên là xong!
