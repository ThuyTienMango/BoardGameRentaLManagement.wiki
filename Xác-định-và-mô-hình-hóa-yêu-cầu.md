### II. Xác định và mô hình hóa yêu cầu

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

