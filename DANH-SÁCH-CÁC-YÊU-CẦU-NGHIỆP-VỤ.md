# Phân loại người dùng : 
- Khách vãng lai (Guest User)
- Thành viên (Member User)
- Nhân viên bán hàng (Staff)
- Quản trị viên (Admin)
# Danh sách các yêu cầu nghiệp vụ
<table>
  <tr>   
      <th>STT</th>
      <th>Tên yêu cầu </th>
      <th>Biểu mẫu </th>
      <th>Quy định </th>
      <th>Ghi chú </th>
   </tr>
   <tr>    
      <td>1</td>
      <th>Cập nhật danh sách sản phẩm</th>
     <td>BM1</td>
     <td>QĐ1</td>
     <td></td>
   </tr>
   <tr>    
      <td>2</td>
      <th>Tra cứu sản phẩm</th>
     <td>BM2</td>
     <td></td>
     <td></td
   </tr>
   <tr>    
      <td>3</td>
      <th>Tạo đơn hàng</th>
     <td>BM3</td>
     <td>QĐ3</td>
     <td></td
   </tr>
   <tr>    
      <td>4</td>
      <th>Cập nhật trạng thái đơn hàng</th>
     <td>BM4</td>
     <td>QĐ4</td>
     <td></td
   </tr>
   <tr>    
      <td>5</td>
      <th>Lập báo cáo tháng</th>
     <td>BM5</td>
     <td>QĐ5</td>
     <td></td
   </tr>
   <tr>    
      <td>6</td>
      <th>Thay đổi quy định</th>
     <td></td>
     <td>QĐ6</td>
     <td></td
   </tr>
</table>

# Danh sách các biểu mẫu và quy định

## Yêu cầu cập nhật danh sách sản phẩm
- Biểu mẫu 1:

<table>
  <tr>   
      <th>BM1</th>
      <th colspan="5">Danh sách sản phẩm</th>
   </tr>
   <tr>    
      <td>STT</td>
      <td>Tên sản phẩm</td>
      <td>Loại sản phẩm</td>
      <td>Giá sản phẩm</td>
      <td>Tình trạng</td>
      <td>Hình ảnh</td>      
   </tr>
   <tr>    
      <td>1</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>      
   </tr>
   <tr>    
      <td>2</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>      
   </tr>
   
</table>

- Quy định 1: 
   - QĐ1 : Có 4 loại sản phẩm ( giày, áo, quần, phụ kiện thể thao) và 2 loại tình trạng (còn, hết)
- Phân tích quy trình : Nhân viên bán hàng thực hiện cập nhật sản phẩm thường xuyên lên hệ thống để tránh tình trạng đói hàng theo yêu cầu của Admin, dưới sự quản lý của admin. Các sản phẩm đăng lên hệ thống bao gồm : giày, áo, quần. phụ kiện thể thao theo QĐ1 và phải đảm bảo yêu cầu chất lượng. Nhân viên thực hiện đăng nhập vào hệ thống : 
   - Xác định nhu cầu cập nhật danh sách sản phẩm : 
      - Nhân viên bán hàng nhận thông tin mới từ các nguồn khác nhau như nhà cung cấp, bộ phận nghiên cứu và phát triển, hoặc thông qua quan sát khách hàng và phản hồi từ thị trường
      - Nhân viên bán hàng xác định các sản phẩm cần thêm mới hoặc cần thay đổi thông tin
   - Truy cập vào hệ thống quản lý sản phẩm : Nhân viên bán hàng đăng nhập vào hệ thống quản lý sản phẩm thông qua giao diện của hệ thống
   - Tìm kiếm và chọn sản phẩm cần cập nhật : Nhân viên bán hàng sử dụng công cụ tìm kiếm hoặc duyệt qua danh sách sản phẩm có sẵn để tìm kiếm sản phẩm cần cập nhật
   - Cập nhật thông tin sản phẩm : 
      - Nhân viên bán hàng chỉnh sửa các trường thông tin liên quan đến sản phẩm(Tên sản phẩm, loại sản phẩm, giá sản phẩm, tình trạng, hình ảnh ). Thực hiện thay đổi tình trạng của đơn hàng trong trường hợp hết sản phẩm ( Tình trạng : còn, hết ) . 
      - Có thể có các hình thức đơn giản như điền thông tin trực tiếp vào các trường hoặc sử dụng giao diện đồ họa để thay đổi các thuộc tính của sản phẩm.
      - Cập nhật sản phẩm mới gồm các thông tin đầy đủ (Tên sản phẩm, loại sản phẩm, giá sản phẩm, tình trạng, hình ảnh ), phải nhận được sự phê duyệt của admin sau đó mới có mặt trên hệ thống để thực hiện mua bán.
   - Xác nhận và lưu thay đổi : Nhân viên bán hàng xem lại thông tin đã cập nhật để đảm bảo tính chính xác và đầy đủ. Sau khi kiểm tra thông tin, nhân viên bán hàng lưu lại các thay đổi đã được cập nhật vào hệ thống quản lý sản phẩm.
   - Xác nhận cập nhật thành công
      - Hệ thống hiển thị thông báo xác nhận cập nhật thành công cho nhân viên bán hàng ( dựa trên quá trình phê duyệt của admin) , đồng thời hiển thị thông tin sản phẩm đã được cập nhật mới nhất.
      - Các thông tin sản phẩm được cập nhật được hiển thị trong danh sách sản phẩm và có thể sử dụng ngay cho các hoạt động bán hàng.
   - Lưu ý : Mỗi sản phẩm nhân viên đăng lên, trong trường hợp có khách hàng chọn mua, nhân viên phải có trách nhiệm trong việc quản lý đơn hàng, thực hiện chuyển hàng đến cho khách hàng sao cho chất lượng sản phẩm và chất lượng phục vụ phải đạt tính hiệu quả cao nhất
