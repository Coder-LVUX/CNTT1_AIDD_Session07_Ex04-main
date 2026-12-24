# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: Chỉ cho đặt trong khoảng tối đa 14 ngày kể từ ngày hiện tại (tính cả ngày thứ 14). Hiện lời báo lỗi ghi rõ ngày xa nhất còn đặt được khi vượt giới hạn.
- Không làm: Hạn mức theo người; duyệt ngoại lệ; màn hình quản trị để đổi số ngày.

## Hành vi
- Khi đặt phòng với ngày quá xa (> 14 ngày) hoặc ngày đã qua, hệ thống phải từ chối. 
- Việc kiểm tra tính hợp lệ phải được thực hiện ở cả giao diện người dùng (Frontend) và máy chủ (Backend).
- Lịch đã đặt từ trước mà vượt giới hạn (do thay đổi chính sách) sẽ được giữ nguyên.

## Trường hợp biên
- Ngày thứ 14 kể từ hôm nay: Vẫn được phép đặt.
- Đổi giờ một lịch: Không cần kiểm giới hạn nếu ngày không thay đổi.
- Hôm nay: Được phép đặt.
- Ngày đã qua: Không được phép đặt.

## Tiêu chí nghiệm thu
1. Đặt một ngày trong khoảng 14 ngày (bao gồm ngày thứ 14): Thành công.
2. Đặt một ngày xa hơn 14 ngày: Máy chủ từ chối và trả về lỗi kèm ngày xa nhất có thể đặt.
3. Đặt một ngày trong quá khứ: Máy chủ từ chối.
4. Các lịch đặt cũ trước khi áp dụng spec: Không bị ảnh hưởng.