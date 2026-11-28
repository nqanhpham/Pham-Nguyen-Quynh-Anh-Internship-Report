---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu kiến thức cơ bản về Elastic Load Balancing (ELB) trên AWS.
* Hiểu cách Amazon EC2 Auto Scaling giúp tăng cường tính sẵn sàng và khả năng mở rộng của ứng dụng.
* Thực hành khởi tạo Application Load Balancer và Auto Scaling Group.
* Học cách xây dựng kiến trúc ứng dụng đáng tin cậy và linh hoạt trên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập lại các khái niệm về Amazon RDS đã học ở tuần trước.<br>- Tìm hiểu kiến thức cơ bản về Elastic Load Balancing (ELB) và các loại bộ cân bằng tải khác nhau trên AWS. | 19/10 | 19/10 | https://000058.awsstudygroup.com/en/1-introduce/ |
| 3 | - Nghiên cứu cách thức hoạt động của Application Load Balancer (ALB).<br>- Thực hành tạo Target Group và cấu hình Health Checks cho các EC2 instance. | 20/10 | 20/10 | https://000058.awsstudygroup.com/en/2-prerequiste/ |
| 4 | - Tìm hiểu kiến thức nền tảng về Amazon EC2 Auto Scaling và Launch Templates.<br>- Cấu hình Auto Scaling Group (ASG) với các thông số sức chứa tối thiểu (minimum), mong muốn (desired) và tối đa (maximum). | 21/10 | 21/10 | https://000058.awsstudygroup.com/en/ |
| 5 | - Tích hợp Auto Scaling Group với Application Load Balancer và Target Group.<br>- Kiểm thử khả năng tự động mở rộng (scaling), thay thế instance qua health check và phân phối lưu lượng giữa các instance. | 22/10 | 22/10 | https://000058.awsstudygroup.com/en/ |
| 6 | - Rà soát lại kiến trúc ELB và Auto Scaling đã xây dựng trong tuần.<br>- Dọn dẹp tài nguyên lab và tổng hợp các kiến thức trọng tâm đã học. | 23/10 | 23/10 | https://000058.awsstudygroup.com/en/ |


### Kết quả đạt được tuần 6:
* Nắm bắt được mục đích cốt lõi của Amazon Relational Database Service (Amazon RDS), lý do các dịch vụ cơ sở dữ liệu được quản lý toàn phần (fully managed) trên AWS mang lại nhiều lợi ích khi vận hành cơ sở dữ liệu quan hệ có khả năng mở rộng, cũng như cách vận hành tự động và thiết lập bảo mật phối hợp để giữ an toàn cho dữ liệu.

* Khám phá các khái niệm nền tảng, chức năng và mục đích của các thành phần chính trong Amazon RDS:
  * Database Instances và Database Engines: Đóng vai trò là máy chủ nền tảng và hệ thống phần mềm để lưu trữ dữ liệu có cấu trúc trên đám mây, bao gồm các engine được hỗ trợ như:
    * MySQL
    * PostgreSQL
    * MariaDB
    * Microsoft SQL Server
    * Oracle Database
  * Multi-AZ Deployment: Được thiết kế nhằm đảm bảo tính sẵn sàng cao (High Availability) và tự động chuyển đổi dự phòng (failover) khi xảy ra sự cố gián đoạn ngoài ý muốn.
  * Automated Backups và Snapshots: Dùng để bảo vệ thông tin hệ thống và hỗ trợ khôi phục hệ thống cũng như dữ liệu thuận lợi theo thời gian.

* Khởi tạo và khởi chạy một Amazon RDS instance đồng thời cấu hình các thông số mạng cần thiết, security group và thiết lập truy cập.

* Kết nối tới cơ sở dữ liệu RDS thông qua công cụ client để kiểm tra khả năng kết nối mượt mà, hiệu năng và hoạt động của dịch vụ.

* Sắp xếp lịch sao lưu tự động, tạo database snapshot để phục hồi hệ thống và theo dõi các chỉ số hiệu năng cùng tình trạng sức khỏe của cơ sở dữ liệu qua Amazon CloudWatch.

* Hoàn thành các bài lab thực hành RDS, tích lũy kỹ năng thực tế trong việc triển khai và quản lý cơ sở dữ liệu quan hệ trên AWS, đồng thời tạo nền tảng vững chắc để kết nối cơ sở dữ liệu với các ứng dụng đám mây và chuẩn bị cho kiến trúc AWS ở mức cao hơn trong các tuần tiếp theo.

* Đến cuối tuần thứ sáu, các khái niệm nền tảng cốt lõi về cân bằng tải (load balancing) và tự động mở rộng (auto scaling) thông qua AWS Management Console đã trở nên quen thuộc hơn, tạo nền tảng vững chắc cho các chủ đề kiến trúc AWS tiếp theo.

