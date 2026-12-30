# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc server/index.js, tests/booking.api.test.js và tests/safety.api.test.js. Liệt kê tất cả các đường API hiện có và các trường hợp/nhánh xử lý chưa có test. | Liệt kê 7 đường API trong `server/index.js` và 14 trường hợp/nhánh xử lý chưa có test (đánh số từ 1 đến 14 theo từng API). | Đối chiếu danh sách 7 đường API và 14 trường hợp với mã nguồn trong `server/index.js` và 2 file test, sau đó chọn 3 trường hợp (1, 6, 13) để giao viết test. |
| 2 | Viết thêm test cho 3 trường hợp 1, 6, 13 vào thư mục tests/. Chỉ test hành vi hiện tại, không sửa code trong server/. Chạy npm test và báo lại tổng số test. | Thêm 3 test case vào cuối `tests/booking.api.test.js` (không sửa `server/`), chạy `npm.cmd test` báo 30/30 test pass (3 suites). | Kiểm tra `git status` xác nhận chỉ đổi `tests/booking.api.test.js`, xác nhận 30/30 test pass, sau đó khởi tạo git và commit (`a18c11a`). |
| 3 | Tách toàn bộ các đường API liên quan đến lịch (/api/bookings, /api/bookings/:id/cancel, /api/bookings/:id/reschedule) từ server/index.js sang file mới server/bookings.js. Giữ nguyên 100% hành vi, mã trạng thái HTTP và nội dung phản hồi. Không sửa test hay giao diện. Sau khi tách, chạy npm test. | Tạo `server/bookings.js` chứa `handleBookingRoutes`, cập nhật `server/index.js` gọi lại hàm này (`+3 / -203` dòng), chạy `npm.cmd test` báo 30/30 test pass. | Chạy kiểm tra lại số test trước và sau (đều 30/30 pass, 0 fail), kiểm tra `git status` và `git diff --stat a18c11a..c6050a2` xác nhận chỉ thay đổi `server/index.js` và thêm `server/bookings.js` (không đụng `tests/` hay `src/`), sau đó commit (`c6050a2`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch về logic hay phạm vi sửa code.
- Phát hiện bằng cách nào: Đã kiểm tra trực tiếp bằng các bước sau:
  - Kiểm tra phạm vi file thay đổi bằng `git status -s` và `git diff --stat a18c11a..c6050a2`: bước viết test chỉ sửa `tests/booking.api.test.js`; bước tách file chỉ tạo `server/bookings.js` (`+239` dòng) và sửa `server/index.js` (`+3 / -203` dòng), không sửa `tests/` hay `src/`.
  - Kiểm tra kết quả chạy test bằng `npm.cmd test` (`node --test`): trước và sau khi tách đều đạt **30/30 pass** (0 fail, 0 skipped) trên cả 3 suite (`Booking API`, `date helpers`, `Booking API safety`).
  - Ghi nhận kỹ thuật nhỏ khi chạy lệnh: trên Windows PowerShell, lệnh `npm test` bị chặn bởi ExecutionPolicy đối với `npm.ps1`, nên đã chạy bằng `npm.cmd test` và thu được kết quả đầy đủ.
- Đã xử lý và kiểm lại ra sao: Không cần sửa lại mã nguồn; chỉ cần hoàn tất thêm bước mở web kiểm tra thủ công 3 thao tác (đặt lịch, hủy một lịch, hủy một chuỗi lặp) và điền kết quả vào mục 4 của `answers.md`.
