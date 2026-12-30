# Bài làm Session 13 · Bài 13

Dự án sử dụng `starter-booking-app` đi kèm gói bài tập. Mốc mã gốc là `138d554`, chạy đạt 27/27 test trên Node.js 24.22.1. [Log mốc gốc](evidence/01-baseline.txt)

## 1. Review và tái hiện

Review được giao ở hội thoại Codex mới. Kết quả gồm 7 phát hiện từ hội thoại review và 1 phát hiện bổ sung khi thử ca biên. Tất cả được kiểm lại bằng request trực tiếp hoặc thao tác trong Chromium trên mã gốc, với SQLite tạm. [Biên bản review](review-report.md) · [Nhật ký giao việc](ai-log.md)

| Ca tái hiện | Thao tác trên mã gốc | Kết quả thực tế | Kết quả mong đợi |
|---|---|---|---|
| #1 Đổi giờ về quá khứ | Tại 09:35 giờ Việt Nam, tạo lịch cùng ngày từ 23:58 đến 23:59. Gửi `PATCH /api/bookings/<id>/reschedule` với `startTime=00:00` và `endTime=00:01`. | `200`, API ghi giờ mới. | `409`, giữ lịch 23:58–23:59. |
| #2 Đặt khi chưa tải danh sách phòng | Chặn `GET /api/rooms` trên trình duyệt, điền nội dung và bấm Đặt phòng với ô Phòng trống. | `201`, lịch lưu vào Phòng Sen. | Hiện lỗi tải phòng và chặn gửi khi chưa chọn phòng. |
| #3 Số buổi lặp thay đổi lúc xác nhận | Tạo lịch chặn tuần thứ hai rồi yêu cầu đặt ba tuần. Khi API báo hai tuần trống, hủy lịch chặn và gửi lại với `skipConflicts: true`. | `201`, tạo ba buổi. | Chỉ đặt hai ngày đã xác nhận hoặc yêu cầu xác nhận lại. |
| #8 Chuỗi lặp vượt phạm vi ngày | Gửi `date=9999-12-31`, `repeatWeekly=true`, `weeks=2` cùng phòng và khung giờ hợp lệ. Đọc lại danh sách lịch. | `201`, cơ sở dữ liệu có `+010000-01`. | Từ chối chuỗi trước khi ghi vì có ngày ngoài định dạng API. |

Các thao tác bổ sung cho phát hiện 4–7 được ghi trong [log kiểm lại review](evidence/02b-review-rechecks.txt). Ca đối chứng `2030-02-31` bị từ chối đúng với `400`. [Log request trực tiếp](evidence/02-reproduction.txt)

## 2. Sửa lỗi đổi lịch về giờ đã qua

`PATCH /api/bookings/:id/reschedule` xác nhận lịch gốc chưa bắt đầu. Sau kiểm tra trùng phòng, nhánh này ghi giờ mới mà chưa so giờ bắt đầu đích với thời điểm hiện tại. Vì ngày đặt giữ nguyên khi đổi giờ, một lịch trong tương lai của hôm nay có thể bị chuyển về một khung giờ đã qua.

Test hồi quy khởi động API thật với SQLite tạm và cố định đồng hồ của tiến trình đó ở 10:00 giờ Việt Nam. Test tạo lịch 11:00–12:00 rồi thử đổi về 09:00 và 10:00. Mỗi lần phải nhận `409` và đọc lại vẫn thấy lịch 11:00–12:00. Bản sửa lấy một mốc thời gian cho yêu cầu và dùng `isBookingNotStarted` để kiểm cả lịch gốc lẫn giờ đích trước khi ghi.

| Mốc | Commit | Lệnh và kết quả |
|---|---|---|
| Test trượt | `07423fd` | `npm test` có 27 pass, 1 fail. Ca 09:00 nhận `200` thay cho `409`. [Log đỏ](evidence/03-red.txt) |
| Bản sửa | `d2fd31d` | `npm test` có 28 pass, 0 fail. [Log xanh](evidence/04-green-before-refactor.txt) |

## 3. Refactor và bấm thử

Trong `server/index.js`, route tạo lịch xử lý cả đặt đơn lẫn lập chuỗi hằng tuần. Phần lập chuỗi được tách thành `createWeeklyBookings`. Route đọc và kiểm tra yêu cầu, sau đó gọi hàm này nếu có lặp. Hàm xử lý số tuần, tính ngày trống hay trùng, trả phản hồi và lưu chuỗi trong transaction.

Test API có sẵn `handles weekly recurring bookings, validation, and partial conflicts` đi qua nhánh lặp từ yêu cầu HTTP. Commit refactor `09a2abc` chỉ sửa `server/index.js`.

| Mốc | Tổng test | Pass | Fail | Bằng chứng |
|---|---:|---:|---:|---|
| Trước refactor | 28 | 28 | 0 | [Log sau bản sửa](evidence/04-green-before-refactor.txt) |
| Sau refactor | 28 | 28 | 0 | [Log sau refactor](evidence/05-after-refactor.txt) |

Build thành công. Chromium chạy bản build với SQLite trong bộ nhớ và bấm qua các luồng sau.

| Luồng | Kết quả |
|---|---|
| Phòng họp → lọc ngày → Đặt phòng này | Biểu mẫu điền đúng Phòng Trúc và ngày 03/02/2027. |
| Đặt một buổi → Lịch của tôi → Hủy lịch | Bấm Quay lại giữ trạng thái Đã đặt. Xác nhận hủy chuyển sang Đã hủy, tải lại vẫn còn thẻ và có thể đặt lại khung giờ. |
| Đặt lặp hai tuần, một tuần bị trùng | Hộp thoại báo còn một tuần trống. Sau xác nhận, Lịch của tôi hiển thị một buổi đúng ngày 10/02/2027. |

[Log build](evidence/06-build.txt) · [Log bấm thử](evidence/07-browser-smoke.txt) · [Ảnh lịch đã hủy](evidence/07a-cancelled-booking.png) · [Ảnh hộp thoại đặt lặp](evidence/07b-weekly-conflict.png)
