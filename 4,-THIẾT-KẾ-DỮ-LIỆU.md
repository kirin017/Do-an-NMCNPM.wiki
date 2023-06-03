## Sơ đồ cơ sở dữ liệu
<img width="1000" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/fd715354-3531-4ec4-83f7-5df7274deab0">

## Danh Sách các bảng dữ liệu có trong sơ đồ:
|STT|Tên bảng dữ liệu|Diễn giải|
|---|---|---|
|1|SanPham|Chứa thông tin các sản phẩm trong kho|
|2|LoaiSanPham|Chứa thông tin các loại sản phẩm|
|3|DonHang|Chứa thông tin đơn hàng của khách hàng |
|4|ChiTietDonHang|Chứa danh sách các sản phẩm trong đơn hàng|
|5|TrangThaiDonHang|Chứa danh sách các trạng thái đơn hàng|
|6|NguoiDung|Chứa thông tin cá nhân của người dùng|
|7|KhuyenMai|Chứa thông tin các mã khuyến mãi|
|8|BaoCaoThang|Thống kê doanh thu nhà hàng theo tháng|
|9|ChiTietBaoCao|Thống kê doanh thu theo từng ngày trong tháng|

## Mô tả từng bảng dữ liệu
### Bảng SanPham
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaSanPham|int|Khóa chính||
|2|MaLoaiSanPham|int|Khóa ngoại|Tham chiếu tới bảng LoaiSanPham (MaLoaiSanPham)|
|3|TenSanPham|varchar(100)|||
|4|HinhAnh|varchar(255)|||
|5|GiaTien|float|||
|6|SoLuong|int||Số lượng sản phẩm còn lại trong kho|

### Bảng LoaiSanPham
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaLoaiSanPham|int|Khóa chính||
|2|TenLoaiSanPham|varchar(100)|||

### Bảng DonHang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaDonHang|int|Khóa chính||
|2|MaNguoiDung|int|Khóa ngoại|Tham chiếu tới bảng NguoiDung (MaNguoiDung)|
|3|TenNguoiNhan|varchar(30)|||
|4|Sdt|varchar(10)|||
|5|DiaChi|varchar(100)|||
|6|NgayDatDon|datetime|||
|7|PhuongThucThanhToan|int||(0: tiền mặt, 1: thẻ)|
|8|PhiGiaoHang|float|||
|9|MaKhuyenMai|int|Khóa ngoại|Tham chiếu tới bảng KhuyenMai (MaKhuyenMai)|
|10|TongTien|float|||
|11|GhiChu|varchar(255)|||
|12|MaTrangThai|int|Khóa Ngoại|Tham chiếu tới bảng TrangThaiDonHang (MaTrangThai)|

### Bảng ChiTietDonHang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaDonHang|int|Khóa chính 1|Khóa ngoại tham chiếu tới bảng DonHang (MaDonHang)|
|2|MaSanPham|int|Khóa chính 2|Khóa ngoại tham chiếu tới bảng SanPham (MaSanPham)|
|3|SoLuong|int|||
|4|TongGia|float|||

### Bảng TrangThaiDonHang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaTrangThai|int|Khóa chính||
|2|TenTrangThai|varchar(20)|||

### Bảng NguoiDung
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaNguoiDung|int|Khóa chính||
|2|TenNguoiDung|varchar(100)|||
|3|TenDangNhap|varchar(100)|||
|4|MatKhau|varchar(100)|||
|5|Email|varchar(100)|||
|6|Sdt|varchar(10)|||
|7|GioiTinh|int||(0: Nam, 1: Nữ)|
|8|LoaiNguoiDung|int||(0: Quản lý, 1: Nhân viên, 2: Khách hàng)|

### Bảng KhuyenMai
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaKhuyenMai|int|Khóa chính||
|2|NgayBatDau|datetime|||
|3|NgayKetThuc|datetime|||
|4|GiaTri|float|||

### Bảng BaoCaoThang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaBaoCao|int|Khóa chính||
|2|Thang|int|||
|3|Nam|int|||
|4|TongDoanhThu|float|||
|5|TongSoDon|int|||

### Bảng ChiTietBaoCao
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaBaoCao|int|Khóa chính 1|Khóa ngoại tham chiếu tới bảng BaoCaoThang (MaBaoCao)|
|2|NgayDatDon|datetime|Khóa chính 2|Khóa ngoại tham chiếu tới bảng DonHang (NgayDatDon)|
|3|TongDoanhThu|float|||
|4|TongSoDon|int|||