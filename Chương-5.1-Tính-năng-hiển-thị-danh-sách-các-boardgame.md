# 1.1 Với tư cách khách hàng, tôi muốn xem danh sách các boardgame hiện tại có sẵn mà không cần đến cửa hàng.

### Product Backlog: 

1. Thiết kế thanh header cho website

2. Hiển thị danh sách các boardgame

### Ý tưởng: 

Có các màn hình sau: màn hình trang chủ, mà hình trang cửa hàng, màn hình đơn hàng (đặt thuê) và màn hình thông tin khách hàng. Màn hình trang chủ hiển thị top những boardgame Best Seller và New. Nếu muốn xem danh mục nhiều sản phẩm người dùng có thể chuyển sang màn hình cửa hàng. Nơi đây sẽ hiển thị hàng loạt sản phẩm.

Khi khách hàng cảm thấy thích thích thú về boardgame. Khách hàng sẽ click vào boardgame, màn hình sẽ chuyển trang sang màn hình boardgame chi tiết

### Hình ảnh mô tả ý tưởng: 
![](https://i.imgur.com/SW3vSyF.jpg)

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng |
|--------------|------|-------|
| 1 | Trang chủ | Mở màn hình trang chủ - hiển thị danh sách sản phẩm theo top New, Best Seller | 
| 2 | Cửa hàng | Mở màn hình cửa hàng - hiển thị trang sản phẩm | 
| 3 | Đặt thuê | Mở màn hình đặt thuê | 
| 4 | Ảnh hồ sơ | Mở màn hình hồ sơ khách hàng | 
| 5 | Board Game | Sắp xếp lại bố cục hiển thị board game | 
| 6 | Mới nhất  | Sắp xếp lại bố cục hiển thị board game | 
| 7 | Phổ Biến | Sắp xếp lại bố cục hiển thị board game | 
| 8 | Liên hệ | Mở màn hình liên hệ | 

### Sơ đồ luồng dữ liệu:
![3.1](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/3_1.png)

* Các ký hiệu
> D1: Khách hàng truy cập vào website và nhập thông tin để đăng nhập bao gồm: tên tài khoản/ Email và mật khẩu. <br>
> D2: Hệ thống xác nhận tính hợp lệ của thông tin D1. <br>
> D3: Sau khi truy cập website & đăng nhập sẽ chuyển hướng đến trang chủ để thực hiện chức năng hiển thị danh sách các boardgame.<br>
> D4: Trang chủ của website được hiển thị. <br>
> D5: Không có. <br>
> D6: Hiển thị trang chủ cho khách hàng bao gồm: danh sách sản phẩm theo top New, Best Seller; Header: Trang chủ, Cửa hàng, Đặt thuê, Liên hệ và ảnh sồ sơ; Footer. <br>
> D7: Không có. <br>
> D8: Các thông tin boardgame bao gồm: Tên boardgame, ảnh, giá, mô tả, tuổi, số lượng người chơi, thời gian chơi. <br>
> D9: Không có. <br>
> D10: Đọc danh sách các boardgame. <br>
> D11: D8. <br>
> D12: Không có. <br>
> D13: D8. <br>
> D14: Không có. <br>

***

# 1.2 Với tư cách khách hàng, tôi muốn có hồ sơ đăng nhập để lưu thông tin account cho thuê của mình.
### Product Backlog:

1. Giao diện đăng nhập 

### Ý tưởng:

Màn hình giao diện đăng nhập được hiển thị khi người dùng nhấn vào avatar profile ở góc màn hình bên phải. Giao diện đăng nhập cần được sử dụng khi người dùng có nhu cầu đặt thuê boardgame để lưu các thông tin cơ bản của người dùng.

### Bảng mô tả đối tượng trên màn hình: 
| STT | Tên | Chức | 
|--------------|-------|--------|
| 1 | Tên đăng nhập | Tên đăng nhập của người dùng | 
| 2 | Mật khẩu | Mật khẩu của người dùng | 
| 3 | Quên mật khẩu | Khi quên mật khẩu người dùng bấm vào đây để đặt lại mật khẩu | 
| 3 | Đăng nhập với Google, Facebook | Nhiều phương thức đăng nhập nhanh khác | 

### Sơ đồ luồng dữ liệu:
![3.2](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/3.2.png)
* Các ký hiệu:
> D1: Thông tin đăng nhập: tên đăng nhập, mật khẩu. <br>
> D2: Không có. <br>
> D3: Thông tin tài khoản khách hàng có sẵn trong database được kiểm tra. <br>
> D4: D1. <br>
> D5: D4. <br>
> D6: Thông tin hiển thị: Đăng nhập thành công hoặc đăng nhập không thành công. <br>

***
1.3  Với tư cách khách hàng, tôi muốn thấy một số thông tin nổi bật của sản phẩm trước khi bấm vào màn hình chi tiết sản phẩm.
### Product Backlog: 
1. Thiết kế thẻ sản phẩm

### Ý tưởng:
Danh sách hiển thị boardgame được xếm theo hàng ngang, mỗi hàng có 4 boardgame. Từ danh sách hiển thị, người dùng có 2 lựa chọn xem nhanh(hiển thị cách thông tin chủ yếu của boardgame đó) và xem chi tiết(hiển thị toàn bộ thông tin boardgame) và gợi ý đến những sản phẩm khác.
Danh sách hiển thị các thông tin cơ bản như: hình ảnh boardgame, tên boardgame, số lượt yêu thích, giá thuê, và click box Thuê ngay.

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Hình ảnh boardgame | Hiển thị hình ảnh boardgame | 
| 2 | Tên boardgame | Hiển thị tên boardgame | 
| 3 | Số lượt yêu thích | Hiển thị số lượt yêu thích của boardgame | 
| 4 | Giá thuê | Hiển thị giá thuê của boardgame | 
| 3 | Thuê ngay | Nhấn vào để chuyển sang màn hình tiến hành đặt thuê boardgame | 

### Sơ đồ luồng dữ liệu
![3.3](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/3.3.png)
* Các ký hiệu <br>
> D1: Không có. <br>
> D2: Thông tin xem nhanh của boardgame; hình ảnh boardgame, tên boardgame, số lượt yêu thích, giá thuê. <br>
> D3: Thông tin boardgame nổi bật được xử lý trong database. <br>
> D4: Không có. <br>
> D5: D2. <br>
> D6: D2. <br>

***
