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
+ Độ yêu thích: nhiều tim đến ít tim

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

