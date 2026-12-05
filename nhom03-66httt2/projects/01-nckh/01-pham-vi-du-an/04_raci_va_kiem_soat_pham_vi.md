# 04. MA TRẬN TRÁCH NHIỆM RACI VÀ KIỂM SOÁT PHẠM VI

- **Tên dự án:** Quản lý khóa học online
- **Nhóm thực hiện:** Nhóm 03 (`nhom03-66httt2`) — Lớp 66HTTT2
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Người phụ trách tài liệu:** Đỗ Gia Khang (MSV: `2451160795` — Vai trò: QA)

---

## 1. Ma trận phân công trách nhiệm (RACI Matrix)

### 1.1. Quy ước ký hiệu RACI
- **R (Responsible — Người thực hiện):** Trực tiếp thực hiện công việc và tạo ra sản phẩm đầu ra. Mỗi gói công việc có ít nhất một `R`.
- **A (Accountable — Người chịu trách nhiệm cuối cùng / Phê duyệt):** Người chịu trách nhiệm nghiệm thu kết quả cuối cùng của gói công việc và ra quyết định phê duyệt. **Mỗi gói công việc chỉ có duy nhất một `A`** (trường hợp người phê duyệt đồng thời trực tiếp thực hiện chính gói đó được ký hiệu là `A/R`).
- **C (Consulted — Người được tham vấn):** Đóng góp ý kiến chuyên môn, cung cấp thông tin đầu vào trước khi hoàn thiện sản phẩm (trao đổi hai chiều).
- **I (Informed — Người được thông báo):** Được cập nhật tiến độ hoặc kết quả sau khi công việc hoàn thành (thông tin một chiều).

### 1.2. Bảng ánh xạ RACI theo toàn bộ WBS (Cấp 3)

| Mã WBS | Gói công việc | Ngô Vân Anh<br>(PM — 2451160743) | Nguyễn Minh Thuận<br>(BA — 2451160833) | Nguyễn Cao Phước<br>(Dev — 2451160816) | Đỗ Gia Khang<br>(QA — 2451160795) |
| :-: | :--- | :---: | :---: | :---: | :---: |
| **1.1.1** | Thành lập nhóm, phân công vai trò và thiết lập kho GitHub | **A/R** | C | I | I |
| **1.1.2** | Xác định tổng quan, mục tiêu SMART và các bên liên quan | **A/R** | C | C | I |
| **1.1.3** | Xây dựng tuyên bố phạm vi dự án (`02_tuyen_bo_pham_vi.md`) | **A** | **R** | C | C |
| **1.1.4** | Xây dựng WBS (`03_wbs_phan_ra_cong_viec.md`) và RACI (`04_...`) | **A** | C | **R** | **R** |
| **1.1.5** | Lập kế hoạch tiến độ, nhân lực và sổ đăng ký rủi ro | **A/R** | C | C | C |
| **1.2.1** | Khảo sát nghiệp vụ quản lý khóa học online | **A** | **R** | C | I |
| **1.2.2** | Đặc tả yêu cầu chức năng và phi chức năng (SRS) | **A** | **R** | C | C |
| **1.2.3** | Xây dựng sơ đồ Use Case và luồng nghiệp vụ 3 vai trò | **A** | **R** | C | C |
| **1.3.1** | Thiết kế kiến trúc tổng thể và cấu trúc API | **A** | C | **R** | I |
| **1.3.2** | Thiết kế mô hình dữ liệu (ERD) và lược đồ CSDL | **A** | C | **R** | C |
| **1.3.3** | Thiết kế giao diện mẫu (Wireframe/UI) | **A** | **R** | C | C |
| **1.4.1** | Xây dựng CSDL, dữ liệu mẫu và module xác thực/phân quyền | **A** | I | **R** | C |
| **1.4.2** | Phát triển phân hệ Giảng viên | **A** | C | **R** | I |
| **1.4.3** | Phát triển phân hệ Học viên | **A** | C | **R** | I |
| **1.4.4** | Phát triển phân hệ Quản trị viên (Admin) | **A** | C | **R** | I |
| **1.5.1** | Lập kế hoạch kiểm thử và viết bộ Test Cases | I | C | I | **A/R** |
| **1.5.2** | Thực thi kiểm thử chức năng, phân quyền và ghi nhận lỗi | I | I | C | **A/R** |
| **1.5.3** | Sửa lỗi, kiểm thử hồi quy và kiểm thử chấp nhận nội bộ (UAT) | **A** | C | **R** | **R** |
| **1.6.1** | Đóng gói mã nguồn và hoàn thiện hướng dẫn cài đặt (`README.md`) | **A** | I | **R** | C |
| **1.6.2** | Biên soạn báo cáo tổng kết đồ án và slide thuyết trình | **A/R** | **R** | C | C |
| **1.6.3** | Nghiệm thu nội bộ, tạo Pull Request nộp bài và bảo vệ dự án | **A/R** | **R** | **R** | **R** |

> **Ghi chú phân công Task 01 (gói `1.1.4`):** Trong giai đoạn Nhiệm vụ 01, Nguyễn Cao Phước phụ trách chính tệp `03_wbs_phan_ra_cong_viec.md`, Đỗ Gia Khang phụ trách chính tệp `04_raci_va_kiem_soat_pham_vi.md`, dưới sự điều phối và phê duyệt của PM Ngô Vân Anh.

---

