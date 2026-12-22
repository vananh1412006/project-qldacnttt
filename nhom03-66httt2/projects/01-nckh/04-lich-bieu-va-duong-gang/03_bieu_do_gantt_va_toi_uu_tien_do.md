# 03. BIỂU ĐỒ GANTT, NÉN TIẾN ĐỘ VÀ CHỐT SCHEDULE BASELINE


- **Nhóm thực hiện:** `nhom03-66httt2` (Nhóm 03 — Lớp `66HTTT2`)
- **Đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*)
- **Người phụ trách tài liệu (Task 04):** Nguyễn Minh Thuận (`mthuan07` — BA)

---

## 1. Biểu đồ Gantt chuẩn hóa (Mermaid Gantt — Schedule Baseline)

> Hiển thị đầy đủ **5 Milestones (`M1`–`M5`)** và **21 gói WBS Cấp 3 (`#22`–`#42`)** khớp 100% với ngày bắt đầu (`2026-12-07 + ES`) và `Duration D` từ `02_mang_cong_viec_va_duong_gang_cpm.md`. Các gói thuộc Đường găng (`TF = 0`) được đánh dấu từ khóa `crit`.

```mermaid
gantt
    title Lịch biểu Dự án SER (nhom03-66httt2) — Baseline 35 ngày (07/12/2026 – 10/01/2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m

    section M1 - Dữ liệu & Tiền xử lý
    1.1.1 (#22) Chọn dataset & nhãn chuẩn (vananh1412006)    :crit, w111, 2026-12-07, 5d
    1.1.2 (#23) Chia Train/Val/Test (khangdo9906)              :crit, w112, 2026-12-09, 5d
    1.1.3 (#24) Phân tích khám phá EDA (mthuan07)              :w113, 2026-12-09, 6d
    1.2.1 (#25) Pipeline tiền xử lý audio (phuoc15)            :crit, w121, 2026-12-13, 6d
    1.2.2 (#26) Data Augmentation (mthuan07)                   :w122, 2026-12-15, 5d
    Mốc M1 hoàn tất                                            :milestone, m1, 2026-12-19, 0d

    section M2 - Đặc trưng & Mô hình DL
    2.1.1 (#27) Trích xuất đặc trưng MFCC/Mel (phuoc15)        :crit, w211, 2026-12-16, 5d
    2.2.1 (#28) Huấn luyện CNN baseline (phuoc15)              :crit, w221, 2026-12-19, 8d
    2.2.2 (#29) Tuning siêu tham số & checkpoint (khangdo9906) :w222, 2026-12-22, 6d
    2.2.3 (#30) Huấn luyện CNN-BiLSTM/Wav2Vec2 (phuoc15)       :crit, w223, 2026-12-23, 9d
    2.2.4 (#31) Tối ưu ONNX/lượng tử hóa (khangdo9906)         :w224, 2026-12-30, 7d
    Mốc M2 hoàn tất                                            :milestone, m2, 2027-01-05, 0d

    section M3 - Đánh giá & Kiểm thử
    3.1.1 (#32) Đánh giá Accuracy/F1/CM (khangdo9906)          :crit, w311, 2026-12-29, 7d
    3.1.2 (#33) Bảng đối chiếu hiệu năng (vananh1412006)       :w312, 2026-12-31, 6d
    3.1.3 (#34) Phân tích lỗi Error Analysis (khangdo9906)     :crit, w313, 2026-12-31, 7d
    3.1.4 (#35) Kiểm thử giọng thu thực tế (khangdo9906)       :w314, 2026-12-31, 8d
    Mốc M3 hoàn tất                                            :milestone, m3, 2027-01-07, 0d

    section M4 - API & Giao diện Demo
    4.1.1 (#36) Xây dựng Inference API FastAPI (phuoc15)       :w411, 2026-12-25, 6d
    4.2.1 (#37) Web Demo upload .wav/.mp3 (mthuan07)           :w421, 2026-12-26, 7d
    4.2.2 (#38) Biểu đồ xác suất & audio player (mthuan07)     :w422, 2026-12-27, 7d
    4.2.3 (#39) Ghi âm trực tiếp bằng micro (mthuan07)         :w423, 2026-12-31, 8d
    4.2.4 (#40) Lưu lịch sử & phổ Waveform/Mel (mthuan07)      :w424, 2027-01-02, 6d
    Mốc M4 hoàn tất                                            :milestone, m4, 2027-01-07, 0d

    section M5 - Đóng gói & Báo cáo
    5.1.1 (#41) Đóng gói mã nguồn & README (vananh1412006)     :crit, w511, 2027-01-04, 6d
    5.1.2 (#42) Báo cáo NCKH & Slide bảo vệ (vananh1412006)    :crit, w512, 2026-12-29, 13d
    Mốc M5 nghiệm thu cuối kỳ                                  :milestone, m5, 2027-01-10, 0d
```

