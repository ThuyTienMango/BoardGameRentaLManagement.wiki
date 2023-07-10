# 1. Sơ đồ cơ sở dữ liệu 
## 1.1. Sơ đồ
![Ảnh sơ đồ các csdl](https://github.com/vmhoang1703/CNPM-img/blob/main/s%C6%A1%20%C4%91%E1%BB%93%20csdl.png)
## 1.2. Mô tả các đối tượng và quan hệ 
| STT | Tên lớp/Quan hệ | Ý nghĩa 
|--------------|-------|---
| 1 | boardgames | Lưu trữ các thông tin boardgame 
| 2 | users | Lưu trữ các thông tin người dùng/khách hàng 
| 3 | orders | Lưu trữ các đơn hàng của khách hàng 
# 2. Thiết kế cơ sở dữ liệu
## 2.1. Bảng boardgames
| STT | Tên thuộc tính | Diễn giải | Kiểu dữ liệu | Ràng buộc
|--------------|-------|---|---------|-------------
| 1 | boargame_id | Mã của boardgame | Chuỗi | Khóa chính
| 2 | name | Tên của boardgame | Chuỗi |
| 3 | price| Giá cho thuê boardgame 7 ngày | Số
| 4 | ages | Độ tuổi tối thiểu để chơi boardgame | Số 
| 5 | playerMin | Số lượng người chơi tối thiểu của boardgame | Số
| 6 | playerMax | Số lượng người chơi tối đa của boardgame | Số
| 7 | image| Tên file ảnh boardgame được upload | Chuỗi
| 8 | imageUrl | Đường dẫn ảnh của boardgame sau khi upload trong server | Chuỗi
| 9 | createdAt| Thời gian chủ cửa hàng thêm boardgame lên trang web để bắt đầu cho thuê | Datetime
| 10 | updatedAt| Thời gian gần nhất chủ cửa hàng cập nhật thông tin boardgame | Datetime
## 2.2. Bảng users
| STT | Tên thuộc tính | Diễn giải | Kiểu dữ liệu | Ràng buộc
|--------------|-------|---|---------|------------
| 1 | user_id | Mã của boardgame | Chuỗi | Khóa chính
| 2 | name | Họ và tên của khách hàng | Chuỗi 
| 3 | username | Tên đăng nhập tài khoản | chuỗi 
| 4 | password | Mật khẩu tài khoản | Chuỗi 
| 5 | email | Email của khách hàng | Chuỗi 
| 6 | tel | Số điện thoại của khách hàng | Chuỗi
| 7 | ident | Số Căn cươc công dân của khách hàng | Chuỗi
| 8 | avatar | Tên file ảnh avatar của khách hàng được upload | Chuỗi
| 9 | avatarUrl | Đường dẫn ảnh của avatar khách hàng sau khi upload trong server | Chuỗi
| 10 | address | Địa chỉ của khách hàng | Chuỗi
| 11 | createdAt| Thời gian đăng ký tài khoản của khách hàng | Datetime
| 12 | updatedAt| Thời gian cập nhật thông tin tài khoản | Datetime
## 2.3. Bảng orders
| STT | Tên thuộc tính | Diễn giải | Kiểu dữ liệu | Ràng buộc
|--------------|-------|---|---------|------------
| 1 | order_id | Mã đơn hàng| Chuỗi | Khóa chính
| 2 | customerId | Mã khách hàng thực hiện đơn hàng đó | Chuỗi | Khóa ngoại
| 3 | productId | Mã boardgame mà khách hàng đó mua | chuỗi | Khóa ngoại
| 4 | duration | Thời gian thuê | Số 
| 5 | quantity | Số lượng boardgame được thuê | Số
| 6 | totalPrice | Tổng giá trị đơn hàng | Số
| 7 | orderStatus | Tình trạng đơn hàng | Số
| 8 | createdAt| Thời gian tạo đơn hàng (bắt đầu sau khi khách hàng xác nhận đặt thuê thành công) | Datetime
| 9 | updatedAt| Thời gian cập nhật đơn hàng (do quản lý thực hiện) | Datetime