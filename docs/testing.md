# Kiểm thử NoteSpace Next.js

Kiểm thử ngày **28/11/2026** trên bản production cục bộ của Next.js 16.4.6 và API Express. Đợt kiểm thử dùng Node.js 24, Chrome 158 và PostgreSQL cục bộ qua PGlite TCP. Cơ sở dữ liệu thử nghiệm có 8 ghi chú mẫu, gồm 2 ghi chú đã ghim và 1 ghi chú trong thùng rác.

## API và cơ sở dữ liệu

Chạy `npm run db:init` với `DATABASE_URL` trỏ tới PostgreSQL thử nghiệm. Đặt `TEST_DATABASE_URL` cùng địa chỉ và chạy `npm test` trong `backend/`.

| Phép kiểm | Kết quả thực tế |
| --- | --- |
| Tạo, lấy danh sách, lấy theo ID và đối chiếu dữ liệu ghi trực tiếp trong PostgreSQL | Đúng tiêu đề Unicode, tag và trạng thái |
| Chỉnh nội dung, ghim, chuyển vào Trash và khôi phục | Nội dung và ngày tạo được giữ, ngày cập nhật được đổi |
| ID sai, ghi chú không tồn tại, tự làm cha hoặc gán cha đã xóa | Trả về mã 400 hoặc 404 theo tình huống |
| Xóa ghi chú cha | Ghi chú cha biến mất và khóa ngoại của ghi chú con về `NULL` |

Suite API đạt **4/4** theo Node test runner, gồm một nhóm kiểm thử và ba kiểm thử con. Kiểm tra thêm `npm run db:init` và `npm run seed` đã nạp đủ 8 ghi chú mẫu qua cùng kết nối.

## Tương tác trên trình duyệt

| Thao tác | Kết quả mong đợi | Kết quả thực tế |
| --- | --- | --- |
| Mở Home, Pinned, Trash rồi dùng Enter để mở một ghi chú | Home chỉ có ghi chú đang hoạt động, Pinned chỉ có ghi chú ghim, Trash chỉ có ghi chú đã xóa | Đạt. Ba danh sách khớp dữ liệu mẫu, mở đúng ID và ghi chú trong Trash ở chế độ chỉ đọc |
| Tạo ghi chú, nhập tiếng Việt và tag, chờ Saved rồi tải lại | Nội dung và tag được lưu | Đạt. Tải lại và gọi API đều đọc được bản đã lưu qua PostgreSQL |
| Lần lượt tìm theo tiêu đề, nội dung, tag và từ khóa không khớp | Danh sách lọc đúng và có trạng thái trống | Đạt. Cả ba truy vấn trả đúng ghi chú thử |
| Ghim, bỏ ghim, chuyển vào Trash, hủy xóa và khôi phục | Ghi chú xuất hiện đúng danh sách sau mỗi thao tác | Đạt. Hủy xóa giữ ghi chú trong Trash, khôi phục đưa ghi chú về Home |
| Xác nhận xóa vĩnh viễn rồi mở lại địa chỉ của ghi chú | Xóa khỏi Trash và trả 404 khi tải ID | Đạt. Trình soạn báo ghi chú đã mất |
| Mô phỏng lỗi tải danh sách một lần rồi bấm Try again | Hiện lỗi và cho phép tải lại | Đạt. Danh sách hiển thị ở lần thử lại |
| Gửi nội dung rỗng tới API AI, xem trước tóm tắt, chọn Discard rồi thử lại và áp dụng | API từ chối nội dung rỗng. Bản xem trước giữ nguyên ghi chú cho đến khi áp dụng | Đạt. API thật trả 400. Các bước xem trước, bỏ và chèn kết quả dùng phản hồi AI mô phỏng ở trình duyệt |
| Đổi sang Dark, tải lại, dùng Test connection, mở About rồi quay về Home | Theme được lưu, kiểm tra được kết nối và điều hướng đúng | Đạt. Sidebar đánh dấu About là trang hiện tại |
| Đổi kích thước khung nhìn và mở sidebar mobile | Trang không tràn ngang, sidebar mở và đóng đúng | Đạt ở 1440 × 960, 768 × 1024 và 390 × 844. Đã mở Pinned và trình soạn qua sidebar mobile |

Ảnh thực tế ở giao diện tối gồm [desktop](screenshots/nextjs/home-desktop.png), [tablet](screenshots/nextjs/home-tablet.png), [mobile](screenshots/nextjs/home-mobile.png), [sidebar mobile](screenshots/nextjs/sidebar-mobile.png) và [trình soạn mobile](screenshots/nextjs/editor-mobile.png). Thanh DevTools trong ảnh hiển thị 768 × 1024 trên tablet và 390 × 844 trên mobile.

