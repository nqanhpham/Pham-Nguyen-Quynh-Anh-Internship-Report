---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến thức nền tảng về Amazon Virtual Private Cloud (VPC).
* Hiểu cách mạng hoạt động trong môi trường AWS.
* Học cách tạo và cấu hình một VPC tùy chỉnh (custom VPC).
* Thực hành triển khai các tài nguyên AWS bên trong VPC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn lại các khái niệm cốt lõi về IAM đã học ở Tuần 2.<br>- Tìm hiểu các khái niệm nền tảng của Amazon VPC và nguyên lý mạng đám mây.<br>- Nghiên cứu dải CIDR, cấu trúc địa chỉ IPv4 và thiết kế kiến trúc VPC. | 28/09 | 28/09 | https://000011.awsstudygroup.com/vi/1-introduce/ |
| 3 | - Ôn lại các khái niệm IAM từ Tuần 2.<br>- Học kiến thức cơ bản về Amazon VPC và mạng đám mây.<br>- Hiểu về dải CIDR, địa chỉ IP và bố cục VPC. | 29/09 | 29/09 | https://000011.awsstudygroup.com/vi/3-createvpc/ |
| 4 | - Tạo và thiết lập Internet Gateway.<br>- Kết nối Route Table với các Subnet.<br>- Kiểm tra kết nối internet từ Public Subnet. | 30/09 | 30/09 | https://000011.awsstudygroup.com/vi/4-creategateway/ |
| 5 | - Tạo EC2 instance bên trong VPC tùy chỉnh.<br>- Thiết lập Security Group và Network ACL.<br>- Kiểm tra kết nối SSH tới EC2 instance. | 01/10 | 01/10 | https://000011.awsstudygroup.com/vi/5-launchinstance/ |
| 6 | - Kiểm tra kiến trúc VPC đã xây dựng trong tuần.<br>- Khắc phục các sự cố mạng phát sinh.<br>- Hoàn thành bài thực hành lab và tổng hợp kiến thức đã học. | 02/10 | 02/10 | https://000011.awsstudygroup.com/vi/6-cleanup/ |


### Kết quả đạt được tuần 3:

* Hiểu được mục đích của Amazon Virtual Private Cloud (VPC) và cách dịch vụ này giúp xây dựng mạng đám mây an toàn, cô lập.

* Nắm được chức năng và mục đích của các thành phần mạng chính trong VPC, bao gồm:
  * VPC và Subnet dùng để tạo môi trường mạng ảo cô lập và phân chia lưu lượng thành các phân đoạn Public và Private.
  * Route Table và Internet Gateway dùng để điều hướng lưu lượng và cấp quyền truy cập internet cho tài nguyên trong Public Subnet.
  * Security Group và Network ACL đóng vai trò như tường lửa để kiểm soát lưu lượng chiều vào và chiều ra ở cả cấp instance lẫn cấp subnet.

* Tạo thành công VPC tùy chỉnh, cấu hình cả Public Subnet và Private Subnet, đồng thời thiết lập Internet Gateway và Route Table.

* Khởi chạy EC2 instance bên trong VPC tùy chỉnh và kiểm tra kết nối mạng qua SSH bảo mật, bao gồm xử lý sự cố mạng và xác minh tổng thể cấu hình kiến trúc.

* Nắm được sự khác biệt cơ bản giữa Security Group và Network ACL, hiểu cách các thành phần mạng phối hợp để tài nguyên AWS giao tiếp an toàn, và hoàn thành đầy đủ các bài thực hành VPC.

* Đến cuối tuần thứ ba, kiến thức nền tảng cốt lõi về mạng đám mây thông qua AWS Management Console đã được làm quen và nắm vững ở mức cơ bản, tạo nền tảng vững chắc cho các chủ đề về lưu trữ và hạ tầng tiếp theo.


