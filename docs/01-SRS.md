# Tài liệu Đặc tả Yêu cầu Phần mềm (SRS)
## Dự án: Website Đặt Tour Du Lịch Trực Tuyến – VietTravel

- **Phiên bản:** 1.0 (Baseline)
- **Trạng thái:** Approved

---

## 1. Giới thiệu

### 1.1. Mục đích
Tài liệu này đặc tả chi tiết các yêu cầu nghiệp vụ, yêu cầu chức năng và yêu cầu phi chức năng cho hệ thống **Website Du Lịch VietTravel**, làm cơ sở thống nhất giữa khách hàng, BA, lập trình viên và đội kiểm thử.

### 1.2. Phạm vi hệ thống
Hệ thống là một ứng dụng web (responsive trên máy tính và điện thoại) cho phép:
- **Khách vãng lai (Guest):** Xem danh sách tour, tìm kiếm/lọc tour, xem chi tiết lịch trình và đánh giá.
- **Khách hàng đã đăng ký (Customer):** Đặt tour, áp dụng mã giảm giá, thanh toán trực tuyến, theo dõi lịch sử đơn, yêu cầu hủy tour và viết đánh giá.
- **Quản trị viên (Admin):** Quản lý danh mục tour, lịch khởi hành, đơn đặt tour, người dùng, mã khuyến mãi và xem báo cáo doanh thu.

---

## 2. Yêu cầu nghiệp vụ (Business Requirements)

| Mã BR | Mô tả yêu cầu nghiệp vụ |
| :---: | :--- |
| **BR-01** | Tăng tỷ lệ chuyển đổi đặt tour trực tuyến lên tối thiểu 30% thông qua quy trình tìm kiếm và đặt chỗ nhanh gọn (dưới 5 bước). |
| **BR-02** | Giảm thiểu sai sót trong quản lý số chỗ còn trống (slot) bằng cách cập nhật tự động theo thời gian thực khi có đơn thanh toán thành công. |
| **BR-03** | Nâng cao độ tin cậy thương hiệu thông qua hệ thống đánh giá xác thực từ khách hàng đã hoàn thành chuyến đi. |
| **BR-04** | Hỗ trợ quản trị viên theo dõi doanh thu và tình trạng đơn đặt tour tập trung, giảm 50% thời gian xử lý thủ công. |

---

## 3. Sơ đồ luồng nghiệp vụ đặt tour tổng quát

```mermaid
flowchart TD
    A["Khách hàng tìm kiếm & lọc tour"] --> B["Xem chi tiết tour & lịch khởi hành"]
    B --> C{"Đã đăng nhập?"}
    C -- "Chưa" --> D["Đăng nhập / Đăng ký"]
    D --> E["Điền thông tin hành khách & số lượng"]
    C -- "Rồi" --> E
    E --> F{"Còn đủ chỗ trống?"}
    F -- "Không" --> G["Thông báo hết chỗ & gợi ý ngày khác"]
    F -- "Có" --> H["Thanh toán trực tuyến (VNPay / MoMo / Thẻ)"]
    H --> I{"Thanh toán thành công?"}
    I -- "Không" --> J["Lưu trạng thái Chờ thanh toán / Hủy sau 15 phút"]
    I -- "Có" --> K["Trừ số chỗ & Gửi Email xác nhận vé điện tử"]
```

---

## 4. Yêu cầu chức năng (Functional Requirements)

