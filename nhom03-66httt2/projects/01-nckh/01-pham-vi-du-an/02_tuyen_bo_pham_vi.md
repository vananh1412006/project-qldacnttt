# 02. TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

- **Tên dự án:** Quản lý khóa học online
- **Nhóm thực hiện:** Nhóm 03 (`nhom03-66httt2`) — Lớp 66HTTT2
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Người phụ trách tài liệu:** Nguyễn Minh Thuận (MSV: `2451160833` — Vai trò: BA)

---

## 1. Mục đích của tuyên bố phạm vi

Tài liệu này xác định ranh giới rõ ràng về các sản phẩm bàn giao, tiêu chí nghiệm thu, những hạng mục **nằm trong phạm vi (In-Scope)** và **ngoài phạm vi (Out-of-Scope)**, cùng các giả định và ràng buộc của dự án **Quản lý khóa học online**. Đây là cơ sở tham chiếu chính thức (Scope Baseline) giúp nhóm kiểm soát thay đổi và tránh tình trạng phình to phạm vi (*Scope Creep*).

---

## 2. Danh mục sản phẩm bàn giao (Deliverables) và Tiêu chí nghiệm thu (Acceptance Criteria)

| Mã SP | Tên sản phẩm bàn giao | Mô tả ngắn gọn | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :-: | :--- | :--- | :--- |
| **DEL-01** | Hồ sơ xác định phạm vi dự án | Bộ 4 tài liệu: Tổng quan & mục tiêu, Tuyên bố phạm vi, WBS 3 cấp & từ điển WBS, Ma trận RACI & kiểm soát phạm vi, kèm `danhsachnhom.md`. | - Đúng cấu trúc thư mục `nhom03-66httt2/projects/01-nckh/01-pham-vi-du-an/` trên nhánh `nhom03-66httt2`.<br>- Đầy đủ nội dung theo yêu cầu Nhiệm vụ 01, không còn nội dung giữ chỗ.<br>- WBS đạt tối thiểu 3 cấp và khớp 100% với ma trận RACI. |
| **DEL-02** | Tài liệu phân tích & thiết kế hệ thống | Tài liệu đặc tả yêu cầu (SRS tóm tắt), sơ đồ Use Case, thiết kế CSDL (ERD, danh sách bảng dữ liệu) và mô tả luồng màn hình chính. | - Mô tả đầy đủ 3 tác nhân (Học viên, Giảng viên, Quản trị viên).<br>- ERD chuẩn hóa tối thiểu dạng 3NF, thể hiện đủ thực thể: Người dùng, Khóa học, Danh mục, Chương/Bài học, Đăng ký học, Tiến độ, Bài kiểm tra/Câu hỏi, Kết quả.<br>- Được nhóm trưởng và Dev xác nhận tính khả thi triển khai. |
| **DEL-03** | Phân hệ xác thực & quản lý người dùng | Chức năng đăng ký, đăng nhập, đăng xuất, cập nhật hồ sơ cá nhân, đổi mật khẩu và phân quyền 3 vai trò. | - Người dùng đăng ký, đăng nhập thành công với mật khẩu được mã hóa (hash).<br>- Phân quyền đúng: Học viên không truy cập được trang quản trị/tạo khóa học; Giảng viên chỉ sửa được khóa học của mình.<br>- Kiểm tra hợp lệ dữ liệu đầu vào (email, mật khẩu rỗng/sai định dạng). |
| **DEL-04** | Phân hệ Quản lý khóa học & bài giảng (Giảng viên & Admin) | Tạo/sửa/ẩn khóa học, quản lý danh mục, quản lý cấu trúc chương – bài học, tải học liệu (link video/PDF), phê duyệt khóa học. | - Giảng viên tạo được khóa học mới gồm ít nhất 2 chương và 4 bài học.<br>- Admin xem được danh sách khóa học chờ duyệt và thực hiện duyệt/từ chối xuất bản.<br>- Dữ liệu thay đổi phản ánh chính xác trên giao diện người học sau khi lưu. |
| **DEL-05** | Phân hệ Học tập, theo dõi tiến độ & kiểm tra (Học viên) | Tìm kiếm/lọc khóa học, đăng ký khóa học, xem bài giảng, đánh dấu hoàn thành bài học, làm bài trắc nghiệm và xem điểm/tiến độ (%). | - Học viên tìm kiếm theo từ khóa/danh mục trả về kết quả chính xác.<br>- Khi hoàn thành bài học, phần trăm tiến độ khóa học tự động cập nhật đúng công thức.<br>- Bài kiểm tra trắc nghiệm chấm điểm tự động ngay khi nộp bài và lưu lịch sử điểm. |
| **DEL-06** | Bộ kịch bản kiểm thử & Báo cáo kiểm thử | Danh sách Test Cases cho các chức năng DEL-03 đến DEL-05 và báo cáo kết quả chạy kiểm thử, danh sách lỗi đã khắc phục. | - Bao phủ 100% các luồng nghiệp vụ chính (happy path & các trường hợp lỗi nhập liệu phổ biến).<br>- Tỷ lệ Test Case đạt `>= 95%`, `0` lỗi mức Critical/Blocker khi nghiệm thu. |
| **DEL-07** | Báo cáo tổng kết dự án, Slide & Hướng dẫn cài đặt | Báo cáo tổng kết quá trình quản lý và phát triển dự án, slide bảo vệ và hướng dẫn cài đặt/chạy mã nguồn (`README.md`). | - Báo cáo trình bày rõ tiến độ, rủi ro, kết quả đạt được.<br>- Giảng viên hoặc thành viên khác làm theo hướng dẫn cài đặt có thể khởi chạy được hệ thống trên máy cục bộ. |