## 2. Quy trình kiểm soát thay đổi phạm vi (Scope Change Control Process)

Mọi thay đổi liên quan đến tính năng hệ thống, cấu trúc dữ liệu, tiêu chí nghiệm thu hoặc tài liệu cơ sở đã thống nhất trong `02_tuyen_bo_pham_vi.md` và `03_wbs_phan_ra_cong_viec.md` đều phải tuân theo quy trình quản lý thay đổi (Change Request — CR) nhằm ngăn chặn *Scope Creep*.

### 2.1. Luồng xử lý yêu cầu thay đổi

```text
[1. Đề xuất CR] ──> [2. Đánh giá tác động] ──> [3. Xem xét & Phê duyệt]
                                                       │
                          ┌────────────────────────────┴────────────────────────────┐
                          ▼ (Từ chối / Hoãn sang phase sau)                         ▼ (Phê duyệt)
               [Lưu nhật ký CR & Giữ nguyên Baseline]                  [4. Cập nhật Baseline & Thông báo]
                                                                                    │
                                                                                    ▼
                                                                       [5. Thực thi & Kiểm thử nghiệm thu]
```

### 2.2. Mô tả chi tiết các bước thực hiện

| Bước | Tên bước | Người thực hiện | Nội dung công việc & Quy tắc quyết định |
| :-: | :--- | :--- | :--- |
| **Bước 1** | **Tiếp nhận & Đề xuất thay đổi (Change Request)** | Bất kỳ thành viên nào trong nhóm hoặc theo góp ý từ GVHD | Người đề xuất lập **Phiếu yêu cầu thay đổi (CR)** ghi rõ: nội dung cần thêm/bớt/sửa, lý do thay đổi và mức độ ưu tiên. |
| **Bước 2** | **Phân tích & Đánh giá tác động (Impact Analysis)** | **BA** (Nguyễn Minh Thuận), **Dev** (Nguyễn Cao Phước), **QA** (Đỗ Gia Khang) | Đánh giá ảnh hưởng trên 4 khía cạnh:<br>1. **Phạm vi:** Có làm vượt khỏi ranh giới In-Scope hay không?<br>2. **Tiến độ:** Tăng/giảm bao nhiêu giờ công, có ảnh hưởng mốc nộp bài không?<br>3. **Kỹ thuật/CSDL:** Có phải sửa lược đồ ERD hoặc API đã viết không?<br>4. **Chất lượng:** Phát sinh thêm bao nhiêu Test Cases và rủi ro lỗi hồi quy? |
| **Bước 3** | **Thẩm định & Phê duyệt (Approval)** | **PM** (Ngô Vân Anh) chủ trì; xin ý kiến **GVHD** nếu thay đổi lớn | - **Thay đổi nhỏ** (không trễ hạn, không phá vỡ kiến trúc): PM phê duyệt sau khi thống nhất với Dev/QA.<br>- **Thay đổi lớn** (thay đổi đề tài, thêm/bớt module lớn, ảnh hưởng mốc nghiệm thu): Phải họp cả nhóm và xin xác nhận của **TS. Đỗ Oanh Cường**.<br>- Nếu tác động vượt quá khả năng thời gian còn lại, CR bị **Từ chối** hoặc chuyển vào danh mục *Định hướng phát triển tương lai (Out-of-Scope)*. |
| **Bước 4** | **Cập nhật tài liệu Baseline & Thông báo** | **PM** & **BA** | Sau khi CR được duyệt: cập nhật lại `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, bảng RACI (nếu có gói việc mới), cập nhật nhật ký thay đổi và thông báo tới toàn bộ 4 thành viên. |
| **Bước 5** | **Thực thi, Kiểm thử & Đóng CR** | **Dev** & **QA** | Dev thực hiện thay đổi trên nhánh `nhom03-66httt2` (commit rõ ràng), QA cập nhật Test Cases tương ứng và kiểm thử lại trước khi đóng CR. |

---

## 3. Biểu mẫu Phiếu yêu cầu thay đổi phạm vi (Change Request Form)

Khi phát sinh đề xuất thay đổi trong quá trình làm dự án, nhóm sử dụng mẫu chuẩn dưới đây (lưu tại nhật ký thay đổi hoặc GitHub Issue):

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CR)
- **Mã CR:** CR-XXX
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ tên - Vai trò]
- **Hạng mục WBS / Sản phẩm liên quan:** [Ví dụ: 1.4.3 / DEL-05]

1. **Mô tả thay đổi đề xuất:**
   [Mô tả cụ thể nội dung thêm mới, chỉnh sửa hoặc loại bỏ]

2. **Lý do cần thay đổi:**
   [Nêu rõ nguyên nhân từ góp ý GVHD, lỗi phát hiện, hay thay đổi nghiệp vụ]

3. **Đánh giá tác động:**
   - Tác động đến Phạm vi (In-Scope / Out-of-Scope): ...
   - Tác động đến Tiến độ (ước lượng số giờ/ngày công): ...
   - Tác động đến Kỹ thuật / CSDL / Kiểm thử: ...

4. **Quyết định phê duyệt:**
   - [ ] Phê duyệt (Approved)
   - [ ] Từ chối (Rejected)
   - [ ] Hoãn sang giai đoạn sau (Deferred)
- **Người phê duyệt:** [PM / GVHD] — **Ngày duyệt:** DD/MM/YYYY
```
