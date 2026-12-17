# Quản lý & Thêm sản phẩm - Linh Kiện Pin Tháp Mười

- **Định danh gói:** `vn.io.linhkienpinthapmuoi.wooapp`
- **Phiên bản:** `v1.0.16`
- **Bản quyền:** Copyright © Mr. Nghi - Linh Kiện Pin Tháp Mười

## Cấu trúc bộ mã nguồn đầy đủ
- `index.html`: Toàn bộ giao diện & logic ứng dụng (thanh tiêu đề và nút trong suốt, đồng hồ vàng, tự động lưu nháp/API, lịch sử phát triển thu gọn, chữ ký Google & chống sao chép, OTA Google Drive).
- `manifest.json`: Cấu hình PWA (cài trực tiếp ra màn hình chính điện thoại).
- `version.json`: Tệp manifest mẫu để tải lên Google Drive cấu hình OTA.
- `.github/workflows/build.yml`: Workflow GitHub Actions đóng gói tự động.
- `README.md`: Tài liệu hướng dẫn.

## Cách đưa lên GitHub
1. Giải nén file zip này.
2. Tạo repository mới trên GitHub và tải toàn bộ nội dung bên trong thư mục lên nhánh `main`.
3. Vào **Settings → Pages → Deploy from a branch (`main`)** để chạy ứng dụng web trực tuyến.
