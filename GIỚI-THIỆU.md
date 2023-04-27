# Welcome to the BoardGameRentaLManagement wiki!
Group of students: 
1. Man Ngô Thủy Tiên - 21521526
2. Hoàng Minh Đức - 21520193
3. Nguyễn Thị Thùy Trang - 21521557
4. Vũ Minh Hoàng - 21520244

## QUẢN LÝ DỊCH VỤ CHO THUÊ BOARD GAME
### Mục lục:
<p>I. Giới thiệu bài toán cần giải quyết</p>
<p>II. Xác định yêu cầu</p>
<p>III. Mô tả quy trình thực hiện các yêu cầu</p>

## CHI TIẾT
### I. Giới thiệu bài toán cần giải quyết
<p>Để tăng khả năng tiếp cận khách hàng, bắt kịp xu hướng thị trường và quản lý hoạt động một cách hiệu quả, các mô hình kinh doanh đặc biệt là mô hình cho thuê cần phải có các website bán hàng thương mại điện tử và phần mềm quản lý hoạt động. Website thương mại điện tử có thể giúp doanh nghiệp dễ dàng tiếp cận nhiều đối tượng khách hàng tiềm năng ở bất cứ đâu trên thế giới và có thể phục vụ khách hàng 24/7. Đồng thời, việc thực hiện quản lý mô hình kinh doanh trên app doanh nghiệp có thể dễ dàng quản lý lượng sản phẩm và tình trạng trả, thuê của từng khách hàng một cách nhanh chóng và chính xác</p>
<p>Với mô hình kinh doanh cho thuê boardgame, website thương mại điện tử sẽ giúp khách hàng có nhiều lựa chọn và tham khảo các mẫu boardgame một cách dễ dàng. Bên cạnh đó, app quản lý sẽ là một cánh tay đắc lực giúp cho doanh nghiệp có thể tiết kiệm chi phí vận hành, dễ dàng theo dõi lịch sử giao dịch và nâng cao chất lượng phục vụ khách hàng.</p>

### II. Xác định yêu cầu

### 1. Thiết kế website thương mại điện tử:
#### 1.1 User Stories:

#### * Khách hàng:
<p> - Với tư cách khách hàng, tôi muốn biết thông tin chi tiết của các boardgame mà tôi dự định thuê bao gồm: số lượng còn lại, giá thuê, thông tin chi tiết, tình trạng hiện tại, đánh giá của những khách hàng trước.</p>
<p> - Với tư cách khách hàng, tôi muốn thao tác tìm kiếm của mình được nhanh chóng, đúng với sở thích và yêu cầu của bản thân.</p>
<p> - Với tư cách khách hàng, tôi muốn có thể tìm kiếm boardgame một cách dễ dành thông qua phân loại như: thể loại, nhà sản xuất, giá, số lượng người chơi, thời lượng, độ tuổi,...
<p> - Với tư cách khách hàng, tôi muốn biết các quy định khi thuê một boardgame tại cửa hàng.</p>
<p> - Với tư cách khách hàng, tôi muốn có thể đặt cọc trước các boardgame mình chọn trước khi đến cửa hàng.</p>
<p> - Với tư cách khách hàng, tôi muốn lưu thông tin đăng nhập và lịch sử đặt cọc các boardgame của mình trên website.</p>
<p> - Với tư cách khách hàng, tôi muốn được có điểm thưởng, điểm tích lũy khi tôi đã thuê nhiều lần.</p>
<p> - Với tư cách khách hàng, tôi muốn được đánh giá sản phẩm sau khi thuê trên website.</p>

#### * Chủ cửa hàng:
<p> - Với tư cách là chủ cửa hàng, tôi muốn có thể nhìn thấy boardgame được khách đặt cọc để chuẩn bị.</p>
<p> - Với tư cách là chủ cửa hàng, tôi muốn nhìn thấy các feedback của khách hàng trên website của mình để phục vụ khách hàng tốt hơn. </p>

