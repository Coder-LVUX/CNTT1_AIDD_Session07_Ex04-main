# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy so sánh file docs/specs/booking-window.md với docs/team-answers.md. Tìm các điểm mâu thuẫn, các điểm spec tự ý thêm vào hoặc các điểm spec còn bỏ ngỏ chưa rõ ràng. | Danh sách 5 điểm sai lệch: số ngày (30 vs 14), màn quản trị, xử lý lịch cũ, tính ngày thứ 14 và thiếu kiểm tra phía server. | Đối chiếu với bảng phân tích tự làm trong answers.md thấy khớp các mục chính. |
| 2 | Dựa trên các điều đã chốt trong team-answers.md, hãy cập nhật lại toàn bộ file docs/specs/booking-window.md. Đảm bảo không bỏ sót yêu cầu nào từ team. | Nội dung spec mới đã sửa lại 14 ngày, bỏ màn quản trị, chốt giữ nguyên lịch cũ và thêm yêu cầu check server. | Đọc lại nội dung file spec mới, kiểm tra từng dòng so với team-answers.md. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Spec ghi 1 tháng nhưng team chốt 14 ngày | Chọn 14 ngày | Tuân thủ team-answers.md. |
| Spec bỏ ngỏ việc tính ngày thứ 14 | Tính cả ngày thứ 14 | Theo đúng dữ kiện trong team-answers.md. |
| Spec tự thêm màn quản trị | Loại bỏ | Team đã chốt không làm màn quản trị. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent tự ý đề xuất thêm việc gửi email thông báo khi lịch bị từ chối.
- Phát hiện bằng cách nào: So soát với team-answers.md không thấy yêu cầu này.
- Đã xử lý và kiểm lại ra sao: Yêu cầu agent bỏ phần gửi email, chỉ tập trung vào thông báo lỗi trên màn hình và phản hồi từ server.