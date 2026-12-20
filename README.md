# Coffee Study Trà Vinh

Website hỗ trợ sinh viên tìm kiếm, lọc đa tiêu chí, xem chi tiết và lưu danh sách quán cà phê học tập tại khu vực Trà Vinh, kèm phân hệ quản trị CRUD và đồng bộ ảnh minh họa[cite: 1, 2, 12].

- **Sinh viên thực hiện:** Nguyễn Thị Tuyết Minh — MSSV: `110124118` — Lớp: `DA24TTC`[cite: 1, 2]
- **Giảng viên hướng dẫn:** ThS. Võ Thành C[cite: 1, 2]
- **Đơn vị:** Khoa Công nghệ Thông tin — Trường Kỹ thuật và Công nghệ, Trường Đại học Trà Vinh[cite: 2]
- **Repository:** `csn-da24ttc-nguyenthituyetminh-coffeestudy`[cite: 5]

## Tính năng chính
- **Trang chủ (`index.php`):** Hiển thị danh sách quán học tập, tìm kiếm theo từ khóa (tên quán, khu vực, địa chỉ) và lọc theo tiêu chí học tập/mức giá[cite: 2, 12].
- **Trang chi tiết (`detail.php`):** Xem đầy đủ địa chỉ, giờ mở cửa, khoảng giá, mô tả, tiện ích và trạng thái lưu yêu thích[cite: 2, 12].
- **Danh sách yêu thích:** Lưu và đồng bộ số lượng quán qua `localStorage` kèm huy hiệu đếm giữa các trang[cite: 1, 2].
- **Phân hệ quản trị (`admin/`):** Thao tác CRUD (thêm, xem, sửa, xóa), kiểm định ảnh tải lên và đồng bộ tổng số lượng quán[cite: 1, 2, 12].

## Công nghệ sử dụng
- **Backend:** PHP 8, PDO (Prepared Statements, `utf8mb4`)[cite: 1, 2]
- **Cơ sở dữ liệu:** MySQL (`cafe_travinh` — `cafes`, `amenities`, `cafe_amenities`)[cite: 1, 2]
- **Frontend:** HTML5, CSS3, JavaScript (`localStorage`), Bootstrap 5[cite: 1, 2]
- **Môi trường phát triển:** XAMPP (Apache, MariaDB/MySQL), VS Code, Git/GitHub[cite: 2, 12]

## Cấu trúc thư mục & tài liệu nộp
- `admin/`: `index.php`, `create.php`, `edit.php`, `delete.php`, `upload_helper.php`[cite: 12]
- `assets/`: `css/`, `js/`, `images/`[cite: 12]
- `config/`: `db.php` (kết nối PDO)[cite: 12]
- `database/`: `cafe_travinh.sql` (lược đồ bảng, khóa ngoại và dữ liệu mẫu)[cite: 2, 12]
- `index.php`, `detail.php`: Giao diện phía người dùng[cite: 2, 12]
- Tài liệu đồ án: Đề cương chi tiết, báo cáo tiến độ, báo cáo đồ án (`.docx` / `.pdf`) và slide thuyết trình (`Slide báo cáo đồ án.pptx`)[cite: 1, 2, 13]

## Hướng dẫn chạy cục bộ (XAMPP)
1. Đặt thư mục dự án tại `D:\xampp\htdocs\Coffee-Study`[cite: 13].
2. Khởi động **Apache** và **MySQL** trong XAMPP Control Panel[cite: 2].
3. Mở **phpMyAdmin**, tạo CSDL `cafe_travinh` và import tệp `database/cafe_travinh.sql`[cite: 2, 12].
4. Kiểm tra cấu hình kết nối trong `config/db.php`[cite: 12].
5. Truy cập `http://localhost/Coffee-Study/index.php` (trang quản trị tại `http://localhost/Coffee-Study/admin/index.php`)[cite: 2, 12].