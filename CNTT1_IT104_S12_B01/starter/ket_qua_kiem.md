# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Bùi Gia Bảo
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu "Sản phẩm": khoảng 42 px (bị bẻ hai dòng); nút "Thêm vào giỏ": khoảng 25 px. Cả hai đều thấp hơn 44 px. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth = 390; scrollWidth = 390 (không còn cuộn ngang) |
