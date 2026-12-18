# Chim Pixel

1. Tạo repo mới trên GitHub, upload toàn bộ nội dung thư mục này (giữ nguyên thư mục `.github`).
2. Vào tab **Actions** → workflow **Build APK** → chờ chạy xong (khoảng 5–10 phút). Có thể bấm **Run workflow** nếu không tự chạy.
3. Mở lần chạy đã xong, kéo xuống **Artifacts** → tải `chim-pixel-apk`, giải nén ra `app-debug.apk`.
4. Chép sang điện thoại, bật "Cài từ nguồn không xác định" rồi cài.

Icon app: `assets/icon-only.png` (hình cú). Muốn đổi icon thì thay 3 file trong `assets/` (1024x1024).
Game nằm ở `www/index.html` (đã nhúng sẵn thư viện, chạy offline).
