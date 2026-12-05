# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN

- **Tên đề tài:** Quản lý khóa học online
- **Nhóm thực hiện:** Nhóm 03 (`nhom03-66httt2`) — Lớp 66HTTT2
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Người phụ trách tài liệu:** Ngô Vân Anh (MSV: `2451160743` — Vai trò: PM)

---

## 1. Bối cảnh và bài toán thực tiễn cần giải quyết

### 1.1. Bối cảnh
Trong bối cảnh chuyển đổi số giáo dục phát triển mạnh mẽ, nhu cầu học tập và đào tạo trực tuyến (E-learning) ngày càng gia tăng ở các trường đại học, trung tâm đào tạo và cộng đồng người học tự do. Sinh viên và người học không chỉ học qua bài giảng trực tiếp trên lớp mà còn cần một nền tảng tập trung để đăng ký khóa học, theo dõi video/tài liệu học tập, làm bài kiểm tra đánh giá và tra cứu tiến độ học tập mọi lúc, mọi nơi.

Tuy nhiên, tại nhiều đơn vị đào tạo quy mô vừa và nhỏ hoặc các nhóm giảng dạy chuyên đề, việc tổ chức khóa học online vẫn còn rời rạc qua nhiều công cụ khác nhau (gửi tài liệu qua Google Drive/Zalo, điểm danh trên bảng tính, giao bài tập qua biểu mẫu riêng lẻ), dẫn đến thiếu đồng bộ dữ liệu và khó theo dõi hiệu quả học tập.

### 1.2. Bài toán thực tiễn cần giải quyết
Dự án **Quản lý khóa học online** được triển khai nhằm giải quyết các vấn đề cốt lõi sau:
1. **Quản lý tập trung nội dung đào tạo:** Chuẩn hóa cấu trúc khóa học theo chương, bài học, học liệu (video, slide, tài liệu PDF) và bài kiểm tra trắc nghiệm thay vì phân tán trên nhiều nền tảng.
2. **Theo dõi tiến độ học tập minh bạch:** Tự động ghi nhận tỷ lệ hoàn thành bài học, lịch sử làm bài kiểm tra và kết quả học tập của từng học viên theo thời gian thực.
3. **Phân quyền rõ ràng theo vai trò:** Tách biệt luồng nghiệp vụ cho **Học viên** (tìm kiếm, đăng ký, học tập, làm bài kiểm tra), **Giảng viên** (tạo và cập nhật nội dung khóa học, xem thống kê học viên) và **Quản trị viên** (quản lý người dùng, phê duyệt khóa học, giám sát vận hành hệ thống).
4. **Chuẩn hóa quy trình quản lý dự án CNTT:** Áp dụng bài bản các chuẩn quản lý dự án (xác định phạm vi, WBS, ma trận RACI, kiểm soát thay đổi, quản lý rủi ro và kiểm thử) xuyên suốt vòng đời phát triển hệ thống.

---

## 2. Mục tiêu dự án theo tiêu chí SMART

Mục tiêu tổng quát của dự án là thiết kế, xây dựng và nghiệm thu bộ hồ sơ quản lý dự án kèm hệ thống web **Quản lý khóa học online** (phiên bản MVP) đáp ứng đầy đủ các chức năng cốt lõi cho Học viên, Giảng viên và Quản trị viên trong khuôn khổ học phần Quản Lý Dự Án CNTT.

Các mục tiêu cụ thể được xác định theo 5 tiêu chí **SMART** (*Specific – Measurable – Achievable – Relevant – Time-bound*):

