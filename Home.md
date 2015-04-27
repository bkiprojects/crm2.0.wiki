## Basic convention
Một số quy tắc code cơ bản:
- Mỗi chức năng mà liên quan tới 1 bảng thì để riêng vào 1 `Controller`. VD: bảng `Contact` thì vào `ContactController`.
- Trong mỗi `Controller` có 5 thao tác chính tương ứng với 5 cái tên hàm Action:
 + `Index`: trang đập vào mắt người dùng khi click chọn chức năng.
 + `Select`: chức năng lấy dữ liệu từ CSDL.
 + `Update`: chức năng thay đổi dữ liệu trên CSDL.
 + `Insert`: thêm thông tin vào CSDL.
 + `Delete`: xóa thông tin khỏi CSDL.
- Những chức năng chỉ cần 1 dòng lệnh hay 1 cấu truy vấn thì có thể làm trực tiếp trên `Controller`.
- Chức năng phức tạp đòi hỏi nhiều dòng lệnh hay truy vấn như `Delete` để đảm bảo ràng buộc dữ liệu thì viết Procedure cho nó trên CSDL.