---

## 3. Phân định phạm vi: Trong phạm vi (In-Scope) và Ngoài phạm vi (Out-of-Scope)

### 3.1. Trong phạm vi (In-Scope)
Dự án tập trung thực hiện các hạng mục sau:
1. **Quản lý dự án & tài liệu:**
   - Lập hồ sơ phạm vi, WBS, ma trận RACI, kế hoạch tiến độ, quản lý rủi ro, báo cáo tổng kết đồ án.
2. **Chức năng dành cho Khách & Học viên:**
   - Xem danh sách khóa học công khai, tìm kiếm theo tên khóa học, lọc theo danh mục/trình độ.
   - Đăng ký tài khoản, đăng nhập, đăng xuất, chỉnh sửa thông tin cá nhân cơ bản.
   - Đăng ký tham gia khóa học (miễn phí hoặc xác nhận ghi danh nội bộ).
   - Xem giao diện học tập: danh sách chương/bài học, xem video nhúng/học liệu đính kèm, đánh dấu hoàn thành bài học.
   - Làm bài kiểm tra trắc nghiệm cuối chương/cuối khóa có tính giờ cơ bản và xem điểm ngay sau khi nộp.
   - Theo dõi tiến độ hoàn thành từng khóa học (%) trên trang "Khóa học của tôi".
3. **Chức năng dành cho Giảng viên:**
   - Tạo mới, chỉnh sửa, gửi duyệt khóa học (tên, mô tả, ảnh bìa, danh mục, mục tiêu).
   - Thêm/sửa/xóa chương và bài học; gắn liên kết video hoặc tài liệu PDF.
   - Tạo ngân hàng câu hỏi trắc nghiệm và cấu hình bài kiểm tra gắn với khóa học.
   - Xem danh sách học viên đã ghi danh và tiến độ/điểm số của học viên trong khóa học mình phụ trách.
4. **Chức năng dành cho Quản trị viên (Admin):**
   - Quản lý danh mục khóa học (thêm, sửa, ẩn/xóa danh mục không sử dụng).
   - Quản lý tài khoản người dùng (xem danh sách, khóa/mở khóa tài khoản, cấp/chuyển vai trò Học viên/Giảng viên).
   - Kiểm duyệt khóa học do Giảng viên gửi lên (Duyệt xuất bản / Yêu cầu chỉnh sửa).
   - Xem bảng thống kê tổng quan: tổng số người dùng, tổng số khóa học, tổng lượt đăng ký.

