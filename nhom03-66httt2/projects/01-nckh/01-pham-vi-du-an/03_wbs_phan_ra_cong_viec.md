# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)

- **Tên dự án:** Quản lý khóa học online
- **Nhóm thực hiện:** Nhóm 03 (`nhom03-66httt2`) — Lớp 66HTTT2
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Người phụ trách tài liệu:** Nguyễn Cao Phước (MSV: `2451160816` — Vai trò: Dev)

---

## 1. Sơ đồ cây phân rã công việc (WBS 3 cấp)

Cấu trúc phân rã công việc được thiết kế theo **3 cấp**:
- **Cấp 1:** Toàn bộ dự án (`1.0`).
- **Cấp 2:** Các giai đoạn / hạng mục công việc chính (`1.1` – `1.6`).
- **Cấp 3:** Các gói công việc cụ thể — *Work Packages* (`1.1.1` – `1.6.3`) làm cơ sở lập lịch trình, gán trách nhiệm RACI và nghiệm thu.

```text
1.0 Dự án Quản lý khóa học online
├── 1.1 Khởi tạo và Lập kế hoạch dự án
│   ├── 1.1.1 Thành lập nhóm, phân công vai trò và thiết lập kho GitHub
│   ├── 1.1.2 Xác định tổng quan, mục tiêu SMART và các bên liên quan
│   ├── 1.1.3 Xây dựng tuyên bố phạm vi dự án (In-Scope / Out-of-Scope)
│   ├── 1.1.4 Xây dựng cấu trúc phân rã công việc (WBS) và ma trận RACI
│   └── 1.1.5 Lập kế hoạch tiến độ, nhân lực và sổ đăng ký rủi ro
├── 1.2 Khảo sát và Phân tích yêu cầu
│   ├── 1.2.1 Khảo sát nghiệp vụ quản lý khóa học online
│   ├── 1.2.2 Đặc tả yêu cầu chức năng và phi chức năng (SRS)
│   └── 1.2.3 Xây dựng sơ đồ Use Case và luồng nghiệp vụ 3 vai trò
├── 1.3 Thiết kế hệ thống và Cơ sở dữ liệu
│   ├── 1.3.1 Thiết kế kiến trúc tổng thể và cấu trúc API
│   ├── 1.3.2 Thiết kế mô hình dữ liệu (ERD) và lược đồ CSDL quan hệ
│   └── 1.3.3 Thiết kế giao diện mẫu (Wireframe/UI) cho Học viên, Giảng viên, Admin
├── 1.4 Phát triển chức năng hệ thống (MVP)
│   ├── 1.4.1 Xây dựng CSDL, dữ liệu mẫu (Seed) và module xác thực/phân quyền
│   ├── 1.4.2 Phát triển phân hệ Giảng viên (khóa học, chương, bài học, quiz)
│   ├── 1.4.3 Phát triển phân hệ Học viên (tìm kiếm, đăng ký, học bài, tiến độ, làm quiz)
│   └── 1.4.4 Phát triển phân hệ Quản trị viên (danh mục, người dùng, duyệt khóa học, thống kê)
├── 1.5 Kiểm thử và Đảm bảo chất lượng
│   ├── 1.5.1 Lập kế hoạch kiểm thử và viết bộ Test Cases
│   ├── 1.5.2 Thực thi kiểm thử chức năng, phân quyền và ghi nhận lỗi
│   └── 1.5.3 Sửa lỗi, kiểm thử hồi quy và kiểm thử chấp nhận nội bộ (UAT)
└── 1.6 Triển khai, Nghiệm thu và Tổng kết
    ├── 1.6.1 Đóng gói mã nguồn và hoàn thiện hướng dẫn cài đặt (README.md)
    ├── 1.6.2 Biên soạn báo cáo tổng kết đồ án và slide thuyết trình
    └── 1.6.3 Nghiệm thu nội bộ, tạo Pull Request nộp bài và bảo vệ dự án
```

---

## 2. Từ điển WBS (WBS Dictionary)

