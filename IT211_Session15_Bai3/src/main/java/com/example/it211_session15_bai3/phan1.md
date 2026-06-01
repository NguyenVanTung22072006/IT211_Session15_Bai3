# Phần 1 - Phân tích logic

Khi truy cập `/products` vẫn xem được danh sách sản phẩm mà không cần đăng nhập vì ứng dụng chưa tích hợp **Spring Security** (`spring-boot-starter-security`).

Do không có cơ chế xác thực nào được cấu hình, mọi request sẽ được chuyển thẳng đến `ProductController` và xử lý bình thường.

**Nguyên nhân gốc rễ:** Ứng dụng chưa có lớp bảo mật (Authentication/Authorization), nên tất cả endpoint đều đang ở trạng thái công khai và có thể được truy cập bởi bất kỳ ai có URL.
