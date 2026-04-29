1. Phân tích I/O (Input/Output)
   Input (Query Parameters từ URL):

userId: Định danh người dùng (thường lấy từ Session/Security).

status: Trạng thái đơn hàng (String - ví dụ: "PENDING", "DELIVERED"). Nếu không chọn, mặc định lấy tất cả.

page: Số trang người dùng muốn xem (Integer).

size: Số lượng bản ghi trên 1 trang (mặc định là 10).

sortBy: Tên thuộc tính dùng để sắp xếp (ví dụ: createdAt, totalAmount).

direction: Hướng sắp xếp (asc hoặc desc).

Output (Đóng gói vào Model):

orderPage: Đối tượng Page<Order> chứa danh sách 10 đơn hàng của trang hiện tại.

totalPages: Tổng số trang (để hiển thị nút chuyển trang).

currentPage: Trang hiện tại (để highlight trên giao diện).

statusFilter: Trạng thái đang lọc (để giữ giá trị trong thẻ <select>).

2. Đề xuất giải pháp
   Sử dụng các thành phần cốt lõi của Spring Data JPA:

Pageable: Interface để truyền thông tin phân trang và sắp xếp vào Repository.

PageRequest: Implementation của Pageable để khởi tạo yêu cầu phân trang.

Page<T>: Đối tượng trả về chứa dữ liệu, tổng số trang, tổng số phần tử.

Sort: Đối tượng xử lý logic sắp xếp.

3. Thiết kế luồng xử lý
   Trình duyệt: Gửi request kèm các tham số (ví dụ: ?page=-5&sortBy=abc).

Controller: Tiếp nhận các tham số dưới dạng @RequestParam.

Service: * Kiểm tra page: Nếu < 0 gán về 0. Nếu > totalPages gán về trang cuối.

Kiểm tra sortBy: Kiểm tra xem thuộc tính có tồn tại trong Entity không, nếu không thì dùng mặc định là createdAt.

Repository: Thực thi findAllByUserIdAndStatus(userId, status, pageable).

Controller: Nhận kết quả từ Service, đẩy vào Model.

View: Render danh sách và các nút phân trang.