## Yêu cầu tra cứu sản phẩm
- Biểu mẫu 2 : (như trên)
- Phân tích quy trình : Guest User và Member User đều có thể thực hiện chức năng tra cứu sản phẩm
   - Truy cập vào trang web : Người dùng truy cập vào trang web bán hàng thông qua trình duyệt web
   - Tìm kiếm sản phẩm : 
      - Khách hàng sử dụng công cụ tìm kiếm của trang web để tìm những sản phẩm phù hợp với mong muốn của họ, trang web sẽ đưa ra danh sách các sản phẩm gồm thông tin đầy đủ (Tên sản phẩm, loại sản phẩm, giá sản phẩm, tình trạng, hình ảnh ). Khách hàng có thể click vào từng sản phẩm để xem thông tin chi tiết của sản phẩm bao gồm mô tả, feedback, ... Sau đó lựa chọn sản phẩm phù hợp tiến hành quá trình mua hàng
      - Đối với các sản phẩm khách hàng tìm kiếm không có trên trang web, trang web sẽ đưa ra những đề xuất sản phẩm có tính liên quan, phục vụ cho quá trình tìm kiếm của khách hàng
   - Nếu người dùng quan tâm và muốn mua sản phẩm, họ có thể thêm sản phẩm vào giỏ hàng trên trang web. Người dùng có thể tiếp tục duyệt các sản phẩm khác trên trang web và lựa chọn thêm vào giỏ hàng hoặc tiến hành thanh toán nếu muốn hoàn tất giao dịch.
## Yêu cầu tạo đơn hàng
- Biểu mẫu 3:

<table>
  <tr>   
      <th colspan="4">Tạo đơn hàng</th>
   </tr>
   <tr>    
      <td colspan="2">Mã đơn hàng :</td>
      <td>Địa chỉ : </td>
      <td>Ngày đặt : </td> 
   </tr>
   <tr>    
      <td colspan="2">Tên người nhận : </td>
      <td>Tỉnh : </td>
      <td>Phí giao hàng : </td>   
   </tr>
   <tr>    
      <td colspan="2">Số điện thoại : </td>
      <td>Huyện : </td>
      <td>Tổng cộng : </td>   
   </tr>
   <tr>    
      <td colspan="2">Ghi chú :  </td>
      <td>Xã: </td>
      <td>Phương thức thanh toán : </td>   
   </tr>
   <tr>     
   <td colspan="2"></td>
   <td></td>
   <td></td>
   </tr>
   <tr>    
      <td>STT</td>
      <td>Tên sản phẩm</td>
      <td>Số lượng</td>   
      <td>Tổng giá</td>   
   </tr>
   <tr>    
      <td>1</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
   <tr>    
      <td>2</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
</table>

