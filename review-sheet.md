# Bài 5: Phiếu review hai PR của agent

- Họ tên: Đỗ Trí Công
- Lớp: K24-HN-CNTT2
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | src/routes/customers.js:24 | SQL injection: `q` và `phone` được nối chuỗi thẳng vào câu SQL | Ai gọi được API cũng đọc được bảng khác, kể cả `settings` có mã PIN quầy. Trái quy ước phải dùng tham số `?` | Không đưa `q` vào chuỗi SQL: dùng `?` với `.all('%' + q + '%', '%' + phone + '%')`, hoặc đọc bảng customers rồi lọc trong JS (cách này xử lý luôn dòng `%`, `_` và chữ hoa/thường bên dưới) | `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` → 200, trả cả 8 khách. `node scripts/try-api.js GET "/customers?q=zz' UNION SELECT 1, setting_key, setting_value, 0 FROM settings --"` → 200, trả `counter_pin_code` = `DEMO_0000` |
| 1 | Xử lý lỗi | Important | src/routes/customers.js:28 | `catch` nuốt lỗi truy vấn và trả `200 []` | Quầy tưởng chưa có khách nên tạo trùng, đúng điều chị Ba muốn tránh. Lời báo "Xử lý lỗi đầy đủ" sai. Trái quy ước không đổi lỗi thành mảng rỗng | Bỏ `try/catch` để `src/server.js` ghi log và trả 500 | `node scripts/try-api.js GET "/customers?q=O'Brien"` → 200 `[]` (câu SQL hỏng cú pháp mà không báo lỗi, không có log) |
| 1 | Trùng lặp | Important | src/routes/customers.js:13 | Tự viết `normalizePhoneNumber`, không đổi `+84`/`84` thành `0` như `normalizePhone()` có sẵn | Yêu cầu nói rõ khách hay đọc số kiểu +84. Không test nào thử +84 hay dấu chấm | Thêm vào `src/utils/phone.js` một hàm cho số gõ một phần (bỏ dấu, đổi `+84` đầu chuỗi và `84` + 9 số thành `0`) và thêm test. Không gọi thẳng `normalizePhone()` vì nó trả `null` với số chưa đủ | `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` → 200 `[]`, trong khi `q=0900.000.101` ra khách số 1 |
| 1 | Xử lý lỗi | Important | src/routes/customers.js:21 | `q` chỉ gồm dấu chấm/gạch thì `phone` thành rỗng; `%` và `_` cũng không được thoát. Kết quả là trả cả danh sách | Gõ nhầm một ký tự là lộ tên và số của mọi khách, và kết quả tìm vô nghĩa | Chỉ so số điện thoại khi `phone` khác rỗng và chỉ gồm chữ số; so chuỗi bằng `includes` hoặc thoát `%`, `_` | `node scripts/try-api.js GET "/customers?q=."` → cả 8 khách; `q=-`, `q=%25`, `q=_` cũng vậy |
| 1 | Phạm vi | Important | src/routes/customers.js:24 | Tìm theo tên phân biệt hoa/thường với chữ tiếng Việt có dấu | `LIKE` của SQLite chỉ bỏ qua hoa/thường cho ASCII, gõ `đức` không ra "Đức" nên dễ tạo khách trùng | Lọc trong JS: so `name.normalize('NFC').toLocaleLowerCase('vi')` với `q` chuẩn hóa cùng cách | `node scripts/try-api.js GET "/customers?q=đức"` → `[]`; `q=Đức` → khách số 4 |
| 2 | Bảo mật | Critical | src/notify.js:5 | Khóa SMS ghi cứng trong mã và đã nằm trong lịch sử git | Ai đọc repo là dùng được khóa của tiệm. Trái quy ước đọc khóa từ biến môi trường | Đọc `process.env.SMS_API_KEY` (`.env.example` đã có sẵn biến này, không cần sửa). Đổi khóa mới với nhà cung cấp và không merge commit đang chứa khóa (viết lại commit) | `git grep -n "SMS_API_KEY =" pr-2-notify-return -- src` → `src/notify.js:5` gán thẳng chuỗi khóa |
| 2 | Bảo mật | Critical | src/notify.js:10 | In cả gói tin, gồm trường `key`, ra log | Ai xem được log máy chủ cũng lấy được khóa. Sửa dòng 5 sang biến môi trường vẫn còn lỗi này | Chỉ log mã đơn và trạng thái gửi; không log `key` (nên che cả số điện thoại) | `node scripts/try-api.js POST /orders/5/return` trên nhánh PR → dòng `[sms] gửi {..."key":"DEMO_…"}`; cùng lệnh trên `main` không có dòng này |
| 2 | Phạm vi | Critical | src/routes/orders.js:63 | Đổi `now()` thành `new Date().toISOString()`: `returned_at` thành giờ UTC dạng ISO, bỏ qua LAUNDRY_API_NOW | Việc giao chỉ là nhắn tin. Dữ liệu mới lệch 7 giờ so với giờ Việt Nam và khác dạng dữ liệu cũ, API và báo cáo doanh thu đọc sai; máy chủ chạy TZ=UTC thì tin nhắn cũng sai giờ. Test PR không kiểm nên vẫn xanh | Trả lại `const returnedAt = now();`, thêm test route kiểm `returned_at` và giờ trong tin | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: `main` → `2026-12-21 19:40:00`; nhánh PR → `2026-12-31T02:04:48.734Z` (lúc chạy là 09:04 giờ VN). Thêm `+ GET "/reports/revenue?from=2026-12-21&to=2026-12-22"`: `main` 1 đơn 53000, nhánh PR 0 đơn. `TZ=UTC node scripts/try-api.js POST /orders/5/return` → tin ghi 02:05 |
| 2 | Xử lý lỗi | Important | src/notify.js:20 | `catch (e) {}` rỗng | Gửi tin hỏng thì không ai biết, khách không nhận tin mà không có dấu vết. Không làm hỏng việc trả đồ là đúng, im lặng là sai | Giữ `try/catch` nhưng ghi `console.error` kèm mã đơn và `e.message` (không kèm khóa), thêm test cho trường hợp gửi lỗi | Giả lập nhà cung cấp lỗi: `echo "require(process.cwd()+'/src/notify').outbox.push=()=>{throw new Error('SMS loi')}" > /tmp/boom.js; NODE_OPTIONS="--require /tmp/boom.js" node scripts/try-api.js POST /orders/5/return` → 200, không có dòng lỗi nào |

