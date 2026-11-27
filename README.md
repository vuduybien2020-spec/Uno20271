# UNO TẾT 2027 — bản mã nguồn đồng bộ

Game UNO online độc lập, tối đa 6 người/phòng tính cả chủ phòng. Có phòng chờ, mã phòng, QR mời người chơi, bài riêng từng người, chat và 8 emoji. Không tích hợp TikTok LIVE.

## Chạy thử
- Cài Node.js 18 trở lên.
- Trong thư mục dự án chạy `npm install` rồi `npm start`.
- Mở `http://localhost:8080`.

## Đưa lên Railway
- Đưa toàn bộ nội dung thư mục này lên GitHub (giữ nguyên `server.js`, `package.json` và thư mục `public`).
- Railway kết nối đúng repository/branch và deploy bằng lệnh `npm start`.
- Trong Settings → Networking, tạo Public Domain trỏ vào port do Railway cấp; ứng dụng tự đọc `process.env.PORT`.
- Kiểm tra `/api/health` phải trả JSON có `ok: true`.

## Cách chơi
- Mở `/admin.html` để tạo phòng.
- Gửi QR hoặc link mời cho người chơi; chủ phòng mở link riêng “Mở bàn chơi với tư cách chủ phòng” để vào bàn bằng tài khoản chủ phòng.
- Cần ít nhất 2 người để bắt đầu; tối đa 6 người tính cả chủ phòng.
- Khi còn 1 lá, người chơi phải bấm UNO. Nếu chưa hô và người khác bắt được trước khi tới lượt tiếp theo, bị phạt rút 2 lá.
- +2/+4 không cộng dồn; người kế tiếp rút bài và mất lượt. Đây là bản MVP, cần kiểm thử thực tế trước khi mở rộng.
