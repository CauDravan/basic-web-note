# Phân công đợt rà soát NoteSpace

[Milestone rà soát trước khi nộp](https://github.com/CauDravan/basic-web-note/milestone/1) có hạn nội bộ **30/11/2026**. Mỗi issue ghi người nhận, tiêu chí hoàn thành và kết quả khi đóng việc.

| Người nhận | Công việc | Nơi theo dõi |
| --- | --- | --- |
| `trungquoc113` | Đối chiếu giao diện Vercel với dữ liệu API, ghi kết quả và cập nhật README | [Issue #33](https://github.com/CauDravan/basic-web-note/issues/33) |
| `CauDravan` | Duyệt wireframe và lược đồ PostgreSQL, ghi quyết định của nhóm | [Issue #34](https://github.com/CauDravan/basic-web-note/issues/34) |
| `CauDravan` | Thêm mô tả trên trang GitHub của repo và xác nhận xử lý thông tin truy cập CSDL cũ | [Issue #35](https://github.com/CauDravan/basic-web-note/issues/35) |

## Công việc đã ghi nhận

### Đặng Vĩnh Quang

Tài khoản GitHub `CauDravan`.

- Xây backend Express, API tạo, đọc, sửa, xóa ghi chú với MongoDB. Lập ERD cho mô hình ghi chú cha–con, thêm dữ liệu mẫu và hướng dẫn trong README. [API ghi chú](https://github.com/CauDravan/basic-web-note/commit/04e6bd8) · [ERD bản MongoDB](https://github.com/CauDravan/basic-web-note/blob/b465afc/README.md#3-database-erd) · [Dữ liệu mẫu #26](https://github.com/CauDravan/basic-web-note/pull/26)
- Làm Home, Pinned, Trash, trình soạn tự lưu và Settings. Tích hợp Gemini để tóm tắt, viết lại và gợi ý tiêu đề. Chuyển các trang và thành phần giao diện sang Next.js. [Giao diện #16](https://github.com/CauDravan/basic-web-note/pull/16) · [Gemini #18](https://github.com/CauDravan/basic-web-note/pull/18) · [Next.js #29](https://github.com/CauDravan/basic-web-note/pull/29)
- Cấu hình triển khai Vercel, tối ưu tải giao diện bản HTML theo Lighthouse, tích hợp Google Analytics và Sentry. [Cấu hình Vercel](https://github.com/CauDravan/basic-web-note/commit/b4ff783) · [Tối ưu #21](https://github.com/CauDravan/basic-web-note/pull/21) · [Theo dõi ứng dụng #24](https://github.com/CauDravan/basic-web-note/pull/24)
- Ngày 28/11/2026, merge PR của Nhật đưa PostgreSQL, trang About và kết quả kiểm thử Next.js vào `main`. [Lịch sử PR #31](https://github.com/CauDravan/basic-web-note/pull/31)

### Nguyễn Hữu Nhật

Tài khoản GitHub `trungquoc113`.

- Thiết kế wireframe ban đầu. Bổ sung wireframe cho Pinned, Trash, Settings và About, ghi công cụ vẽ và liên kết mã nguồn trong README. [Wireframe ban đầu](wireframe.pdf) · [Wireframe bổ sung](wireframe-nextjs.html) · [Tài liệu #32](https://github.com/CauDravan/basic-web-note/pull/32)
- Chuyển lớp lưu trữ từ MongoDB sang PostgreSQL, cập nhật lược đồ và ERD, thêm script chuyển dữ liệu, kiểm thử API và GitHub Actions. Thêm trang About và chỉnh danh sách ghi chú cho màn hình nhỏ. [Thay đổi PostgreSQL và CI](https://github.com/CauDravan/basic-web-note/commit/09aaa7e) · [About và giao diện responsive](https://github.com/CauDravan/basic-web-note/commit/d1a8f08)
- Kiểm thử các tương tác trên Next.js, đo Lighthouse cho Home, trình soạn, Pinned và Trash. Bổ sung ảnh mobile, tablet, desktop, video demo của nhóm và đối chiếu dữ liệu hiển thị trên Vercel với API. [Kết quả kiểm thử, ảnh và video](testing.md) · [PR #31](https://github.com/CauDravan/basic-web-note/pull/31) · [Đối chiếu Vercel #33](https://github.com/CauDravan/basic-web-note/issues/33)
- Gửi góp ý cho ShopEasy, NutriVN và Remi, tổng hợp phản hồi trong README. Xử lý góp ý về tìm kiếm trên Home mobile và bộ lọc trong Trash. Sửa sidebar để tự đóng cả khi chọn lại trang đang mở. [Góp ý từng nhóm](../README.md#11-peer-review-uiux) · [Bản sửa #39](https://github.com/CauDravan/basic-web-note/pull/39) · [Sidebar #42](https://github.com/CauDravan/basic-web-note/pull/42)

## Duyệt thiết kế và lược đồ

- **Wireframe · mục 1(b).** Mở [wireframe ban đầu](wireframe.pdf) và [wireframe bổ sung](wireframe-nextjs.html), rồi đối chiếu vị trí điều hướng và các thao tác chính trên [bản Vercel](https://basic-web-note-frontend.vercel.app/). Ví dụ, ở Trash cần tìm được thao tác khôi phục và xóa vĩnh viễn.
- **Lược đồ · mục 3(a).** Đối chiếu [ERD](erd.dbml) với [SQL](../backend/db/schema.sql). Khi xóa ghi chú cha, ghi chú con phải còn và `parent_id` chuyển thành `NULL`. Nhóm có thể xem phép thử này trong [kiểm thử API](../backend/test/notes.test.js).

Người duyệt ghi ngày, người tham gia và quyết định cho từng phần vào [issue #34](https://github.com/CauDravan/basic-web-note/issues/34). Nếu phát hiện điểm cần sửa, ghi rõ trang hoặc trường dữ liệu và liên kết bản sửa trước khi đóng issue.

**Biên bản phân vai · mục 1(a).** Khi nhóm có buổi họp, ghi ngày giờ, người thực sự tham dự, vai trò và phần việc đã thống nhất, rồi liên kết biên bản từ đây.
