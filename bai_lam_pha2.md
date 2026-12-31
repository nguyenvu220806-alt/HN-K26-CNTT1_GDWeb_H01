# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:** Nguyễn Hồng 
- **Lớp:** CNTT1
- **Link repository:** https://github.com/nguyenvu220806-alt/HN-K26-CNTT1_GDWeb_H01/tree/main
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/01709514-a2e2-4cf7-9e18-304f5f491aac

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file banhxe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |img {
  width: 100%;
  height: 300px; |ảnh bị méo vì chiều cao luôn là 300px còn chiều rộng thay đổi theo khung. Ảnh nhỏ cũng bị kéo giãn cho đầy khung nên có thể mờ, vỡ. |img {
  max-width: 100%;
  height: auto; |
| 2 |@media (min-width: 768px) {
  .card { flex-basis: 48%; } |từ 1024px, cả hai truy vấn đều đúng. Hai quy tắc .card có cùng độ ưu tiên nên quy tắc viết sau (48%) thắng. Màn hình lớn chỉ hiện 2 thẻ mỗi hàng thay vì 3. |@media (min-width: 1024px) {
  .layout { flex-direction: row; }
  .sidebar { width: 240px; }
  .card { flex-basis: 31%; } |
| 3 |.card { flex-basis: 33.33%; } |3 thẻ đã chiếm gần 100% chiều ngang, cộng thêm gap hoặc margin thì vượt quá khung. Nếu khung có flex-wrap: wrap, thẻ thứ 3 rớt xuống hàng dưới. Nếu không, các thẻ bị co lại hoặc tràn gây cuộn ngang. Đề cũng yêu cầu rõ là 31%. |.card { flex-basis: 31%; } |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
