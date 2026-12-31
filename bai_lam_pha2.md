# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:**Tạ Hà Việt
- **Lớp:**CNTT2
- **Link repository:**https://github.com/haviet982008-netizen/HN-K26-CNTT2-GDWeb-H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [ x ] Ảnh co giãn
- [ x ] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [ x ] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [ x ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | 	Dòng 3–4 trong img có width: 100%; và height: 300px; |Ở màn hình 390px, banner rộng khoảng 343px nhưng bị ép cao 300px, khiến ảnh bị kéo dài theo chiều dọc. Với tỉ lệ gốc 3:1, ảnh chỉ nên cao khoảng 114px. |Dùng max-width: 100%; và height: auto; để ảnh co theo khung và giữ tỉ lệ gốc. |
| 2 | Dòng 19 viết @media (min-width: 768)| Khi tăng từ 767px lên 768px, trình duyệt vẫn bỏ qua quy tắc trong khối này vì thiếu đơn vị. Ở 1280px, thẻ vẫn nằm ngang do quy tắc gốc ở dòng 8.| Sửa thành @media (min-width: 768px).|
| 3 | Dòng 8 đặt flex-direction: row; và dòng 21 đặt flex-direction: column; cho .card.| Ở 390px, ảnh nằm cạnh nội dung khiến phần chữ bị thu hẹp. Nếu chỉ sửa dòng 19, từ 768px trở lên ảnh lại nằm trên nội dung, trái với yêu cầu.|Đặt flex-direction: column; ở dòng 8 và flex-direction: row; ở dòng 21. Giữ flex-basis: 100%; để mỗi hàng vẫn có một thẻ. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |862 | Không|
| 768px |1 |862 |Không |
| 1280px | 1| 1100| Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:


