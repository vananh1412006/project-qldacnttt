````markdown
# CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG & NGUỒN LỰC (15 TIÊU CHÍ)


## Nhóm A — Phạm vi và độ bao phủ
- [x] **C01.** 100% WBS Cấp 3 In-Scope và Issue tương ứng có dòng ước lượng.  
  *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (mục 2) ước lượng đủ 21 gói `REQ-01`–`REQ-21` ứng với Issues `#22`–`#42`[cite: 16].
- [x] **C02.** Đủ họp, làm sạch dữ liệu, tích hợp, test, bug fixing, báo cáo và slide.  
  *Minh chứng:* Bao phủ tiền xử lý/làm sạch dữ liệu (`#25`), đánh giá & kiểm thử thực tế (`#32`–`#35`), tích hợp API & Web demo (`#36`–`#40`), đóng gói (`#41`), báo cáo & slide (`#42`), cùng `Contingency Reserve` 15% cho bug fixing/họp điều phối[cite: 16].
- [x] **C03.** Không ước lượng Out-of-Scope.  
  *Minh chứng:* Chỉ tính 21 yêu cầu In-Scope (`REQ-01`–`REQ-21`), loại trừ hoàn toàn `REQ-22`–`REQ-24`[cite: 16].
- [x] **C04.** Có đủ nhân lực và 3 nhóm nguồn lực phi nhân sự.  
  *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (mục 2, 3, 5) và `02_bang_uoc_luong_pert_wbs.md` (mục 4) có đủ Nhân lực, Hạ tầng/thiết bị, Phần mềm/API/dữ liệu và Ngân sách/dự phòng[cite: 16].

## Nhóm B — Phương pháp và độ tin cậy
- [x] **C05.** PERT có `O <= M <= P`, `E` và `sigma` đúng công thức.  
  *Minh chứng:* Toàn bộ 21 dòng ở `02_bang_uoc_luong_pert_wbs.md` thỏa mãn $O \le M \le P$, $E = (O + 4M + P)/6$ và $\sigma = (P - O)/6$ làm tròn 2 chữ số thập phân[cite: 16].
- [x] **C06.** Gói `sigma` lớn được cảnh báo rủi ro.  
  *Minh chứng:* Các gói có độ bất định cao (`#28`, `#30`, `#35`, `#37`, `#39`, `#42`) được nêu rõ trong mục 3 của `02_bang_uoc_luong_pert_wbs.md`[cite: 16].
- [x] **C07.** Có `Basis of Estimates` thực tế.  
  *Minh chứng:* Cột `Basis of Estimates` trong `02_bang_uoc_luong_pert_wbs.md` (mục 2) nêu rõ đầu việc kỹ thuật, số bước/thành phần và phạm vi kiểm thử của từng gói[cite: 16].
- [x] **C08.** Tính `Focus Factor` `0.70–0.80` và `Contingency Reserve` `10%–20%`.  
  *Minh chứng:* Dùng `Focus Factor = 0.75` (`01_co_cau_va_nang_luc_nguon_luc.md`, mục 3) và `Contingency Reserve = 15%` (`02_bang_uoc_luong_pert_wbs.md`, mục 3)[cite: 16].

## Nhóm C — Capacity và khả thi
- [x] **C09.** `Available Hours` đã trừ lịch học, thi và việc cá nhân.  
  *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (mục 3) tính trên quỹ giờ rảnh thực tế sau lịch học/thi và nhân với `Focus Factor = 0.75`[cite: 16].
- [x] **C10.** Không quá tải sau cân bằng; chênh lệch tải hợp lý.  
  *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (mục 2) điều chuyển các gói quá tải của `phuoc15` sang các thành viên khác và cập nhật ngày trên Project/Roadmap[cite: 16].
- [x] **C11.** Có `Skill Matrix`, `Skill Gap`, `SPOF` và biện pháp khắc phục.  
  *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (mục 4) chấm thang `1–5` cho 4 thành viên, chỉ ra Skill Gap & SPOF và phương án Pair Work / backup / trích giờ học[cite: 16].
- [x] **C12.** Dữ liệu, phần cứng/Cloud và ngân sách đều có phương án khả thi.  
  *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (mục 3) trả lời đầy đủ 5 câu hỏi đánh giá khả thi kèm dẫn chứng tài liệu và Issue[cite: 16].

## Nhóm D — GitHub và Git
- [ ] **C13.** `Estimate` và ngày trên Project khớp PERT sau cân bằng.  
  *Minh chứng / Cần kiểm tra:* Đối chiếu cột `Estimate`, `Start Date`, `Target Date` trên GitHub Project `[QLDACNTT]03-66httt2-phân loại cảm xúc qua giọng nói` và comment cập nhật trên từng Issue đã sửa[cite: 16].
- [ ] **C14.** 100% thành viên tự cập nhật phần việc và có commit `[task03]`.  
  *Minh chứng / Cần kiểm tra:* Kiểm tra lịch sử commit trên nhánh nhóm (`nhom03-66httt2`) để xác nhận cả 4 thành viên đều có commit theo chuẩn `docs(nhom03-66httt2): [task03] ...`[cite: 16].
- [x] **C15.** Không dùng `main`, không sửa tệp gốc, không commit tệp rác.  
  *Minh chứng:* Thực hiện trên nhánh riêng của nhóm trong kho Fork, đặt đúng 4 file `.md` vào `nhom03-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/`[cite: 15, 16].
````[cite: 16]
