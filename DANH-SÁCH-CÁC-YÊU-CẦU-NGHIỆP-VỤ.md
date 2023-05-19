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
## Yêu cầu tra cứu sản phẩm
- Biểu mẫu 2 : (như trên)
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
   - QĐ5 : Mỗi nhân viên phải thực hiện báo cáo doanh số từng tháng, báo cáo trực tiếp lên cho admin - Người quản lý chính của trang web bán hàng thể thao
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
