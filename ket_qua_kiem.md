# Phiếu kết quả đo trang cũ

Họ tên: Hoàng Ngọc Sơn
Lớp: CNTT1
Trình duyệt và phiên bản: Chromium 157 (theo số đo mẫu của đề)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả |
|---|---|
| Trang cũ, chưa có thẻ viewport: `innerWidth` | 980 |
| Sau khi thêm viewport, trước khi xóa bố cục cũ: `document.documentElement.scrollWidth`; khối tràn | 512 px; khung lọc 240 px và các thẻ sản phẩm rộng cố định 200 px làm nội dung tràn mép phải |
| Chiều cao liên kết menu và nút “Thêm vào giỏ” ở bố cục cũ | Liên kết menu là chữ 14 px nội tuyến, bị xuống hai dòng; nút “Thêm vào giỏ” cao 25 px (theo số đo mẫu của đề) |
| Sau khi hoàn thành: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | 390 px và 390 px |