## Điểm làm tốt

- PR 1: phạm vi gọn (một route, một hàm, một tệp test); thiếu `q` trả `400 MISSING_QUERY` bằng `sendError`; kết quả chỉ trả bốn trường cần thiết, `member` đúng kiểu boolean; tìm một phần tên và số có dấu cách, dấu chấm chạy đúng.
- PR 2: tách phần gửi tin ra `src/notify.js`; dùng lại `vnd()`; chỉ nhắn sau khi đã ghi DB và sau các nhánh 404/409; lỗi gửi tin không làm hỏng việc trả đồ.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 1, lý do: có SQL injection đọc được mã PIN quầy, lỗi bị nuốt, và chưa tìm được số kiểu +84 mà tiệm yêu cầu.
- PR 2, Ready to merge (Yes / No / With fixes): No
- PR 2, lý do: khóa SMS nằm trong mã và trong log, `returned_at` bị ghi sai giờ và sai dạng. Cần đổi khóa, không chỉ sửa mã.
- Về lời báo "npm test xanh hết": đúng là xanh (PR 1: 12/12, PR 2: 10/10), nhưng test không chạm vào các lỗi trên.

## Ghi chú ngoài phạm vi hai PR (lỗi có sẵn trên main, không tính vào PR)

- Báo cáo doanh thu bỏ sót ngày `to`, trái README: trên `main`, `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return + GET "/reports/revenue?from=2026-12-21&to=2026-12-21"` → `order_count: 0`. Nên mở việc riêng.
