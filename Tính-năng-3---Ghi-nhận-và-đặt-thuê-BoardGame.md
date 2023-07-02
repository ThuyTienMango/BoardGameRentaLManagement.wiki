# Product Backlog:
3. Ghi nhận và đặt thuê boardgame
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
| 4 | Giá thuê  | Giá thuê sản phẩm | 
| 5 | Đặt thuê | Nhấn vào để đặt thuê | 
| 6 | Sản phẩm tương tự | Một số sản phẩm đề xuất | 
| 7 | Playing Time | Thời gian chơi: 15 minutes or less, 30 minutes or less, 40 minutes or less, 60 minutes or less...  |
| 8 | Player Minimum | Số người chơi tối thiểu: 1 player, 2 players, 4 players... | 
| 9 | Player Maximum | Số người chơi tối đa: 18 players, 15 players, 12 players...| 
| 10 | Budget | Giá  | 
| 11 | Suggest Age | Tuổi: 8+, 12+, 18+... | 

### Mô tả luồng dữ liệu:


***
# `US_6` Với tư cách khách hàng, tôi muốn thấy chi phí số tiền cần thanh toán và yêu cầu xác nhận trước khi đơn hàng được xác nhận. 
### Ý tưởng:
Vị trí thực hiện: màn hình Đặt thuê (đã đề cập ở Sprint 1 - 3.1)
Màn hình sẽ hiển thị danh sách các sản phẩm đã được người dùng thêm vào giỏ hàng cùng với một số thông tin cơ bản như: sản phẩm, thời gian thuê, số lượng, giá thuê, thành tiền.
Khi người dùng chọn vào một sản phẩm qua nút tick ở trước sản phẩm. Màn hình góc phải sẽ hiển thị tiền hàng, cùng với một số tính năng khác như: điểm tích lũy, phiếu giảm giá, và tổng tiền cần thanh toán.

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/6Zk99Pi.jpg)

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
### Ý tưởng: 
Màn hình trang chủ: Trong màn hình trang chủ ngoài hiển thị một số danh sách boardgame ưu tiên, mới nhất. Sẽ có phần nội dung nhỏ ở dưới gồm các bước để đặt thuê boardgame: Khám phá danh sách boardgame -> Xem thông tin chi tiết -> Hoàn tất các bước đặt cọc -> Đến cửa hàng nhận và thanh toán. Và trong mỗi mục sẽ có hướng dãn chi tiết để khách hàng có thể xem các quy định.

Ngoài ra, ở màn hình Đặt thuê, trước khi khách hàng nhấn nút quyết định Đặt thuê, sẽ có box nhỏ chứa các điều khoản đặt thuê và khách hàng cần phải nhất nút Tôi đồng ý với các điều khoản thì mới được phép đặt thuê.

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/z51G6Bd.jpg)
![](https://i.imgur.com/CCFrv4T.jpg)
### Bảng mô tả đối tượng trên màn hình
#### Màn hình trang chủ
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 |Bạn muốn thuê boardgame?  | Chuyển trang hướng dẫn thuê | 
| 2 | Khám phá danh sách boargame | Để xem danh sách boardgame | 
| 3 | Xem thông tin chi tiết | Để xem thông tin chi tiết | 
| 4 | Hoàn tất các bước đặt thuê | Để xem các bước đặt thuê | 
| 5 | Đến cửa hàng nhận và thanh toán | Để xem thủ tục nhận và thanh toán | 

#### Màn hình đặt thuê
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Điều khoản thuê boardgame | Nội dung các điều khoản | 
| 2 | Click box Tôi đồng ý với các điều khoản | Để xác nhận người dùng đã đồng ý trước khi thuê | 

### Sơ đồ luồng dữ liệu: 

***
# `US_10` Với tư cách khách hàng, tôi muốn nhận được ưu đãi khi thuê board game .
### Ý tưởng:
Trong hồ sơ của người dùng, ngoài hiển thị thông tin cơ bản về tài khoản như: tên, email, số điện thoại, cccd, địa chỉ... Sẽ hiển thị lịch sử thuê và điểm tích lũy. Để nhận được ưu đãi người dùng cần đạt được số lượng boardgame thuê nhất định. Ngoài ra sẽ có các voucher để người dùng sử dụng khi thuê boardgame.

### Hình ảnh mô tả ý tưởng:
 ![](https://i.imgur.com/qyCqU1k.png)

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Tài khoản của tôi | Chứa hồ sơ, lịch sử thuê, điểm tích lũy | 
| 2 | Hồ sơ | Chứa thông tin cá nhân: tên, email, số điện thoại, cccd, địa chỉ | 
| 3 | Lịch sử thuê | Chứa danh sách boardgame đã thuê | 
| 4 | Điểm tích lũy | Điểm tích lũy từ các thanh toán trước | 
| 5 | Thông báo | Để nhận thông báo boardgame mới, voucher... | 
| 6 | Voucher | Áp dụng voucher để được giảm giá khi thuê boardgame | 

### Sơ đồ luồng dữ liệu

***
# `US_11` Với tư cách chủ cửa hàng, tôi muốn khách hàng chỉ có thể đặt chỗ trên web và phải đến cửa hàng để thanh toàn toàn bộ. 