# Yêu cầu chức năng
### User ([Requirements](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1))
1. Chức năng tìm kiếm:
- Người dùng truy cập trang web bán hàng và thấy một bộ lọc sản phẩm ở thanh trang chủ
*	Người dùng thực hiện chọn loại sản phẩm mong muốn
*	Hệ thống xử lý yêu cầu tìm kiếm và hiển thị kết quả tìm kiếm dựa trên lựa chọn của người dùng
*	Trang web hiển thị một danh sách các sản phẩm liên quan đến loại sản phẩm được chọn
*	Danh sách sản phẩm được hiển thị với thông tin cơ bản như hình ảnh, tên sản phẩm và giá.
*	Người dùng có thể cuộn xuống để xem thêm sản phẩm 
*	Người dùng có thể nhấp vào một sản phẩm trong danh sách để xem thông tin chi tiết về sản phẩm đó trên trang chi tiết sản phẩm.

2. Trang chi tiết sản phẩm:
*	Người dùng thấy một danh sách các sản phẩm được hiển thị trên trang web bán hàng.
*	Người dùng quan tâm đến một sản phẩm cụ thể trong danh sách và nhấp vào hình ảnh hoặc tên sản phẩm của nó.
*	Hệ thống chuyển hướng người dùng đến trang chi tiết sản phẩm tương ứng với sản phẩm mà họ đã chọn.
*	Trang chi tiết sản phẩm hiển thị thông tin chi tiết và các thành phần quan trọng như mô tả, giá, hình ảnh
*	Mô tả: Trang hiển thị một mô tả chi tiết về sản phẩm, bao gồm thông tin về chất liệu, kích thước, màu sắc, các tính năng đặc biệt và các thông tin liên quan khác.
*	Giá: Trang hiển thị giá của sản phẩm đó, có thể bao gồm các thông tin về giá gốc, giá khuyến mãi (nếu có) 
*	Hình ảnh: Trang hiển thị hình ảnh chất lượng cao của sản phẩm, giúp người dùng có cái nhìn toàn diện về sản phẩm.
*	Các nút hành động: Trang cung cấp các nút hành động như “Thêm vào giỏ hàng” để người dùng thực hiện hành động mong muốn liên quan đến sản phẩm.

3. Lựa chọn số lượng sản phẩm:
*	Người dùng đang xem trang chi tiết sản phẩm và quyết định mua sản phẩm đó.
*	Người dùng thấy các tùy chọn để lựa chọn  số lượng sản phẩm trước khi thêm vào giỏ hàng..
*	Người dùng chọn số lượng cho sản phẩm mà họ muốn mua.
*	Người dùng nhấp vào nút "Thêm vào giỏ hàng" để thêm sản phẩm vào giỏ hàng.
*	Hệ thống xác nhận lựa chọn của người dùng và thêm sản phẩm vào giỏ hàng với và số lượng tương ứng.
*	Người dùng có thể tiếp tục duyệt danh sách sản phẩm hoặc điều hướng đến trang giỏ hàng để kiểm tra và chỉnh sửa đơn hàng của mình.

4. Chức năng giỏ hàng:
*	Người dùng đã tìm thấy một chiếc áo thun mà họ muốn mua và nhấp vào nút "Thêm vào giỏ hàng" trên trang chi tiết sản phẩm.
*	Hệ thống xác nhận và thêm sản phẩm vào giỏ hàng của người dùng.
*	Trang web tự động chuyển hướng người dùng đến trang giỏ hàng khi người dùng nhấn vào nút giỏ hàng, nơi họ có thể xem toàn bộ danh sách các sản phẩm đã thêm.
*	Trên giao diện giỏ hàng, người dùng thấy danh sách các sản phẩm đã thêm vào giỏ hàng, bao gồm tên sản phẩm, giá, hình ảnh và số lượng.
*	Giao diện giỏ hàng cũng hiển thị tổng số lượng sản phẩm hiện có trong giỏ hàng.
*	Người dùng có thể xem thông tin chi tiết về từng sản phẩm, chỉnh sửa số lượng sản phẩm hoặc xóa sản phẩm khỏi giỏ hàng.
*	Nếu người dùng muốn tiếp tục mua sắm, họ có thể nhấp vào nút "Tiếp tục mua hàng" để quay lại trang sản phẩm hoặc tìm kiếm sản phẩm khác.
*	Người dùng cũng có thể nhấp vào nút "Tiến hành thanh toán" để tiếp tục quá trình thanh toán và hoàn tất mua hàng.

