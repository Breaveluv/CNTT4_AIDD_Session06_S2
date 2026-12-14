# Quy ước dự án device-api

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices)
- Chạy test: `npm test`
- Kiểm đầy đủ (test và kiểm tên): `npm run check`
- Chỉ kiểm quy ước tên: `node scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server và bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route `onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`
- `src/store/device_store.js`: đọc/ghi dữ liệu thiết bị (`readDevices`)
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: trả phản hồi JSON bằng `reply`, `replyError`, `readBody`
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý
- `test/`: bộ test tự động (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`)

## Quy ước code
- Tên tệp mã nguồn và tệp test dùng chữ thường nối bằng dấu gạch dưới, ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang, bắt đầu bằng `/`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route đặt tên bắt đầu bằng `on` (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js` (route cố định đặt trước route có `:code`).
- Chuẩn hóa mã, xếp thứ tự mã và so tên người phải gọi hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`; không viết hàm mới trùng chức năng.
- Trả kết quả bằng `reply` (dạng `{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (dạng `{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc để mã thử nghiệm ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: đây là luật chung của nhóm, sai tên thì sửa lại tên cho đúng.
- Không cài thêm gói npm ngoài (không chạy `npm install`): dự án chỉ dùng Node thuần (`node:http`).
- Không tự `git commit` thay Nam: Nam cần đọc `git diff` trước rồi mới commit.
