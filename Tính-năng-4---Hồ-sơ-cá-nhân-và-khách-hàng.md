# CÁC USER STORIES MÀ TÍNH NĂNG NÀY GIẢI QUYẾT 
`US_2` Với tư cách khách hàng, tôi muốn có hồ sơ đăng nhập để lưu thông tin account cho thuê của mình.

`US_7` Với tư cách khách hàng, tôi muốn xem được các boardgame đã thuê của mình.

`US_12` Với tư cách chủ cửa hàng, tôi cần khách hàng phải cung cấp các thông tin cá nhân chính xác khi thuê boardgame.

# Ý TƯỞNG THỰC HIỆN
Chức năng của tính năng Hồ sơ cá nhân và khách hàng

Cập nhật thông tin cá nhân: Người dùng có thể cập nhật và quản lý thông tin cá nhân của mình trong hồ sơ cá nhân.Bao gồm tên, địa chỉ, số điện thoại, địa chỉ email và căn cước công dân.

Theo dõi lịch sử thuê: Người dùng có thể xem và theo dõi lịch sử thuê board game, bao gồm các đơn đã đặt thuê và các khoản thanh toán đã thực hiện.

## Ý tưởng để triển khai tính năng
**1. Giao diện để lưu trữ thông tin cá nhân:** Phần mềm sẽ lưu trữ thông tin cá nhân của khách hàng, bao gồm tên, địa chỉ, số điện thoại, địa chỉ email, CCCD. Giúp tạo ra một hồ sơ cá nhân đầy đủ cho khách hàng.

**2. Hiển thị thông tin cá nhân:** Sau khi khách hàng nhập và lưu thông tin cá nhân, phần mềm sẽ hiển thị thông tin cá nhân của khách hàng trong hồ sơ cá nhân, bao gồm các thông tin đã được cung cấp và thông tin khác như điểm tích luỹ.

**3. Cập nhật thông tin cá nhân:** Ngoài ra, khách hàng có thể cập nhật thông tin cá nhân của mình trong hồ sơ cá nhân, bao gồm thay đổi địa chỉ, số điện thoại, email, mật khẩu.

# MÔ TẢ CHI TIẾT GIAO DIỆN MÀN HÌNH
![Hồ sơ khách hàng](https://github.com/ThuyTienMango/ThuyTienMango/blob/main/H%E1%BB%93%20s%C6%A1%20kh%C3%A1ch%20h%C3%A0ng.png)

# BẢNG MÔ TẢ CÁC ĐỐI TƯỢNG TRÊN MÀN HÌNH
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Tài khoản của tôi | Chứa hồ sơ khách hàng, lịch sử thuê và điểm tích lũy | 
| 2  |  Hồ sơ khách hàng   |    Chứa Tên, Email, SĐT, CCCD, Ảnh, Địa chỉ |
| 3  |  Lịch sử thuê   |   Chứa danh sách các sản phẩm đã thuê   |
| 4 |  Điểm tích lũy   |   Nơi ghi thông tin điểm tích lũy của khách hàng   |
| 5  |  Thông báo   |  Các thông báo ghi nhận đặt thuê sản phẩm    |
| 6  | Kho voucher    |   Kho voucher khách hàng đã tích lũy   |

# MÔ TẢ LUỒNG DỮ LIỆU