5. Thanh toán :
*	Người dùng đã thêm sản phẩm vào giỏ hàng và quyết định tiến hành thanh toán.
*	Trên trang giỏ hàng, người dùng nhấp vào nút "Tiến hành thanh toán" để bắt đầu quá trình thanh toán.
*	Hệ thống chuyển hướng người dùng đến trang thanh toán, nơi họ có thể xem lại đơn hàng và cung cấp thông tin thanh toán.
*	Người dùng chọn phương thức thanh toán (thanh toán khi nhận hàng).
*	Hệ thống kiểm tra thông tin thanh toán và tính toán tổng số tiền cần thanh toán, bao gồm cả phí vận chuyển hoặc các chi phí khác (nếu có).
*	Người dùng xác nhận thông tin thanh toán và nhấn nút "Hoàn tất thanh toán".
*	Sau khi giao dịch được xác nhận thành công, hệ thống hiển thị thông báo xác nhận thanh toán thành công cho người dùng.
*	Hệ thống cập nhật trạng thái đơn hàng của người dùng và gửi thông báo xác nhận đơn hàng, bao gồm các chi tiết như số đơn hàng, ngày giao dự kiến và hướng dẫn chi tiết về việc theo dõi đơn hàng.
*	Người dùng nhận được xác nhận đơn hàng và các thông tin liên quan qua email hoặc trên trang web.

6. Xác nhận đơn hàng:
*	Sau khi người dùng hoàn tất quá trình xác nhận thông tin và phương thức thanh toán , hệ thống tự động tạo một thông báo xác nhận đơn hàng.
*	Thông báo xác nhận đơn hàng được gửi đến địa chỉ email mà người dùng đã cung cấp trong quá trình thanh toán.
*	Thông báo xác nhận đơn hàng bao gồm các chi tiết sau:
* *	Số đơn hàng: Mã duy nhất đại diện cho đơn hàng của người dùng.
* *	Ngày đặt hàng: Ngày mà người dùng đã hoàn tất quá trình thanh toán.
* *	Chi tiết sản phẩm: Danh sách các sản phẩm đã mua, bao gồm tên sản phẩm, mô tả, giá cả, kích thước, màu sắc, số lượng và tổng cộng.
* *	Địa chỉ giao hàng: Địa chỉ mà người dùng đã cung cấp cho quá trình giao hàng.
* *	Phương thức thanh toán: Phương thức thanh toán mà người dùng đã chọn (ví dụ: thẻ tín dụng).
* *	Tổng tiền: Tổng số tiền đã thanh toán bao gồm cả phí vận chuyển (nếu có).
* *	Ngày giao dự kiến: Ngày dự kiến mà người dùng sẽ nhận được đơn hàng.
* *	Hướng dẫn theo dõi đơn hàng: Cung cấp thông tin và liên kết để người dùng có thể theo dõi trạng thái đơn hàng của mình (ví dụ: số điện thoại, trang web, mã theo dõi).
*	Người dùng nhận thông báo xác nhận đơn hàng qua email và có thể xem nó trong hộp thư đến của mình.
*	Người dùng kiểm tra thông tin chi tiết đơn hàng trong thông báo xác nhận để đảm bảo rằng mọi thông tin là chính xác và đáp ứng nhu cầu của họ.
*	Nếu có bất kỳ sự không phù hợp hoặc vấn đề nào, người dùng có thể liên hệ với dịch vụ khách hàng để được hỗ trợ và giải quyết.
*	Thông báo xác nhận đơn hàng là một bằng chứng cho việc người dùng đã hoàn tất quá trình mua hàng và sẽ được sử dụng để xác nhận và theo dõi đơn hàng trong quá trình vận chuyển và giao nhận.
*	Người dùng có thể lưu trữ thông báo xác nhận đơn hàng hoặc in nó ra như một hồ sơ cho mục đích tham khảo hoặc khi cần liên hệ với người bán hoặc dịch vụ khách hàng.