#### 1.2 Product Backlog:
> Hiển thị danh sách boardgame
<p>Màn hình hiển thị danh sách các boardgame đồng thời một số nội dung tiêu biểu của mỗi boardgame: tên boardgame, số lượt thích, giá thuê.</p>

> Công cụ lọc và tìm kiếm boardgame
<p>- Thanh tìm kiến boardgame theo tên </p>
<p>- Filter phân loại các boardgame theo thuộc tính như: 
Sản phẩm ( được thuê nhiều nhất, on sale, mới nhất, đặt trước), Nhà sản xuất, Giá, Chất liệu, Số người chơi tối đa, Số người chơi tối thiểu, Độ tuổi, Thời lượng, Thể loại ...</p>

> Ghi nhận đặt thuê boardgame
<p>-Gửi yêu cầu đăng kí thuê, được rep tối đa nửa ngày.</p>
<p>-Có giá thuê mặc định theo ngày. Nếu như khách hàng thuê hơn 3 ngày trở lên có giá khác, 7 ngày có giá khác, 30 ngày, Max là 60 ngày.</p>
<p>-Có thuê chọn gói, theo tháng. Ví dụ 500k/thang không giới hạn lần thuê -> sẽ phải đặt cọc.</p> 
<p>-Trên Web chỉ có tác dụng giữ chỗ cho người thuê, phải tới tận cửa hàng để thuê. Chỉ có tác dụng giữ chỗ trong thời gian nhất định</p>
<p>-Người thuê trên 2 lần sẽ có điểm tích lũy. Và cho thuê bằng pts.

### 2. Thiết kế app quản lý thuê boardgame:
#### 2.1 User stories:

#### * Chủ cửa hàng:
<p>- Với tư cách là chủ cửa hàng, tôi muốn biết thông tin khách hàng bao gồm: Thông tin khách hàng, Điểm tích luỹ, Lịch sử thuê, Hiện đang thuê, Săp hết hạn thuê để tiện cho việc chăm sóc và quản lý. </p>
<p>- Với tư cách là chủ cửa hàng, tôi muốn có các chức năng quản lý thông tin boardgame:</p>

- Các thông tin báo cáo về tình trạng chung của các boardgame bao gồm: số lượng boardgame hiện tại còn trong kho, số lượng boardgame đang được mượn (kiểm tra mất mát), số lượng boardgame bị hư hỏng, độ mới là bao nhiêu,...
- Các thông tin quản lí chi tiết từng boardgame: thống kê số lần mượn của từng boardgame, kiểm tra chất lượng của từng boargame,...
<p>- Với tư cách là chủ cửa hàng, tôi muốn có các chức năng về quản lý kinh doanh theo chi tiết và tổng quát:</p>

- Các thông tin cần báo cáo về tài chính: tổng doanh thu được tính theo tháng, ngân sách được chi ra để bảo hành hoặc mua boardgame mới, các chi phí quản lí trang web, dịch vụ,...

#### 2.2 Product Backlog: 
> Quản lý danh sách boardgame của cửa hàng: 

- Danh sách chung của boardgame (tên, nhà sản xuất, thể loại, giá gốc), ngày nhập, giá thuê, tình trạng.

- Danh sách boardgame đang thuê: mã thuê boardgame, ngày thuê, ngày tới hạn

- Danh sách boardgame đã trễ hạn trả: mã thuê boardgame, ngày thuê, ngày tới hạn, số ngày trễ

> Quản lý thông tin khách thuê: 

-  Họ và tên, Địa chỉ, Số điện thoại,  Ngày thuê, Số lượng thuê, Sản phẩm thuê.

> Báo cáo thống kê tình hình thuê boardgame theo tháng: 

- Tên boardgame, số lượt thuê, tỉ lệ.

> Báo cáo thống kê danh sách boardgame trả trễ:

- Tên boardgame, ngày thuê, số ngày trả trễ.

> Báo cáo doanh thu theo ngày/tháng:

- STT, Tên boardgame, Giá thuê, Số lượt thuê, Thành tiền, Tổng tiền.



