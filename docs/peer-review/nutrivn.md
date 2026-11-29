# Góp ý của NoteSpace cho NutriVN

Ngày 29/11/2026, NoteSpace gửi hai góp ý về luồng ghi nhật ký ăn uống. [NutriVN #93](https://github.com/Tl4826/Myproject/issues/93)

## Kết quả xử lý của NutriVN

**Đã sửa 2/2 · Issue đã đóng.** NutriVN xử lý cả hai góp ý trong PR #94 và đã merge vào `main` ngày 29/11/2026. Nhóm ghi trong PR rằng đã kiểm tra liên kết quét trên Chromium ở chiều rộng 375 px và thử tìm món bằng tiếng Việt có dấu lẫn không dấu. [Bản sửa và kết quả kiểm thử của NutriVN](https://github.com/Tl4826/Myproject/pull/94)

| Góp ý | Thay đổi đã merge |
| --- | --- |
| Mở màn quét từ nhật ký trống | Người dùng có thể bấm liên kết ngay trong nhật ký trống để đến khu vực quét món. |
| Tìm món khi AI nhận diện sai | Danh sách món thay thế cho phép lọc theo tên có dấu, tên không dấu hoặc mã món. |

## Góp ý NoteSpace đã gửi

1. **Mở màn quét từ nhật ký trống.** Khi chưa có món, nhật ký hướng dẫn người dùng bấm **Quét món ăn**, nhưng cụm chữ này chưa bấm được. Đề xuất cho người dùng bấm ngay vào lời nhắc để mở màn quét hiện có và ghi món đầu tiên.
2. **Tìm theo tên khi AI nhận diện sai món.** Người dùng có thể chọn lại từ danh sách 100 món. Đề xuất đặt ô **Tìm tên món** ngay trên danh sách và lọc trong lúc gõ. Ví dụ, nhập `pho` sẽ thấy các món có chữ “phở” để chọn lại.

[Quay lại mục 11](../../README.md#11-peer-review-uiux)
