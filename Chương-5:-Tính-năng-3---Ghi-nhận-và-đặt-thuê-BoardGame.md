# `US_4`Với tư cách khách hàng, tôi muốn xem chi tiết thông tin sản phẩm khi nhấn vào sản phẩm đó.
### Ý tưởng:
Sau khi người dùng click vào sản phẩm ở trang xem nhanh. Màn hình sẽ chuyển sang màn hình chi tiết sản phẩm. Tại đây người dùng sẽ được xem chi tiết toàn bộ sản phẩm. 
Với hình ảnh mở rộng, thông tin mô tả chi tiết bao gồm: nội dung giới thiệu, sản phẩm chứa bên trong, độ tuổi, số người chơi, thời lượng game. Bên dưới sẽ hiển thị một số sản phẩm tương tự với sản phẩm người dùng chọn. 

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/Jcv9j0x.jpg)
### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Hình ảnh sản phẩm chi tiết | Hiển thị chi tiết các mặt cắt của sản phẩm | 
| 2 | Tên sản phẩm | Hiển thị tên sản phẩm | 
| 3 | Thông tin chi tiết sản phẩm | Chi tiết sản phẩm | 
| 3 | Giá thuê  | Giá thuê sản phẩm | 
| 3 | Đặt thuê | Nhấn vào để đặt thuê | 
| 3 | Sản phẩm tương tự | Một số sản phẩm đề xuất | 

### Mô tả luồng dữ liệu:


***
# `US_6` Với tư cách khách hàng, tôi muốn thấy chi phí số tiền cần thanh toán và yêu cầu xác nhận trước khi đơn hàng được xác nhận. 
### Ý tưởng:
Vị trí thực hiện: màn hình Đặt thuê (đã đề cập ở Sprint 1 - 3.1)
Màn hình sẽ hiển thị danh sách các sản phẩm đã được người dùng thêm vào giỏ hàng cùng với một số thông tin cơ bản như: sản phẩm, thời gian thuê, số lượng, giá thuê, thành tiền.
Khi người dùng chọn vào một sản phẩm qua nút tick ở trước sản phẩm. Màn hình góc phải sẽ hiển thị tiền hàng, cùng với một số tính năng khác như: điểm tích lũy, phiếu giảm giá, và tổng tiền cần thanh toán.

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Danh mục sản phẩm trong giỏ hàng | Chứa list sản phẩm đã được thêm vào giỏ hàng | 
| 2 | Sản phẩm | Tên sản phẩm | 
| 3 | Số lượng còn lại | Nhìn thấy số hàng trong kho | 
| 4 | Thời gian thuê | Thời gian mà người dùng muốn thuê | 
| 5 | Số lượng | Số lượng sản phẩm muốn thuê | 
| 6 | Giá thuê | Giá mỗi sản phẩm | 
| 7 | Thành tiền | Giá thuê x Số lượng sản phẩm | 
| 8 | Tiền hàng | Tổng cộng thành tiền phải thanh toán | 
| 9 | Điểm tích lũy | Điểm mà người dùng đã tích lũy | 
| 10 | Phiếu giảm giá | Số tiền được giảm giá | 
| 11 | Tổng thanh toán | Số tiền cần thanh toán sau khi trừ giảm giá và tích lũy | 

### Sơ đồ luồng dữ liệu: 


***
# `US_9` Với tư cách khách hàng tôi muốn được xem những quy định cho thuê của cửa hàng.

***
# `US_10` Với tư cách khách hàng, tôi muốn nhận được ưu đãi khi thuê board game .
***
# `US_11` Với tư cách chủ cửa hàng, tôi muốn khách hàng chỉ có thể đặt chỗ trên web và phải đến cửa hàng để thanh toàn toàn bộ. 