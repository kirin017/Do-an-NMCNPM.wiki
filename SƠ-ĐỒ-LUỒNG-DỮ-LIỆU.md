# Sơ đồ luồng cho yêu cầu nhập danh sách sản phẩm
<img width="396" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/be28506e-7a87-4519-926d-29682e4d303b">

* Mô tả các luồng dữ liệu:
   * D1: Thông tin về Danh sách các món ăn (Tên món ăn, Loại món ăn, Đơn giá món, Calo, Đề xuất, Tình trạng, Hình ảnh)
   * D2: Không có
   * D3: Danh sách các Loại món ăn, Đề xuất và Tình trạng tương ứng
   * D4: D1
   * D5: D4
   * D6: Không có
* Thuật toán:
   * B1: Nhận D1 từ người dùng
   * B2: Kết nối cơ sở dữ liệu
   * B3: Đọc D3 từ bộ nhớ phụ
   * B4: Kiểm tra Loại món ăn (D1) có thuộc danh sách Loại món ăn (D3) hay không?
   * B5: Kiểm tra dạng Đề xuất (D1) có thuộc danh sách Đề xuất (D3) hay không?
   * B6: Kiểm tra Tình trạng (D1) có thuộc danh sách loại Tình trạng (D3) hay không?
   * B7: Nếu không thỏa điều kiện trên thì nhảy sang B10
   * B8: Lưu D4 xuống bộ nhớ
   * B9: Xuất D5 ra màn hình 
   * B10: Đóng kết nối cơ sở dữ liệu
   * B11: Kết thúc

# Sơ đồ luồng cho yêu cầu tra cứu sản phẩm
<img width="404" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/aaa4800c-4e47-4166-bcbb-b4553ec7b01d">

* Mô tả các luồng dữ liệu:
   * D1: Tiêu chuẩn tra cứu (Tên sản phẩm,..)
   * D2: Không có
   * D3: Danh sách Sản phẩm và các thuộc tính liên quan
   * D4: Không có
   * D5: Danh sách các Sản phẩm thỏa yêu cầu D1
   * D6: D5
* Thuật toán:
   * B1: Nhận D1 từ người dùng
   * B2: Kết nối cơ sở dữ liệu
   * B3: Đọc D3 từ bộ nhớ phụ
   * B4: Xuất D5 ra màn hình
   * B5: Trả D6 cho người dùng
   * B6: Đóng kết nối cơ sở dữ liệu
   * B7: Kết thúc
# Sơ đồ luồng cho yêu cầu tạo đơn hàng
<img width="396" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/36f33274-5e57-4237-8b1f-8f55808984fb">

* Mô tả các luồng dữ liệu:
   * D1: Thông tin đơn hàng (Tên người nhận, Số điện thoại, Địa chỉ, Tỉnh Huyện, Xã, Phương thức thanh toán, Ghi chú, Danh sách sản phẩm)
   * D2: Không có
   * D3: Danh sách nhà hàng, khuyến mãi, phí giao hàng, ngày đặt đơn
   * D4: D1
   * D5: D4
   * D6: D5
* Thuật toán:
   * B1: Nhận D1 từ người dùng
   * B2: Kết nối cơ sở dữ liệu
   * B3: Đọc D3 từ bộ nhớ phụ
   * B4: Kiểm tra xem có nhà hàng còn mở cửa trong vòng bán kính 5km hay không
   * B5: Nếu không thõa điều kiện chuyển xuống B15
   * B6: Kiểm tra xem phương thức thanh toán có nằm trong 2 phương thức (tiền mặt, thẻ) hay không?
   * B7: Nếu không thõa điều kiện chuyển xuống B15
   * B8: Kiểm tra có khuyến mãi ở thời điểm hiện tại hay không 
   * B9: Nếu không thì giá trị khuyến mãi tại thời điểm đặt là 0
   * B10: Tính tổng giá từng món (Tổng giá = (Số lượng * đơn giá món) * (1 - giá trị khuyến mãi tại thời điểm đặt))
   * B11: Tính tổng giá trị đơn hàng (Tổng cộng = Tổng giá + Phí giao hàng)
   * B12: Lưu D4 xuống bộ nhớ
   * B13: Xuất D5 ra màn hình
   * B14: Trả D6 cho người dùng
   * B15: Đóng kết nối cơ sở dữ liệu
   * B16: Kết thúc

# Sơ đồ luồng cho yêu cầu cập nhật trạng thái đơn hàng
<img width="399" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/f640612b-d25a-4969-a92f-c891e8bb49e6">

* Mô tả các luồng dữ liệu:
   * D1: Đơn hàng cần cập nhật trạng thái
   * D2: Không có
   * D3: Trạng thái đơn hàng
   * D4: D1
   * D5: D6
   * D6: D5
* Thuật toán:
   * B1: Nhận D1 từ người dùng
   * B2: Kết nối cơ sở dữ liệu
   * B3: Đọc D3 từ bộ nhớ phụ
   * B4: Kiểm tra xem người dùng có phải nhân viên của nhà hàng nhận hay không?
   * B5: Nếu không thỏa điều kiện nhảy xuống B12
   * B6: Kiểm tra xem đơn hàng có trong 5 trạng thái (nháp, đã đặt, đã xác nhận, đã giao, đã hủy) hay không?
   * B7: Nếu không thỏa điều kiện nhảy xuống B12
   * B8: Cập nhật trạng thái đơn hàng
   * B9: Lưu D4 xuống bộ nhớ
   * B10: Xuất D5 ra màn hình
   * B11: Trả D6 cho người dùng
   * B12: Đóng kết nối cơ sở dữ liệu
   * B13: Kết thúc

# Sơ đồ luồng cho yêu cầu lập báo cáo tháng
<img width="398" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/c16cec87-0dad-434e-b5b3-9b2840837bbe">

* Mô tả các luồng dữ liệu:
   * D1: Tháng, năm
   * D2: Không có
   * D3: Danh sách các hóa đơn thanh toán trong Tháng (D1)
   * D4: D1 + Tổng doanh thu trong Tháng + Tổng số đơn hàng thành công trong tháng
   * D5: D4
   * D6: D5
* Thuật toán:
   * B1: Nhận D1 từ người dùng
   * B2: Kết nối cơ sở dữ liệu
   * B3: Đọc D3 từ bộ nhớ phụ
   * B4: Tính Doanh Thu (Ngày) = tổng thành tiền trong các đơn hàng thành công cho từng đơn trong ngày
   * B5: Tính Tổng Doanh Thu = tổng các Doanh Thu của các ngày trong tháng
   * B6: Lưu D4 xuống bộ nhớ
   * B7: Xuất D5 ra màn hình
   * B8: Trả D6 cho người dùng
   * B9: Đóng kết nối cơ sở dữ liệu
   * B10: Kết thúc