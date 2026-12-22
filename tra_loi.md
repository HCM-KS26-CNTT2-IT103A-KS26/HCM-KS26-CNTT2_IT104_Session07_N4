# Trả lời câu hỏi bài N4 - Nha khoa Răng Xinh

## 1. Khi chưa đặt thứ tự lớp (`z-index`) cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang và chọn Kiểm tra thì phần tử được chọn là gì và vì sao?

- **Phần tử được chọn:** Phần tử tên phòng khám nằm trong thẻ `header` (phần đầu trang dính).
- **Vì sao:** Phần tử `header` được định vị dính (`position: sticky`) và có `z-index` (hoặc tạo stacking context với thứ tự xếp lớp cao hơn). Khi `.overlay` chưa được đặt `z-index`, nó mặc định ở mức `auto` (tương đương `0` trong ngữ cảnh xếp lớp gốc), nên `header` nằm đè lên trên `.overlay`. Do đó khi nhấp chuột phải vào vùng tên phòng khám ở đầu trang, trình duyệt sẽ chọn trúng phần tử trong `header`.

## 2. Điểm tựa (containing block) của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?

- **Điểm tựa của nút "Đóng" (`.close-link`):** Sẽ là `.overlay`.
- **Vì sao:** Phần tử có `position: absolute` luôn định vị dựa trên phần tử tổ tiên gần nhất có `position` khác `static`. Khi bỏ `position: relative` khỏi `.dialog`, `.dialog` quay về giá trị mặc định `position: static` nên không còn là điểm tựa nữa. Trình duyệt sẽ tiếp tục tìm lên phần tử cha gần nhất có định vị là `.overlay` (`position: fixed`), khiến nút "Đóng" nhảy ra góc trên bên phải của toàn màn hình (lớp phủ) thay vì nằm ở góc trên bên phải của hộp thông báo.