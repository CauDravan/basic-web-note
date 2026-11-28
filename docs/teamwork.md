# Phân công đợt rà soát NoteSpace

[Milestone rà soát trước khi nộp](https://github.com/CauDravan/basic-web-note/milestone/1) có hạn nội bộ **30/11/2026**. Mỗi issue ghi người nhận, tiêu chí hoàn thành và kết quả khi đóng việc.

| Người nhận | Công việc | Nơi theo dõi |
| --- | --- | --- |
| `trungquoc113` | Đối chiếu giao diện Vercel với dữ liệu API, ghi kết quả và cập nhật README | [Issue #33](https://github.com/CauDravan/basic-web-note/issues/33) |
| `CauDravan` | Duyệt wireframe và lược đồ PostgreSQL, ghi quyết định của nhóm | [Issue #34](https://github.com/CauDravan/basic-web-note/issues/34) |
| `CauDravan` | Thêm mô tả trên trang GitHub của repo và xác nhận xử lý thông tin truy cập CSDL cũ | [Issue #35](https://github.com/CauDravan/basic-web-note/issues/35) |

Ở đợt trước, `trungquoc113` mở PR bổ sung PostgreSQL và các bằng chứng Next.js, `CauDravan` merge ngày 28/11/2026. [Lịch sử PR #31](https://github.com/CauDravan/basic-web-note/pull/31)

## Duyệt thiết kế và lược đồ

- **Wireframe · mục 1(b).** Mở [wireframe ban đầu](wireframe.pdf) và [wireframe bổ sung](wireframe-nextjs.html), rồi đối chiếu vị trí điều hướng và các thao tác chính trên [bản Vercel](https://basic-web-note-frontend.vercel.app/). Ví dụ, ở Trash cần tìm được thao tác khôi phục và xóa vĩnh viễn.
- **Lược đồ · mục 3(a).** Đối chiếu [ERD](erd.dbml) với [SQL](../backend/db/schema.sql). Khi xóa ghi chú cha, ghi chú con phải còn và `parent_id` chuyển thành `NULL`. Nhóm có thể xem phép thử này trong [kiểm thử API](../backend/test/notes.test.js).

Người duyệt ghi ngày, người tham gia và quyết định cho từng phần vào [issue #34](https://github.com/CauDravan/basic-web-note/issues/34). Nếu phát hiện điểm cần sửa, ghi rõ trang hoặc trường dữ liệu và liên kết bản sửa trước khi đóng issue.

**Biên bản phân vai · mục 1(a).** Khi nhóm có buổi họp, ghi ngày giờ, người thực sự tham dự, vai trò và phần việc đã thống nhất, rồi liên kết biên bản từ đây.
