# Tên usecase: Xóa đơn hàng
### Mô tả:
Xoá một đơn hàng khỏi danh sách đơn hàng.
Thông báo: Xác nhận thông báo từ người dùng đã chắc chắn muốn xoá đơn hàng đó.

| STT | Tiêu đề | Nội dung |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt| Nhân viên doanh nghiệp chọn icon "Thùng rác"  tại danh sách hiển thị các đơn hàng|
| 2 | Actors | Nhân viên hoặc chủ cửa hàng|
| 3 | Use-case liên quan| Đăng nhập,  Quản lý đơn hàng |
| 4 | Tiền điều kiện| Nhân viên doanh nghiệp đã đăng nhập và có quyền quản lý đơn hàng. |
| 5 | Hậu điều kiện| Hệ thống cập nhật danh sách đơn hàng sau khi xoá đơn hàng |
| 6 | Luồng sự kiện chính| "Nhân viên đăng nhập với tài khoản admin <br> Nhân viên vào mục đơn hàng <br> 1. Nhân viên muốn xóa đơn hàng vì một số lý do nào đó <br> 2. Nhân viên chọn sticker thùng rác để xóa đơn hàng <br> 3. Hệ thống hiển thị thông báo **Bạn có chắc chắn muốn xóa đơn hàng** này? <br> OK: xóa đơn hàng <br> Hủy: không xóa <br> 4. Nếu xóa hệ thống cập nhật danh sách đơn hàng sau khi xóa đơn hàng <br> 5. Kết thúc use case"|

### Bảng thành phần chức năng xóa sản phẩm trong màn hình
![](https://i.imgur.com/4m01K7R.png)
| STT | Tên đối tượng | Chức năng |Điều kiện|
|--------------|-------|---|---|
| 1 | Thùng rác | Để xóa sản phẩm | Ok trong thông báo bạn có muốn xóa|
| 2 | Thông báo | Để chắc chắn người dùng muốn xóa | Ok: Xóa <br> Hủy: Không xóa |

### Sequence diagram
![ffff](https://imgur.com/VIUwwma.png) <br>
Mô tả chi tiết: <br>
Admin đăng nhập vào trình duyệt web sử dụng tài khoản admin.<br>
Admin truy cập vào mục "Đơn hàng" trên giao diện quản lý.<br>
Admin muốn xóa một đơn hàng vì một số lý do nào đó.<br>
Admin chọn sticker thùng rác hoặc biểu tượng xóa để thực hiện xóa đơn hàng.<br>
Máy chủ hiển thị thông báo "Bạn có chắc chắn muốn xóa đơn hàng này?" cho Admin.<br>
Sau khi chắc chắn, Admin chọn "Ok". Nếu chọn "Hủy" thì hiện lại trang quản lý đơn hàng. <br>
Máy chủ nhận yêu cầu xóa đơn hàng từ Admin.<br>
Máy chủ xác nhận xóa đơn hàng và thực hiện xóa khỏi cơ sở dữ liệu.<br>
Máy chủ cập nhật danh sách đơn hàng sau khi xóa sản phẩm.<br>
Máy chủ gửi thông báo xóa đơn hàng thành công cho trình duyệt web.<br>
Trình duyệt web nhận thông báo xóa đơn hàng thành công và hiển thị danh sách đơn hàng mới cho Admin.<br>
### Activity Diagram
![yyyy](https://imgur.com/quSkgEL.png)