7. Theo dõi đơn hàng:
*	Người dùng nhận được mã đơn hàng trong thông báo xác nhận đơn hàng hoặc thông qua email xác nhận.
*	Thông tin xem trạng thái đơn hàng bao gồm:
* *	Đang xử lý: Đơn hàng đang được xử lý và chuẩn bị để được gửi đi.
* *	Đang giao hàng: Đơn hàng đang được vận chuyển đến địa chỉ giao hàng.
* *	Đã giao hàng: Đơn hàng đã được giao thành công cho người nhận.
* *	Đã hủy: Đơn hàng đã bị hủy và không còn trong quá trình vận chuyển.
*	Người dùng cũng có thể xem dự kiến thời gian nhận hàng với thông tin được cập nhật gửi về email, có thể được cung cấp theo ngày cụ thể hoặc phạm vi thời gian (ví dụ: từ 5-7 ngày làm việc).
*	Nếu có bất kỳ vấn đề hoặc thắc mắc nào liên quan đến đơn hàng, người dùng có thể liên hệ với dịch vụ khách hàng để được hỗ trợ và giải quyết.
*	Người dùng có thể tiếp tục theo dõi trạng thái đơn hàng bằng cách truy cập lại trang theo dõi đơn hàng 
*	Khi đơn hàng đã được giao thành công, người dùng nhận được thông báo hoặc email xác nhận về việc giao hàng thành công và có thể đánh giá hoặc nhận xét về trải nghiệm mua hàng nếu cần.

8. Liên hệ và hỗ trợ khách hàng:
*	Người dùng truy cập trang web của cửa hàng và tìm thấy mục Liên hệ trên trang chủ.
*	Người dùng nhấp vào  tùy chọn "Liên hệ " , hệ thống sẽ hiện ra các thông tin contact để người dùng có thể trao đổi thông qua contact đó
*       Người dùng thực hiện hỏi đáp yêu cầu về các vấn đề liên quan đến shop, đội ngũ admin sẽ trả lời trong vòng 1 ngày

9. Quản lý thông tin đơn hàng và lịch sử mua hàng:
*	Người dùng truy cập trang web của cửa hàng và đăng nhập vào tài khoản cá nhân của mình.
*	Sau khi đăng nhập thành công, người dùng được chuyển đến trang tài khoản cá nhân của mình.
*	Trên trang tài khoản cá nhân, người dùng có thể tìm thấy phần "Thông tin đơn hàng" hoặc "Lịch sử mua hàng".
*	Người dùng nhấp vào phần "Thông tin đơn hàng" hoặc "Lịch sử mua hàng" để xem chi tiết.
*	Một danh sách các đơn hàng trước đây được hiển thị, bao gồm thông tin như số đơn hàng, ngày đặt hàng, tình trạng đơn hàng và tổng số tiền đã thanh toán.
*	Người dùng có thể nhấp vào một đơn hàng cụ thể để xem thông tin chi tiết về đơn hàng đó.
*	Trên trang chi tiết đơn hàng, người dùng có thể xem thông tin như sản phẩm đã đặt, số lượng, giá, địa chỉ giao hàng, phương thức thanh toán và tình trạng giao hàng.
*	Người dùng cũng có thể in hoặc tải xuống phiếu đặt hàng hoặc hóa đơn thanh toán của đơn hàng đó.
*	Người dùng có thể lưu trữ và tra cứu lịch sử mua hàng của mình trên trang tài khoản cá nhân để dễ dàng theo dõi và tham khảo trong tương lai.