| Mã WBS | Giai đoạn (Cấp 2) | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến |
| :-: | :--- | :--- | :--- | :--- |
| **1.1.1** | 1.1 Khởi tạo & Lập kế hoạch | Thành lập nhóm, phân công vai trò và thiết lập kho GitHub | Thống nhất đề tài, phân vai PM/BA/Dev/QA, Fork kho lưu trữ, tạo nhánh `nhom03-66httt2`, cấp quyền Collaborator và hoàn thiện `danhsachnhom.md`. | Nhánh `nhom03-66httt2` hoạt động và tệp `danhsachnhom.md` hoàn chỉnh. |
| **1.1.2** | 1.1 Khởi tạo & Lập kế hoạch | Xác định tổng quan, mục tiêu SMART và các bên liên quan | Phân tích bối cảnh bài toán học trực tuyến, xây dựng 4 mục tiêu SMART, sản phẩm cốt lõi và bảng phân tích các bên liên quan (Stakeholders). | Tệp `01_tong_quan_va_muc_tieu.md`. |
| **1.1.3** | 1.1 Khởi tạo & Lập kế hoạch | Xây dựng tuyên bố phạm vi dự án | Liệt kê danh mục sản phẩm bàn giao (`DEL-01`–`DEL-07`), tiêu chí nghiệm thu, ranh giới In-Scope/Out-of-Scope, giả định và ràng buộc. | Tệp `02_tuyen_bo_pham_vi.md`. |
| **1.1.4** | 1.1 Khởi tạo & Lập kế hoạch | Xây dựng WBS và ma trận RACI | Phân rã toàn bộ dự án thành cây WBS 3 cấp, lập từ điển WBS, ánh xạ ma trận RACI cho 4 thành viên và thiết lập quy trình kiểm soát thay đổi phạm vi. | Các tệp `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md`. |
| **1.1.5** | 1.1 Khởi tạo & Lập kế hoạch | Lập kế hoạch tiến độ, nhân lực và sổ đăng ký rủi ro | Ước lượng thời gian từng gói WBS, vẽ biểu đồ Gantt, phân bổ nguồn lực theo tuần và nhận diện các rủi ro kỹ thuật/tiến độ kèm phương án ứng phó. | Tài liệu kế hoạch tiến độ (Gantt) và Sổ đăng ký rủi ro (Risk Register). |
| **1.2.1** | 1.2 Khảo sát & Phân tích yêu cầu | Khảo sát nghiệp vụ quản lý khóa học online | Tham khảo các nền tảng E-learning phổ biến để chuẩn hóa quy trình tạo khóa học, duyệt khóa học, ghi danh học viên, chấm bài quiz và tính tiến độ. | Biên bản tổng hợp kết quả khảo sát nghiệp vụ. |
| **1.2.2** | 1.2 Khảo sát & Phân tích yêu cầu | Đặc tả yêu cầu chức năng và phi chức năng (SRS) | Chi tiết hóa các yêu cầu cho 3 phân hệ (Học viên, Giảng viên, Admin) và các yêu cầu về hiệu năng, bảo mật mật khẩu, tính dễ sử dụng. | Tài liệu đặc tả yêu cầu phần mềm (SRS tóm tắt). |
| **1.2.3** | 1.2 Khảo sát & Phân tích yêu cầu | Xây dựng sơ đồ Use Case và luồng nghiệp vụ 3 vai trò | Vẽ sơ đồ Use Case tổng quát/chi tiết và mô tả luồng hoạt động (Activity/Sequence) cho các kịch bản chính như đăng ký học, làm bài kiểm tra, duyệt khóa học. | Bộ sơ đồ Use Case và mô tả kịch bản nghiệp vụ. |
| **1.3.1** | 1.3 Thiết kế hệ thống & CSDL | Thiết kế kiến trúc tổng thể và cấu trúc API | Lựa chọn stack công nghệ phù hợp, thiết kế kiến trúc phân tầng (Frontend – Backend API – Database) và danh sách các endpoint RESTful API chính. | Tài liệu thiết kế kiến trúc & danh mục API. |
| **1.3.2** | 1.3 Thiết kế hệ thống & CSDL | Thiết kế mô hình dữ liệu (ERD) và lược đồ CSDL | Xây dựng sơ đồ thực thể kết hợp (ERD) gồm các bảng: `Users`, `Categories`, `Courses`, `Chapters`, `Lessons`, `Enrollments`, `LessonProgress`, `Quizzes`, `Questions`, `QuizAttempts`. | Sơ đồ ERD và script SQL khởi tạo bảng CSDL. |
| **1.3.3** | 1.3 Thiết kế hệ thống & CSDL | Thiết kế giao diện mẫu (Wireframe/UI) | Thiết kế bố cục các màn hình chính: Trang chủ/Tìm khóa học, Chi tiết khóa học, Giao diện học bài & làm quiz, Trang quản lý của Giảng viên và Dashboard Admin. | Bộ Wireframe / Mockup giao diện người dùng. |
| **1.4.1** | 1.4 Phát triển hệ thống (MVP) | Xây dựng CSDL, dữ liệu mẫu và module xác thực/phân quyền | Triển khai CSDL từ script SQL, tạo dữ liệu mẫu (seed), lập trình API + giao diện đăng ký, đăng nhập, mã hóa mật khẩu và middleware phân quyền 3 vai trò. | CSDL chạy ổn định và module Auth/RBAC hoạt động. |
| **1.4.2** | 1.4 Phát triển hệ thống (MVP) | Phát triển phân hệ Giảng viên | Lập trình các chức năng tạo/sửa khóa học, thêm chương và bài học (gắn video/tài liệu), tạo bộ câu hỏi trắc nghiệm và xem thống kê học viên của khóa học. | Phân hệ Giảng viên hoàn chỉnh và tích hợp API thành công. |
| **1.4.3** | 1.4 Phát triển hệ thống (MVP) | Phát triển phân hệ Học viên | Lập trình trang duyệt/tìm kiếm khóa học, nút đăng ký học, giao diện xem bài học, đánh dấu hoàn thành bài để tính % tiến độ và làm bài quiz tự chấm điểm. | Phân hệ Học viên hoàn chỉnh, cập nhật tiến độ và điểm số chính xác. |
| **1.4.4** | 1.4 Phát triển hệ thống (MVP) | Phát triển phân hệ Quản trị viên (Admin) | Lập trình trang quản lý danh mục khóa học, quản lý/khóa/phân quyền tài khoản, phê duyệt hoặc từ chối khóa học và bảng thống kê tổng quan hệ thống. | Phân hệ Admin hoàn chỉnh, kiểm duyệt được khóa học thực tế. |
| **1.5.1** | 1.5 Kiểm thử & Đảm bảo chất lượng | Lập kế hoạch kiểm thử và viết bộ Test Cases | Dựa trên tiêu chí nghiệm thu (`02_tuyen_bo_pham_vi.md`) và SRS để viết kịch bản kiểm thử cho từng chức năng (happy case, validation, phân quyền). | Kế hoạch kiểm thử và bảng danh sách Test Cases. |
| **1.5.2** | 1.5 Kiểm thử & Đảm bảo chất lượng | Thực thi kiểm thử chức năng, phân quyền và ghi nhận lỗi | Chạy toàn bộ Test Cases trên hệ thống tích hợp, ghi nhận kết quả Pass/Fail và lập danh sách lỗi (Bug Log) kèm mức độ nghiêm trọng. | Báo cáo kết quả kiểm thử vòng 1 và Bug Log. |
| **1.5.3** | 1.5 Kiểm thử & Đảm bảo chất lượng | Sửa lỗi, kiểm thử hồi quy và kiểm thử chấp nhận nội bộ (UAT) | Dev khắc phục các lỗi đã ghi nhận, QA kiểm thử lại (Regression Testing) và cả nhóm rà soát UAT theo tiêu chí nghiệm thu dự án. | Báo cáo kiểm thử cuối cùng (`>= 95%` pass, `0` lỗi Critical). |
| **1.6.1** | 1.6 Triển khai, Nghiệm thu & Tổng kết | Đóng gói mã nguồn và hoàn thiện hướng dẫn cài đặt | Làm sạch mã nguồn, kiểm tra `.gitignore` (không đưa `node_modules/`, `.env`, tệp rác lên repo), viết hướng dẫn cài đặt và chạy demo chi tiết. | Mã nguồn sạch trên nhánh `nhom03-66httt2` và `README.md` hướng dẫn chạy. |
| **1.6.2** | 1.6 Triển khai, Nghiệm thu & Tổng kết | Biên soạn báo cáo tổng kết đồ án và slide thuyết trình | Tổng hợp toàn bộ hồ sơ QLDA, kết quả sản phẩm, bài học kinh nghiệm vào báo cáo tổng kết và thiết kế slide trình bày trước giảng viên. | Tệp báo cáo tổng kết và slide thuyết trình. 
| **1.6.3** | 1.6 Triển khai, Nghiệm thu & Tổng kết | Nghiệm thu nội bộ, tạo Pull Request nộp bài và bảo vệ dự án | Rà soát toàn bộ checklist nộp bài, mở Pull Request từ nhánh `nhom03-66httt2` về kho gốc (khi giảng viên yêu cầu) và demo bảo vệ đồ án.  Pull Request hợp lệ và hoàn tất nghiệm thu học phần. 
Updated WBS