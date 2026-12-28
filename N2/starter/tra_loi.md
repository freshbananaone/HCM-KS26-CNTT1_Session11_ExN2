# Trả lời bài N2

## 1. Chiều cao phần đầu trang

| Bề rộng màn hình | Chiều cao phần đầu trang |
| --- | --- |
| 390 px | 168 px |
| 768 px | 113.6 px |
| 1024 px | 72 px |
| 1280 px | 72 px |

Các giá trị trên được đối chiếu với đề bài và ảnh mẫu, không phải kết quả đo trực tiếp bằng DevTools.

## 2. Bề rộng tối thiểu để ba khối nằm trên một hàng

Ước tính khoảng 799 px (xấp xỉ 800 px), khi phông Manrope đã tải.

Ở 768 px, khối media đã áp dụng bố cục hàng ngang, nhưng `flex-wrap: wrap` vẫn cho phép khối điều hướng xuống dòng vì tổng bề rộng của tên sân, biểu mẫu tìm sân, danh sách liên kết, hai khoảng cách `gap` và phần đệm hai bên lớn hơn 768 px.

Khi bề rộng đủ chứa toàn bộ ba khối và các khoảng cách, cả ba mới cùng nằm trên một hàng. Vì vậy, điểm ngắt 768 px chỉ là thời điểm thay đổi quy tắc CSS, không phải bề rộng mà nội dung chắc chắn vừa một hàng.

Môi trường kiểm tra không mở được trang trong trình duyệt để đo trực tiếp, nên cần dùng chế độ thiết bị của Chrome, thử từ 798 đến 801 px để xác nhận ngưỡng chính xác trên máy đang sử dụng.

## 3. Tự kiểm

`python kiem_tra.py`: 44/44 mục đạt.