### 3.2. Ngoài phạm vi (Out-of-Scope)
Để đảm bảo tính khả thi về thời gian và nguồn lực của đồ án môn học, các tính năng sau **không nằm trong phạm vi** thực hiện của phiên bản này:
1. **Thanh toán trực tuyến thương mại:** Không tích hợp cổng thanh toán ngân hàng thật (VNPay, MoMo, Stripe, PayPal), hóa đơn điện tử hay đối soát tài chính.
2. **Ứng dụng di động gốc (Native Mobile App):** Không phát triển ứng dụng iOS/Android riêng; hệ thống chỉ hỗ trợ trình duyệt web (responsive cơ bản trên máy tính và thiết bị di động).
3. **Học trực tuyến thời gian thực (Livestream / Video Call):** Không xây dựng hệ thống truyền phát video tương tác hai chiều (WebRTC, Zoom/Meet tích hợp sâu).
4. **Trí tuệ nhân tạo & Chấm bài tự luận:** Không xây dựng hệ thống AI gợi ý lộ trình học cá nhân hóa, chatbot gia sư AI hay chấm điểm bài tự luận tự động.
5. **Diễn đàn mạng xã hội & Thông báo đa kênh phức tạp:** Không xây dựng hệ thống chat thời gian thực P2P, thông báo SMS/Push Notification trên thiết bị di động.
6. **Vận hành hạ tầng Cloud quy mô lớn (High Availability):** Không yêu cầu triển khai đa vùng, CDN phát video chuyên dụng hay cân bằng tải chịu tải hàng chục nghìn người dùng đồng thời; sản phẩm được nghiệm thu trên môi trường cục bộ (localhost) hoặc triển khai thử nghiệm quy mô nhỏ.

---

## 4. Các giả định (Assumptions) và ràng buộc (Constraints)

### 4.1. Các giả định (Assumptions)
1. Tất cả 4 thành viên trong nhóm duy trì kết nối ổn định, sử dụng thành thạo các lệnh Git cơ bản (`pull`, `commit`, `push`) và tham gia họp nhóm định kỳ hàng tuần.
2. Giảng viên hướng dẫn cung cấp phản hồi kịp thời tại các mốc kiểm tra phạm vi, thiết kế và thử nghiệm sản phẩm.
3. Học liệu video trong giai đoạn demo có thể sử dụng liên kết video nhúng (ví dụ YouTube/Google Drive hoặc tệp mẫu dung lượng nhỏ) để không gây quá tải lưu trữ máy chủ cục bộ.
4. Dữ liệu người dùng và khóa học ban đầu được nhóm tạo dữ liệu mẫu (seed data) phục vụ kiểm thử và trình diễn.

### 4.2. Các ràng buộc (Constraints)

| Loại ràng buộc | Mô tả chi tiết |
| :--- | :--- |
| **Thời gian** | Dự án phải hoàn thành trọn vẹn trong thời lượng của học phần Quản Lý Dự Án CNTT (khoảng 12–14 tuần trong học kỳ), tuân thủ đúng các mốc nộp bài từng giai đoạn do giảng viên giao. |
| **Nhân lực** | Nhóm gồm đúng 4 sinh viên lớp 66HTTT2 (`Ngô Vân Anh - PM`, `Nguyễn Minh Thuận - BA`, `Nguyễn Cao Phước - Dev`, `Đỗ Gia Khang - QA`), mỗi thành viên đều phải kiêm nhiệm phối hợp công việc học tập các môn khác. |
| **Ngân sách / Hạ tầng** | Ngân sách triển khai bằng `0 VNĐ` (sử dụng công cụ mã nguồn mở, gói miễn phí GitHub, localhost hoặc dịch vụ hosting miễn phí nếu triển khai demo). Không đưa tệp nhị phân nặng, thư viện phụ thuộc (`node_modules/`, `vendor/`) lên kho GitHub. |
| **Công nghệ** | Sử dụng kiến trúc Web phổ thông dễ cài đặt và bảo trì (HTML/CSS/JS hoặc React/Vue cho Frontend, Node.js/PHP cho Backend, MySQL/PostgreSQL cho CSDL), tương thích chạy trên Windows/Linux mà không yêu cầu phần cứng đặc thù. |
| **Quy chuẩn nộp bài** | 100% tài liệu và mã nguồn phải đặt trong thư mục `nhom03-66httt2/` trên nhánh `nhom03-66httt2` của kho Fork; không chỉnh sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`) và không commit vào `main`. |
