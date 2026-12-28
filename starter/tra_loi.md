## 1. Chiều cao phần đầu trang (.site-header)

- 390 px: 168 px

- 768 px: 113.6 px

- 1024 px: 72 px

- 1280 px: 72 px

## 2. Bề rộng nhỏ nhất để 3 khối nằm gọn một hàng

- Bề rộng: Khoảng 775 px – 790 px (tùy font chữ và trình duyệt).

- Lý do khác 768 px: Vì ở mốc 768 px, tổng bề rộng thực tế của 3 khối cộng với gap và padding lớn hơn không gian sẵn có, nên `flex-wrap: wrap đẩy .site-nav` xuống dòng dưới. Phải kéo rộng hơn 768 px thì cả 3 khối mới đủ chỗ nằm trên một hàng