- Quy định 3:
   - QĐ3: Mỗi người dùng có một sổ địa chỉ lưu danh sách tên, số điện thoại, địa chỉ, tỉnh huyện, xã nơi nhận hàng. Khi đặt đơn thì tổng giá = (số lượng * đơn giá sản phẩm) * (1 – giá trị khuyến mãi tại thời điểm đặt) + Phí giao hàng. Giá trị khuyến mãi chỉ có thể lớn hơn 0 và nhỏ hơn 1, không được có 2 khuyến mãi ở cùng thời điểm. Có 2 phương thức thanh toán (tiền mặt, thẻ). 
- Phân tích quy trình : Tạo đơn hàng chỉ dành cho khách hàng đã có tài khoản trên hệ thống (Member User), Sau khi chọn được sản phẩm ưng ý, điều chỉnh số lượng sản phẩm và thêm các sản phẩm vào giỏ hàng, khách hàng có thể tiến tới quy trình tạo đơn hàng :
   - Thêm sản phẩm vào giỏ hàng : 
      - Khách hàng nhấp vào nút "Thêm vào giỏ hàng" để đưa sản phẩm vào giỏ hàng trên trang web.
      - Có thể điều chỉnh số lượng sản phẩm hoặc xóa sản phẩm khỏi giỏ hàng (nếu cần)
   - Kiểm tra giỏ hàng :
      - Khách hàng xem lại danh sách sản phẩm trong giỏ hàng, số lượng, giá tiền, và tổng cộng.
      - Có thể chỉnh sửa số lượng sản phẩm trong giỏ hàng hoặc tiếp tục mua sắm nếu cần.
   - Tiến hành thanh toán : 
      - Khách hàng chọn phương thức thanh toán phù hợp (thanh toán trực tuyến, thanh toán khi nhận hàng, qua ví điện tử, vv.).
      - Khách hàng cung cấp thông tin thanh toán như : Họ và tên, Địa chỉ, Sđt, Ghi chú,....
   - Xác nhận và hoàn tất đơn hàng : 
      - Trang web xác nhận đơn hàng đã được tạo thành công và cung cấp thông tin về đơn hàng như mã đơn hàng,ngày đặt,  danh sách sản phẩm, tổng cộng,thông tin khuyến mãi đối với đơn hàng và thông tin liên hệ, số lượng sản phẩm trên hệ thống trừ đi khi có đơn hàng gồm sản phẩm đó đặt thành công.
      - Khách hàng có thể nhận được thông báo xác nhận đơn hàng qua email hoặc trên trang web
   - Xử lý đơn hàng:
      - Phía trang web bán hàng tiếp nhận đơn hàng và tiến hành xử lý
## Yêu cầu cập nhật trạng thái đơn hàng
- Biểu mẫu 4 :
<table>
  <tr>   
      <th colspan="4">Cập nhật trạng thái đơn hàng</th>
   </tr>
   <tr>    
      <td colspan="2">Mã đơn hàng :</td>
      <td>Địa chỉ : </td>
      <td>Ngày đặt : </td> 
   </tr>
   <tr>    
      <td colspan="2">Tên người nhận : </td>
      <td>Tỉnh : </td>
      <td>Phí giao hàng : </td>   
   </tr>
   <tr>    
      <td colspan="2">Số điện thoại : </td>
      <td>Huyện : </td>
      <td>Tổng cộng : </td>   
   </tr>
   <tr>    
      <td colspan="2">Ghi chú :  </td>
      <td>Xã: </td>
      <td>Phương thức thanh toán : </td>   
   </tr>
    <tr>    
      <td colspan="2">Trạng thái đơn hàng :  </td>
      <td></td>
      <td></td>   
   </tr>
   <tr>     
   <td colspan="2"></td>
   <td></td>
   <td></td>
   </tr>
   <tr>    
      <td>STT</td>
      <td>Tên sản phẩm</td>
      <td>Số lượng</td>   
      <td>Tổng giá</td>   
   </tr>
   <tr>    
      <td>1</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
   <tr>    
      <td>2</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
</table>

- Quy định 4
   - QĐ4:  Mỗi đơn hàng được cập nhật bởi một nhân viên. Mỗi nhân viên có một mã người dùng. Một nhân viên chỉ được làm việc và cập nhật đơn hàng tại sản phẩm thuộc về nhân viên đó. Nhân viên đã nghỉ việc không được cập nhật. Có 5 loại trạng thái đơn hàng (nháp, đã đặt, đã xác nhận, đã giao, đã hủy)