---

## 2. Kịch bản giả lập nén tiến độ (Schedule Compression Scenario)

### 2.1. Tình huống rủi ro giả định
- Trong nhóm gói kỹ thuật thuộc Đường găng (`TF = 0`), gói có độ bất định lớn nhất là **`2.2.3 (#30) — Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2)`** ($\sigma_E = 4.00\text{h}$, $\sigma_D = 1.44\text{ ngày}$).
- **Giả định sự cố:** Do lỗi tràn VRAM khi chạy chuỗi âm thanh dài và ngắt phiên Google Colab đúng tuần ôn thi, gói `2.2.3 (#30)` bị **trễ `+7 ngày`** ($D: 9 \rightarrow 16\text{ ngày}$).
- **Tác động dây chuyền lên CPM:** Tổng thời lượng dự án vọt từ `35 ngày` lên **`42 ngày`** (kết thúc `2027-01-17`, **trễ 7 ngày** so với hạn chót `2027-01-10`), chỉ số $Z = (35 - 42)/3.25 = \mathbf{-2.15}$ ($P \approx 1.58\%$).

### 2.2. So sánh các phương án nén tiến độ (Fast Tracking vs Crashing vs Kết hợp)

| Phương án | Gói găng tác động | Số ngày rút ngắn | Ảnh hưởng `Utilization` / Chi phí (Task 03) | Rủi ro phát sinh (Rework / Đường găng mới) | Quyết định chọn |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Fast Tracking** | `3.1.1 (#32)` & `5.1.1 (#41)` | **-3 ngày** (`42 -> 39 ngày`, $Z = -1.28$) | Không tăng giờ công hay chi phí tiền mặt (`0 VNĐ`). | Đổi quan hệ `2.2.3 -> 3.1.1` từ `FS-3` sang `SS+5` và `3.1.3 -> 5.1.1` sang `SS+2` làm **đường găng chuyển nhánh sang `2.2.4 (#31)`** (`... -> 2.2.3 -> 2.2.4 -> 5.1.1 -> 5.1.2`); rủi ro phải chạy lại script đánh giá (`rework`) nếu checkpoint cuối của `2.2.3` thay đổi lớn. | Chỉ dùng kết hợp, không đủ bù hết 7 ngày trễ. |
| **Crashing** | `2.2.3 (#30)` & `5.1.2 (#42)` | **-5 ngày** (`42 -> 37 ngày`, $Z = -0.61$) | Kích hoạt gói Colab Pro `200.000 VNĐ` (trong quỹ dự phòng `350k` Task 03) để tránh ngắt phiên 90p + Pair Work `6.00h` từ `khangdo9906` (`81.21% -> 88.48% <= 100%`) và `6.00h` từ `mthuan07` phụ viết báo cáo `5.1.2` (`90.89% -> 98.89% <= 100%`). | Tăng nhẹ `Utilization` của `khangdo9906` và `mthuan07` (vẫn dưới ngưỡng `100%`); cần `1.5h` đồng bộ giao tiếp Pair Work. | Giảm mạnh thời lượng gốc nhưng vẫn còn dư `2 ngày` trễ. |
| **Kết hợp (FT + Crashing `#30`)** | `2.2.3 (#30)` + `3.1.1 (#32)` | **-7 ngày** (`42 -> 35 ngày`, $Z = 0.00$) | Kích hoạt Colab Pro `200.000 VNĐ` + Pair Work `6.00h` từ `khangdo9906` (`81.21% -> 88.48%`), giữ nguyên `phuoc15 = 91.46%`, `mthuan07 = 90.89%`, `vananh1412006 = 75.55%`; **không ai vượt `100%` Capacity**. | Đường găng mới đi qua nhánh `2.2.4 (#31)` (`... -> 2.2.3 -> 2.2.4 -> 5.1.1 -> 5.1.2`, $\sigma_{CP} = 3.13$ ngày); kiểm soát rủi ro rework ở `3.1.1` bằng cách cố định script đánh giá chung từ `2.2.1`. | **CHỌN** nếu sự cố `+7 ngày` xảy ra để bảo vệ hạn chót `2027-01-10`. |

