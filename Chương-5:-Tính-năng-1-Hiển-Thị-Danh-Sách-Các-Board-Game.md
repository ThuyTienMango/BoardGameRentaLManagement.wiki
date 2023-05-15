# CÁC USER STORIES MÀ TÍNH NĂNG NÀY GIẢI QUYẾT 

`US_1` Với tư cách khách hàng, tôi muốn xem danh sách các boardgame hiện tại có sẵn mà không cần đến cửa hàng.


`US_3` Với tư cách khách hàng, tôi muốn thấy một số thông tin nổi bật của sản phẩm trước khi bấm vào màn hình chi tiết sản phẩm.

# Ý TƯỞNG THỰC HIỆN
Tính năng "Hiển thị danh sách các board game" nhằm giúp người dùng có thể xem và tìm kiếm thông tin về các board game có sẵn trong hệ thống
## Ý tưởng để triển khai tính năng: 

**1.Giao diện danh sách board game:** Thiết kế một giao diện hiển thị danh sách các board game. Giao diện này  sử dụng dạng dạng danh sách (list), trong đó mỗi board game được hiển thị với thông tin cơ bản như tên, hình ảnh, giá thuê, lượt thích.

**2.Xem chi tiết board game:** Khi người dùng nhấp vào một board game trong danh sách, hiển thị trang chi tiết cho board game đó. Trang chi tiết bao gồm thông tin chi tiết về board game như mô tả, hình ảnh lớn và các thông tin khác.

**3.Phân trang:** Nếu danh sách board game rất dài, chia trang (phân trang) để hiển thị một số lượng hợp lý board game trên mỗi trang. Đồng thời, cung cấp các nút điều hướng để người dùng có thể chuyển đến trang tiếp theo hoặc trang trước.


# MÔ TẢ CHI TIẾT GIAO DIỆN MÀN HÌNH

## Wireframe



[![Màn hình hiển thị board game](https://i.imgur.com/UGcxPIc.png)](https://www.figma.com/file/qakoaE0BhwulQrlpuBi7Wy/BoardGameWebsite?type=design&node-id=0%3A1&t=a9njspGtzbHjBDAZ-1)
## Bảng các thành phần có trong màn hình 
| STT | Tên | Chức năng| 
|--------------|-------|------|
| 1 | Trang Chủ | Màn hình hiển thị các Boardgame Mới nhất, Best Seller | 
| 2 | Cửa hàng | Khi nhấn vào cửa hàng, màn hình sẽ hiển thị danh sách hàng loạt boardgame| 
| 3 | Đặt thuê | Khi nhấn vào đặt thuê, màn hình đăng nhập sẽ hiện ra và khách hàng cần đăng nhập để đặt thuê | 
| 4 | Liên hệ | Khi nhấn vào liên hệ, thông tin về cửa hàng và người bán hàng sẽ hiện lên | 
| 5 | Profile | Khi nhấn vào profile, khách hàng cần đăng nhập để hiện lên thông tin của chính mình | 

# SƠ ĐỒ LUỒNG DỮ LIỆU

![Sơ đồ luồng dữ liệu cho tính năng 1](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/3.1.drawio.png)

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
> D15: Đọc thông tin các tài khoản trong database users. <br>
> D16: Không có. <br>

![Hiển thị thẻ sản phẩm](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/3.2.drawio.png)
* Các ký hiệu <br>
> D1: Không có. <br>
> D2: Thông tin xem nhanh của boardgame; hình ảnh boardgame, tên boardgame, số lượt yêu thích, giá thuê. <br>
> D3: Thông tin boardgame nổi bật được xử lý trong database. <br>
> D4: Không có. <br>
> D5: D2. <br>
> D6: D2. <br>

# THIẾT KẾ DỮ LIỆU
![THIETKEDULIEUTN1](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/THIETKEDULIEUTN1.png)
# SƠ ĐỒ LOGIC
![logicdulieutn1](https://github.com/vmhoang1703/sodoluongdulieu-img/blob/main/logicdulieu.drawio.png)
# MÔ TẢ TỪNG BẢNG DỮ LIỆU
## Xác định yêu cầu:
Bảng Users: lưu trữ thông tin của các người dùng, bao gồm tên đăng nhập và mật khẩu, email, số điện thoại, địa chỉ.<br>
Bảng Boardgames: lưu trữ thông tin của các trò chơi, bao gồm tên, hình ảnh, mô tả, giá, độ tuổi phù hợp, số lượng người chơi tối thiểu và tối đa, thời gian chơi.<br>
## Thiết kế khung sườn:
### Bảng Users:
user_id (int): khóa chính (primary key) của bảng, duy nhất cho mỗi người dùng.<br>
username (varchar): tên đăng nhập của người dùng.<br>
password (varchar): mật khẩu của người dùng.<br>
email (varchar): email của người dùng đã đăng ký tài khoản.<br>
phone_number (varchar): số điện thoại của người dùng.<br>
address (varchar): địa chỉ của người dùng.<br>
### Bảng Boardgames:
boardgame_id (int): khóa chính (primary key) của bảng, duy nhất cho mỗi trò chơi.<br>
name (varchar): tên của trò chơi.<br>
image (varchar): đường dẫn URL tới hình ảnh của trò chơi.<br>
description (text): mô tả về trò chơi.<br>
price (decimal): giá của trò chơi.<br>
ages (varchar): độ tuổi phù hợp cho trò chơi.<br>
playerMin (int): số lượng người chơi tối thiểu của trò chơi.<br>
playerMax (int): số lượng người chơi tối đa của trò chơi.<br>
length (int): thời gian chơi của boardgame.<br>
## Xác định quan hệ giữa các bảng:
Mỗi người dùng (Users) có thể yêu thích nhiều trò chơi (Boardgames), và mỗi trò chơi cũng có thể được yêu thích bởi nhiều người dùng. Đây là một quan hệ nhiều-nhiều (many-to-many), cần tạo ra bảng thứ ba để lưu thông tin về quan hệ này. 
### Bảng Favorites:
user_id (int): khóa ngoại (foreign key) đến bảng Users, đại diện cho người dùng yêu thích trò chơi. <br>
boardgame_id (int): khóa ngoại đến bảng Boardgames, đại diện cho trò chơi được yêu thích.
 