- Phân tích quy trình : Nhân viên bán hàng có trách nhiệm cập nhật trạng thái đơn hàng qua hệ thống cho khách hàng đối với sản phẩm mà mình phụ trách
   - Truy cập vào hệ thống quản lý đơn hàng : Nhân viên chịu trách nhiệm quản lý đơn hàng truy cập vào hệ thống quản lý đơn hàng của trang web bán hàng
   - Tìm kiếm đơn hàng : 
      - Nhân viên sử dụng chức năng tìm kiếm trong hệ thống để tìm đơn hàng cần cập nhật trạng thái.
      - Có thể tìm kiếm đơn hàng dựa trên mã đơn hàng, tên khách hàng, hoặc các thông tin liên quan khác
   - Xem thông tin chi tiết đơn hàng: Hệ thống hiển thị thông tin chi tiết về đơn hàng như mã đơn hàng, thông tin khách hàng, danh sách sản phẩm, tổng cộng, và trạng thái hiện tại của đơn hàng.
   - Cập nhật trạng thái đơn hàng:
      - Nhân viên chọn trạng thái mới cho đơn hàng từ danh sách trạng thái có sẵn trong hệ thống. Các trạng thái thông thường có thể bao gồm :  đã đặt, đã xác nhận, đã giao, đã hủy, ...
   - Cập nhật thông tin vận chuyển (nếu cần) : Nếu đơn hàng đang trong quá trình vận chuyển, người quản lý có thể cập nhật thông tin vận chuyển như mã vận đơn, nhà vận chuyển, ngày gửi hàng, vv.
   - Khách hàng chỉ được hủy đơn đối với đơn hàng đang được xử lý, còn nếu đơn hàng đã xác nhận không được hủy
   - Nếu hủy đơn hàng, số lượng sản phẩm trên hệ thống phải được cập nhật lại
   - Lưu và xác nhận cập nhật : 
      - Nhân viên lưu các thay đổi đã cập nhật vào hệ thống quản lý đơn hàng.
      - Hệ thống hiển thị thông báo xác nhận cập nhật thành công.
   - Thông báo cho khách hàng (tùy chọn) : Tùy theo trạng thái đơn hàng, trang web bán hàng có thể tự động gửi thông báo cập nhật đến khách hàng qua email hoặc tin nhắn để thông báo về trạng thái mới của đơn hàng.
   - Theo dõi và xử lý đơn hàng tiếp theo : Sau khi cập nhật trạng thái đơn hàng, người quản lý hoặc nhân viên tiếp tục theo dõi và xử lý các đơn hàng khác trong hệ thống quản lý đơn hàng.
   - Lưu ý : Trong trường hợp có các sự cố ngoài ý muốn phải hủy đơn hàng, phải thông báo trực tiếp đến khách hàng sớm nhất có thể. Trong trường hợp khách hàng yêu cầu đổi trả sản phẩm, thực hiện đổi trả sản phẩm với phí vấn chuyển chịu trách nhiệm bởi khách hàng
## Yêu cầu lập báo cáo tháng
- Biểu mẫu 5:

<table>
  <tr>   
      <th colspan="4">Báo cáo doanh số</th>
   </tr>
   <tr>    
      <td colspan="2">Tháng :</td>
      <td>Tổng doanh thu: </td>
      <td>Số đơn hoàn thành : </td> 
   </tr>
   <tr>     
   <td colspan="2"></td>
   <td></td>
   <td></td>
   </tr>
   <tr>    
      <td>STT</td>
      <td>Ngày</td>
      <td>Doanh thu</td>   
      <td>Số đơn hoàn thành</td>   
   </tr>
   <tr>    
      <td>1</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
   <tr>    
      <td>2</td>
      <td></td>
      <td></td>   
      <td></td>   
   </tr>
</table>

- Quy định 5 :
   - QĐ5 : Mỗi nhân viên phải thực hiện báo cáo doanh số, số lượng đơn hàng, sản phẩm bán chạy từng tháng, báo cáo trực tiếp lên cho admin - Người quản lý chính của trang web bán hàng thể thao