> **Khuyến nghị chủ động cho Baseline (`0` trễ):** Ngay ở kế hoạch bình thường (`35 ngày`, $Z = 0.00$, $P = 50\%$), nhóm nên áp dụng **Pair Work có kiểm soát (`Crashing nhẹ` bằng Colab/Kaggle song song + viết khung báo cáo `#42` sớm)** để rút `2.2.3` và `5.1.2` tổng cộng `3–4 ngày`, đưa ngày kết thúc dự kiến về `2027-01-06` (`31 ngày`) và nâng xác suất đạt hạn chót `2027-01-10` lên **$Z = +1.23 \implies P \approx 89.07\% > 85\%$**.

---

## 3. Bảng Schedule Baseline chốt cuối cùng (Đối chiếu Milestones & GitHub Projects)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | Effort `E` (GH) | Duration (ngày) | Start Date | Target Date | Milestone (Hạn mốc) | Đường găng (`critical-path`) |
| :--- | :---: | :--- | :--- | ---: | ---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `#22` | Chọn bộ dữ liệu chuẩn & chuẩn hóa nhãn cảm xúc | `vananh1412006` | 10.5 | 5 | `2026-12-07` | `2026-12-11` | `M1` (`2026-12-19`) | **Có** |
| `1.1.2` | `#23` | Chia tập Train / Validation / Test hợp lệ | `khangdo9906` | 9.5 | 5 | `2026-12-09` | `2026-12-13` | `M1` (`2026-12-19`) | **Có** |
| `1.1.3` | `#24` | Phân tích khám phá dữ liệu (EDA) | `mthuan07` | 11.5 | 6 | `2026-12-09` | `2026-12-14` | `M1` (`2026-12-19`) | Không (`TF=19`) |
| `1.2.1` | `#25` | Pipeline tiền xử lý audio (mono, 16 kHz, cắt lặng, chuẩn độ dài) | `phuoc15` | 15.0 | 6 | `2026-12-13` | `2026-12-18` | `M1` (`2026-12-19`) | **Có** |
| `1.2.2` | `#26` | Tăng cường dữ liệu âm thanh (Data Augmentation) | `mthuan07` | 10.5 | 5 | `2026-12-15` | `2026-12-19` | `M1` (`2026-12-19`) | Không (`TF=1`) |
| `2.1.1` | `#27` | Trích xuất đặc trưng âm học (MFCC / Log-Mel Spectrogram) | `phuoc15` | 12.0 | 5 | `2026-12-16` | `2026-12-20` | `M2` (`2027-01-05`) | **Có** |
| `2.2.1` | `#28` | Xây dựng & huấn luyện mô hình học sâu nền tảng (CNN) | `phuoc15` | 21.5 | 8 | `2026-12-19` | `2026-12-26` | `M2` (`2027-01-05`) | **Có** |
| `2.2.2` | `#29` | Tinh chỉnh siêu tham số cơ bản & lưu checkpoint tốt nhất | `khangdo9906` | 12.0 | 6 | `2026-12-22` | `2026-12-27` | `M2` (`2027-01-05`) | Không (`TF=1`) |
| `2.2.3` | `#30` | Huấn luyện mô hình thứ 2 (CNN-BiLSTM / Wav2Vec2) để so sánh | `phuoc15` | 24.5 | 9 | `2026-12-23` | `2026-12-31` | `M2` (`2027-01-05`) | **Có** |
| `2.2.4` | `#31` | Tối ưu suy luận mô hình nhẹ (ONNX / lượng tử hóa) | `khangdo9906` | 10.5 | 7 | `2026-12-30` | `2027-01-05` | `M2` (`2027-01-05`) | Không (`TF=3`) |
| `3.1.1` | `#32` | Đánh giá định lượng (Accuracy, F1-score, Confusion Matrix) | `khangdo9906` | 11.5 | 7 | `2026-12-29` | `2027-01-04` | `M3` (`2027-01-07`) | **Có** |
| `3.1.2` | `#33` | Bảng đối chiếu hiệu năng giữa nhiều kiến trúc & đặc trưng | `vananh1412006` | 9.0 | 6 | `2026-12-31` | `2027-01-05` | `M3` (`2027-01-07`) | Không (`TF=3`) |
| `3.1.3` | `#34` | Phân tích lỗi (Error Analysis) các cặp cảm xúc dễ nhầm | `khangdo9906` | 10.5 | 7 | `2026-12-31` | `2027-01-06` | `M3` (`2027-01-07`) | **Có** |
| `3.1.4` | `#35` | Kiểm thử chéo với giọng nói thu thực tế ngoài bộ dữ liệu | `khangdo9906` | 13.0 | 8 | `2026-12-31` | `2027-01-07` | `M3` (`2027-01-07`) | Không (`TF=1`) |
| `4.1.1` | `#36` | Xây dựng Inference API nhận audio & trả về cảm xúc | `phuoc15` | 16.0 | 6 | `2026-12-25` | `2026-12-30` | `M4` (`2027-01-07`) | Không (`TF=1`) |
| `4.2.1` | `#37` | Giao diện Web Demo tải lên file `.wav`/`.mp3` để dự đoán | `mthuan07` | 13.5 | 7 | `2026-12-26` | `2027-01-01` | `M4` (`2027-01-07`) | Không (`TF=1`) |
| `4.2.2` | `#38` | Hiển thị biểu đồ xác suất từng cảm xúc & trình phát lại audio | `mthuan07` | 9.5 | 7 | `2026-12-27` | `2027-01-02` | `M4` (`2027-01-07`) | Không (`TF=1`) |
| `4.2.3` | `#39` | Ghi âm trực tiếp trên trình duyệt bằng micro | `mthuan07` | 11.5 | 8 | `2026-12-31` | `2027-01-07` | `M4` (`2027-01-07`) | Không (`TF=1`) |
| `4.2.4` | `#40` | Lưu lịch sử phân tích & vẽ biểu đồ Waveform / Mel-Spectrogram | `mthuan07` | 11.5 | 6 | `2027-01-02` | `2027-01-07` | `M4` (`2027-01-07`) | Không (`TF=1`) |
| `5.1.1` | `#41` | Đóng gói mã nguồn sạch & `README.md` hướng dẫn chạy | `vananh1412006` | 11.5 | 6 | `2027-01-04` | `2027-01-09` | `M5` (`2027-01-10`) | **Có** |
| `5.1.2` | `#42` | Báo cáo tổng kết thực nghiệm & slide bảo vệ đề tài | `vananh1412006` | 26.0 | 13 | `2026-12-29` | `2027-01-10` | `M5` (`2027-01-10`) | **Có** |

