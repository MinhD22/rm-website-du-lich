# Hướng dẫn đưa Hệ thống RM Website Du Lịch lên GitHub (Từng bước)

Làm theo 6 bước dưới đây (mất khoảng 10–15 phút) để có một kho GitHub Quản lý Yêu cầu (RM) hoàn chỉnh, chuyên nghiệp và sẵn sàng nộp URL cho giảng viên.

---

## Bước 1: Tạo kho lưu trữ (Repository) Public trên GitHub
1. Truy cập https://github.com và đăng nhập tài khoản của bạn.
2. Bấm nút **New** (hoặc dấu `+` góc phải trên → **New repository**).
3. Điền thông tin:
   - **Repository name:** `rm-website-du-lich`
   - **Description:** `Hệ thống Quản lý Yêu cầu (RM) cho dự án Website Du Lịch VietTravel`
   - **Visibility:** Chọn **Public** *(Bắt buộc theo yêu cầu đề bài để giảng viên xem được)*.
   - **Không** tích vào ô *Add a README file* (vì trong máy bạn đã có sẵn `README.md`).
4. Bấm **Create repository**.

---

## Bước 2: Đẩy toàn bộ thư mục từ máy lên GitHub

### Cách A: Dùng lệnh Git (Nhanh & giữ nguyên thư mục `.github/ISSUE_TEMPLATE`)
Mở **PowerShell** tại thư mục `c:\quan ly yeu cau\rm-website-du-lich` và chạy từng lệnh sau (thay `<TEN_GITHUB_CUA_BAN>` bằng username GitHub của bạn):

```powershell
cd "c:\quan ly yeu cau\rm-website-du-lich"
git init
git add .
git commit -m "Initial commit: Requirements Management system for VietTravel"
git branch -M main
git remote add origin https://github.com/<TEN_GITHUB_CUA_BAN>/rm-website-du-lich.git
git push -u origin main
```

### Cách B: Tải trực tiếp trên trình duyệt (nếu máy chưa cài Git)
1. Ở trang kho vừa tạo, bấm link **uploading an existing file**.
2. Kéo thả toàn bộ các file và thư mục `docs`, `.github`, `README.md` vào.
3. Nhập mô tả commit rồi bấm **Commit changes**.

---

## Bước 3: Tạo bộ Labels chuẩn RM
Vào tab **Issues** → bấm **Labels** → bấm **New label** và tạo các nhãn sau (bạn có thể xóa bớt nhãn mặc định không dùng nếu muốn):

- **Loại yêu cầu:**
  - `type: FR` (màu `#0052CC`)
  - `type: NFR` (màu `#5319E7`)
  - `type: CR` (màu `#D93F0B`)
  - `type: Bug` (màu `#B60205`)
- **Độ ưu tiên (MoSCoW):**
  - `priority: Must-Have` (màu `#E11D48`)
  - `priority: Should-Have` (màu `#F59E0B`)
  - `priority: Could-Have` (màu `#10B981`)
- **Trạng thái:**
  - `status: Proposed` (màu `#94A3B8`)
  - `status: Approved` (màu `#0EA5E9`)
  - `status: In-Progress` (màu `#EAB308`)
  - `status: Verified` (màu `#16A34A`)

---

## Bước 4: Tạo Milestones (Các Sprint)
Vào tab **Issues** → bấm **Milestones** → bấm **New milestone** và tạo 4 Milestone:
1. `Sprint 1 - Khởi tạo & Tài khoản`
2. `Sprint 2 - Tìm kiếm & Chi tiết Tour`
3. `Sprint 3 - Đặt Tour, Thanh toán & Đánh giá`
4. `Sprint 4 - Quản trị, Phi chức năng & CR`

---

