# Bài 13 · Review, sửa và dọn dự án đặt phòng

- [Biên bản review](review-report.md) ghi 8 phát hiện trên mã gốc.
- [Bài làm](answers.md) trình bày cách tái hiện, bản sửa, refactor và kết quả kiểm thử.
- [Nhật ký giao việc](ai-log.md) ghi lời giao review và phần kiểm chứng độc lập.
- [Bằng chứng](evidence/) gồm log chạy lệnh và ảnh giao diện.

## Chạy dự án

Cần Node.js từ 22.13.0. Chạy từ thư mục dự án.

```sh
npm ci
npm test
npm run build
npm start
```

Mở [ứng dụng đặt phòng](http://localhost:5191). SQLite tự tạo dữ liệu mẫu trong `server/data.db`. Bộ test API dùng cơ sở dữ liệu tạm.
