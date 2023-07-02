#  Tên usecase: Đăng ký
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

### Giao diện màn hình
![đăng ký](https://i.imgur.com/9r83Vhz.png)
### Các đối tượng trong giao diện
| STT | Tên đối tượng | Chức năng |Điều kiện|
|--------------|-------|---|---|
| 1 | Họ và tên| Người dùng nhập thông tin họ và tên của mình| Không |
| 2 | Tên đăng nhập | Người dùng tự đặt tên đăng nhập | Tên đăng nhập phải không được trùng với tên đăng nhập đã có |
| 3 | Mật khẩu | Người dùng đặt mật khẩu |Không|
| 4 | Email | Người dùng nhập email của mình | Email không được trùng với email đã được đăng ký trước đó|
| 5 | Số điện thoại | Người dùng nhập số điện thoại | Không |
| 6 | CCCD | Người dùng nhập mã số căn cước công dân | Không |
| 7 | Avatar | Người dùng upload hình ảnh | Lưu ý: *File png |
| 8 | Địa chỉ | Người dùng nhập địa chỉ của mình | Không |
| 9 | Nút đăng ký | Người dùng click để đăng ký| Nhập đủ các thông tin trên |
---
# Tên usecase: Đăng nhập
### Mô tả:

Người dùng đăng nhập vào hệ thống để truy cập các chức năng. Hình thức đăng nhập từ tài khoản và mật khẩu đã đăng ký trước đó. Phân cấp người dùng để xác định đây là tài khoản của khách hàng sử dụng web đặt thuê board game hay chủ doanh nghiệp sử dụng web quản lý doanh nghiệp
| STT | Tính năng | Miêu tả |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt|Người dùng truy cập vào đường dẫn của website cho thuê board game |
| 2 | Actors |Người dùng |
| 3 | Use-case liên quan|Đăng ký, Xem chi tiết board game, Đăng nhập, Tìm kiếm board game, Xem danh sách board game, Đặt thuê board game, Quản lý hồ sơ cá nhân, Quản lý sản phẩm, Quản lý đơn hàng|
| 4 | Tiền điều kiện| Hệ thống đã được khởi động và có tài khoản người dùng đã được tạo |
| 5 | Hậu điều kiện| Hệ thống xác nhận đăng nhập thành công và chuyển người dùng đến trang chủ |
| 6 | Luồng sự kiện chính| 1. Hệ thống hiển thị màn hình đăng nhập <br> 2. Người dùng nhập tên đăng nhập và mật khẩu <br> 3. Hệ thống kiểm tra thông tin đăng nhập <br> 4. Nếu thành công hệ thống hiển thị màn hình giao diện trang chủ <br> 5. Kết thúc Use-Case |
| 7 | Luồng sự kiện phụ| A1 - Tên đăng nhập, mật khẩu không hợp lệ: khi người dùng nhập sai tên đăng nhập và mật khẩu <br> 1. Hệ thống hiển thị lại màn hình đăng nhập để người dùng nhập lại thông tin. <br> 2. Quay lại bước 2 trong luồng sự kiện chính <br> A2 - Quên mật khẩu: Khi người dùng chọn chức năng quên mật khẩu trên màn hình đăng nhập. <br> 1. Hệ thống hiển thị màn hình để người dùng nhập email <br> 2. Người dùng nhập email và chọn Lấy lại mật khẩu <br> 3. Hệ thống kiểm tra email hợp lệ hay không và gửi mã để người dùng lấy lại mật khẩu mới <br> 4. Người dùng nhập mã và tạo mật khẩu mới <br> 5. Xác nhận mật khẩu mới <br> 6. Thành công và quay lại màn hình đăng nhập  <br> 7. Nhập tên đăng nhập và mật khẩu mới <br> 8. Use case kết thúc. |

### Giao diện màn hình
![đăng nhập](https://i.imgur.com/lWpMCBV.png)
### Các đối tượng trong giao diện
| STT | Tên đối tượng | Chức năng |Điều kiện|
|--------------|-------|---|---|
| 1 | Tên đăng nhập | Người dùng nhập đúng thông tin đăng nhập | Nhập sai -> phải nhập lại đến khi đúng |
| 2 | Mật khẩu | Người dùng nhập đúng mật khẩu | Nhập sai -> phải nhập lại đến khi đúng |
| 3 | Quên mật khẩu | Nếu người dùng quên mật khẩu | Không |
| 4 | Nút đăng nhập | Người dùng click để đăng nhập| Nhập đủ các thông tin tên đăng nhập và mật khẩu |