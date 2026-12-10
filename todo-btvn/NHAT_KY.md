# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Nguyễn Dương Phương Trang
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Planning
- Cài đặt hỏi trước đã bật: Có
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không có khác biệt (mã thoát `0`) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js | 20 +++++++++++++++++---` (1 tệp thay đổi) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi hoàn tất sửa `todo.js` | `8/8 tình huống đạt.` (so với `5/8` ở điểm xuất phát) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `M todo.js` (`17 insertions(+), 3 deletions(-)`), không có tệp mới hay sửa tệp ngoài phạm vi |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; `undone abc` in `Số việc không hợp lệ: "abc".` với mã thoát `1` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ sửa duy nhất tệp `todo.js`, không tạo thêm tệp khác | Giữ | Đúng ràng buộc trong `YEU_CAU.md`; `git status --short` chỉ báo `M todo.js` |
| Tách hàm `findTask` dùng chung cho `done` và `undone` | Giữ | Tránh lặp lại logic kiểm tra số hợp lệ và tìm việc theo ID, vẫn giữ nguyên hành vi lệnh `done` |
| Hàm `undone` kiểm tra thiếu số, việc chưa xong và giữ nguyên dữ liệu khi lỗi | Giữ | Qua toàn bộ `8/8` tình huống của `kiem_tra.js` và khớp hoàn toàn khi so `ban_luu.txt` với `ban_sau.txt` |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)
