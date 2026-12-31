# FitMate Backend

Backend Spring Boot của [ứng dụng FitMate](https://github.com/23010216-hieusphamj/fitmate-frontend)
sử dụng Spring Web MVC, Bean Validation và JDBC. Hiện có máy chủ HTTP và kiểm thử khởi động.
Chưa có endpoint nghiệp vụ hoặc tích hợp với ứng dụng Flutter.

## Chạy nhanh không cần MySQL

Dùng JDK 21 và Maven đã cài trên máy. Dự án đã được kiểm thử với Temurin 21 và Maven 3.9.16.
[pom.xml](pom.xml) khai báo Spring Boot 4.1.1. Lần chạy đầu cần kết nối mạng để Maven tải các thành phần còn thiếu.

Nếu chưa có mã nguồn, chạy trong PowerShell từ thư mục chứa dự án.

```powershell
git clone https://github.com/23010216-hieusphamj/fitmate-backend.git
cd fitmate-backend
if (-not (Test-Path pom.xml)) { git switch chore/project-bootstrap }
```

Lệnh cuối chọn nhánh khởi tạo nếu `main` chưa có dự án Maven.
Từ thư mục chứa `pom.xml`, kiểm tra Maven đang dùng Java 21 và khởi động ứng dụng.

```powershell
java -version
mvn -version
mvn spring-boot:run
```

Khi log hiển thị `Started FitMateApplication`, kiểm tra cổng Tomcat trong một cửa sổ PowerShell khác.
Cổng mặc định là 8080.

```powershell
Test-NetConnection localhost -Port 8080
```

Kết quả `TcpTestSucceeded` bằng `True` cho biết cổng đang nhận kết nối.
Truy cập `http://localhost:8080/` có thể trả về HTTP 404 vì chưa có controller cho đường dẫn gốc.
Nhấn `Ctrl+C` trong cửa sổ chạy Maven để dừng máy chủ.

## Kiểm thử khởi động

```powershell
mvn test
```

[FitMateApplicationTests](src/test/java/com/hieusphamj/fitmate/FitMateApplicationTests.java)
khởi động Spring và Tomcat trên cổng ngẫu nhiên với profile `test`.
Kết quả mong đợi là `BUILD SUCCESS`, không có lỗi hoặc kiểm thử thất bại.
Kiểm thử này chưa xác minh kết nối MySQL.

## Cấu hình MySQL tùy chọn

Theo [application.properties](src/main/resources/application.properties), cấu hình nguồn dữ liệu
chỉ bật khi profile `mysql` hoạt động. Chuẩn bị sẵn cơ sở dữ liệu MySQL riêng cho môi trường phát triển
và cung cấp ba biến môi trường cho tiến trình Maven qua terminal hoặc IDE.

| Biến | Nội dung |
| --- | --- |
| `DB_URL` | URL JDBC của cơ sở dữ liệu đã tạo, ví dụ `jdbc:mysql://localhost:3306/fitmate` |
| `DB_USERNAME` | Tên tài khoản MySQL có quyền trên cơ sở dữ liệu đó |
| `DB_PASSWORD` | Mật khẩu của tài khoản MySQL |

```powershell
mvn spring-boot:run "-Dspring-boot.run.profiles=mysql"
```

Không commit `.env`, mật khẩu hoặc cấu hình riêng. Khi kiểm thử tích hợp, dùng cơ sở dữ liệu
kiểm thử riêng. Hiện chưa có migration hoặc truy vấn nghiệp vụ để xác minh kết nối.
