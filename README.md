# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
# Lớp: 58KTPM
# Bài tập 03:

## SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE
## deadline : 23h59 ngày 12 tháng 5 năm 2026.
### Bài Làm

1. Tạo 1 dự án chứa bài tập:
<img width="651" height="75" alt="image" src="https://github.com/user-attachments/assets/816f22f2-d458-46c5-9a65-af130f3d1993" />
2. Cấu hình file docker-compose.yml bằng lệnh nano bao gồm các service:
  * Hệ quản trị CSDL word press:
<img width="1471" height="745" alt="image" src="https://github.com/user-attachments/assets/e5a77536-f946-44c1-a18f-4c74ce7ac5f9" />
  * Quản lý giao diện Database  PhpAdmin:
<img width="1070" height="421" alt="image" src="https://github.com/user-attachments/assets/c97e134e-fab1-42f6-a63e-661a51a5d79f" />

* Truyền các thông tin truy cập csdl mariadb cho word press
  <img width="660" height="382" alt="image" src="https://github.com/user-attachments/assets/367bfaea-3b5c-485e-9388-4ddab799c112" />

3. Khởi động docker để pull các dịch vụ:
   <img width="1457" height="707" alt="image" src="https://github.com/user-attachments/assets/5b870631-97f9-47b9-be72-687b35c2b176" />

==> các dịch vụ đã chạy:
  <img width="1897" height="1007" alt="image" src="https://github.com/user-attachments/assets/a186ae60-4a7e-4057-aaab-b7abaf2fdf87" />
  <img width="1902" height="1035" alt="image" src="https://github.com/user-attachments/assets/f77ebec8-c511-4c06-9606-763aa092f54c" />

4.public web này lên 1 sub-domain
<img width="1895" height="1014" alt="image" src="https://github.com/user-attachments/assets/1472848f-2e4f-49f4-85d4-e0add149e491" />


5.  Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ... 
<img width="1888" height="1020" alt="image" src="https://github.com/user-attachments/assets/a53d7d68-9049-4307-9a13-fe8d177b4e59" />


6. Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...
   <img width="1902" height="1017" alt="image" src="https://github.com/user-attachments/assets/1ecf8ef6-37e5-4b46-bad8-38d8f1094e02" />

7. Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website:
  *  Hiệu quả triển khai (Kỹ thuật Docker hóa): 
    - Việc ứng dụng công nghệ Docker đã tạo ra một bước ngoặt về tốc độ thiết lập. Thay vì tiêu tốn hàng giờ đồng hồ để cấu hình thủ công từng lớp dịch vụ (Apache, PHP, MySQL) vốn dễ phát sinh lỗi xung đột, giải pháp Docker Compose cho phép đóng gói và khởi chạy toàn bộ môi trường chỉ trong tích tắc. Điều này không chỉ đảm bảo tính đồng nhất tuyệt đối giữa các môi trường phát triển mà còn tối ưu hóa quy trình vận hành.
  * Trải nghiệm người dùng và Quản trị:
    - Sức mạnh của WordPress nằm ở khả năng tối giản hóa kỹ thuật. Giao diện quản trị được thiết kế theo hướng trực quan hóa, giúp người dùng không có nền tảng lập trình vẫn có thể làm chủ hệ thống. Các thao tác từ biên tập nội dung đến quản lý thư viện đa phương tiện đều mượt mà và quen thuộc như các trình soạn thảo văn bản phổ biến, giúp giảm thiểu tối đa thời gian đào tạo.
  * Hiệu suất và Tài nguyên hệ thống:
    - WordPress là một hệ quản trị nội dung (CMS) cực kỳ tối ưu về mặt chi phí hạ tầng:
       +  Bộ nhớ (RAM): Hoạt động ổn định trong ngưỡng 400MB - 500MB, cho phép vận hành trơn tru ngay cả trên các gói VPS phổ thông nhất (1GB RAM).
       + Vi xử lý (CPU): Chỉ số tiêu thụ cực thấp ở trạng thái chờ, giúp tiết kiệm tài nguyên cho các tác vụ xử lý quan trọng khác.
     
==> WordPress là phương án tối ưu về mặt kinh tế và thời gian cho các mục đích như trang tin tức hoặc Portfolio cá nhân. Tuy nhiên, sự tiện lợi này phụ thuộc lớn vào phương thức triển khai; nếu thiếu đi sự hỗ trợ của Docker, việc quản trị bảo mật và duy trì hệ thống sẽ trở nên thách thức hơn đối với những người mới bắt đầu.





