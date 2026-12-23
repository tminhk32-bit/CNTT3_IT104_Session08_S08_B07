# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Đào Tuấn Minh

Lớp: HN-K26-CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

|Đoạn mã (tệp, dòng)|Quyết định|Lý do|Bằng chứng|
|-|-|-|-|
|`\* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6)|giữ|quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền|ngăn computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320|
|`body { font-family: Manrope, Arial, sans-serif; font-size: 1rem; line-height: 1.6; color: #1f2a30; background-color: #f4f8f9; }` (`css/style.css`, dòng 8 đến 14)|giữ|khớp bảng màu, phông và cỡ chữ thân trang trong yêu cầu|ngăn computed: `font-size: 16px`, `line-height: 25.6px`, `color: rgb(31, 42, 48)`|
|`.site-header` thiếu `top: 0` (`css/style.css`, dòng 15 đến 21)|sửa|thêm `top: 0` để phần đầu trang dính đúng mép trên khi cuộn|ngăn computed trước sửa: `position: sticky`, `top: auto`; sau khi cuộn ở 390px và 1280px không bám mép trên|
|`.product-list { position: relative; }` (`css/style.css`, dòng 65 đến 67)|loại bỏ|làm sai điểm tựa cho `.badge`, khiến nhãn bị đẩy ra ngoài thẻ và chồng nhau|đo vị trí ở 390px và 1280px: hai `.badge` trùng tọa độ trên `.product-list`|
|`.product-card` có `height: 22rem;` và thiếu `position: relative;` (`css/style.css`, dòng 70 đến 79)|sửa|bỏ `height: 22rem;` để thẻ tự giãn theo nội dung, thêm `position: relative;` làm điểm tựa cho `.badge`|hình hộp thẻ cốc 600 ml trước sửa có `height` cố định gây tràn mô tả; sau sửa bao trọn nội dung|
|khối `<article class="product-card">` và nội dung mô tả hoặc giá (`index.html`, dòng 26 đến 55)|giữ|đủ 3 sản phẩm, 2 nhãn giảm giá, không mất câu chữ nào|đối chiếu nội dung với `yeu\_cau\_gui\_ai.md`; kiểm tra W3C HTML|

## Công cụ nào thấy vấn đề nào

|Vấn đề (tệp, dòng)|Script|Trình kiểm W3C|DevTools (Styles, Computed, hình hộp)|So với yêu cầu ở 390 px và 1280 px, có cuộn trang|
|-|-|-|-|-|
|`.site-header` thiếu `top: 0` (`css/style.css`, dòng 15–21)|không|không|thấy |thấy |
|`.product-list` làm điểm tựa sai cho `.badge`(`css/style.css`, dòng 65–67)|không|không|thấy|thấy|
|`.product-card` cố định `height: 22rem` (`css/style.css`, dòng 70–79)|không|không|thấy|thấy|

## Việc dùng AI (bỏ trống nếu không dùng)

* tôi đã hỏi: rà soát `index.html` và `css/style.css` theo `yeu\_cau\_gui\_ai.md`, chỉ ra lỗi kèm dòng và hậu quả, sửa mã và điền mẫu `nhat\_ky.md`
* đề xuất tôi giữ, và cách tôi kiểm chứng: giữ cấu trúc HTML, bảng màu hoặc phông và quy tắc khởi tạo, kiểm chứng bằng `python kiem\_tra.py`, W3C Validator và DevTools ở 390 px, 1280 px
* đề xuất tôi loại, và vì sao: loại `position: relative` trên `.product-list` và `height: 22rem` trên `.product-card` vì gây chồng nhãn `SALE 30%` và tràn chữ thẻ sản phẩm

