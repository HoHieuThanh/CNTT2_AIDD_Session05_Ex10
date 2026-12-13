# Tách việc và tổ chức hội thoại

## Ba việc trong log

1. **Tìm lịch của tôi theo nội dung.** Nam yêu cầu ô tìm trong màn Lịch của tôi, không phân biệt chữ hoa chữ thường. Chị Linh chốt: khi không có lịch nào khớp, hiện đúng câu `Không tìm thấy lịch phù hợp`. Mã nguồn ban đầu chưa có ô tìm dù agent nói đã thêm; việc này được chọn làm và commit trong bài.
2. **Đếm lịch theo phòng và ngày.** Màn Phòng họp cho chọn ngày và xem số lịch của từng phòng. Chị Linh chốt ngày mặc định là `14/12/2026` và lịch đã hủy không được tính. Agent mới nói đang sửa server; log không xác nhận đã hoàn thành.
3. **Đổi tiêu đề màn đặt phòng.** Nam chốt tiêu đề là `Đặt phòng mới`. Log chưa cho biết thay đổi đã được làm.

## Hai cách tổ chức hội thoại

| Cách | Dễ kiểm | Dễ bỏ một việc | Số lần giải thích lại | Nguy cơ lẫn việc |
|---|---|---|---|---|
| Một hội thoại, chia thành ba chặng có tên; chỉ chuyển chặng sau khi chặng trước đã kiểm và commit | Khá dễ: xem từng diff/commit theo chặng | Khá dễ: dừng trước chặng chưa làm | Thấp: bối cảnh chung đã có | Trung bình: yêu cầu cũ có thể bị kéo sang chặng sau khi nói “làm tiếp” |
| Ba hội thoại riêng, mỗi hội thoại một việc; chép yêu cầu liên quan và tiêu chí kiểm vào lời giao | Dễ: một diff và một commit cho mỗi việc | Dễ: bỏ hoặc hoãn một hội thoại | Cao hơn: phải chép lại bối cảnh chung và quy tắc liên quan | Thấp: phạm vi của từng hội thoại rõ ràng |

## Cách chọn

Chọn ba hội thoại riêng. Bài yêu cầu từng việc kiểm và commit riêng, và log đã cho thấy câu “Làm tiếp đi” gây nhập nhằng. Việc chép lại bối cảnh làm tăng công chuẩn bị, nhưng giúp tách bạch phạm vi và bỏ một việc mà không ảnh hưởng hai việc kia.

## Lời giao cho từng việc

### Hội thoại 1 — Tìm lịch của tôi (đã làm)

> Làm riêng tính năng tìm theo nội dung trên màn Lịch của tôi trong `starter-booking-app`. Thêm ô tìm và lọc theo nội dung tiêu đề lịch, không phân biệt chữ hoa chữ thường. Nếu danh sách có lịch nhưng không có lịch nào khớp, hiện đúng `Không tìm thấy lịch phù hợp`. Giữ trạng thái “chưa có lịch đặt phòng nào” khi danh sách gốc rỗng. Không sửa thống kê phòng hoặc tiêu đề màn đặt phòng. Kiểm tra diff và build, rồi commit riêng với thông điệp nêu tính năng tìm kiếm.

### Hội thoại 2 — Đếm lịch theo phòng/ngày

> Làm riêng tính năng đếm lịch theo từng phòng ở màn Phòng họp trong `starter-booking-app`. Cho chọn ngày, mặc định `14/12/2026` (giá trị input date tương ứng `2026-12-14`), và hiển thị số lịch của từng phòng trong ngày đó. Không tính lịch đã hủy; giữ bộ lọc này ở phía server để kết quả API đúng. Không sửa ô tìm lịch của tôi hoặc tiêu đề màn đặt phòng. Kiểm tra trường hợp ngày mặc định, đổi ngày, phòng không có lịch và lịch đã hủy; xem diff và commit riêng.

### Hội thoại 3 — Tiêu đề màn đặt phòng

> Làm riêng việc đổi tiêu đề màn Đặt phòng thành chính xác `Đặt phòng mới` trong `starter-booking-app`. Chỉ đổi tiêu đề trang tương ứng, giữ nguyên nhãn nút điều hướng và các chức năng khác. Kiểm tra tiêu đề ở màn Phòng họp và Lịch của tôi vẫn giữ nguyên; xem diff và commit riêng.
