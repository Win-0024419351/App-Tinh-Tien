# Tính tiền lời

Web app tính tiền lời theo tháng (HTML + CSS + JavaScript thuần, không cần cài đặt hay build).
Chạy tốt trên máy tính và điện thoại, cài được như app (PWA), dùng được khi mất mạng.

## Cách tính
- Đủ tháng: tính theo lời mỗi tháng.
- Ngày lẻ còn lại: mỗi ngày tính 1/30 tháng.
- Lời mỗi tháng nhập theo số tiền (₫) hoặc theo % trên tiền gốc.

## Đưa lên GitHub Pages
1. Tạo repository mới, tải toàn bộ file trong thư mục này lên.
2. Vào **Settings → Pages**, chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`.
3. Chờ khoảng 1 phút, mở link `https://<tên-github>.github.io/<tên-repo>/`.

## Cài thành app
- **Điện thoại Android (Chrome):** menu ⋮ → *Thêm vào màn hình chính*.
- **iPhone (Safari):** nút Chia sẻ → *Thêm vào MH chính*.
- **Máy tính (Chrome/Edge):** bấm biểu tượng cài đặt ở thanh địa chỉ.

Dữ liệu chỉ lưu trong trình duyệt của thiết bị (localStorage), không gửi đi đâu.
Khi sửa code, hãy tăng số phiên bản `CACHE` trong `sw.js`.