10. Đăng kí tài khoản:
*	Người dùng truy cập trang web của cửa hàng và tìm thấy liên kết "Đăng ký" hoặc "Tạo tài khoản" trên trang chủ hoặc trang đăng nhập.
*	Người dùng nhấp vào liên kết "Đăng ký" để tiếp tục quá trình tạo tài khoản.
*	Trang đăng ký tài khoản hiển thị với các trường thông tin yêu cầu để người dùng điền vào, bao gồm:
* *	Họ và tên: Người dùng nhập họ và tên đầy đủ của mình.
* *	Địa chỉ email: Người dùng cung cấp địa chỉ email hợp lệ.
* *	Mật khẩu: Người dùng tạo một mật khẩu an toàn và nhập lại mật khẩu để xác nhận.
* *	Điều khoản và điều kiện: Người dùng đồng ý với các điều khoản và điều kiện sử dụng dịch vụ của trang web.
*	Người dùng hoàn tất việc điền thông tin và nhấp vào nút "Đăng ký" hoặc "Tạo tài khoản" để tiếp tục.
*	Nếu thông tin được cung cấp hợp lệ và chưa được sử dụng bởi người dùng khác, tài khoản cá nhân mới sẽ được tạo thành công.
*	Trang web hiển thị thông báo thành công và gửi email xác nhận tài khoản đến địa chỉ email mà người dùng đã đăng ký.
*	Sau khi tài khoản được kích hoạt, người dùng quay trở lại trang web và sử dụng địa chỉ email và mật khẩu đã đăng ký để đăng nhập vào tài khoản cá nhân.
*	Trang web xác nhận thông tin đăng nhập và chuyển người dùng đến trang tài khoản cá nhân, nơi họ có thể quản lý thông tin cá nhân, xem lịch sử mua hàng, đổi mật khẩu và thực hiện các tác vụ khác liên quan đến tài khoản cá nhân của mình.

11.Chức năng đăng nhập tài khoản:
*	Người dùng truy cập trang web của cửa hàng và tìm thấy liên kết "Đăng nhập" trên trang chủ hoặc trang đăng ký.
*	Người dùng nhấp vào liên kết "Đăng nhập" để tiếp tục quá trình đăng nhập.
*	Trang đăng nhập hiển thị với các trường thông tin yêu cầu để người dùng nhập vào, bao gồm:
* *	Tên đăng nhập: Người dùng cung cấp tên đăng nhập đã được đăng ký.
* *	Mật khẩu: Người dùng nhập mật khẩu đã đăng ký để xác nhận danh tính.
*	Người dùng hoàn tất việc nhập thông tin và nhấp vào nút "Đăng nhập" để tiếp tục.
*	Trang web kiểm tra thông tin đăng nhập và xác thực tài khoản của người dùng.
*	Nếu thông tin đăng nhập chính xác, người dùng sẽ được đăng nhập vào tài khoản cá nhân của mình.
*	Trang web xác nhận thông tin đăng nhập và chuyển người dùng đến trang tài khoản cá nhân, nơi họ có thể quản lý thông tin cá nhân, xem lịch sử mua hàng, đổi mật khẩu và thực hiện các tác vụ khác liên quan đến tài khoản cá nhân của mình.
*	Nếu thông tin đăng nhập không chính xác, trang web hiển thị thông báo lỗi và yêu cầu người dùng nhập lại thông tin đăng nhập.
*       Nếu người dùng quên mật khẩu, bấm vào mục quên mật khẩu, hệ thống sẽ hiện ra thông tin contact tới các admin để hỗ trợ khách hàng lấy lại mật khẩu của mình

### Nhân viên bán hàng ([Requirements](https://github.com/kirin017/Do-an-NMCNPM/wiki/USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-1))

#### Đăng nhập vào hệ thống với tài khoản Staff được cấp bởi Admin, vào giao diện STAFF.

1. Chức năng quản lí sản phẩm 

Truy cập vào menu quản lí sản phẩm và nhấp vào các nút tương ứng để thêm, sửa các sản phẩm
* Cho phép thêm, xoá, sửa các sản phẩm
* * Mỗi lần chỉ được thêm một sản phẩm.
* * Thêm sản phẩm gồm: Thêm tên sản phẩm, hình ảnh minh họa sản phẩm, giá sản phẩm, số lượng tồn kho, thông tin.( Ấn xác nhận để thêm sau khi nhập xong thông tin)
* Cập nhật sản phẩm: Sau khi hiện ra danh sách sản phẩm chọn sản phẩm cần cập nhật sẽ chuyển hướng đến nơi chứa thông tin sản phẩm, chọn chỉnh sửa để cập nhật thông tin sản phẩm, ấn cập nhật sau khi chỉnh sửa.
2. Chức năng quản lí đơn hàng

