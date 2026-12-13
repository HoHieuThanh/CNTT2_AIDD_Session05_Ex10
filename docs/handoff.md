# Bàn giao hai việc còn lại

Hai việc dưới đây chưa được thực hiện trong phần bài này. Mỗi việc có thể giao ở một hội thoại riêng và kiểm/commit độc lập.

## 1. Đếm lịch theo phòng/ngày

**Đã chốt:** màn Phòng họp hiển thị số lịch từng phòng cho ngày được chọn; ngày mặc định 14/12/2026; lịch đã hủy không được đếm. Log cho biết agent đang sửa `server/index.js`, nhưng chưa xác nhận xong. Hãy kiểm tra trạng thái mã hiện tại trước khi sửa để tránh làm trùng.

**Lời giao:**

> Làm riêng tính năng đếm lịch theo từng phòng ở màn Phòng họp trong `starter-booking-app`. Cho chọn ngày, mặc định `14/12/2026` (giá trị input date tương ứng `2026-12-14`), và hiển thị số lịch của từng phòng trong ngày đó. Không tính lịch đã hủy; giữ bộ lọc này ở phía server để kết quả API đúng. Không sửa ô tìm lịch của tôi hoặc tiêu đề màn đặt phòng. Kiểm tra trường hợp ngày mặc định, đổi ngày, phòng không có lịch và lịch đã hủy; xem diff và commit riêng.

## 2. Đổi tiêu đề màn đặt phòng

**Đã chốt:** tiêu đề màn Đặt phòng là `Đặt phòng mới`. Log không ghi nhận agent đã làm việc này.

**Lời giao:**

> Làm riêng việc đổi tiêu đề màn Đặt phòng thành chính xác `Đặt phòng mới` trong `starter-booking-app`. Chỉ đổi tiêu đề trang tương ứng, giữ nguyên nhãn nút điều hướng và các chức năng khác. Kiểm tra tiêu đề ở màn Phòng họp và Lịch của tôi vẫn giữ nguyên; xem diff và commit riêng.
