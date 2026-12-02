KEY MANAGER – HƯỚNG DẪN NHANH

1) Mở index.html để chạy thử giao diện.
2) Để PWA/offline hoạt động ổn định, tải toàn bộ thư mục lên hosting hỗ trợ HTTPS (ví dụ GitHub Pages hoặc Cloudflare Pages).
3) Mở đường dẫn HTTPS bằng Chrome trên Android.
4) Chọn menu ⋮ > Thêm vào màn hình chính / Cài đặt ứng dụng.

DỮ LIỆU:
- Key được lưu trong LocalStorage của trình duyệt trên thiết bị.
- Không tự động đồng bộ lên máy chủ.
- Nên xuất JSON định kỳ để sao lưu.
- Xóa dữ liệu trình duyệt có thể làm mất danh sách key nếu chưa sao lưu.

LƯU Ý:
- Khi sao chép lần đầu, key được đánh dấu ĐÃ SỬ DỤNG và lưu thời gian lần đầu.
- Sao chép lại không thay đổi thời gian đó.
- Sao chép hàng loạt chỉ đánh dấu những key chưa sử dụng.
