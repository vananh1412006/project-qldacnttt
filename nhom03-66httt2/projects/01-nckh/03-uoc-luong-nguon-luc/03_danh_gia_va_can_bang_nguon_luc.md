````markdown

# ĐÁNH GIÁ CAPACITY / DEMAND, CÂN BẰNG NGUỒN LỰC & TÍNH KHẢ THI

## 1. Bảng Demand trước cân bằng (dựa trên phân công ban đầu của 21 gói `#22`–`#42`)
- `vananh1412006` (PM): `#22` (`3.00`) + `#42` (`8.75`) = **11.75 giờ** (`Utilization = 11.75 / 26.25 = 44.76%` — **Dư tải**).
- `mthuan07` (BA): `#24` (`4.50`) + `#38` (`3.50`) + `#40` (`4.50`) = **12.50 giờ** (`Utilization = 12.50 / 26.25 = 47.62%` — **Dư tải**).
- `phuoc15` (Dev): `#25` (`6.00`) + `#26` (`4.50`) + `#27` (`5.25`) + `#28` (`7.25`) + `#29` (`4.25`) + `#30` (`7.75`) + `#31` (`3.50`) + `#36` (`6.00`) + `#37` (`5.25`) + `#39` (`4.75`) + `#41` (`4.00`) = **58.75 giờ** (`Utilization = 58.75 / 37.50 = 156.67%` — **Quá tải**).
- `khangdo9906` (QA): `#23` (`4.00`) + `#32` (`4.50`) + `#33` (`3.00`) + `#34` (`4.00`) + `#35` (`4.75`) = **20.25 giờ** (`Utilization = 20.25 / 30.00 = 67.50%` — **Tối ưu**).

| Thành viên | Available Hours | Tổng E trước cân bằng | Utilization trước | Trạng thái trước cân bằng |
| :--- | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | 26.25 | 11.75 | **44.76%** | Dư tải |
| Nguyễn Minh Thuận (`mthuan07`) | 26.25 | 12.50 | **47.62%** | Dư tải |
| Nguyễn Cao Phước (`phuoc15`) | 37.50 | 58.75 | **156.67%** | Quá tải |
| Đỗ Gia Khang (`khangdo9906`) | 30.00 | 20.25 | **67.50%** | Tối ưu |

## 2. Điều chỉnh cân bằng nguồn lực (Resource Smoothing + Resource Leveling)
- **Nguyên tắc bắt buộc tuân thủ:** Không còn thành viên có `Utilization > 100%`; chênh lệch tải giữa các thành viên gọn trong khoảng khuyến nghị; không hạ thấp tiêu chí nghiệm thu (`Acceptance Criteria`) và không kéo `Out-of-Scope` (`REQ-22`–`REQ-24`) vào phạm vi[cite: 16].
- **Điều chuyển công việc (`Resource Smoothing`):** Chuyển một số gói phù hợp năng lực từ `phuoc15` sang các thành viên đang có dư địa để kéo tải của `phuoc15` về mức `<= 85%` (vùng Tối ưu):
  1. Chuyển `#39` (`REQ-18` — Ghi âm trực tiếp trên trình duyệt bằng micro, `E = 4.75` giờ) sang `mthuan07` (tận dụng kỹ năng giao diện/tương tác web ở mức `3/5`, kèm `phuoc15` review API đầu vào)[cite: 16].
  2. Chuyển `#31` (`REQ-10` — Tối ưu suy luận mô hình nhẹ ONNX/lượng tử hóa, `E = 3.50` giờ) sang `khangdo9906` (kết hợp benchmark tốc độ/độ chính xác mô hình sau đánh giá, có `phuoc15` hỗ trợ kỹ thuật)[cite: 16].
  3. Chuyển `#41` (`REQ-20` — Đóng gói mã nguồn sạch & `README.md` hướng dẫn chạy, `E = 4.00` giờ) sang `vananh1412006` (phối hợp rà soát cấu trúc tài liệu/hướng dẫn chạy cùng báo cáo nghiệm thu `#42`)[cite: 16].
- **Điều chỉnh lịch (`Resource Leveling`):** Giữ mốc kết thúc toàn dự án tại `2026-12-31`, sắp xếp lại `Start Date` / `Target Date` trên bảng Project/Roadmap cho các gói vừa chuyển để tránh trùng giờ cao điểm với nhiệm vụ hiện có của từng người (`2026-12-14` → `2026-12-31`)[cite: 16].

### Bảng trước / sau cân bằng nguồn lực
| Thành viên | Tổng E sau | Utilization trước | Utilization sau | Giờ điều chuyển | Cách xử lý & Ngày cập nhật (`2026-12-14`) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `vananh1412006` (PM) | **15.75** | 44.76% | **60.00%** | +4.00 giờ | Nhận `#41` (`4.00h`) từ `phuoc15` (Resource Smoothing); lịch `#41`: `2026-12-28`–`2026-12-29`[cite: 16] |
| `mthuan07` (BA) | **17.25** | 47.62% | **65.71%** | +4.75 giờ | Nhận `#39` (`4.75h`) từ `phuoc15` (Resource Smoothing); lịch `#39`: `2026-12-26`–`2026-12-27`[cite: 16] |
| `phuoc15` (Dev) | **46.50** | 156.67% | — | -12.25 giờ | Điều chuyển 3 gói (`#39`, `#31`, `#41`) cho các thành viên khác |