Truy cập vào Quản lí đơn hàng trong thanh MENU để vào phần chức năng quản lí đơn hàng: nháy vào nút hiển thị danh sách đơn hàng để hiển thị đơn hàng 
* Cho phép xem thông tin danh sách các đơn hàng, chi tiết từng đơn hàng: ngày đặt, sản phẩm đặt, thông tin người đặt, hình thức thanh toán, trạng thái đơn hàng.
* Cho phép hủy đơn hàng khi được yêu cầu.( Chỉ những đơn hàng đang có trạng thái đang xử lí mới được phép hủy, vào đơn hàng cần hủy nháy nút hủy đơn hàng và xác nhận để hủy đơn hàng khi được khách yêu cầu)
3. Quản lí chương trình khuyến mãi /
Trong thanh MENU truy cập vào Quản lí chương trình khuyến mãi sẽ hiện ra danh sách các chương trình khuyến mãi hiện đang có.
* Chức năng thêm khuyến mãi khi ấn vào sẽ hiện ra form tạo chương trình khuyến mãi mới, thêm các thông tin cần thiết để thêm chương trình khuyến mãi.
- Có thể xóa mã khuyến mãi nếu cần
4. Chức năng quản lí đánh giá
* Nhận email về đánh giá và các phản hồi của khách hàng về sản phẩm, Nhân viên thực hiện phản hồi theo nhu cầu của khách hàng

### Admin [Requirements](https://github.com/kirin017/Do-an-NMCNPM/wiki/2.1-USER-STORIES-V%C3%80-REQUIREMENTS#user-stories-v%C3%A0-requirements-cho-admin-website)

#### Vào phần MENU ở trang chủ và truy cập vào mục Dành cho ADMIN để vào, đăng nhập với tài khoản mật khẩu được cấp để truy cập.
1. Chức năng quản lí nhân viên, khách hàng
* Vào phần chức năng quản lí nhân viên ở mục MENU sử dụng các nút tương ứng để thao tác
* Thêm, xóa, cập nhập thông tin của nhân viên.
* Thông tin nhân viên gồm: Họ tên, ngày sinh, giới tính, sđt, quê quán, giấy tờ tùy thân.
* Thông tin ca làm của nhân viên.
* Thông tin về lương của nhân viên
2. Chức năng quản lí danh mục sản phẩm
* Thêm, xóa, sửa cập nhật doanh mục sản phẩm: thêm doanh mục sản phẩm mới vào phần menu sản phẩm
3. Chức năng quản lí thông tin sản phẩm
* Cập nhật thông tin, giá cả, khuyến mãi, kho hàng của sản phẩm.
4. Quản lí giao diện website
* Cho phép sửa đổi giao diện website bán hàng: thay đổi vị trí, định dạng, màu sắc chung.
* Cập nhật giao diện thường xuyên
5. Quản lí thống kê và báo cáo sản phẩm
* Vẽ và tạo biểu đồ thống kê về số lượng sản phẩm bán được, doanh thu sản phẩm, số lượng truy cập website, của từng thời điểm.
* Biểu đồ và số liệu chi tiết và trực quan giúp dễ dàng theo dõi được quá trình mua và bán hàng.
6. Quản lí doanh thu
* Cập nhật doanh thu theo từng ngày, tuần, tháng, năm.
* Xem được doanh thu theo từng sản phẩm, ngành hàng.
7. Quản lí tài khoản người dùng
* Xem được số lượng tài khoản người dùng.
* Thống kê số tài khoản mới thoe từng thời điểm
* Cấp lại tài khoản, mật khẩu cho người dùng khi quên mật khẩu(bằng SĐT, email, giấy tờ tùy thân)
