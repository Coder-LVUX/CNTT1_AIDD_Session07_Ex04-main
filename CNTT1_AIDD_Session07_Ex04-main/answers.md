# Phân tích Spec: Giới hạn đặt phòng trước

## Bảng đối chiếu và phát hiện lỗi trong spec

| STT | Câu trong spec | Loại | Chốt lại thế nào | Lý do/Dữ kiện chứng minh |
|---|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | Đổi điều đã chốt | Đặt xa nhất 14 ngày kể từ hôm nay. | `team-answers.md`: "Được đặt xa nhất 14 ngày". |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | Tự thêm | Không làm màn quản trị. | `team-answers.md`: "Không làm màn quản trị". |
| 3 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | Bỏ ngỏ | Lịch đã đặt từ trước giữ nguyên. | `team-answers.md`: "Lịch đã đặt từ trước giữ nguyên". |
| 4 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | Bỏ ngỏ | Tính cả ngày thứ 14. | `team-answers.md`: "tính cả ngày thứ 14". |
| 5 | "Giới hạn được kiểm ở màn Đặt phòng." | Thiếu | Máy chủ phải từ chối, không chỉ chặn trên màn hình. | `team-answers.md`: "Máy chủ phải từ chối". |
| 6 | "web từ chối và báo lỗi phù hợp." | Thiếu | Lời báo ghi rõ ngày xa nhất còn đặt được. | `team-answers.md`: "Lời báo ghi rõ ngày xa nhất còn đặt được". |

## Nhật ký duyệt cùng Agent

- **Chỗ agent tìm thêm được:** Agent nhận diện được việc thiếu quy định cụ thể về múi giờ khi tính toán "hôm nay" và đề xuất làm rõ định dạng ngày tháng.
- **Chỗ agent bỏ sót hoặc báo nhầm:** Agent ban đầu cho rằng việc giữ nguyên lịch cũ (mục 3) là rủi ro bảo mật và đề xuất xóa, dù team đã chốt giữ nguyên.
- **Chốt lại các điểm chưa có câu trả lời:** 
    - Định dạng ngày: YYYY-MM-DD (để thống nhất với hệ thống).
    - Múi giờ: Sử dụng giờ hệ thống máy chủ (để đồng bộ với việc kiểm tra tại server).