### Video demo

[Video nhóm quay ngày 29/11/2026](evidence/notespace-demo.mp4) theo dõi cùng một ghi chú trên bản Next.js triển khai ở Vercel. Các mốc dưới đây minh họa tương tác JavaScript và dữ liệu hiển thị trên các trang.

| Thời gian | Thao tác và kết quả quan sát được |
| --- | --- |
| 00:00–00:11 | Từ Home, tạo ghi chú `demo`, nhập nội dung `123`. Trình soạn hiển thị `Saved`. |
| 00:11–00:19 | Mở Pinned, quay lại trình soạn để ghim `demo`, rồi mở lại Pinned. Danh sách có thêm đúng ghi chú vừa ghim. |
| 00:19–00:31 | Chuyển `demo` vào Trash rồi khôi phục. Ghi chú xuất hiện lại trên Home. Mở lại ghi chú thấy nội dung `123` vẫn còn. |
| 00:31–00:40 | Chuyển `demo` vào Trash lần nữa, chọn xóa vĩnh viễn và xác nhận trong hộp thoại. Trash hiển thị 0 ghi chú. |

### Video demo trợ lý AI

Trong [video nhóm quay ngày 29/11/2026 (53 giây)](evidence/notespace-ai-demo.mp4), người dùng tạo ghi chú `demo`, nhập một đoạn tiếng Việt rồi xem trước và áp dụng lần lượt ba gợi ý của AI.

| Mốc trong video | Thao tác và kết quả |
| --- | --- |
| 00:17–00:20 | Chọn **Use as title** để đổi tên `demo` thành “Ứng dụng AI trong quản lý thời gian và ghi chú”. |
| 00:28–00:31 | Xem bản cải thiện văn phong rồi chọn **Replace text** để thay nội dung ghi chú. |
| 00:47–00:50 | Xem bản tóm tắt rồi chọn **Insert at top**. Bản tóm tắt xuất hiện ở đầu, đoạn văn vẫn còn bên dưới. |

## Đối chiếu dữ liệu trên Vercel

Ngày **29/11/2026** (giờ Việt Nam), Chrome mở bản Next.js công khai và đọc dữ liệu từ API production. `GET /api/test` trả HTTP 200. Với mỗi trang danh sách, phép thử so sánh toàn bộ ID trong các liên kết ghi chú trên giao diện với ID trong phản hồi API của chính lượt tải đó. [Mở NoteSpace](https://basic-web-note-frontend.vercel.app/) · [Kiểm tra kết nối](https://basic-web-note-backend.vercel.app/api/test)

| Trang | Đối chiếu với API | Kết quả quan sát |
| --- | --- | --- |
| Home | Các ghi chú có `trashed = false` | Khớp cả 10 ID trên tổng số 11 ghi chú |
| Pinned | Các ghi chú có `pinned = true` và `trashed = false` | Khớp cả 2 ID |
| Trash | Các ghi chú có `trashed = true` | Khớp 1 ID |
| Trình soạn | Mở một ghi chú đang hoạt động, so sánh tiêu đề, nội dung và tag với `GET /api/notes/:id` | Cả ba trường khớp |

Số lượng trên là kết quả tại thời điểm kiểm tra. Các thao tác tạo, sửa, xóa dùng cơ sở dữ liệu thử nghiệm ở phần trên. Với cùng commit `b113b38`, CI đã khởi tạo lược đồ và chạy kiểm thử API trên PostgreSQL 17. [Kết quả CI](https://github.com/CauDravan/basic-web-note/actions/runs/46173279499)

## Lighthouse

Lighthouse 13.6.0, cấu hình mobile mặc định, chạy trên bản production cục bộ với dữ liệu mẫu. Mở từng báo cáo HTML để xem chi tiết các chỉ số và audit.

| Trang | Performance | Accessibility | Best Practices | SEO | Báo cáo |
| --- | ---: | ---: | ---: | ---: | --- |
| Home | 100 | 100 | 100 | 100 | [Home](lighthouse/home.html) |
| Trình soạn ghi chú | 95 | 100 | 100 | 100 | [Note editor](lighthouse/editor.html) |
| Pinned | 100 | 100 | 100 | 100 | [Pinned](lighthouse/pinned.html) |
| Trash | 100 | 100 | 100 | 100 | [Trash](lighthouse/trash.html) |
