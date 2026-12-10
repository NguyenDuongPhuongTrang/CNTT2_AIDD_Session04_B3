# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong trở về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal qua `node todo.js <lệnh>`. Tệp chính là `todo.js` ở thư mục gốc của dự án, hiện đã có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js` (chứa `nextId` và danh sách `tasks` gồm `id`, `title`, `done`). Khi chạy `list`, mỗi việc in dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`; khi lệnh không làm được, app in một dòng nêu lý do và thoát mã 1.

Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi tên hay cách lưu của `todos.json`. Lệnh `undone` chỉ thay đổi trạng thái của đúng việc được chỉ định và giữ nguyên các việc khác; khi lỗi phải in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu. Ba lệnh cũ (`add`, `list`, `done`) phải chạy và in ra y như trước.

Tiêu chí hoàn thành:
- Có việc #1 đã xong ("Đặt phòng họp") và #2 đã xong ("Gửi lịch demo"): chạy `node todo.js undone 1` in đúng một dòng `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` thấy `#1 [ ] Đặt phòng họp` còn `#2 [x] Gửi lịch demo` giữ nguyên.
- Thiếu số: chạy `node todo.js undone` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không hợp lệ: chạy `node todo.js undone abc` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không có trong danh sách: chạy `node todo.js undone 999` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Việc đang chưa xong (ví dụ #2 đang ở trạng thái `[ ]`): chạy `node todo.js undone 2` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Ba lệnh cũ: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js list`, `node todo.js done 1` vẫn in đúng định dạng và hoạt động y như trước.
```

