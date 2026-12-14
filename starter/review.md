# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test qua 11/11 nhưng kiểm tên chưa đạt (mã thoát 1): `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList` (`Kiểm tên: 4 chỗ sai.`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` dạng camelCase thay vì chữ thường nối dấu gạch dưới | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đặt tên tệp test `test/checkList.test.js` dạng camelCase thay vì chữ thường nối dấu gạch dưới | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối dấu gạch ngang | Tin nhắn 7 | Chạy `npm run check` và `git diff src/server.js` |
| Đặt tên hàm xử lý route là `getCheckList` (không bắt đầu bằng `on`) và tách sang `src/routes/checkList.js` thay vì đặt trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check`, `git diff src/server.js`, và đọc `src/routes/checkList.js` |
| Viết mới hàm `cleanCode` trùng chức năng với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git log --oneline` (`671b810`) |
| Viết mới hàm `codeOrder` trùng chức năng với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` báo 4 lỗi sai quy ước đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`). Ngoài ra agent còn tự viết lại hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
