# 4.1. Lập sơ đồ logic
## 4.1.1. Xét yêu cầu nghiệp vụ lập danh sách sản phẩm
### 4.1.1.1. Thiết kế dữ liệu với tính đúng đắn:
- Biểu mẫu liên quan: BM1
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : TenSanPham, HinhAnh, GiaTien, SoLuong
- Thiết kế dữ liệu

<img width="322" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/9bf834cf-822a-4847-bb7d-155f78b69830">

- Các thuộc tính trừu tượng : MaSanPham
### 4.1.1.2. Thiết kế dữ liệu với tính tiến hóa
- Quy định liên quan : QĐ1
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : TenLoaiSanPham
- Các tham số mới : Không có
- Thiết kế dữ liệu : 

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/e66bf617-bac5-49bf-9bfa-04c320068c9b)

- Các thuộc tính trừu tượng : MaLoaiSanPham
- Sơ đồ logic :

<img width="503" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/027694ef-f283-4db4-bd0d-564ba7eeb250">

## 4.1.2. Xét yêu cầu nghiệp vụ tra cứu sản phẩm
### Thiết kế dữ liệu với tính đúng đắn:
- Biểu mẫu liên quan: BM1
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : Không có
- Thiết kế dữ liệu: Như trên
- Các thuộc tính trừu tượng : Như trên
- Sơ đồ logic : Như trên
## 4.1.3. Xét yêu cầu nghiệp vụ tạo đơn hàng
### 4.1.3.1. Thiết kế dữ liệu với tính đúng đắn:
- Biểu mẫu liên quan: BM3
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : TenNguoiNhan, Sdt, DiaChi, NgayDatDon, PhuongThucThanhToan, PhiGiaoHang, TongTien, GhiChu, SoLuong, TongGia, TenNguoiDung, TenDangNhap, MatKhau, Email, Sdt, GioiTinh, LoaiNguoiDung
- Thiết kế dữ liệu

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/8970f048-32f0-41a2-9afc-532dae579d46)

- Các thuộc tính trừu tượng : MaNguoiDung, MaDonHang
- Sơ đồ logic :

<img width="559" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/2b3c6679-f792-4852-944f-df5b7ef88c65">

### 4.1.3.2. Thiết kế dữ liệu với tính tiến hóa
- Quy định liên quan : QĐ3
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : NgayBatDau, NgayKetThuc, GiaTri
- Các tham số mới : Không có
- Thiết kế dữ liệu : 

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/f22d5def-94a4-454d-a2ae-c1ae090d363c)

- Các thuộc tính trừu tượng : MaKhuyenMai
- Sơ đồ logic :

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/51378982-f20b-40bc-bff0-11da399e0327)

## 4.1.4. Xét yêu cầu nghiệp vụ cập nhật trạng thái đơn hàng
### 4.1.4.1. Thiết kế dữ liệu với tính đúng đắn:
- Biểu mẫu liên quan: BM4
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : TenTrangThai
- Thiết kế dữ liệu

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/6e5a3ec6-6afc-45f5-a15d-7f468ff3482f)

- Các thuộc tính trừu tượng : MaTrangThai
- Sơ đồ logic :

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/7ce6f58b-c2fd-41d7-84d0-b73ee5e81ead)

## 4.1.5. Xét yêu cầu nghiệp vụ lập báo cáo tháng
### 4.1.5.1. Thiết kế dữ liệu với tính đúng đắn:
- Biểu mẫu liên quan: BM5
- [Sơ đồ luồng dữ liệu](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1)
- Các thuộc tính mới : TongDoanhThu, TongSoDon, Thang, Nam, DoanhThu, SoDon
- Thiết kế dữ liệu

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/6f7381a0-32bf-40bc-99ac-cc175c344e3f)

- Các thuộc tính trừu tượng : MaBaoCao
- Sơ đồ logic :

![image](https://github.com/kirin017/Do-an-NMCNPM/assets/113035712/6d3be546-a717-422e-b8dd-d03ba81a04cc)



# 4.2 Sơ đồ logic hoàn chỉnh
<img width="560" alt="image" src="https://github.com/kirin017/Do-an-NMCNPM/assets/131854924/fb9b7e20-cfd5-4ccd-8e07-3b76bc37285d">

# 4.3 Danh Sách các bảng dữ liệu có trong sơ đồ:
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

# 4.4 Mô tả từng bảng dữ liệu
## 4.4.1 Bảng SanPham
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaSanPham|int|Khóa chính||
|2|MaLoaiSanPham|int|Khóa ngoại|Tham chiếu tới bảng LoaiSanPham (MaLoaiSanPham)|
|3|TenSanPham|varchar(100)|||
|4|HinhAnh|varchar(255)|||
|5|GiaTien|float|||
|6|SoLuong|int||Số lượng sản phẩm còn lại trong kho|

## 4.4.2 Bảng LoaiSanPham
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaLoaiSanPham|int|Khóa chính|(1: Phụ kiện thể thao, 2:áo ,3: giày,4:quần |
|2|TenLoaiSanPham|varchar(100)|||

## 4.4.3 Bảng DonHang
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

## 4.4.4 Bảng ChiTietDonHang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaDonHang|int|Khóa chính 1|Khóa ngoại tham chiếu tới bảng DonHang (MaDonHang)|
|2|MaSanPham|int|Khóa chính 2|Khóa ngoại tham chiếu tới bảng SanPham (MaSanPham)|
|3|SoLuong|int|||
|4|TongGia|float|||

## 4.4.5 Bảng TrangThaiDonHang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaTrangThai|int|Khóa chính||
|2|TenTrangThai|varchar(20)|||

## 4.4.6 Bảng NguoiDung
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

## 4.4.7 Bảng KhuyenMai
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaKhuyenMai|int|Khóa chính||
|2|NgayBatDau|datetime|||
|3|NgayKetThuc|datetime|||
|4|GiaTri|float|||

## 4.4.8 Bảng BaoCaoThang
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaBaoCao|int|Khóa chính||
|2|Thang|int|||
|3|Nam|int|||
|4|TongDoanhThu|float|||
|5|TongSoDon|int|||

## 4.4.9 Bảng ChiTietBaoCao
|STT|Thuộc tính|Kiểu dữ liệu|Ràng buộc|Diễn giải|
|---|---|---|---|---|
|1|MaBaoCao|int|Khóa chính 1|Khóa ngoại tham chiếu tới bảng BaoCaoThang (MaBaoCao)|
|2|NgayDatDon|datetime|Khóa chính 2|Khóa ngoại tham chiếu tới bảng DonHang (NgayDatDon)|
|3|TongDoanhThu|float|||
|4|TongSoDon|int|||