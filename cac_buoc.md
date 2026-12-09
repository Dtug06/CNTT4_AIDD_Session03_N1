# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi trường người phụ trách từ `owner` sang `assignee` trong dữ liệu và khi đọc dữ liệu. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | Không có dòng khác với bản lưu. |
| 2 | Thêm Ánh vào danh sách nhóm. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | Chỉ thêm dòng `- Ánh: 0` ngay sau `- An: 1`. |
| 3 | Thêm mục việc chưa giao ở cuối báo cáo chung, chỉ lấy việc chưa xong. | `node src/app.js 2026-12-11` | Có dòng của Ánh và hai dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`. |

Ở mỗi bước, chạy `npm test` (Windows PowerShell dùng `npm.cmd test`) và so
`node src/app.js 2026-12-11 Nam` với báo cáo riêng ban đầu. Chạy các lệnh
có `diff` trong Git Bash.

Đây là kế hoạch cho bản test thực hiện với Codex.
