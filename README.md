# Website-Restaurant-Reservation
Dự án này là một hệ thống web cho phép người dùng đặt bàn nhà hàng trực tuyến, giúp kết nối khách hàng với các nhà hàng thông qua việc tra cứu, đề xuất, và quản lý thông tin đặt chỗ. Website hỗ trợ đa vai trò: Khách hàng, Đối tác (nhà hàng), và Quản trị viên.

## 👨‍💻 Thành viên nhóm

| Họ tên               | MSSV         |
|----------------------|--------------|
| Lê Văn Anh           | 22DH114435   |
| Nguyễn Thị Thuỳ Dương| 22DH114488   |
| Lương Tiến Đạt       | 22DH114497   |
| Nguyễn Huỳnh Phú Quý | 22DH113081   |
| Lê Văn Thiện         | 22DH113465   |

## 🧩 Chức năng chính

### Với người dùng:
- Đăng ký, đăng nhập và quản lý tài khoản
- Đặt bàn tại nhà hàng
- Xem thông tin nhà hàng, menu, đánh giá
- Thêm vào danh mục yêu thích
- Quản lý lịch sử đặt bàn, đánh giá, và phản hồi

### Với đối tác (chủ nhà hàng):
- Đăng ký hợp tác
- Quản lý thông tin chi tiết nhà hàng, bài viết, combo món ăn
- Quản lý đơn đặt bàn (xác nhận, hủy, hoàn thành)
- Thống kê doanh thu, đánh giá và lượng đặt bàn

### Với admin:
- Phân quyền đối tác
- Quản lý người dùng và đối tác
- Phê duyệt và xác nhận đăng ký hợp tác
- Thống kê hệ thống và kiểm tra truy cập website

## 🗂️ Cấu trúc thư mục 
.
├── .vscode/                       # Cấu hình môi trường phát triển (VS Code)
│   └── settings.json
│
├── baimoi/                        # Thư mục gốc của project Maven
│   ├── .mvn/                      # Cấu hình Maven Wrapper
│   │   └── maven-wrapper.properties
│   │
│   ├── src/
│       ├── main/
│       │   ├── java/com/example/baimoi/
│       │   │   ├── controller/   # Chứa các REST API controller
│       │   │   ├── model/        # Chứa các lớp Entity hoặc DTO
│       │   │   ├── repository/   # Chứa interface kết nối database (JPA Repository)
│       │   │   ├── service/      # Chứa các lớp xử lý logic nghiệp vụ
│       │   │   └── BaimoiApplication.java  # File main chạy ứng dụng Spring Boot
│       │
│       └── resources/            # Chứa file cấu hình (application.properties), static resources
├── pom.xml                       # File cấu hình Maven (dependencies, plugins,...)
├── .gitignore                    # Các file/folder không cần đẩy lên Git
├── README.md                     # Tài liệu giới thiệu dự án
└── Report_Detail.pdf             # Báo cáo phân tích yêu cầu hệ thống

## 🛠️ Công nghệ sử dụng
- Backend: Java Spring Boot
- Frontend: HTML5, CSS3, JavaScript
- Cơ sở dữ liệu: SQL Server
  
## 📌 Tiêu chuẩn thiết kế

- Giao diện người dùng thân thiện, dễ sử dụng
- Phân quyền rõ ràng giữa các vai trò
- Bảo mật tài khoản và dữ liệu
- Xử lý nghiệp vụ bán tự động hoặc tự động tùy yêu cầu
