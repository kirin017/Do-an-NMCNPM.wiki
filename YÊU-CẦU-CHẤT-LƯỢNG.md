# Yêu cầu tiến hóa

## Danh sách các yêu cầu

<table>
<tr>
    <th>Ngiệp vụ</th>
    <th>Tham số cần thay đổi</th>
    <th>Miền giá trị cần thay đổi</th>
</tr>
<tr>
 <td>Thay đổi qui định về cập nhật danh sách sản phẩm</td>
 <td></td>
 <td>Loại sản phẩm</td>
</tr>
<tr>
 <td>Thay đổi qui định tạo đơn hàng</td>
 <td>Giá trị khuyến mãi tối đa và tối thiểu

Bán kính giao hàng tối đa
</td>
 <td></td>
</tr>

</table>

## Bảng trách nhiệm

<table>
<tr>
 <th>Nghiệp vụ</th>
 <th>Người dùng</th>
 <th>Phần mềm</th>
 <th>Ghi chú</th>
</tr>
<tr>
 <td>Cập nhật danh sách sản phẩm</td>
 <td>Cho biết giá trị mới của các loại sản phẩm</td>
 <td>Ghi nhận giá trị mới và thay đổi cách thức kiểm tra</td>
 <td></td>
</tr>
<tr>
 <td>Thay đổi qui định tạo đơn hàng</td>
 <td>Cho biết giá trị mới của giá trị khuyến mãi tối đa tối thiểu và bán kính giao hàng tối đa.</td>
 <td>Ghi nhận giá trị mới và thay đổi cách thức kiểm tra</td>
 <td></td>
</tr>
</table>

# Yêu cầu hiệu quả

## Danh sách các yêu cầu

<table>
  <tr>
    <th>Ngiệp vụ</th>
    <th>Tốc độ xử lý</th>
    <th>Dung lượng lưu trữ</th>
    <th>Ghi chú</th>
  </tr>
  <tr>
    <td>Cập nhật danh sách sản phẩm</td>
    <td>50 danh sách/h</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Tra cứu sản phẩm</td>
    <td>Ngay tức thì/h</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Tạo đơn hàng</td>
    <td>50 đơn/h</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Cập nhật trạng thái đơn hàng</td>
    <td>Ngay tức thì</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Lập báo cáo tháng</td>
    <td>30 báo cáo/h</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Thay đổi qui định</td>
    <td>Ngay tức thì</td>
    <td></td>
    <td></td>
  </tr>
</table>

##  Bảng trách nhiệm

<table>
<tr>
 <th>Nghiệp vụ</th>
 <th>Người dùng</th>
 <th>Phần mềm</th>
 <th>Ghi chú</th>
</tr>
<tr>
 <td>Cập nhật danh sách đơn hàng</td>
 <td>Thông tin đơn hàng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Tra cứu sản phẩm</td>
 <td></td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Tạo đơn hàng</td>
 <td>Thông tin đơn hàng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Cập nhật trạng thái đơn hàng</td>
 <td>Nhận danh sách đơn hàng cần cập nhật</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Lập báo cáo tháng</td>
 <td>Danh sách các đơn đặt hàng thành công</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Thay đổi qui định</td>
 <td></td>
 <td>Thực hiện đúng theo yêu cầu</td> 
 <td></td>
</tr>
</table>

# Yêu cầu tiện dụng

## Danh sách các yêu cầu

<table>
<tr>
 <th>Nghiệp vụ</th>
 <th>Mức độ dễ học</th>
 <th>Mức độ dễ sử dụng</th>
 <th>Ghi chú</th>
</tr>
<tr>
 <td>Cập nhật danh sách đơn hàng</td>
 <td>Không cần hướng dẫn</td>
 <td>Tỷ lệ phạm lỗi trung bình là 1%</td>
 <td></td>
</tr>
<tr>
 <td>Tra cứu sản phẩm</td>
 <td>Không cần hướng dẫn</td>
 <td>Không biết thông tin về sản phẩm muốn tìm</td>
 <td>Có đầy đủ thông tin sản phẩm</td>
</tr>
<tr>
 <td>Tạo đơn hàng</td>
 <td>5 phút hướng dẫn</td>
 <td>Tỷ lệ phạm lỗi trung bình là 1%</td>
 <td></td>
</tr>
<tr>
 <td>Cập nhật trạng thái đơn hàng</td>
 <td>5 phút hướng dẫn</td>
 <td>Tỷ lệ phạm lỗi trung bình là 1%</td>
 <td></td>
</tr>
<tr>
 <td>Lập báo cáo tháng</td>
 <td>5 phút hướng dẫn</td>
 <td>Tỷ lệ phạm lỗi trung bình là 1%</td>
 <td></td>
</tr>
<tr>
 <td>Thay đổi qui định</td>
 <td>5 phút hướng dẫn</td>
 <td>Tỷ lệ phạm lỗi trung bình là 1%</td> 
 <td></td>
</tr>
</table>

## Bảng trách nhiệm

<table>
<tr>
 <th>Nghiệp vụ</th>
 <th>Người dùng</th>
 <th>Phần mềm</th>
 <th>Ghi chú</th>
</tr>
<tr>
 <td>Cập nhật danh sách đơn hàng</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Tra cứu sản phẩm</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Tạo đơn hàng</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Cập nhật trạng thái đơn hàng</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Lập báo cáo tháng</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td>
 <td></td>
</tr>
<tr>
 <td>Thay đổi qui định</td>
 <td>Đọc tài liệu hướng dẫn sử dụng</td>
 <td>Thực hiện đúng theo yêu cầu</td> 
 <td></td>
</tr>
</table>