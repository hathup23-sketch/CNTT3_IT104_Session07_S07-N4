# Trả lời

## Khi chưa đặt thứ tự lớp cho `.overlay`

Khi chuột phải vào tên phòng khám ở đầu trang và chọn **Kiểm tra**, phần tử được chọn là `<p class="site-name">Nha khoa Răng Xinh</p>`.

Nguyên nhân: header có `position: sticky` và `z-index: 10`, trong khi `.overlay` không có `z-index`; header thuộc lớp thứ tự cao hơn nên phần tử tên phòng khám có thể tiếp tục được chọn và nhấn lên phía trên lớp phủ.

## Khi bỏ `position` của `.dialog`

Nếu bỏ `position: relative` khỏi `.dialog`, nút "Đóng" có `position: absolute` sẽ tìm phần tử cha gần nhất có `position`. Vì `.overlay` có `position: fixed`, điểm tựa của nút sẽ là `.overlay` (lớp phủ), thay vì hộp `.dialog`.
