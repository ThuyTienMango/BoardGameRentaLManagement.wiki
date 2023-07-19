
# DANH MỤC USER STORIES: 

##  Khách hàng:

`US_1` Với tư cách khách hàng, tôi muốn xem danh sách các boardgame hiện tại có sẵn mà không cần đến cửa hàng.

`US_2` Với tư cách khách hàng, tôi muốn có hồ sơ đăng nhập để lưu thông tin account cho thuê của mình.

`US_3` Với tư cách khách hàng, tôi muốn thấy một số thông tin nổi bật của sản phẩm trước khi bấm vào màn hình chi tiết sản phẩm.

`US_4` Với tư cách khách hàng, tôi muốn xem chi tiết thông tin sản phẩm khi nhấn vào sản phẩm đó.

`US_5` Với tư cách khách hàng, tôi muốn có thể sàng lọc danh sách boardgame theo các yêu cầu mà tôi mong muốn.

`US_6` Với tư cách khách hàng, tôi muốn thấy tổng chi phí số tiền cần thanh toán và yêu cầu xác nhận trước khi đơn hàng được xác nhận. 

`US_7` Với tư cách khách hàng, tôi muốn xem được các boardgame đã thuê của mình. 

`US_8` Với tư cách khách hàng, tôi muốn thấy những boardgame mới nhất được thêm vào danh sách để có những lựa chọn mới.

`US_9` Với tư cách khách hàng tôi muốn được xem những quy định cho thuê của cửa hàng.

`US_10` Với tư cách khách hàng, tôi muốn nhận được ưu đãi khi thuê boardgame.

##  Chủ cửa hàng:

`US_11` Với tư cách chủ cửa hàng, tôi muốn khách hàng chỉ có thể đặt chỗ trên web và phải đến cửa hàng để thanh toàn toàn bộ. 

`US_12` Với tư cách chủ cửa hàng, tôi cần khách hàng phải cung cấp các thông tin cá nhân chính xác khi thuê boardgame.

`US_13` Với tư cách chủ cửa hàng, tôi cần một số chức năng xử lý yêu cầu về đơn hàng ví dụ: xác nhận, cập nhật thông tin đã thanh toán, đã đặt cọc, chưa thanh toán...

`US_14` Với tư cách chủ cửa hàng, tôi muốn biết toàn bộ thông tin khách hàng để tiện cho việc chăm sóc và quản lý. 

`US_15` Với tư cách chủ cửa hàng, tôi muốn có giao diện quản lý dễ sử dụng để tạo và quản lý danh sách boardgame.

`US_16` Với tư cách chủ cửa hàng, tôi muốn thêm, chỉnh sửa và xóa boardgame khỏi danh sách để cập nhật thông tin sản phẩm.


`US_17` Với tư cách chủ cửa hàng, tôi muốn xem danh sách đơn hàng thuê boardgame để quản lý quá trình thuê và trả hàng.

`US_18`Với tư cách chủ cửa hàng, tôi muốn tạo báo cáo về doanh thu và lợi nhuận từ việc cho thuê boardgame. -- note để bỏ

`US_19` Với tư cách chủ cửa hàng, tôi muốn nhận thông báo về các đơn hàng đặt cọc thuê mới để có thể xử lý và chuẩn bị hàng. --note để bỏ

`US_20` Với tư cách chủ cửa hàng, tôi muốn thấy danh sách lịch sử sản phẩm mà khách hàng đã thuê. 

`US_21` Với tư cách chủ cửa hàng, tôi muốn thấy danh sách các sản phẩm mà 1 khách hàng chi tiết đang thuê .

--thêm mới US
`US_22` Với tư cách chủ cửa hàng, tôi cần xem quản lý sản phẩm nhanh chóng thông qua 2 tính năng: lọc (lọc theo còn và hết sản phẩm) và tìm kiếm.

`US_23` Với tư cách chủ cửa hàng, tôi cần quản lý danh sách đơn đặt thuê theo trạng thái đơn hàng khác nhau: chưa thanh toán, đang thuê, đến hạn trả, đã trả. 

`US_24` Với tư cách chủ cửa hàng, tôi cần tìm kiếm thông tin đơn hàng một cách nhanh chóng thông qua ID đơn hàng khách cung cấp khi đến cửa hàng.


***

# MÔ TẢ PRODUCT BACKLOG

## Bảng mô tả tính năng 

| STT | Product Backlog | Mô tả tính năng | Đáp Ứng User Stories  | Tính năng con |
| :--- | :--- | :--- | :---   |:---   |
| 1 | Hiển Thị Danh Sách Board Game  | Cho phép người dùng xem danh sách các board game có sẵn trong hệ thống. Tính năng này cung cấp một giao diện dễ sử dụng và thuận tiện để người dùng tìm hiểu về các  board game và có thể lựa chọn board game phù hợp để đặt thuê. |`US_1`  `US_3`| `Giao diện danh sách` `Xem chi tiết` |
| 2 | Công Cụ Lọc Và Tìm Kiếm Board Game | Cho phép người dùng dễ dàng tìm kiếm và lọc danh sách các board game theo các tiêu chí khác nhau. Tính năng này giúp người dùng tìm ra các board game phù hợp với sở thích và yêu cầu cụ thể của họ.| `US_5`  `US_8` | `Tìm kiếm theo tên` `Lọc theo thời gian chơi` `Lọc theo số người chơi` `Lọc theo giá` `Lọc theo độ tuổi chơi` |
| 3 |Ghi Nhận Đặt Thuê Board Game | Giúp người dùng dễ dàng ghi nhận và quản lý các đặt thuê board game một cách thuận tiện. Nó cung cấp một quy trình đơn giản và tin cậy để người dùng có thể tận hưởng trải nghiệm thuê board game mà không cần lo lắng về việc quản lý đặt thuê.| `US_4`  `US_6` `US_9`  `US_10` `US_11`| `Chọn board game` `Chọn thời gian thuê` `Xác nhận đặt thuê` `Xem và quản lý đặt thuê`|
|4| Hồ Sơ Cá Nhân Khách Hàng| Giúp người dùng có một trang cá nhân riêng để cung cấp thông tin cá nhân, theo dõi lịch sử thuê board game, và tùy chỉnh các tùy chọn cá nhân.Giúp trang web xây dựng một cơ sở dữ liệu khách hàng đáng tin cậy,tạo điều kiện thuận lợi cho việc phân tích dữ liệu và tạo ra các chiến lược kinh doanh trong tương lai. |  `US_2`  `US_7` `US_12` | `Đăng ký tài khoản` `Thông tin cá nhân` `Lịch sử thuê`|
|5| Quản Lý Doanh Nghiệp | Cung cấp một bộ công cụ quản lý toàn diện để giúp chủ doanh nghiệp quản lý và điều hành hoạt động kinh doanh một cách hiệu quả. | `US_13`  `US14` `US_15`  `US_16` `US_17` `US18` `US_19`  `US_20` `US_21` | `Quản lý sản phẩm/dịch vụ` `Quản lý đơn hàng` `Quản lý khách hàng` `Báo cáo và thống kê`|

***
