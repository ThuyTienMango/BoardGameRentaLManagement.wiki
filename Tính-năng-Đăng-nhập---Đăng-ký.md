##  Tên usecase: Đăng ký
### Mô tả:

Người dùng đăng ký tài khoản để truy cập và sử dụng hệ thống. Lưu lý với tài khoản của chủ doanh nghiệp sẽ được cấp sẵn. Không đăng ký như tài khoản người đặt thuê.

| STT | Tính năng | Miêu tả |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt | Người dùng truy cập vào đường dẫn của website cho thuê board game. Click chọn " Đăng ký" |
| 2 | Actors | Người dùng |
| 3 | Use-case liên quan | Đăng nhập |
| 4 | Tiền điều kiện | Hệ thống đã được khởi động |
| 5 | Hậu điều kiện | Hệ thống tạo tài khoản người dùng mới và chuyển người dùng đến trang đăng nhập |
| 6 | Luồng sự kiện chính | 1. Hệ thống hiển thị màn hình đăng ký <br> 2. Người dùng nhập các thông tin đăng ký bao gồm: tên đăng nhập, mật khẩu, email, số điện thoại, CCCD, ảnh avatar, Địa chỉ <br> 3. Hệ thống kiểm tra thông tin đăng ký có hợp lệ hay chưa <br> 4. Nếu thông tin đăng ký hợp lệ hệ thống hiển thị đăng kí thành công. Và ngược lại hệ thống yêu cầu người dùng nhập lại thông tin đăng ký <br> 5. Kết thúc Use-case |
| 7 | Luồng sự kiện phụ | A1 - Tên đăng nhập không hợp lệ: khi tên đăng nhập đã tồn tại <br> 1. Hệ thống hiển thị hiển thị thông báo tên đăng nhập không hợp lệ vì đã tồn tại <br> 2. Quay lại đặt tên đăng nhập <br> A2 - Địa chỉ email không hợp lệ: khi người dùng nhập địa chỉ email đã tồn tại <br> 1. Hệ thống hiển thị thông báo địa chỉ email không hợp lệ vì đã tồn tại <br> 2. Quay lại nhập địa chỉ email |

## Tên usecase: Đăng nhập
### Mô tả:

Người dùng đăng nhập vào hệ thống để truy cập các chức năng. Hình thức đăng nhập từ tài khoản và mật khẩu đã đăng ký trước đó. Phân cấp người dùng để xác định đây là tài khoản của khách hàng sử dụng web đặt thuê board game hay chủ doanh nghiệp sử dụng web quản lý doanh nghiệp
| STT | Tính năng | Miêu tả |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt|Người dùng truy cập vào đường dẫn của website cho thuê board game |
| 2 | Actors |Người dùng |
| 3 | Use-case liên quan|Đăng ký, Xem chi tiết board game, Đăng nhập, Tìm kiếm board game, Xem danh sách board game, Đặt thuê board game, Quản lý hồ sơ cá nhân, Quản lý sản phẩm, Quản lý đơn hàng|
| 4 | Tiền điều kiện| |
| 5 | Hậu điều kiện| |
| 6 | Luồng sự kiện chính| |
| 7 | Luồng sự kiện phụ| |