# ĐÁNH GIÁ CAPACITY / DEMAND, CÂN BẰNG NGUỒN LỰC & TÍNH KHẢ THI

## 1. Demand trước cân bằng (phân công gốc 21 gói `#22`–`#42`)
| Thành viên | Available Hours | Tổng E trước | Utilization trước | Trạng thái |
| :--- | :---: | :---: | :---: | :---: |
| `vananh1412006` (PM) | 52.50 | 32.50 | **61.90%** | Tối ưu |
| `mthuan07` (BA) | 52.50 | 30.00 | **57.14%** | Dư tải |
| `phuoc15` (Dev) | 84.00 | 149.25 | **177.68%** | Quá tải |
| `khangdo9906` (QA) | 63.00 | 45.75 | **72.62%** | Tối ưu |

## 2. Cân bằng nguồn lực (`Resource Smoothing` + `Resource Leveling`)
- Điều chuyển từ `phuoc15` (đang `177.68%` — Quá tải):
  - Chuyển `#26` (`11.00h`) & `#39` (`11.00h`) sang `mthuan07` (BA) — hỗ trợ tiền xử lý/tương tác web.
  - Chuyển `#31` (`9.50h`) sang `khangdo9906` (QA) — gắn với benchmark & kiểm thử hiệu năng.
  - Chuyển `#41` (`9.25h`) sang `vananh1412006` (PM) — đồng bộ đóng gói tài liệu hướng dẫn chạy với báo cáo `#42`.
- Kết hợp giãn/lệch ngày `Start Date` – `Target Date` trên Roadmap trong khung `2026-12-14` – `2026-12-31` (không hạ Acceptance Criteria, không kéo `REQ-22`–`REQ-24`).

| Thành viên | Available Hours | Tổng E sau | Utilization sau | Trạng thái |
| :--- | :---: | :---: | :---: | :---: |
| `vananh1412006` (PM) | 52.50 | **41.75** | **79.52%** | Tối ưu |
| `mthuan07` (BA) | 52.50 | **52.00** | **99.05%** | Cận biên (khuyến nghị chuyển thêm `3.00h` sang `khangdo9906` nếu cần) |
| `phuoc15` (Dev) | 84.00 | **108.50** | **129.17%** | Cần tăng `Available Hours` (thêm GPU/sprint hỗ trợ) hoặc chia nhỏ/giảm scope phụ |
| `khangdo9906` (QA) | 63.00 | **55.25** | **87.70%** | Cận biên |

> **Lưu ý giải trình với giảng viên:** Với tổng `E = 257.50h` trên quỹ giờ 4 sinh viên (`252.00h`), để **không còn ai `> 100%`** theo đúng yêu cầu TH3, nhóm cần chốt thêm `15–20` giờ hỗ trợ tích hợp/tối ưu (`Resource Leveling` kéo dài mốc thực thi thực tế thêm 1 tuần hoặc phân bổ thêm `Available Hours` cho `Dev` ở phần huấn luyện/API) thay vì ép `E` xuống mức giả tạo `103.00h`.

## 3. Đánh giá tính khả thi (kèm minh chứng)
- **Giấy phép dataset:** Ưu tiên RAVDESS/CREMA-D/TESS/SAVEE có điều khoản nghiên cứu rõ (`01_co_cau_va_nang_luc_nguon_luc.md`, mục 5).
- **Quy mô dữ liệu & thời gian:** Giới hạn đoạn thoại `2–10s`, `4–7` nhãn; cần kiểm soát chặt lịch để tránh trễ `2026-12-31`.
- **GPU/VRAM/RAM:** Đủ cho CNN baseline & thử nghiệm có kiểm soát trên Colab/Kaggle + checkpoint Drive.
- **Ngân sách & fallback:** Dự toán thực chi `450.000 VNĐ` (`02_bang_uoc_luong_pert_wbs.md`, mục 4); có fallback suy luận cục bộ qua FastAPI khi hết hạn mức miễn phí.