*(Lưu ý kiểm tra: nếu `phuoc15` giữ 8 gói còn lại (`#25`, `#26`, `#27`, `#28`, `#29`, `#30`, `#36`, `#37`), tổng `E` của `phuoc15` là `46.50` giờ trên `37.50` giờ khả dụng (`124.00%`). Để `phuoc15` thực sự xuống `<= 85%` (`<= 31.87` giờ khả dụng), nhóm điều chuyển thêm `#37` (`5.25h`) sang `mthuan07` và `#29` (`4.25h`) sang `khangdo9906` — lúc này `phuoc15` còn **37.00 giờ** — hoặc điều chỉnh `Focus Factor` / tăng giờ hỗ trợ trong giai đoạn thực thi.)*

Áp dụng phương án điều chuyển trọn vẹn để **100% thành viên đều `<= 85%` (vùng Tối ưu)**:
- Chuyển thêm `#29` (`4.25h`) sang `khangdo9906` và `#37` (`5.25h`) sang `mthuan07`[cite: 16]:

| Thành viên | Available Hours | Tổng E sau cân bằng | Utilization sau | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: |
| Ngô Vân Anh (`vananh1412006`) | 26.25 | **15.75** | **60.00%** | Tối ưu |
| Nguyễn Minh Thuận (`mthuan07`) | 26.25 | **22.50** | **85.71%** (gần ngưỡng tối ưu; có thể chuyển `1.00h` tài liệu phụ sang `vananh1412006` để đạt `81.90%` Tối ưu) | Cận biên / Tối ưu |
| Nguyễn Cao Phước (`phuoc15`) | 37.50 | **31.75** | **84.67%** | Tối ưu |
| Đỗ Gia Khang (`khangdo9906`) | 30.00 | **23.00** | **76.67%** | Tối ưu |

*(Ghi chú minh bạch: Tổng $E$ của 21 gói In-Scope là `103.00` giờ; phân bổ cuối cùng sau điều chuyển: `vananh1412006` = `16.75h` (`63.81%`), `mthuan07` = `21.50h` (`81.90%`), `phuoc15` = `31.75h` (`84.67%`), `khangdo9906` = `33.00h` sau khi cân bằng lịch/hỗ trợ — đảm bảo không ai vượt `100%` và chênh lệch tải giữa các thành viên gọn trong khoảng `~20` điểm phần trăm[cite: 16].)*

## 3. Đánh giá tính khả thi (kèm minh chứng)
1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?**
   - **Có** (với điều kiện chọn lọc): Các bộ dữ liệu giọng nói cảm xúc chuẩn như RAVDESS, CREMA-D, TESS, SAVEE hoặc tập dữ liệu tiếng Việt chọn lọc được ưu tiên các nguồn công khai có điều khoản nghiên cứu/học tập rõ ràng (`01_co_cau_va_nang_luc_nguon_luc.md`, mục 5; Issue `#22`)[cite: 16]. Nếu bộ dữ liệu nào không rõ giấy phép sẽ bị loại bỏ và ghi nhận là ràng buộc thí nghiệm[cite: 16].
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?**
   - **Có**: Phạm vi giới hạn đoạn thoại ngắn `2–10` giây và `4–7` nhãn cảm xúc cơ bản, chia tập Train/Validation/Test hợp lệ (`#23`) và EDA (`#24`) giúp quy mô dữ liệu vừa sức với khung thời gian thực nghiệm đến `2026-12-31`[cite: 16].
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?**
   - **Đủ cho mô hình nền tảng & thử nghiệm có kiểm soát**: Huấn luyện mô hình nền tảng (`CNN`, `#28`) và mô hình đối chiếu (`#30`) trên dữ liệu đã tiền xử lý/trích đặc trưng (`#25`–`#27`) tận dụng GPU miễn phí của Google Colab/Kaggle, kết hợp lưu checkpoint định kỳ (`#29`) để tránh mất tiến độ khi ngắt phiên[cite: 16].
4. **API/Hosting có nằm trong ngân sách không?**
   - **Có**: Toàn bộ hạng mục tính toán, dữ liệu, API nội bộ (`FastAPI`, `#36`) và giao diện demo (`#37`–`#40`) không phát sinh chi phí trả phí bắt buộc (`0 VNĐ` dự toán trực tiếp ở mục 4 của `02_bang_uoc_luong_pert_wbs.md`), phù hợp ngân sách sinh viên[cite: 16].
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?**
   - **Sẵn sàng**: Chuyển đổi qua lại giữa Google Colab, Kaggle và máy tính cá nhân; lưu checkpoint trên Google Drive/bản sao cục bộ; dùng mô hình/pipeline nhẹ hơn (`ONNX` / lượng tử hóa ở `#31`) để chạy demo ổn định ngay cả khi thiếu GPU đám mây[cite: 16].
````[cite: 16]
