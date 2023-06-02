# `US_5` Với tư cách khách hàng, tôi muốn có thể sàn lọc danh sách boardgame theo các yêu cầu mà tôi mong muốn.
### Product Backlog: 
1. Công cụ lọc và tìm kiếm boardgame

### Ý tưởng: 
Người dùng mong muốn sàn lọc được loại boardgame vì vậy cần có công cụ lọc boardgame. Công cụ lọc dẽ hiển thị một số cách lọc như: 

+ Playing time: 15 minutes or less, 30 minutes or less, 40 minutes or less, 60 minutes or less...

+ Player minimum: 1 player, 2 players, 4 players...

+ Player maximum: 18 players, 15 players, 12 players...

+ Budget: giá từ thấp đến cao, từ cao đến thấp.

+ Age: 8+, 12+, 18+...

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/g2gCls7.jpg)

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Filter | Chứa các đối tượng cần lọc | 
| 2 | Playing Time | Thời gian chơi: 15 minutes or less, 30 minutes or less, 40 minutes or less, 60 minutes or less...  |
| 3 | Player Minimum | Số người chơi tối thiểu: 1 player, 2 players, 4 players... | 
| 4 | Player Maximum | Số người chơi tối đa: 18 players, 15 players, 12 players...| 
| 5 | Budget | Giá  | 
| 6 | Suggest Age | Tuổi: 8+, 12+, 18+... | 

### Sơ đồ luồng dữ liệu:


***
# `US_8` Với tư cách khách hàng, tôi muốn thấy những boardgame mới nhất được thêm vào danh sách để có những lựa chọn mới.
### Product Backlog:
1. Công cụ lọc và tìm kiếm boardgame

### Ý tưởng:
Màn hình trang chủ: sẽ có dòng danh mục Mới nhất và luôn cập nhật danh sách các boardgame mới nhập về. Ở màn hình Cửa hàng, sẽ có các obtion như: Chung, Mới nhất, Phổ biến. Nó giống như một công cụ lọc nhưng bao quát hơn và người dùng dễ dàng lọc cũng như xem được nhiều boardgame mới nhất hơn.

Thao tác: Khi người dùng click vào mới nhất, màn hình sẽ mở ra dãy danh sách các boardgame mới nhất hiện có.

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/ARqSuSE.jpg)
![](https://i.imgur.com/bPpVZvw.jpg)

### Bảng mô tả đối tượng trên màn hình
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Boardgame | Hiển thị các boardgame chung | 
| 2 | Mới nhất | Hiển thị các boardgame mới nhất | 
| 3 | Phổ biến | Hiển thị các boardgame được thuê nhiều nhất | 

### Mô tả luồng dữ liệu

***
#`US_22`Với tư cách khách hàng, tôi muốn dễ dàng tìm kiếm boardgame mình mong muốn.
### Product Backlog:
1. Công cụ lọc và tìm kiếm boardgame

### Ý tưởng:
Để đáp ứng nhu cầu tìm kiếm của người dùng, ta cần có thanh công cụ tìm kiểm được hiển thị trên thanh navbar của màn hình. Người dùng có thể nhập vào tên bộ sưu tập, tên boardgame... và tìm kiếm boardgame mình mong muốn. Ngoài ra, người dùng còn có thể thấy lịch sử của một số tìm kiếm trước đó.

### Hình ảnh mô tả ý tưởng:
![](https://i.imgur.com/DM20A3G.jpg)

### Bảng mô tả đối tượng trên màn hình:
| STT | Tên | Chức năng | 
|--------------|-------|------|
| 1 | Thanh tìm kiếm | Tìm kiếm boardgame theo mong muốn | 
| 2 | Lịch sử tìm kiếm gần đây | Xem lại từ danh sách tìm kiếm gần nhất | 

### Sơ đồ luồng dữ liệu
![Sơ đồ luồng dữ liệu 3.1](https://github.com/TrangNguyen0909/practice/blob/main/Screenshot%202023-05-17%20212741.png)
>D1: Bộ lọc khách hàng muốn tìm kiếm. <br>
>D2: Thông tin bộ lọc khách hàng muốn tìm kiếm. <br>
>D3: Dữ liệu thông tin lọc được xử lý. <br>
>D4: D2 <br>
>D5: Không có <br>
>D6: Thông tin kết quả bộ lọc khách hàng được hiển thị. <br>
>D7: D6 <br>
>D8: D6 <br>
>D9: Không có <br>
>D10:Không có <br>
>D11:Quá trình xử lý bộ lọc được diễn ra <br>
## Thiết kế dữ liệu
![TKDL1](https://github.com/TrangNguyen0909/practice/blob/main/Screenshot%202023-05-17%20223438.png)
![TKDL2](https://github.com/TrangNguyen0909/practice/blob/main/Screenshot%202023-05-17%20225716.png)
![TKDL2](https://github.com/TrangNguyen0909/practice/blob/main/Screenshot%202023-05-17%20230308.png)
# SƠ ĐỒ LOGIC
![logicdulieutn2](https://github.com/TrangNguyen0909/practice/blob/main/Screenshot%202023-06-02%20194144.png)
# MÔ TẢ TỪNG BẢNG DỮ LIỆU
## Xác định yêu cầu: <br>
Bảng Boardgames: lưu trữ thông tin của các trò chơi, bao gồm tên, hình ảnh, mô tả, giá, độ tuổi phù hợp, số lượng người chơi tối thiểu và tối đa, thời gian chơi.<br>
## Thiết kế khung sườn:
### Bảng Boardgames:
boardgame_id (int): khóa chính (primary key) của bảng, duy nhất cho mỗi trò chơi.<br>
name (varchar): tên của trò chơi.<br>gi
image (varchar): đường dẫn URL tới hình ảnh của trò chơi.<br>
description (text): mô tả về trò chơi.<br>
price (decimal): giá của trò chơi.<br>
ages (varchar): độ tuổi phù hợp cho trò chơi.<br>
playerMin (int): số lượng người chơi tối thiểu của trò chơi.<br>
playerMax (int): số lượng người chơi tối đa của trò chơi.<br>
length (int): thời gian chơi của boardgame.<br>
## Xác định quan hệ giữa các bảng:
Mỗi filter (bộ lọc) cho ra một bộ lọc danh sách boardgame (), và mỗi boardgame có thể được trùng bộ lọc filter. Đây là một quan hệ 1-n.

