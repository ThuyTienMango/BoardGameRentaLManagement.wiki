# Tên usecase: Quản lý khách hàng

### Mô tả: 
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
### Sequence Diagram
![ee](https://imgur.com/YUewoob.png)
### Activity Diagram
![gg](https://imgur.com/tc3rjdR.png)