| Mã mục tiêu | Tên mục tiêu | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Phù hợp) | Time-bound (Thời hạn) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | Hoàn thiện hồ sơ phạm vi & kế hoạch dự án | Xây dựng đầy đủ tài liệu xác định phạm vi, WBS 3 cấp, ma trận RACI, quy trình kiểm soát thay đổi và kế hoạch triển khai. | 100% tài liệu phạm vi (4 tệp `.md`) đạt đủ tiêu chí nghiệm thu của giảng viên, 100% gói công việc WBS được gán RACI rõ ràng. | Thực hiện bởi 4 thành viên đã được phân công rõ vai trò PM/BA/Dev/QA. | Phù hợp trực tiếp với chuẩn đầu ra học phần QLDACNTT và định hướng NCKH. | Hoàn thành giai đoạn xác định phạm vi và lập kế hoạch trong 03 tuần đầu của học kỳ. |
| **OBJ-02** | Xây dựng hệ thống Web Quản lý khóa học online (MVP) | Phát triển 3 phân hệ: Học viên (đăng ký/học/làm quiz), Giảng viên (tạo khóa học/bài giảng/xem tiến độ), Quản trị viên (quản lý tài khoản/duyệt khóa học). | Hoàn thành 100% các module chức năng In-Scope (tối thiểu 12–15 chức năng cốt lõi); thời gian phản hồi API trung bình `< 2 giây` ở môi trường thử nghiệm. | Sử dụng stack công nghệ phổ biến mà thành viên đã có nền tảng (Web Frontend + Backend API + CSDL quan hệ). | Giải quyết đúng bài toán quản lý khóa học tập trung và theo dõi tiến độ học viên. | Hoàn thành lập trình và tích hợp trước tuần thứ 10 của dự án. |
| **OBJ-03** | Đảm bảo chất lượng & kiểm thử hệ thống | Thiết kế bộ Test Cases cho toàn bộ chức năng chính, thực hiện kiểm thử chức năng và kiểm thử chấp nhận (UAT) nội bộ. | Đạt tỷ lệ Test Case pass `>= 95%`; `0` lỗi mức độ Nghiêm trọng (Critical/Blocker) còn tồn đọng khi bàn giao. | Đội ngũ có QA chuyên trách phối hợp cùng Dev sửa lỗi theo chu kỳ ngắn. | Đảm bảo sản phẩm chạy ổn định khi trình bày demo và nghiệm thu đồ án. | Hoàn tất kiểm thử và sửa lỗi trước tuần thứ 12 của dự án. |
| **OBJ-04** | Bàn giao, báo cáo & bảo vệ đồ án | Hoàn thiện báo cáo tổng kết, slide thuyết trình, hướng dẫn cài đặt và lưu trữ đầy đủ trên nhánh GitHub `nhom03-66httt2`. | Đủ 100% sản phẩm bàn giao trong danh mục; toàn bộ mã nguồn và tài liệu chạy được khi cài đặt theo hướng dẫn. | Được chuẩn bị song song trong suốt quá trình thực hiện dự án. | Đáp ứng yêu cầu đánh giá cuối kỳ học phần QLDACNTT của TS. Đỗ Oanh Cường. | Hoàn tất trước buổi báo cáo tổng kết cuối kỳ (tuần thứ 13–14). |

---

## 3. Sản phẩm cốt lõi dự kiến

