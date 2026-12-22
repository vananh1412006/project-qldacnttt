# 04. CHECKLIST TỰ KIỂM TRA LỊCH BIỂU & ĐƯỜNG GĂNG (15 TIÊU CHÍ S01–S15)


- **Nhóm thực hiện:** `nhom03-66httt2` — Đề tài: *Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (SER — Loại B, AI/ML)*
- **Người phụ trách tài liệu (Task 04):** Đỗ Gia Khang (`khangdo9906` — QA)
- **Quy ước đánh dấu:** `[x]` = Đã hoàn tất và đối chiếu chính xác trong hồ sơ; `[ ]` = Chờ thực hiện bước đồng bộ trên giao diện GitHub Projects / chụp ảnh `roadmap_baseline.png` / đẩy commit cá nhân `[task04]`.

---

## Nhóm A — Quy đổi Duration và Mạng phụ thuộc
- [x] **S01.** 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi `Effort -> Duration` và bảng CPM; không chứa Out-of-Scope.
  - *Minh chứng:* Đủ 21 gói `WBS-1.1.1`–`WBS-5.1.2` (`REQ-01`–`REQ-21`, Issues `#22`–`#42`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2); tuyệt đối không đưa `REQ-22`–`REQ-24` vào bảng.
- [x] **S02.** Công thức quy đổi `Effort E` (Task 03) sang `Duration` sử dụng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian).
  - *Minh chứng:* Dùng $\text{Duration (ngày)} = \lceil (E / \text{Quỹ khả dụng/tuần}) \times 7 \rceil$ với quỹ khả dụng tuần `11.00–19.50 h/w` (`Focus Factor = 0.75`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1 & 2).
- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi `Duration` và xếp lịch.
  - *Minh chứng:* Tuần `2026-12-28` – `2027-01-03` (ngày lịch 21–27) giảm công suất khả dụng thực tế xuống `11.00–12.00 h/w` cho các gói `#31`–`#35`, `#38`–`#39` tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1 & 2).
- [x] **S04.** Mọi quan hệ phụ thuộc (`FS/SS/FF/SF`, `Lead/Lag`) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi).
  - *Minh chứng:* Cột `Lý do phụ thuộc kỹ thuật` giải thích đầy đủ cho 21 gói; kiểm tra đồ thị chỉ có `1.1.1` là nút bắt đầu và `5.1.2` là nút kết thúc (`01_quan_he_phu_thuoc_va_thoi_luong.md`, Mục 2 & `02_mang_cong_viec_va_duong_gang_cpm.md`, Mục 3).

## Nhóm B — Độ chính xác của CPM và PERT-CPM
- [x] **S05.** Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng:* Tính đầy đủ và kiểm chứng số học cho cả 21 gói (đến $T_{\text{dự án}} = \max EF = 35$ ngày) tại `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2).
- [x] **S06.** Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng:* Tính ngược từ $LF_{\text{kết thúc}} = 35$ ngày qua đầy đủ các ràng buộc `FS/SS/FF` tại `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2).
- [x] **S07.** Tính đúng `Total Float` và `Free Float` ($0 \le FF_i \le TF_i$ ở mọi gói).
  - *Minh chứng:* Toàn bộ 21 dòng trong bảng CPM đều có $0 \le FF_i \le TF_i$ (`02_mang_cong_viec_va_duong_gang_cpm.md`, Mục 2).
- [x] **S08.** Xác định đúng chuỗi Đường găng (`TF = 0`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.
  - *Minh chứng:* Chuỗi 10 gói `1.1.1 -> 1.1.2 -> 1.2.1 -> 2.1.1 -> 2.2.1 -> 2.2.3 -> 3.1.1 -> 3.1.3 -> 5.1.1 -> 5.1.2` được tô viền đỏ (`#B60205`) và mũi tên đậm trong khối `flowchart LR` tại `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 3).
- [x] **S09.** Tính đúng $D_{CP}$, $\sigma_{CP} = \sqrt{\sum \sigma^2_{(D,i)}}$ và xác suất hoàn thành đúng hạn $P(X \le T)$ qua $Z$-score.
  - *Minh chứng:* $D_{CP} = 35$ ngày, $\sum \sigma_{D,i}^2 = 10.5849$, $\sigma_{CP} = 3.25$ ngày, $Z = 0.00 \implies P(X \le 35) = 50.00\% < 85\%$ và chỉ ra ngay 3 nút găng cần nén (`#30`, `#42`, `#28`) tại `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 4).

## Nhóm C — Biểu đồ Gantt và Nén tiến độ
- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM.
  - *Minh chứng:* Toàn bộ 21 thanh công việc + 5 milestone trong `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1) khớp 1-1 với `Start Date`, `Duration D` và tag `crit` của bảng CPM.
- [x] **S11.** Phương án nén tiến độ (`Fast Tracking` & `Crashing`) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới.
  - *Minh chứng:* Giả định gói găng $\sigma$ lớn nhất (`2.2.3 / #30`) trễ `+7 ngày` (`T = 42`), thiết kế 3 phương án (`Fast Tracking` sang `SS+5` làm lộ đường găng mới qua `2.2.4`; `Crashing` dùng Colab Pro `200k` + Pair Work `khangdo9906 = 88.48% <= 100%`; `Kết hợp` rút về đúng `35 ngày`) tại `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2).
- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.
  - *Minh chứng:* Baseline `2026-12-07` – `2027-01-10` khớp với `5.0 tuần` đã cân bằng ở Task 03 và khớp `Due Date` của 5 Milestones (`M1: 2026-12-19`, `M2: 2027-01-05`, `M3: 2027-01-07`, `M4: 2027-01-07`, `M5: 2027-01-10`) tại `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 3).

## Nhóm D — Đồng bộ GitHub Projects và Kỷ luật Git
- [ ] **S13.** 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`.
  - *Cần hoàn tất:* PM & các thành viên cập nhật `Start Date`, `Target Date`, `Milestone Due Date` lên GitHub Project UI theo bảng Mục 3 của `03_bieu_do_gantt_va_toi_uu_tien_do.md`, gắn label `critical-path` (`#B60205`) cho 10 Issues găng (`#22`, `#23`, `#25`, `#27`, `#28`, `#30`, `#32`, `#34`, `#41`, `#42`) và chụp ảnh lưu vào `04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`.
- [ ] **S14.** 100% thành viên tự tham gia xây dựng/rá soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân.
  - *Cần hoàn tất:* 4 tài khoản (`vananh1412006`, `phuoc15`, `mthuan07`, `khangdo9906`) tự thực hiện `git commit` và `git push` trên nhánh `nhom03-66httt2` theo cú pháp `docs(nhom03-66httt2): [task04] ...`.
- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.
  - *Minh chứng:* Toàn bộ 4 tệp nằm trong `nhom03-66httt2/projects/01-nckh/04-lich-bieu-va-duong-gang/`, không chạm `main`, `README.md`, `.gitignore`, `_template_nhom/`.
