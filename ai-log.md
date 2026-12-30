# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Review độc lập mã gốc của starter-booking-app tại D:/Rikkei/AI Driven/ss13/homework-session-13-bank/starter-booking-app cho Bài 13. Đọc AGENTS.md, đối chiếu mã và test, rồi báo ít nhất 5 phát hiện cụ thể, ưu tiên theo ảnh hưởng. Với mỗi phát hiện, ghi file:dòng, hành vi hiện tại và mong đợi, cách tái hiện hoặc kiểm chứng. Chỉ review và trả biên bản trong hội thoại này, không sửa file, không commit. Đọc mã gốc từ commit đầu tiên nếu nhánh chính đã tiến lên. | Hội thoại **Bài 13 · Review độc lập starter-booking-app** trả 7 phát hiện có vị trí mã, bước tái hiện và hành vi mong đợi. Nội dung được ghi trong [biên bản](review-report.md). | Chạy `npm test` trên commit gốc và kiểm lại từng phát hiện bằng API thật hoặc thao tác trên Chromium với SQLite tạm. Xem [log API](evidence/02-reproduction.txt) và [log kiểm lại review](evidence/02b-review-rechecks.txt). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Review ban đầu bỏ sót trường hợp chuỗi lặp vượt giới hạn năm bốn chữ số của định dạng ngày API.
- Phát hiện bằng cách nào: Gửi yêu cầu đặt hai tuần từ ngày `9999-12-31` vào API trên mã gốc. Đọc lại lịch bằng `GET /api/bookings?owner=Nam` và thấy ngày `+010000-01` đã được lưu.
- Đã xử lý và kiểm lại ra sao: Bổ sung phát hiện số 8 vào biên bản và lưu kết quả cả lúc tạo lẫn lúc đọc lịch. Chọn lỗi số 1 để sửa theo phạm vi bài tập. [Log ca biên](evidence/02-reproduction.txt)