1. **Bộ hồ sơ Quản lý dự án CNTT:**
   - Tài liệu xác định phạm vi dự án (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`).
   - Tài liệu phân tích thiết kế hệ thống (Sơ đồ Use Case, mô hình dữ liệu ERD, đặc tả API/chức năng).
   - Kế hoạch tiến độ, chi phí, nhân lực, sổ đăng ký rủi ro và báo cáo tổng kết.
2. **Hệ thống phần mềm Web Quản lý khóa học online (MVP):**
   - **Phân hệ Khách / Học viên:** Đăng ký/đăng nhập tài khoản, duyệt & tìm kiếm khóa học theo danh mục, đăng ký tham gia khóa học, xem nội dung bài học (video/tài liệu), đánh dấu hoàn thành bài học, làm bài kiểm tra trắc nghiệm và xem kết quả/tiến độ.
   - **Phân hệ Giảng viên:** Tạo và chỉnh sửa thông tin khóa học, quản lý cấu trúc chương – bài học, tải học liệu, tạo câu hỏi/bài kiểm tra trắc nghiệm, theo dõi danh sách và tiến độ học viên đăng ký khóa học của mình.
   - **Phân hệ Quản trị viên (Admin):** Quản lý danh mục khóa học, quản lý và phân quyền tài khoản (Học viên/Giảng viên/Admin), kiểm duyệt khóa học trước khi xuất bản, xem bảng thống kê tổng quan (số khóa học, số học viên, lượt đăng ký).
3. **Bộ tài liệu kiểm thử & triển khai:**
   - Danh sách Test Cases, báo cáo lỗi/kết quả kiểm thử, tệp `README.md` hướng dẫn cài đặt và chạy demo.

---

## 4. Danh sách các bên liên quan chính (Stakeholders)

| STT | Bên liên quan | Nhóm / Vai trò | Mối quan tâm & Kỳ vọng chính | Mức độ ảnh hưởng | Kênh tương tác |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn / Bên nghiệm thu | Định hướng chuyên môn, theo dõi tiến độ thực hiện đúng quy chuẩn Git/GitHub và đánh giá chất lượng hồ sơ dự án + sản phẩm. | Rất cao | Trên lớp học phần, GitHub Pull Request / Issues, báo cáo định kỳ |
| 2 | **Ngô Vân Anh** (`2451160743`) | Quản lý dự án (PM) — Nhóm 03 | Điều phối công việc đúng tiến độ, kiểm soát phạm vi và rủi ro, đảm bảo sự đóng góp đồng đều của các thành viên. | Cao | Họp nhóm hàng tuần, GitHub, Zalo/Chat nhóm |
| 3 | **Nguyễn Minh Thuận** (`2451160833`) | Phân tích nghiệp vụ (BA) — Nhóm 03 | Làm rõ yêu cầu chức năng/phi chức năng, ranh giới phạm vi In-Scope/Out-of-Scope và mô hình hóa nghiệp vụ chính xác. | Cao | Họp nhóm, tài liệu đặc tả & GitHub |
| 4 | **Nguyễn Cao Phước** (`2451160816`) | Lập trình viên (Dev) — Nhóm 03 | Thiết kế kiến trúc hệ thống, cơ sở dữ liệu khả thi, phát triển phần mềm ổn định đúng đặc tả và phân rã WBS. | Cao | GitHub repository, họp kỹ thuật nhóm |
| 5 | **Đỗ Gia Khang** (`2451160795`) | Kiểm thử & Đảm bảo chất lượng (QA) — Nhóm 03 | Kiểm tra tiêu chí nghiệm thu, viết và chạy Test Cases, giám sát RACI và quy trình kiểm soát thay đổi phạm vi. | Cao | GitHub, bảng theo dõi lỗi & biên bản kiểm thử |
| 6 | **Học viên (End-User)** | Người dùng cuối giả lập / đối tượng khảo sát | Giao diện dễ sử dụng, tìm và đăng ký khóa học nhanh, theo dõi tiến độ học tập và làm bài kiểm tra thuận tiện. | Trung bình | Khảo sát nhu cầu, kiểm thử UAT |
| 7 | **Giảng viên dạy khóa học (End-User)** | Người dùng cuối giả lập | Tạo khóa học, sắp xếp bài giảng, tạo bài kiểm tra dễ dàng và nắm bắt kịp thời tiến độ học viên. | Trung bình | Khảo sát nghiệp vụ, kiểm thử UAT |
| 8 | **Bộ môn / Khoa CNTT — ĐH Thủy lợi** | Đơn vị quản lý đào tạo | Đảm bảo đồ án học phần tuân thủ quy định học thuật và chuẩn đầu ra chương trình đào tạo HTTT. | Thấp – Trung bình | Quy định học phần của Khoa |