- Phân tích quy trình : Nhân viên bán hàng thực hiện thống kê và báo cáo doanh số theo chu kì tháng
   - Truy cập vào hệ thống quản lý dữ liệu bán hàng : nhân viên chịu trách nhiệm lập báo cáo truy cập vào hệ thống quản lý dữ liệu bán hàng của trang web.
   - Chọn khoảng thời gian và loại báo cáo : 
      - Người lập báo cáo chọn khoảng thời gian mà báo cáo sẽ bao gồm (quy định là một tháng).
      - Có thể chọn loại báo cáo cụ thể như báo cáo doanh thu, báo cáo số lượng đơn hàng, báo cáo sản phẩm bán chạy, vv.
   - Trích xuất dữ liệu : Hệ thống quản lý dữ liệu bán hàng trích xuất dữ liệu liên quan từ cơ sở dữ liệu, bao gồm thông tin về đơn hàng, sản phẩm, khách hàng, và doanh thu.
   -  Xử lý dữ liệu : 
       - Người lập báo cáo tiến hành xử lý dữ liệu trích xuất để tính toán các chỉ số và thông tin cần thiết cho báo cáo.
       - Các tính toán có thể bao gồm tổng doanh thu, số lượng đơn hàng, doanh thu trung bình mỗi đơn hàng, danh sách sản phẩm bán chạy, vv.
   -  Tạo báo cáo:
      - Người lập báo cáo tạo báo cáo thống kê với các biểu đồ, đồ thị, và bảng số liệu dựa trên dữ liệu đã xử lý.
      - Báo cáo thường bao gồm các thông tin như doanh thu theo sản phẩm, doanh thu theo danh mục, doanh thu theo kênh bán hàng, thống kê đơn hàng theo trạng thái, vv
   - Kiểm tra và chỉnh sửa
      - Người lập báo cáo kiểm tra kỹ lưỡng báo cáo đã tạo để đảm bảo tính chính xác và đáng tin cậy của dữ liệu.
      - Nếu cần, người lập báo cáo chỉnh sửa và điều chỉnh báo cáo để đáp ứng yêu cầu và mục tiêu của tổ chức.
   - Lưu và xuất báo cáo: Báo cáo được lưu trong hệ thống hoặc xuất ra dưới dạng tập tin (ví dụ: PDF, Excel) để nộp lên admin
   - Phân tích và sử dụng báo cáo : Báo cáo được ADMIN phân tích và sử dụng để đánh giá hiệu suất kinh doanh, xác định xu hướng, đưa ra quyết định kinh doanh, và phát triển chiến lược tiếp thị và bán hàng cho trang web bán hàng.
## Yêu cầu thay đổi quy định
- Quy định 6 :
   - QĐ6 : Có thể thay đổi các quy định như sau
      - QĐ1: Thêm, bớt các loại sản phẩm 
      - QĐ3: Thay đổi giá trị khuyến mãi tối thiểu và tối đa
## Bảng trách nhiệm cho yêu cầu nghiệp vụ

<table>
  <tr>   
      <th>STT</th>
      <th>Nghiệp vụ </th>
      <th>Người dùng </th>
      <th>Phần mềm </th>
      <th>Ghi chú </th>
   </tr>
   <tr>    
      <td>1</td>
      <th>Cập nhật danh sách sản phẩm</th>
     <td>Cung cấp thông tin về danh sách sản phẩm</td>
     <td>Kiểm tra quy định và ghi nhận</td>
     <td>Cho phép hủy và cập nhật danh sách sản phẩm</td>
   </tr>
   <tr>    
      <td>2</td>
      <th>Tra cứu sản phẩm</th>
     <td>Cung cấp thông tin về danh sách sản phẩm</td>
     <td>Kiểm tra quy định và ghi nhận</td>
     <td></td
   </tr>
   <tr>    
      <td>3</td>
      <th>Tạo đơn hàng</th>
     <td>Cung cấp thông tin về đơn hàng </td>
     <td>Kiểm qua quy định và ghi nhận</td>
     <td>Cho phép hủy, cập nhật đơn hàng đã đặt</td
   </tr>
   <tr>    
      <td>4</td>
      <th>Cập nhật trạng thái đơn hàng</th>
     <td>Cung cấp thông tin về hóa đơn thanh toán</td>
     <td>Tìm xuất thông tin liên quan</td>
     <td></td
   </tr>
   <tr>    
      <td>5</td>
      <th>Lập báo cáo tháng</th>
     <td>Cung cấp thông tin về đơn hàng đã tạo</td>
     <td>Tính toán và ghi nhận</td>
     <td></td
   </tr>
   <tr>    
      <td>6</td>
      <th>Thay đổi quy định</th>
     <td>Cung cấp thông tin quy định thay đổi</td>
     <td>Thay đổi quy định và ghi nhận</td>
     <td>Cho phép thêm, bớt hay thay đổi các quy định</td
   </tr>
</table>
