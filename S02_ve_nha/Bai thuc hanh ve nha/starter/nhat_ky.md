# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Võ Phan Đăng Khoa
Lớp: IT01

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" (`<h2>`) | Giữ | Đúng cấp mục lớn, cùng cấp với mục "Đăng ký" và đặt ngay sau mục "Đăng ký", trước `<hr>` | Script `kiem_tra.py`: mục "Dàn ý của trang khớp với đề" đạt |
| Các tiêu đề câu hỏi con (`<h3>`) và đoạn trả lời (`<p>`) | Giữ | Đúng thứ bậc tiêu đề (`h2` -> `h3`), không nhảy cấp, dùng thẻ đoạn văn cơ bản của Session 01 | Script `kiem_tra.py`: mục "Đúng một h1, cấp tiêu đề không nhảy bậc" đạt; W3C Validator: 0 lỗi, 0 cảnh báo |
| Thẻ `<details>` và `<summary>` cho danh sách câu hỏi đóng/mở | Loại bỏ | Nằm ngoài phạm vi kiến thức Session 01 (đề chỉ cho phép dùng các thẻ đã học ở buổi 1) | Đề bài mục 5 & mục 6 quy định chỉ dùng kiến thức Session 01, thay bằng cặp thẻ `<h3>` và `<p>` |
| Thuộc tính `style="margin-top: 16px;"` trên thẻ `<h2>` | Loại bỏ | Buổi này chưa dùng CSS kể cả thuộc tính `style` inline | Script `kiem_tra.py`: mục "Không có CSS và JavaScript" đạt sau khi xóa thuộc tính `style` |

## Câu lệnh đã gửi cho AI

Viết thêm mục lớn "Câu hỏi thường gặp" đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang cho trang HTML giới thiệu giải chạy Một Vòng Sân Trường. Mục gồm 3 câu hỏi thường gặp của sinh viên, mỗi câu hỏi là một tiêu đề con kèm một đoạn trả lời ngắn gọn, chỉ sử dụng các thẻ HTML cơ bản  không dùng CSS hay JavaScript.
