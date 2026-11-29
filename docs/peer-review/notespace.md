# Góp ý NoteSpace nhận được

Ngày 29/11/2026, `hadess-95` gửi hai góp ý sau khi dùng thử NoteSpace. Nhóm đã tiếp nhận cả hai, triển khai trong PR #39, trả lời người góp ý và đóng issue. [Góp ý #37](https://github.com/CauDravan/basic-web-note/issues/37) · [Bản sửa #39](https://github.com/CauDravan/basic-web-note/pull/39) · [Phản hồi sau kiểm thử](https://github.com/CauDravan/basic-web-note/issues/37#issuecomment-7250749621)

### Tìm ghi chú ngay trên Home ở điện thoại

Ở 390 × 844, người dùng phải mở sidebar mới tìm được ghi chú. Nhóm thêm ô **Search notes** ngay dưới lời chào trên Home ở màn hình rộng tối đa 760 px. Ô này và sidebar dùng chung từ khóa, nên người dùng có thể tiếp tục tìm khi chuyển giữa hai nơi.

Trên Chrome 390 × 844 với dữ liệu thử, nhập `Checklist` khi sidebar đang đóng thu danh sách từ hai ghi chú còn một. [Ảnh Home khi tìm kiếm](../evidence/issue-37-home-mobile.png)

### Nhìn thấy và xóa được bộ lọc trong Trash

Khi chuyển từ Home sang Trash, từ khóa vẫn còn hiệu lực nhưng trước đây chỉ hiện trong sidebar. Nhóm giữ từ khóa để người dùng có thể tìm tiếp trong các ghi chú đã xóa, đồng thời hiển thị từ khóa và nút **Clear filter** ngay trên danh sách.

Trên Vercel với dữ liệu thật, tìm `Checklist` ở Home rồi mở Trash hiện 0 kết quả. Bấm **Clear filter** ngay trong Trash hiện lại 1 ghi chú, khớp với API. Nút cũng dùng được bằng phím Enter trên desktop. [Ảnh Trash ở trạng thái đang lọc](../evidence/issue-37-trash-mobile.png)

[Quay lại mục 11](../../README.md#11-peer-review-uiux)
