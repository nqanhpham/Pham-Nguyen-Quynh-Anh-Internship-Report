---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Nắm vững kiến thức nền tảng về Amazon Relational Database Service (Amazon RDS).
* Hiểu lợi ích của các dịch vụ cơ sở dữ liệu được quản lý (managed database services) trên AWS.
* Thực hành thiết lập và vận hành các instance của Amazon RDS.
* Học cách kết nối ứng dụng tới cơ sở dữ liệu quan hệ lưu trữ trên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập lại các khái niệm về Amazon S3 đã học ở tuần trước.<br>- Tìm hiểu kiến thức cơ bản về Amazon RDS và các trường hợp sử dụng phổ biến.<br>- So sánh Amazon RDS với các cơ sở dữ liệu tự quản lý truyền thống. | 12/10 | 12/10 | https://000005.awsstudygroup.com/vi/1-introduce/ |
| 3 | - Nghiên cứu các engine cơ sở dữ liệu được hỗ trợ, bao gồm MySQL, PostgreSQL, MariaDB, SQL Server và Oracle.<br>- Tìm hiểu các bước thiết lập một Amazon RDS instance. | 13/10 | 13/10 | https://000005.awsstudygroup.com/vi/2-prerequiste/ |
| 4 | - Thiết lập và khởi chạy một Amazon RDS instance.<br>- Cấu hình thiết lập mạng, security group và thông tin đăng nhập cơ sở dữ liệu.<br>- Thực hành kết nối tới cơ sở dữ liệu bằng database client. | 14/10 | 14/10 | https://000005.awsstudygroup.com/vi/3-accessrds/ |
| 5 | - Nghiên cứu sao lưu tự động (automated backups), snapshots và triển khai Multi-AZ.<br>- Tìm hiểu giám sát cơ sở dữ liệu bằng Amazon CloudWatch.<br>- Thực hành xử lý sao lưu hệ thống. | 15/10 | 15/10 | https://000005.awsstudygroup.com/vi/4-modifyrds/ |
| 6 | - Rà soát lại quá trình triển khai RDS.<br>- Kiểm tra kết nối cơ sở dữ liệu và các bước quản trị.<br>- Hoàn thành các bài tập thực hành của Tuần 5. | 16/10 | 16/10 | https://000005.awsstudygroup.com/vi/5-cleanup/ |


### Kết quả đạt được tuần 5:

* Nắm bắt được mục đích cốt lõi của Amazon Relational Database Service (Amazon RDS), lý do các dịch vụ cơ sở dữ liệu được quản lý toàn phần (fully managed) mang lại nhiều lợi ích khi vận hành cơ sở dữ liệu quan hệ có khả năng mở rộng trên AWS, cũng như cách vận hành tự động và thiết lập bảo mật phối hợp để giữ an toàn cho dữ liệu.

* Tìm hiểu các khái niệm nền tảng, chức năng và mục đích của các thành phần chính trong Amazon RDS:
  * **Database Instances và Database Engines:** Đóng vai trò là máy chủ nền tảng và hệ thống phần mềm để lưu trữ dữ liệu có cấu trúc trên đám mây, bao gồm các engine được hỗ trợ như:
    * MySQL
    * PostgreSQL
    * MariaDB
    * Microsoft SQL Server
    * Oracle Database
  * **Multi-AZ Deployment:** Được thiết kế nhằm đảm bảo tính sẵn sàng cao (High Availability) và tự động chuyển đổi dự phòng (failover) khi xảy ra sự cố gián đoạn ngoài ý muốn.
  * **Automated Backups và Snapshots:** Dùng để bảo vệ thông tin hệ thống và hỗ trợ khôi phục hệ thống cũng như dữ liệu thuận lợi theo thời gian.

* Khởi tạo và khởi chạy Amazon RDS instance đồng thời cấu hình các thông số mạng cần thiết, security group và thiết lập truy cập cơ sở dữ liệu.

* Kết nối tới cơ sở dữ liệu RDS thông qua công cụ client để kiểm tra khả năng kết nối mượt mà, hiệu năng và hoạt động tổng thể của dịch vụ.

* Sắp xếp lịch sao lưu tự động, tạo database snapshot để phục hồi hệ thống và theo dõi các chỉ số hiệu năng cùng tình trạng sức khỏe của cơ sở dữ liệu qua Amazon CloudWatch.

* Hoàn thành các bài lab thực hành RDS, tích lũy kỹ năng thực tế trong việc triển khai và quản lý cơ sở dữ liệu quan hệ trên AWS, đồng thời tạo nền tảng vững chắc để kết nối cơ sở dữ liệu với các ứng dụng đám mây và chuẩn bị cho kiến trúc AWS ở mức cao hơn trong các tuần tiếp theo.

* Đến cuối tuần thứ năm, kiến thức nền tảng cốt lõi về cơ sở dữ liệu đám mây thông qua AWS Management Console đã trở nên quen thuộc hơn, tạo tiền đề thuận lợi cho các chủ đề tích hợp ứng dụng tiếp theo.