## Bước 5: Tạo GitHub Issues từ Backlog & Change Requests
1. Vào tab **Issues** → bấm **New issue**. Bạn sẽ thấy 4 mẫu template đã tạo sẵn (`Functional Requirement`, `Non-Functional Requirement`, `Change Request`, `Bug Report`).
2. Copy nội dung từng mục từ file `docs/02-User-Stories-Backlog.md` và `docs/04-Change-Requests.md` để tạo ít nhất **8–12 Issues** tiêu biểu:
   - `[FR-01] Đăng ký và Đăng nhập tài khoản` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: Approved` | Milestone: `Sprint 1`
   - `[FR-02] Quản lý hồ sơ cá nhân & Wishlist` → Gắn nhãn `type: FR`, `priority: Should-Have`, `status: Approved` | Milestone: `Sprint 1`
   - `[FR-03] Tìm kiếm và lọc tour theo nhiều tiêu chí` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: Approved` | Milestone: `Sprint 2`
   - `[FR-04] Xem chi tiết lịch trình tour` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: Approved` | Milestone: `Sprint 2`
   - `[FR-05] Đặt tour trực tuyến` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: In-Progress` | Milestone: `Sprint 3`
   - `[FR-06] Thanh toán trực tuyến & Gửi vé điện tử` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: Proposed` | Milestone: `Sprint 3`
   - `[FR-08] Đánh giá và nhận xét tour sau chuyến đi` → Gắn nhãn `type: FR`, `priority: Should-Have`, `status: Proposed` | Milestone: `Sprint 3`
   - `[FR-09] Quản trị danh mục Tour & Lịch khởi hành` → Gắn nhãn `type: FR`, `priority: Must-Have`, `status: Proposed` | Milestone: `Sprint 4`
   - `[NFR-01] Đảm bảo hiệu năng tải trang <= 2 giây` → Gắn nhãn `type: NFR`, `priority: Must-Have`, `status: Approved` | Milestone: `Sprint 4`
   - `[NFR-05] Chống Overbooking & Bảo mật hệ thống` → Gắn nhãn `type: NFR`, `priority: Must-Have`, `status: Approved` | Milestone: `Sprint 4`
   - `[CR-01] Bổ sung tính năng áp dụng mã giảm giá (Voucher)` → Gắn nhãn `type: CR`, `priority: Should-Have`, `status: Approved` | Milestone: `Sprint 4`
   - `[CR-02] Cho phép hủy tour và tính mức hoàn tiền tự động` → Gắn nhãn `type: CR`, `priority: Should-Have`, `status: Proposed` | Milestone: `Sprint 4`

*(Mẹo: Bạn có thể đóng (Close) 1–2 Issue ở Sprint 1 và gắn nhãn `status: Verified` để bảng tiến độ Milestone hiển thị % hoàn thành trực quan!)*

---

## Bước 6: Tạo GitHub Projects (Bảng Kanban theo dõi RM)
1. Trong kho `rm-website-du-lich`, vào tab **Projects** → bấm **Link a project** → **New project**.
2. Chọn mẫu **Board** (Kanban), đặt tên: `VietTravel - Requirements Management Board`.
3. Tạo các cột: `Backlog`, `Approved`, `In Progress`, `Review / Testing`, `Done`.
4. Thêm toàn bộ Issues vừa tạo vào bảng và kéo thả vào đúng cột tương ứng.
5. **QUAN TRỌNG:** Vào **Settings** (góc phải trên của Project) → mục **Danger zone / Visibility** → chuyển Project sang **Public** để giảng viên có thể xem được cả bảng Kanban!

---

## Bước 7: Kiểm tra lại trước khi nộp bài
- Mở trình duyệt ẩn danh (Incognito) và dán đường link: `https://github.com/<TEN_GITHUB_CUA_BAN>/rm-website-du-lich`
- Kiểm tra xem người ngoài có xem được:
  - [ ] Trang chủ `README.md` và thư mục `docs/` (SRS, Backlog, RTM, Change Requests)
  - [ ] Tab **Issues** (có đầy đủ Labels, Milestones, Templates)
  - [ ] Tab **Projects** (xem được bảng Kanban Public)
- Nếu tất cả hiển thị bình thường, copy URL kho GitHub đó để nộp bài!