| Mã FR | Tên chức năng | Mô tả chi tiết | Độ ưu tiên | Liên kết BR |
| :---: | :--- | :--- | :---: | :---: |
| **FR-01** | Đăng ký & Đăng nhập tài khoản | Cho phép người dùng đăng ký bằng email/số điện thoại, xác thực email, đăng nhập và khôi phục mật khẩu. | Must-Have | BR-01 |
| **FR-02** | Quản lý hồ sơ cá nhân | Khách hàng có thể cập nhật họ tên, số điện thoại, địa chỉ, đổi mật khẩu và xem danh sách tour đã lưu (Wishlist). | Should-Have | BR-01 |
| **FR-03** | Tìm kiếm & Lọc tour | Hỗ trợ tìm theo từ khóa (điểm đến, tên tour) và lọc theo: khoảng giá, thời lượng (số ngày), ngày khởi hành, khu vực (trong nước/quốc tế). | Must-Have | BR-01 |
| **FR-04** | Xem chi tiết tour | Hiển thị hình ảnh, lịch trình chi tiết từng ngày, giá người lớn/trẻ em, dịch vụ bao gồm/không bao gồm, số chỗ còn lại và đánh giá. | Must-Have | BR-01 |
| **FR-05** | Đặt tour (Booking) | Cho phép chọn ngày khởi hành, nhập số lượng người lớn/trẻ em, thông tin liên hệ, tự động tính tổng tiền và kiểm tra số chỗ còn trống. | Must-Have | BR-01, BR-02 |
| **FR-06** | Thanh toán trực tuyến | Tích hợp cổng thanh toán (VNPay/MoMo/Chuyển khoản QR), giữ chỗ trong 15 phút, tự động xác nhận đơn khi thanh toán thành công. | Must-Have | BR-01, BR-02 |
| **FR-07** | Gửi xác nhận & Quản lý lịch sử đơn | Tự động gửi email xác nhận kèm mã đặt chỗ (Booking Code); khách hàng xem được trạng thái đơn (Chờ thanh toán, Đã xác nhận, Đã hoàn thành, Đã hủy). | Must-Have | BR-02 |
| **FR-08** | Đánh giá & Nhận xét tour | Chỉ khách hàng có đơn ở trạng thái "Đã hoàn thành" mới được chấm điểm (1–5 sao), viết nhận xét và tải ảnh trải nghiệm. | Should-Have | BR-03 |
| **FR-09** | Quản lý Tour (Admin) | Admin có thể thêm mới, chỉnh sửa, ẩn/xóa tour, cập nhật lịch khởi hành và số chỗ tối đa cho từng đợt. | Must-Have | BR-02, BR-04 |
| **FR-10** | Quản lý Đơn đặt tour (Admin) | Admin xem danh sách đơn, lọc theo trạng thái/ngày, xác nhận thanh toán thủ công hoặc xử lý yêu cầu hủy đơn. | Must-Have | BR-04 |
| **FR-11** | Báo cáo & Thống kê doanh thu | Hiển thị biểu đồ doanh thu theo tháng/quý, top tour bán chạy, tỷ lệ hủy tour và cho phép xuất file CSV/Excel. | Should-Have | BR-04 |
| **FR-12** | Hỗ trợ trực tuyến / Gửi liên hệ | Khách hàng có thể gửi form yêu cầu tư vấn tour riêng (Custom Tour) hoặc câu hỏi hỗ trợ về hệ thống. | Could-Have | BR-01 |

---

## 5. Yêu cầu phi chức năng (Non-Functional Requirements)

| Mã NFR | Phân loại | Mô tả chi tiết & Chỉ tiêu đo lường | Độ ưu tiên |
| :---: | :--- | :--- | :---: |
| **NFR-01** | Hiệu năng (Performance) | Thời gian tải trang danh sách và kết quả tìm kiếm tour ≤ 2 giây với 500 người dùng truy cập đồng thời. | Must-Have |
| **NFR-02** | Bảo mật (Security) | Toàn bộ kết nối dùng HTTPS (TLS 1.3); mật khẩu mã hóa bằng bcrypt/Argon2; chống SQL Injection, XSS và CSRF; không lưu thông tin thẻ thanh toán trên server. | Must-Have |
| **NFR-03** | Khả dụng (Availability) | Hệ thống đảm bảo uptime tối thiểu 99.5%/tháng; có cơ chế sao lưu cơ sở dữ liệu tự động hằng ngày. | Must-Have |
| **NFR-04** | Khả năng sử dụng (Usability) | Giao diện responsive tương thích tốt trên Desktop, Tablet và Mobile (Chrome, Edge, Safari); người dùng mới hoàn thành đặt tour trong ≤ 3 phút. | Should-Have |
| **NFR-05** | Toàn vẹn dữ liệu (Concurrency) | Sử dụng transaction/locking khi đặt chỗ để tránh tình trạng đặt quá số chỗ (overbooking) khi nhiều người đặt cùng 1 tour tại cùng thời điểm. | Must-Have |
| **NFR-06** | Khả năng mở rộng (Scalability) | Kiến trúc tách biệt Frontend và Backend (REST API) để dễ dàng mở rộng thêm ứng dụng di động (Mobile App) trong tương lai. | Could-Have |
