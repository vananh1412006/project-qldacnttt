# CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG & NGUỒN LỰC (15 TIÊU CHÍ)

## Nhóm A — Phạm vi và độ bao phủ
- [x] **C01.** 100% WBS Cấp 3 In-Scope (`REQ-01`–`REQ-21`, `#22`–`#42`) có dòng ước lượng (`02_bang_uoc_luong_pert_wbs.md`, mục 2).
- [x] **C02.** Bao phủ tiền xử lý/làm sạch, đánh giá, tích hợp API/Web, đóng gói, báo cáo/slide & dự phòng (`#25`, `#32`–`#42`, Contingency 15%).
- [x] **C03.** Không đưa Out-of-Scope (`REQ-22`–`REQ-24`) vào ước lượng.
- [x] **C04.** Đủ 4 nhóm RBS (nhân lực, hạ tầng, phần mềm/dữ liệu, ngân sách/dự phòng).

## Nhóm B — Phương pháp và độ tin cậy
- [x] **C05.** PERT thỏa mãn `O <= M <= P`, `E` và `sigma` đúng công thức.
- [x] **C06.** Đã cảnh báo các gói có `sigma` lớn (`#28`, `#30`, `#35`, `#36`, `#37`, `#39`, `#42`).
- [x] **C07.** Có `Basis of Estimates` cụ thể cho từng gói.
- [x] **C08.** Dùng `Focus Factor = 0.75` và `Contingency Reserve = 15%`.

## Nhóm C — Capacity và khả thi
- [x] **C09.** `Available Hours` tính sau lịch học/thi và nhân `Focus Factor`.
- [ ] **C10.** *Cần chốt thêm với thầy:* Tổng `E` thực tế `257.50h` cao hơn quỹ giờ `252.00h` ở mốc `3.5` tuần quy đổi, nên `phuoc15` vẫn cần điều chỉnh lịch/tăng capacity để đạt `<= 100%` tuyệt đối.
- [x] **C11.** Có `Skill Matrix`, `Skill Gap`, `SPOF` và biện pháp Pair Work/backup.
- [x] **C12.** Đánh giá đầy đủ khả thi dataset, GPU, ngân sách (`450.000 VNĐ`) và fallback.

## Nhóm D — GitHub và Git
- [ ] **C13.** Cập nhật lại `Estimate` / `Start Date` / `Target Date` trên GitHub Project & comment trên các Issue điều chuyển.
- [ ] **C14.** 100% thành viên có commit `[task03]` theo chuẩn `docs(nhom03-66httt2): [task03] ...`.
- [x] **C15.** Làm trên nhánh riêng của nhóm, không commit trực tiếp lên `main`.
