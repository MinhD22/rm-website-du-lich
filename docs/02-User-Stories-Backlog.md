# Product Backlog – Epics & User Stories
## Dự án: Website Du Lịch VietTravel

Tài liệu này liệt kê toàn bộ **User Stories** được phân rã từ tài liệu SRS, kèm **Acceptance Criteria (Tiêu chí nghiệm thu)**, độ ưu tiên (**MoSCoW**), **Story Points** và **Milestone** để tạo trực tiếp thành **GitHub Issues**.

---

## Epic 1: Quản lý Tài khoản (`Sprint 1`)

### US-01: Đăng ký và Đăng nhập tài khoản (`FR-01`)
- **User Story:** Là một khách hàng mới, tôi muốn đăng ký tài khoản bằng email và đăng nhập vào hệ thống, để có thể đặt tour và lưu lại lịch sử chuyến đi của mình.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 1
- **Acceptance Criteria:**
  - [ ] Kiểm tra định dạng email hợp lệ và mật khẩu tối thiểu 8 ký tự (có chữ và số).
  - [ ] Báo lỗi rõ ràng nếu email đã tồn tại trong hệ thống.
  - [ ] Mật khẩu được băm (hash) trước khi lưu vào cơ sở dữ liệu.
  - [ ] Có chức năng "Quên mật khẩu" gửi link đặt lại mật khẩu qua email (hết hạn sau 15 phút).

### US-02: Cập nhật hồ sơ cá nhân & Danh sách yêu thích (`FR-02`)
- **User Story:** Là một khách hàng đã đăng nhập, tôi muốn chỉnh sửa thông tin cá nhân và lưu các tour yêu thích, để đặt tour nhanh hơn cho các lần sau.
- **Ưu tiên:** `Should-Have` | **Story Points:** 3 | **Milestone:** Sprint 1
- **Acceptance Criteria:**
  - [ ] Cho phép cập nhật họ tên, số điện thoại, ngày sinh, địa chỉ.
  - [ ] Cho phép thêm/bỏ tour khỏi danh sách yêu thích (Wishlist).
  - [ ] Hiển thị thông báo lưu thành công/thất bại rõ ràng.

---

## Epic 2: Khám phá & Tìm kiếm Tour (`Sprint 2`)

### US-03: Tìm kiếm và lọc tour theo nhiều tiêu chí (`FR-03`)
- **User Story:** Là một khách vãng lai, tôi muốn tìm kiếm tour theo điểm đến và lọc theo mức giá, số ngày đi, ngày khởi hành, để nhanh chóng tìm được tour phù hợp với ngân sách và lịch rảnh.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 2
- **Acceptance Criteria:**
  - [ ] Tìm kiếm không phân biệt chữ hoa/thường và hỗ trợ tiếng Việt có dấu/không dấu.
  - [ ] Kết hợp đồng thời nhiều bộ lọc (khoảng giá + điểm đến + thời lượng) mà không lỗi.
  - [ ] Có chức năng sắp xếp theo: Giá tăng dần, Giá giảm dần, Đánh giá cao nhất.
  - [ ] Hiển thị thông báo gợi ý khi không có kết quả phù hợp.

### US-04: Xem chi tiết lịch trình tour (`FR-04`)
- **User Story:** Là một khách hàng tiềm năng, tôi muốn xem đầy đủ hình ảnh, lịch trình từng ngày, giá vé và số chỗ còn trống của tour, để ra quyết định đặt tour.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 2
- **Acceptance Criteria:**
  - [ ] Hiển thị bộ sưu tập ảnh, giá người lớn/trẻ em, dịch vụ bao gồm & không bao gồm.
  - [ ] Hiển thị lịch trình chi tiết theo từng ngày (Ngày 1, Ngày 2...).
  - [ ] Hiển thị chính xác số chỗ còn trống theo từng ngày khởi hành.
  - [ ] Hiển thị danh sách đánh giá và điểm trung bình sao của tour.

---

## Epic 3: Đặt Tour, Thanh toán & Đánh giá (`Sprint 3`)

### US-05: Đặt tour trực tuyến (`FR-05`)
- **User Story:** Là một khách hàng, tôi muốn chọn ngày khởi hành, nhập số lượng hành khách và thông tin liên hệ để đặt tour, nhằm giữ chỗ cho chuyến đi của mình.
- **Ưu tiên:** `Must-Have` | **Story Points:** 8 | **Milestone:** Sprint 3
- **Acceptance Criteria:**
  - [ ] Không cho phép đặt vượt quá số chỗ còn trống của ngày khởi hành đã chọn.
  - [ ] Tự động tính tổng tiền = (Số người lớn × Giá người lớn) + (Số trẻ em × Giá trẻ em).
  - [ ] Bắt buộc nhập đầy đủ họ tên, số điện thoại và email người liên hệ.
  - [ ] Tạo đơn ở trạng thái `Chờ thanh toán` và tạm giữ chỗ trong 15 phút.

