# Tên usecase: Quản lý khách hàng

### Mô tả 
Quản lý danh sách các khách hàng khi đăng ký tài khoản 
- Hiển thị danh sách khách hàng gồm: ID, Tên khách hàng, Ngày tham gia, Số điện thoại, Email.

| STT | Tiêu đề | Nội dung |
|--------------|-------|---|
| 1 | Sự kiện kích hoạt|Nhân viên doanh nghiệp chọn "Khách hàng" tại side bar website quản lý doanh nghiệp |
| 2 | Actors | Nhân viên hoặc chủ cửa hàng|
| 3 | Use-case liên quan| Đăng nhập, Xem chi tiết khách hàng |
| 4 | Tiền điều kiện| Nhân viên doanh nghiệp đã đăng nhập và có quyền quản lý danh sách khách hàng. |
| 5 | Hậu điều kiện| Doanh nghiệp xem được danh sách khách hàng trong hệ thống. |
| 6 | Luồng sự kiện chính| Nhân viên đăng nhập với tài khoản admin  <br> Nhân viên vào khách hàng  <br> 1. Nhân viên muốn xem danh sách khách hàng <br> 2. Nhân viên có thể xem chi tiết khách hàng  <br> 3. Thông tin danh sách khách hàng bao gồm: <br> + ID <br> + Tên khách hàng <br> + Ngày tham gia <br> + Số điện thoại <br> + Email <br> 4. Nhân viên xem thông tin chi tiết khách hàng bằng cách nhấn vào icon ""Mắt"" <br> 5. Kết thúc use case|
| 7 | Luồng sự kiện phụ| **A1 - Xem chi tiết khách hàng:** nhân viên muốn xem chi tiết khách hàng <br> 1. Nhân viên chọn icon ""mắt"" <br> 2. Nhấp vào icon  <br> 3. Hệ thống chuyển sang giao diện chi tiết khách hàng|

### Bảng mô tả các thành phần chính trong màn hình
![](https://i.imgur.com/ntGQaYX.png)
| STT | Tên đối tượng | Chức năng |Điều kiện|
|--------------|-------|---|---|
| 1 | ID | ID của từng khách hàng |Random |
| 2 | Tên khách hàng |Tên khách hàng đăng ký | Khách hàng nhập lúc đăng ký (có thể thay đổi nếu khách hàng sửa hồ sơ)|
| 3 | Ngày tham gia | Ngày tham gia|Kể từ ngày khách hàng đăng ký tài khoản |
| 4 | Số điện thoại | Số điện thoại khách hàng đăng ký| Khách hàng nhập lúc đăng ký (có thể thay đổi nếu khách hàng sửa hồ sơ)|
| 5 | Email | Email khách hàng đăng ký | Không đổi kể từ lúc khách hàng đăng ký|
| 6 | Tất cả | Danh sách tất cả khách hàng | |
| 7 | Thanh tìm kiếm | Nhập ID khách hàng để tìm kiếm| Nhập đúng từng kí tự (khách hàng khi đến cửa hàng sẽ đưa id mình cho admin để việc tìm kiếm dễ dàng hơn |
| 8 | Sticker tìm kiếm| Nhấn vào để tìm kiếm có thể thay thế bằng cách nhấn OK | |
| 9 | Sticker mắt | Nhấn vào để xem chi tiết khách hàng | |

### Sequence Diagram
![ee](https://imgur.com/YUewoob.png)
Mô tả chi tiết: <br>
Admin truy cập vào trang web quản lý doanh nghiệp bằng cách đăng nhập bằng quyền admin.<br>
Admin truy cập danh mục "khách hàng"
Trình duyệt web gửi yêu cầu hiển thị danh sách khách hàng đến máy chủ.<br>
Máy chủ nhận yêu cầu từ trình duyệt web.<br>
Máy chủ truy xuất dữ liệu danh sách khách hàng từ cơ sở dữ liệu.<br>
Máy chủ xử lý dữ liệu và tạo ra một trang web động chứa danh sách khách hàng.<br>
Máy chủ gửi trang web với danh sách khách hàng cho trình duyệt web.<br>
Trình duyệt web nhận trang web và hiển thị danh sách khách hàng cho admin.<br>
Admin có thể xem các thông tin hiển thị danh sách khách hàng
(
+ ID
+ Tên khách hàng
+ Ngày tham gia
+ Số điện thoại
+ Email).<br>

### Activity Diagram
![gg](https://imgur.com/tc3rjdR.png)