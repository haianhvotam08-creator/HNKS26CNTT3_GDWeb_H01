# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Nguyễn Hải Anh
- **Lớp:**CNTT3
- **Link repository:**https://github.com/haianhvotam08-creator/HNKS26CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/gGpks7BrgZ4F

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi kích thước màn hình (đặc biệt trên mobile 390px và tablet 768px), ảnh bị ép cứng chiều cao 300px nên bị méo, biến dạng tỷ lệ khung hình. | Đổi thành `max-width: 100%; height: auto;` (hoặc thêm `object-fit: cover;` nếu cần chiều cao cố định). |
| 2 | `@media (min-width: 768) { ... }` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ quy tắc media query này. Từ 768px trở lên (cả 1280px), `.hero` và `.card` vẫn xếp dọc thay vì chuyển sang nằm ngang. | Thêm đơn vị `px`: `@media (min-width: 768px) { ... }`. |
| 3 | `@media (min-width: 1024px) { .card { flex-basis: 50%; } }` | Từ 1024px trở lên (như màn 1280px), do `.card-list` có khoảng cách `gap`, việc đặt `flex-basis: 50%` làm tổng chiều rộng 2 thẻ + `gap` vượt quá 100%, khiến thẻ thứ 2 bị rớt xuống dòng dưới (chỉ hiển thị 1 thẻ/hàng). | Trừ đi khoảng cách `gap` (ví dụ `flex: 0 0 calc(50% - 0.625rem);` khi `gap: 1.25rem;`). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358px | Không |
| 768px | 1 | 736px | Không |
| 1280px | 2 | 534px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo hoàn toàn khớp với yêu cầu ở Mục 4.7: số thẻ trên hàng đầu lần lượt là 1 / 1 / 2 ứng với các mốc 390px / 768px / 1280px, bố cục chuyển đổi đúng hướng và không xuất hiện thanh cuộn ngang.