### Đối chiếu mốc hạn 5 Milestones (khớp `EF` của gói cuối cùng trong mỗi Milestone)
- **M1 — Dữ liệu & Tiền xử lý âm thanh:** Hạn chót `2026-12-19` (gói cuối `1.2.2` kết thúc `2026-12-19`).
- **M2 — Đặc trưng & Mô hình học sâu:** Hạn chót `2027-01-05` (gói cuối `2.2.4` kết thúc `2027-01-05`).
- **M3 — Đánh giá & Kiểm thử mô hình:** Hạn chót `2027-01-07` (gói cuối `3.1.4` kết thúc `2027-01-07`).
- **M4 — Triển khai API & Giao diện Demo:** Hạn chót `2027-01-07` (gói cuối `4.2.3`, `4.2.4` kết thúc `2027-01-07`).
- **M5 — Đóng gói, Báo cáo & Nghiệm thu:** Hạn chót `2027-01-10` (gói cuối `5.1.2` kết thúc `2027-01-10`).

---

## 4. Ảnh chụp minh chứng GitHub Projects Roadmap View

> **Hướng dẫn đồng bộ:** Sau khi PM/thành viên cập nhật xong `Start Date`, `Target Date`, `Due Date` của 5 Milestones và gắn nhãn `critical-path` (`#B60205`) cho 10 Issues găng (`#22`, `#23`, `#25`, `#27`, `#28`, `#30`, `#32`, `#34`, `#41`, `#42`), mở **Roadmap View** trên GitHub Project, chụp ảnh màn hình lưu đúng tên `images/roadmap_baseline.png` rồi tick `[x]` tiêu chí `S13` trong tệp `04_checklist_kiem_tra_lich_bieu.md`.

![GitHub Projects Roadmap Baseline](images/roadmap_baseline.png)
