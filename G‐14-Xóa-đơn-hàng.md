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
![ffff](https://imgur.com/VIUwwma.png)
### Activity Diagram
![yyyy](https://imgur.com/quSkgEL.png)