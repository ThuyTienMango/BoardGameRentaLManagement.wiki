# Tên usecase: Tìm kiếm đơn hàng

### Mô tả:
Chủ cửa hàng cần chức năng tìm kiếm để:
+ Tìm kiếm đơn hàng trong cửa hàng

Thông tin sẽ được tìm theo ID:
+ Chủ cửa hàng nhập ID đơn hàng vào thanh tìm kiếm và tìm kiếm

| STT | Tiêu đề | Nội dung |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt| Nhân viên cửa hàng nhấn vào thanh công cụ tìm kiếm |
| 2 | Actors | Nhân viên hoặc chủ cửa hàng|
| 3 | Use-case liên quan|Đăng nhập, Quản lý đơn hàng |
| 4 | Tiền điều kiện| Nhân viên doanh nghiệp đã đăng nhập để có quyền quản lý |
| 5 | Hậu điều kiện| Nhân viên cửa hàng tìm được đơn hàng mình muốn tìm kiếm|
| 6 | Luồng sự kiện chính| Nhân viên đăng nhập với tài khoản admin <br> Nhân viên vào mục Đơn hàng <br> 1. Nhân viên nhập tên ID đơn hàng muốn tìm kiếm <br> 2. Nhấn tìm kiếm <br> **3. Kết quả** <br> 3.1 Hệ thống lọc và hiện ra kết quả chi tiết nếu trùng id tìm thấy <br> 3.2 Hiển thị thông báo **Đơn hàng không tồn tại** nếu không tìm thấy. <br> 4. Kết thúc usecase. |

### Bảng mô tả các thành phần trong màn hình
![](https://i.imgur.com/PDb4xm9.png)
| STT | Tên đối tượng | Chức năng |Điều kiện|
|--------------|-------|---|---|
| 1 | Thanh tìm kiếm |Nhập ID đơn hàng |Nhập chính xác từng kí tự |
| 2 | Sticker tìm kiếm |Nhấn vào để tìm kiếm có thể thay thế bằng cách nhấn OK | Đã nhập ID muốn tìm kiếm|


### Sequence Diagram
![ffff](https://imgur.com/q8W5RIb.png) <br>
Mô tả chi tiết: <br>
>- Admin nhập Id đơn hàng cần tìm vào thanh công cụ trên trang web.<br>
>- Trình duyệt web gửi yêu cầu tìm kiếm đơn hàng với Id vào máy chủ.<br>
>- Máy chủ nhận yêu cầu tìm kiếm đơn hàng từ trình duyệt web.<br>
>- Máy chủ truy xuất cơ sở dữ liệu hoặc nguồn dữ liệu khác để tìm kiếm đơn hàng phù hợp với từ khóa.<br>
>- Máy chủ xử lý dữ liệu và trả về kết quả tìm kiếm cho trình duyệt web.<br>
>- Trình duyệt web nhận kết quả tìm kiếm từ máy chủ.<br>
>- Trình duyệt web hiển thị kết quả tìm kiếm đơn hàng cho Admin.<br>
>- Admin có thể xem danh sách đơn hàng phù hợp với từ khóa tìm kiếm. <br>
### Activity Diagram
![yyyy](https://imgur.com/oKJMJIK.png)