### US-06: Thanh toán trực tuyến & Nhận vé điện tử (`FR-06`, `FR-07`)
- **User Story:** Là một khách hàng, tôi muốn thanh toán đơn đặt tour qua cổng thanh toán trực tuyến và nhận email xác nhận, để yên tâm rằng chỗ của tôi đã được đảm bảo.
- **Ưu tiên:** `Must-Have` | **Story Points:** 8 | **Milestone:** Sprint 3
- **Acceptance Criteria:**
  - [ ] Hỗ trợ thanh toán qua VNPay/MoMo hoặc mã QR chuyển khoản.
  - [ ] Khi thanh toán thành công: cập nhật đơn sang `Đã xác nhận`, trừ chính xác số chỗ trống và gửi email kèm Mã đặt chỗ.
  - [ ] Nếu quá 15 phút không thanh toán: tự động hủy đơn và hoàn lại số chỗ đã giữ.

### US-07: Đánh giá và nhận xét tour sau chuyến đi (`FR-08`)
- **User Story:** Là một khách hàng đã hoàn thành chuyến đi, tôi muốn chấm điểm sao và viết nhận xét về tour, để chia sẻ trải nghiệm cho những khách hàng khác.
- **Ưu tiên:** `Should-Have` | **Story Points:** 3 | **Milestone:** Sprint 3
- **Acceptance Criteria:**
  - [ ] Chỉ tài khoản có đơn đặt tour ở trạng thái `Đã hoàn thành` mới được gửi đánh giá (mỗi đơn 1 lần).
  - [ ] Bắt buộc chọn điểm từ 1 đến 5 sao; nội dung nhận xét tối đa 1000 ký tự.
  - [ ] Điểm trung bình của tour được cập nhật tự động sau khi đánh giá được đăng.

---

## Epic 4: Quản trị Hệ thống & Yêu cầu Phi chức năng (`Sprint 4`)

### US-08: Quản trị danh mục Tour & Lịch khởi hành (`FR-09`)
- **User Story:** Là một quản trị viên, tôi muốn thêm, sửa, ẩn tour và quản lý số chỗ từng đợt khởi hành, để luôn giữ thông tin trên website chính xác.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 4
- **Acceptance Criteria:**
  - [ ] Chỉ tài khoản có vai trò `Admin` mới truy cập được trang quản trị.
  - [ ] Hỗ trợ thêm/sửa đầy đủ thông tin tour và upload nhiều ảnh.
  - [ ] Không cho phép xóa cứng (hard delete) tour đã có đơn đặt chỗ; chỉ cho phép chuyển sang trạng thái `Ngừng kinh doanh`.

### US-09: Quản lý đơn đặt tour & Báo cáo doanh thu (`FR-10`, `FR-11`)
- **User Story:** Là một quản trị viên, tôi muốn xem danh sách đơn đặt tour, cập nhật trạng thái đơn và xem biểu đồ doanh thu theo tháng, để quản lý hoạt động kinh doanh hiệu quả.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 4
- **Acceptance Criteria:**
  - [ ] Lọc danh sách đơn theo mã đơn, trạng thái, ngày đặt và tên tour.
  - [ ] Hiển thị biểu đồ doanh thu theo tháng/quý và top 5 tour bán chạy nhất.
  - [ ] Cho phép xuất báo cáo doanh thu ra định dạng CSV/Excel.

### US-10: Đảm bảo chống Overbooking & Bảo mật hệ thống (`NFR-02`, `NFR-05`)
- **User Story:** Là một quản trị hệ thống, tôi muốn đảm bảo hai khách hàng đặt chỗ cuối cùng cùng lúc không bị ghi đè dữ liệu và toàn bộ phiên giao dịch được bảo mật, để hệ thống vận hành an toàn.
- **Ưu tiên:** `Must-Have` | **Story Points:** 5 | **Milestone:** Sprint 4
- **Acceptance Criteria:**
  - [ ] Sử dụng database transaction/row-level lock khi kiểm tra và trừ số chỗ trống.
  - [ ] Khi 2 người cùng đặt 1 chỗ cuối cùng, chỉ 1 giao dịch thành công, giao dịch còn lại nhận thông báo hết chỗ.
  - [ ] Kiểm tra vượt qua các bài test cơ bản về SQL Injection, XSS và phân quyền API.
