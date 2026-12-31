# Hệ Thống Quản Lý Yêu Cầu (RM) – Dự Án Website Du Lịch (VietTravel)

Kho lưu trữ này được xây dựng nhằm phục vụ công tác **Quản lý Yêu cầu Phần mềm (Requirements Management - RM)** cho dự án **Website Đặt Tour Du Lịch Trực Tuyến (VietTravel)** bằng công cụ **GitHub** (Repository, Issues, Labels, Milestones và GitHub Projects).

---

## 1. Tổng quan dự án
- **Tên dự án:** Website Du Lịch Trực Tuyến – VietTravel
- **Mục tiêu:** Cung cấp nền tảng trực tuyến giúp khách hàng dễ dàng tìm kiếm, so sánh, đặt tour du lịch, thanh toán trực tuyến và đánh giá trải nghiệm; đồng thời hỗ trợ quản trị viên quản lý danh mục tour, lịch khởi hành, đơn đặt chỗ và doanh thu.
- **Công cụ RM:** GitHub Repository + GitHub Issues + Labels + Milestones + GitHub Projects (Kanban Board).

---

## 2. Cấu trúc kho lưu trữ

```text
rm-website-du-lich/
├── README.md                              # Tổng quan hệ thống RM & quy ước quản lý
├── HUONG-DAN-DUA-LEN-GITHUB.md            # Hướng dẫn từng bước triển khai lên GitHub
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── functional-requirement.md      # Mẫu Issue: Yêu cầu chức năng (FR / User Story)
│       ├── non-functional-requirement.md  # Mẫu Issue: Yêu cầu phi chức năng (NFR)
│       ├── change-request.md              # Mẫu Issue: Yêu cầu thay đổi (CR)
│       └── bug-report.md                  # Mẫu Issue: Báo lỗi liên quan yêu cầu
└── docs/
    ├── 01-SRS.md                          # Đặc tả yêu cầu phần mềm (SRS)
    ├── 02-User-Stories-Backlog.md         # Product Backlog (Epics & User Stories)
    ├── 03-RTM.md                          # Ma trận truy vết yêu cầu (RTM - Markdown)
    ├── 03-RTM.csv                         # Ma trận truy vết yêu cầu (RTM - Excel/CSV)
    └── 04-Change-Requests.md              # Quy trình & Nhật ký thay đổi yêu cầu (Change Log)
```

---

## 3. Quy ước đánh mã yêu cầu (Requirement ID Convention)

| Tiền tố | Ý nghĩa | Ví dụ |
| :---: | :--- | :--- |
| `BR-XX` | Business Requirement (Yêu cầu nghiệp vụ) | `BR-01` |
| `FR-XX` | Functional Requirement (Yêu cầu chức năng) | `FR-01` |
| `NFR-XX` | Non-Functional Requirement (Yêu cầu phi chức năng) | `NFR-01` |
| `US-XX` | User Story | `US-01` |
| `CR-XX` | Change Request (Yêu cầu thay đổi) | `CR-01` |
| `TC-XX` | Test Case (Ca kiểm thử) | `TC-01` |

---

## 4. Hệ thống nhãn (GitHub Labels)

| Nhóm nhãn | Tên nhãn | Màu gợi ý | Mục đích |
| :--- | :--- | :---: | :--- |
| **Loại yêu cầu** | `type: FR` | `#0052CC` | Yêu cầu chức năng / User Story |
| | `type: NFR` | `#5319E7` | Yêu cầu phi chức năng (hiệu năng, bảo mật...) |
| | `type: CR` | `#D93F0B` | Yêu cầu thay đổi sau khi chốt baseline |
| | `type: Bug` | `#B60205` | Lỗi phát sinh sai lệch với yêu cầu |
| **Độ ưu tiên (MoSCoW)** | `priority: Must-Have` | `#E11D48` | Bắt buộc có trong bản phát hành đầu |
| | `priority: Should-Have` | `#F59E0B` | Quan trọng nhưng có thể làm ở sprint sau |
| | `priority: Could-Have` | `#10B981` | Có thì tốt, không ảnh hưởng cốt lõi |
| **Trạng thái RM** | `status: Proposed` | `#94A3B8` | Mới đề xuất, chờ thẩm định |
| | `status: Approved` | `#0EA5E9` | Đã duyệt vào baseline |
| | `status: In-Progress` | `#EAB308` | Đang triển khai / thiết kế |
| | `status: Verified` | `#16A34A` | Đã kiểm thử và nghiệm thu đạt |

---

## 5. Lộ trình Milestones

1. **Sprint 1 – Khởi tạo & Tài khoản (`v1.0-sprint1`):** Đăng ký, đăng nhập, quản lý hồ sơ khách hàng.
2. **Sprint 2 – Tìm kiếm & Chi tiết Tour (`v1.0-sprint2`):** Trang chủ, bộ lọc tour, chi tiết lịch trình, so sánh tour.
3. **Sprint 3 – Đặt Tour, Thanh toán & Đánh giá (`v1.0-sprint3`):** Giỏ đặt tour, thanh toán online, xác nhận email, đánh giá sau chuyến đi.
4. **Sprint 4 – Quản trị & Phi chức năng (`v1.0-sprint4`):** Trang Admin (CRUD tour, duyệt đơn, thống kê), bảo mật, hiệu năng & Change Requests.

---

## 6. Quy trình Quản lý Yêu cầu trên GitHub Projects

```mermaid
flowchart LR
    A["Backlog (Proposed)"] --> B["Approved (Ready)"]
    B --> C["In Progress"]
    C --> D["Review / Testing"]
    D --> E["Done (Verified)"]
```

- Mọi yêu cầu mới hoặc thay đổi đều được tạo bằng **GitHub Issue** theo đúng template trong `.github/ISSUE_TEMPLATE/`.
- Mỗi Issue gắn đầy đủ **Labels** (Loại + Ưu tiên + Trạng thái) và **Milestone**.
- Liên kết Issue vào **GitHub Projects Board** để theo dõi tiến độ trực quan và truy vết tới Pull Request / Commit.
