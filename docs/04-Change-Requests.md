# Quy trình & Nhật ký Quản lý Thay đổi Yêu cầu (Change Management)
## Dự án: Website Du Lịch VietTravel

---

## 1. Quy trình xử lý Yêu cầu thay đổi (Change Control Process)

1. **Đề xuất (Submit):** Stakeholder hoặc thành viên nhóm tạo GitHub Issue bằng template `Change Request` (`type: CR`).
2. **Phân tích tác động (Impact Analysis):** BA và Tech Lead đánh giá mức độ ảnh hưởng đến SRS, thiết kế, tiến độ, chi phí và các yêu cầu liên quan (dựa vào ma trận RTM).
3. **Phê duyệt (CCB Decision):** Nhóm quản trị thay đổi (PM/PO/BA) quyết định: `Approved` (Chấp nhận), `Deferred` (Hoãn sang phiên bản sau) hoặc `Rejected` (Từ chối).
4. **Cập nhật Baseline & Triển khai:** Cập nhật `01-SRS.md`, `03-RTM.md`, gắn Milestone và theo dõi trên GitHub Projects.

---

## 2. Nhật ký Yêu cầu thay đổi (Change Log)

### CR-01: Bổ sung tính năng áp dụng mã giảm giá (Voucher) khi đặt tour
- **Người đề xuất:** Bộ phận Marketing / Product Owner
- **Yêu cầu bị ảnh hưởng:** `FR-05` (Đặt tour), `FR-06` (Thanh toán), `FR-09` (Quản trị)
- **Lý do thay đổi:** Cần chạy các chiến dịch khuyến mãi mùa cao điểm (lễ 30/4, hè) để thu hút khách đặt tour mới.
- **Phân tích tác động:**
  - *Thiết kế & Code:* Thêm bảng `Vouchers` (mã, % giảm / số tiền giảm, ngày hết hạn, lượt dùng tối đa), thêm ô nhập mã ở bước thanh toán và trang tạo voucher cho Admin.
  - *Thời gian ước tính:* +2 ngày công (Sprint 4).
  - *Rủi ro:* Cần kiểm tra điều kiện áp dụng đồng thời để tránh dùng 1 mã nhiều lần vượt giới hạn.
- **Quyết định:** **Approved** (Đưa vào Sprint 4).

---

### CR-02: Cho phép khách hàng tự gửi yêu cầu hủy tour và tính mức hoàn tiền tự động
- **Người đề xuất:** Bộ phận Chăm sóc khách hàng
- **Yêu cầu bị ảnh hưởng:** `FR-07` (Lịch sử đơn), `FR-10` (Quản lý đơn hàng Admin)
- **Lý do thay đổi:** Giảm tải cho nhân viên CSKH khi khách muốn hủy tour, minh bạch hóa chính sách hoàn tiền (ví dụ: hủy trước 7 ngày hoàn 80%, trước 3 ngày hoàn 50%, dưới 3 ngày không hoàn).
- **Phân tích tác động:**
  - *Thiết kế & Code:* Thêm nút "Yêu cầu hủy tour", hiển thị số tiền hoàn dự kiến, chuyển trạng thái đơn sang `Chờ duyệt hủy` để Admin xác nhận hoàn tiền và cộng lại số chỗ trống.
  - *Thời gian ước tính:* +3 ngày công.
- **Quyết định:** **Under Review** (Đang chờ PO chốt chính sách hoàn tiền cụ thể với đối tác lữ hành).
