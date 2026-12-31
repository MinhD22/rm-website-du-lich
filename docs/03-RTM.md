# Ma trận Truy vết Yêu cầu (Requirements Traceability Matrix – RTM)
## Dự án: Website Du Lịch VietTravel

Ma trận RTM dùng để truy vết hai chiều từ **Yêu cầu nghiệp vụ (BR)** → **Yêu cầu chức năng/phi chức năng (FR/NFR)** → **User Story / GitHub Issue** → **Module thiết kế** → **Ca kiểm thử (Test Case)** → **Trạng thái**.

| Mã BR | Mã Yêu cầu | Tên yêu cầu | User Story | GitHub Issue | Module / Thành phần | Test Case | Milestone | Trạng thái |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| BR-01 | FR-01 | Đăng ký & Đăng nhập tài khoản | US-01 | #1 | Auth Module | TC-01, TC-02 | Sprint 1 | Approved |
| BR-01 | FR-02 | Quản lý hồ sơ cá nhân & Wishlist | US-02 | #2 | User Profile Module | TC-03 | Sprint 1 | Approved |
| BR-01 | FR-03 | Tìm kiếm & Lọc tour | US-03 | #3 | Tour Catalog & Search | TC-04, TC-05 | Sprint 2 | Approved |
| BR-01 | FR-04 | Xem chi tiết tour | US-04 | #4 | Tour Detail Page | TC-06 | Sprint 2 | Approved |
| BR-01, BR-02 | FR-05 | Đặt tour trực tuyến | US-05 | #5 | Booking Engine | TC-07, TC-08 | Sprint 3 | In-Progress |
| BR-01, BR-02 | FR-06 | Thanh toán trực tuyến | US-06 | #6 | Payment Gateway | TC-09, TC-10 | Sprint 3 | Proposed |
| BR-02 | FR-07 | Gửi xác nhận & Lịch sử đơn | US-06 | #6 | Notification & Order | TC-11 | Sprint 3 | Proposed |
| BR-03 | FR-08 | Đánh giá & Nhận xét tour | US-07 | #7 | Review Module | TC-12 | Sprint 3 | Proposed |
| BR-02, BR-04 | FR-09 | Quản lý Tour (Admin) | US-08 | #8 | Admin Tour CRUD | TC-13 | Sprint 4 | Proposed |
| BR-04 | FR-10 | Quản lý Đơn đặt tour (Admin) | US-09 | #9 | Admin Order Mgmt | TC-14 | Sprint 4 | Proposed |
| BR-04 | FR-11 | Báo cáo & Thống kê doanh thu | US-09 | #9 | Admin Analytics | TC-15 | Sprint 4 | Proposed |
| BR-01 | FR-12 | Hỗ trợ trực tuyến / Custom Tour | - | #10 | Support Form | TC-16 | Sprint 4 | Proposed |
| BR-01 | NFR-01 | Hiệu năng tải trang ≤ 2s | - | #11 | Performance / Cache | TC-17 | Sprint 4 | Approved |
| BR-02 | NFR-02 | Bảo mật HTTPS, Auth, OWASP | US-10 | #10 | Security Layer | TC-18 | Sprint 4 | Approved |
| BR-02 | NFR-05 | Chống Overbooking (Concurrency) | US-10 | #10 | DB Transaction Lock | TC-19 | Sprint 4 | Approved |
| BR-01 | CR-01 | Áp dụng mã giảm giá (Voucher) | - | #12 | Booking & Payment | TC-20 | Sprint 4 | Approved |
| BR-02 | CR-02 | Hủy tour & Hoàn tiền theo ngày | - | #13 | Booking & Refund | TC-21 | Sprint 4 | Under Review |

> **Lưu ý:** Khi tạo Issues trên GitHub, cập nhật lại đúng số `#Issue` (ví dụ `#1`, `#2`...) để GitHub tự động liên kết chéo trực tiếp.
