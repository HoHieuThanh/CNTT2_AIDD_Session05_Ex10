# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Làm riêng tính năng tìm theo nội dung trên màn Lịch của tôi trong `starter-booking-app`. Thêm ô tìm và lọc theo nội dung tiêu đề lịch, không phân biệt chữ hoa chữ thường. Nếu danh sách có lịch nhưng không có lịch nào khớp, hiện đúng `Không tìm thấy lịch phù hợp`. Giữ trạng thái “chưa có lịch đặt phòng nào” khi danh sách gốc rỗng. Không sửa thống kê phòng hoặc tiêu đề màn đặt phòng. Kiểm tra diff và build, rồi commit riêng với thông điệp nêu tính năng tìm kiếm. | Thêm ô tìm và lọc tiêu đề không phân biệt hoa thường; hiện thông báo chị Linh chốt khi không khớp. Tạo repo Git cục bộ vì starter chưa có repo, rồi commit snapshot ứng dụng cùng với việc này. | Đọc mã trong `src/MyBookings.jsx` và `src/styles.css`; xác nhận bằng đọc mã các nhánh tìm kiếm hoa thường, thông báo không khớp và danh sách gốc rỗng. `npm run build` chưa chạy được vì thiếu `node_modules` (`vite` không được nhận diện). Xem lại commit bằng `git show --stat --oneline HEAD`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: agent trong log nói “Đã thêm ô tìm, lọc ngay khi gõ”, nhưng mã nguồn ban đầu trong starter chưa có ô tìm hay lọc.
- Phát hiện bằng cách nào: đọc `src/MyBookings.jsx` và thấy danh sách render trực tiếp từ `bookings.map` mà không có state tìm kiếm hoặc input.
- Đã xử lý và kiểm lại ra sao: thêm input và lọc theo `booking.title` với chuẩn hóa chữ thường tiếng Việt; giữ empty state cũ cho danh sách gốc rỗng và thêm đúng câu chị Linh yêu cầu cho kết quả lọc rỗng. Đọc diff và mã để kiểm logic; build bị chặn do thiếu `node_modules`/Vite; commit riêng.
