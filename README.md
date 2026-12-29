# ShopLite-BugTracking-24031635

Kho lưu trữ quản lý báo cáo lỗi (**Bug Tracking**) cho **Thực hành Buổi 2** — Học phần *Kiểm thử và Đảm bảo chất lượng phần mềm*.

- **Sinh viên thực hiện:** Đặng Thanh Sang
- **MSSV:** `24031635`
- **Lớp:** `DH24CT2`
- **Hệ thống kiểm thử (SUT):** ShopLite (`https://www.saucedemo.com`)
- **Tài khoản săn lỗi:** `problem_user` / `secret_sauce`

## Danh mục 05 Bug Report
1. **#1 (`FR02`):** Sai hình ảnh cả 6 sản phẩm (cùng hiển thị ảnh chú chó `sl-404`)
2. **#2 (`FR03`):** Nút `Remove` bị đơ không xóa được sản phẩm khỏi giỏ hàng *(kèm mô phỏng Vòng đời Lỗi: Fixed → Retest → Reopened)*
3. **#3 (`FR02`):** Bộ lọc sắp xếp `Price (low to high)` không hoạt động
4. **#4 (`FR02`):** Nhấp tên sản phẩm `Sauce Labs Backpack` mở nhầm trang chi tiết `Sauce Labs Fleece Jacket`
5. **#5 (`FR04`):** Ô `Last Name` tại Checkout nhảy đè sang `First Name`, chặn hoàn toàn luồng đặt hàng
