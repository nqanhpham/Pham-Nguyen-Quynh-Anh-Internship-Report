---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 1:

* Làm quen và kết nối với các thành viên trong chương trình First Cloud AI Journey.
* Tìm hiểu về chương trình thực tập và môi trường học tập của First Cloud AI Journey.
* Nắm vững kiến thức nền tảng về AWS và các dịch vụ cốt lõi.
* Khám phá cách sử dụng AWS Management Console và AWS CLI.
* Thực hành triển khai máy chủ ảo Amazon EC2 và thực hiện các tác vụ quản trị AWS cơ bản.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | - Tham gia buổi định hướng thực tập<br>- Đọc và rà soát các quy định, chính sách thực tập cùng hướng dẫn học tập. | 14/9 | 14/9 | |
| 2 | - Học kiến thức nền tảng về AWS và Điện toán đám mây (Cloud Computing).<br>- Tìm hiểu các nhóm dịch vụ chính, bao gồm Compute (Tính toán), Storage (Lưu trữ), Networking (Mạng) và Database (Cơ sở dữ liệu).<br>- Ghi chép mục đích và các tình huống sử dụng điển hình cho từng nhóm. | 15/9 | 15/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 3 | - Tạo tài khoản AWS Free Tier<br>- Làm quen với giao diện AWS Management Console<br>- Cài đặt AWS CLI trên máy cá nhân<br>- Cấu hình Access Key, Secret Access Key và Default Region<br>- Chạy các lệnh AWS CLI cơ bản để kiểm tra cấu hình. | 16/9 | 16/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 4 | - Tìm hiểu kiến thức nền tảng về Amazon EC2<br>- Nghiên cứu Instance Types, AMI, EBS và Elastic IP<br>- Học cách tạo Key Pair và kết nối tới EC2 instance qua SSH. | 17/9 | 17/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 5 | - Thực hành khởi chạy Amazon EC2 instance<br>- Cấu hình thiết lập Security Group<br>- Thiết lập kết nối SSH tới EC2 instance<br>- Gắn thêm ổ đĩa EBS volume và kiểm tra hoạt động của instance. | 18/9 | 18/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |


### Kết quả đạt được tuần 1:

* Trong tuần đầu tiên, đã làm quen và kết nối với các thành viên của First Cloud AI Journey, đồng thời làm quen với chương trình thực tập và môi trường học tập. Thông qua buổi định hướng, đã được phổ biến các quy định thực tập và hướng dẫn học tập để nắm rõ yêu cầu của chương trình.

* Bên cạnh đó, đã học các kiến thức nền tảng về AWS và Điện toán đám mây. Tìm hiểu các nhóm dịch vụ chính gồm Compute, Storage, Networking và Database, đồng thời ghi lại mục đích cũng như các tình huống sử dụng phổ biến của từng nhóm. Những kiến thức này giúp hiểu rõ cách AWS cung cấp hạ tầng và dịch vụ đám mây.

* Ngoài ra, thực hành triển khai và quản trị Amazon EC2 instance theo hướng sẵn sàng cho môi trường production:
  * Tạo và cấu hình thành công EC2 instance trên cả Public Subnet (có Public IP để truy cập internet trực tiếp) và Private Subnet (bảo mật, ẩn khỏi internet và không có Public IP), sử dụng Amazon Linux 2023, custom AMI, key pair và security group.
  * Thực hành kết nối SSH tới instance public và làm chủ kỹ thuật nhảy tầng (multi-hop tunneling) tới instance private, cũng như tìm hiểu các phương thức truy cập hiện đại bằng EC2 Instance Connect Endpoint (EIC) và AWS Systems Manager Session Manager để phục vụ kiểm toán và quản trị an toàn mà không cần mở cổng 22 từ bên ngoài.
  * Thiết kế và triển khai NAT Gateway có tính sẵn sàng cao đi kèm Elastic IP (EIP) và cấu hình route table riêng cho private subnet, giúp instance private truy cập internet chiều đi ra an toàn trong khi chặn lưu lượng trái phép từ bên ngoài đi vào.
  * Sử dụng AWS VPC Reachability Analyzer để kiểm tra tĩnh đường đi mạng, quy tắc security group và cấu hình định tuyến giữa tài nguyên public và private mà không cần gửi lưu lượng thực tế.
  * Triển khai giám sát và cảnh báo với Amazon CloudWatch bằng cách theo dõi các chỉ số quan trọng như gói tin bị drop trên NAT Gateway, thiết lập cảnh báo qua email với SNS, phân tích VPC Flow Logs cho các kết nối bị từ chối (`REJECT`) và tạo dashboard giám sát vận hành.

* Kết thúc tuần đầu tiên, đã xây dựng được nền tảng khởi đầu về kiến trúc đám mây AWS, triển khai máy chủ và bảo mật mạng, làm bước đệm vững chắc để khám phá thêm nhiều dịch vụ cloud trong các tuần tiếp theo.

### Tóm tắt kiến thức lý thuyết: Triển khai Amazon EC2 & Quản trị hạ tầng chuẩn Production

#### Phần 1: Tạo EC2 Instance (EC2 Public & EC2 Private Subnet)
* **Tổng quan Amazon EC2:** Dịch vụ điện toán đám mây cho phép triển khai các máy chủ ảo trên nền tảng AWS Cloud.
* **Kiến trúc triển khai:**
  * **EC2 Public:** Đặt trong Public Subnet và được cấp Public IP, cho phép kết nối internet trực tiếp.
  * **EC2 Private:** Đặt trong Private Subnet không có Public IP (tính bảo mật cao, cô lập khỏi internet), chỉ xử lý lưu lượng nội bộ.
* **Các bước cấu hình cơ bản:**
  * **AMI (Amazon Machine Image):** Chọn hệ điều hành chuẩn (ví dụ: Amazon Linux 2023).
  * **Instance Type:** Chọn cấu hình phần cứng phù hợp (ví dụ: `t3.micro` / `t2.micro` thuộc gói Free Tier).
  * **Key Pair:** Tạo và lưu trữ an toàn file `.pem` (cho kết nối SSH trực tiếp) hoặc file `.ppk` (cho các công cụ chuyển đổi trên Windows).
  * **Security Group:** Cấu hình quy tắc tường lửa để kiểm soát lưu lượng mạng chiều vào và chiều ra theo từng phạm vi.
  * **Status Checks:** Kiểm tra instance đạt trạng thái `3/3 checks passed` và `Running` trước khi sử dụng.

#### Phần 2: Kiểm tra kết nối mạng (SSH cơ bản & Định tuyến)
* **Kết nối tới EC2 Public:** Dùng Visual Studio Code (extension Remote - SSH) hoặc terminal với file `.pem` thông qua địa chỉ Public IP.
* **Kết nối tới EC2 Private (qua EC2 Public):**
  * Vì EC2 Private không có Public IP, chuyển file key (`.pem`) sang EC2 Public bằng công cụ `pscp`.
  * Từ terminal của EC2 Public, phân quyền hạn chế cho file key (`chmod 400`) và dùng SSH kết nối tới Private IP của EC2 Private.
* **Kiểm tra internet:** Lệnh ping ra internet từ EC2 Private ở bước này sẽ chưa thành công do chưa cấu hình NAT Gateway.

#### Phần 3: Tạo NAT Gateway và cấu hình Route Table
* **Khái niệm NAT Gateway:** Dịch vụ quản lý giúp các instance trong private subnet kết nối ra internet (tải bản cập nhật, gọi API) nhưng vẫn chặn kết nối chủ động từ bên ngoài đi vào.
* **Thành phần đi kèm:**
  * **Elastic IP (EIP):** Địa chỉ IPv4 tĩnh cần thiết để NAT Gateway đóng vai trò định danh công khai trên internet.
  * **Route Table riêng cho Private Subnet:** Định tuyến lưu lượng chưa rõ đích (`0.0.0.0/0`) qua NAT Gateway thay vì Internet Gateway (IGW).
* **Luồng hoạt động:** `EC2 Private → Private Subnet → NAT Gateway → Internet Gateway → Internet`

#### Phần 4: Sử dụng Reachability Analyzer
* **Tổng quan:** Công cụ phân tích cấu hình mạng tĩnh trong VPC dùng để kiểm tra khả năng kết nối giữa các tài nguyên (ví dụ: từ EC2 Public tới EC2 Private) mà không gửi gói tin thật.
* **Lợi ích:** Tiết kiệm chi phí, phản hồi nhanh, phân tích chi tiết cả chiều đi (Forward Path) lẫn chiều về (Reverse Path).
* **Phạm vi phân tích:** Kiểm tra cấu hình của Security Group, Network ACL, Route Table và ENI.

#### Phần 5: Phương thức truy cập nâng cao (EIC Endpoint & Systems Manager Session Manager)
* **EC2 Instance Connect Endpoint (EIC Endpoint):** Giải pháp hiện đại thay thế bastion host truyền thống, cho phép kết nối an toàn tới EC2 trong private subnet qua SSH/RDP mà không cần Public IP.
* **AWS Systems Manager Session Manager:**
  * **Đặc điểm:** Cung cấp phiên shell tương tác an toàn ngay trên trình duyệt mà không cần SSH key, bastion host hay mở inbound port (cổng 22) trong Security Group.
  * **Yêu cầu:** Gắn IAM Role `AmazonSSMManagedInstanceCore` cho EC2 instance và cấu hình các VPC Endpoint (`ssm`, `ssmmessages`, `ec2messages`).
  * **Lợi ích:** Áp dụng mô hình bảo mật Zero Trust, lưu đầy đủ lịch sử kiểm toán phiên làm việc (Audit Trail) phục vụ tuân thủ.

#### Phần 6: Giám sát & cảnh báo với CloudWatch
* **Mục đích:** Theo dõi hiệu năng, băng thông mạng và các sự kiện bảo mật trên toàn hạ tầng VPC.
* **Các chỉ số (Metrics) chính:**
  * **NAT Gateway:** Theo dõi `BytesInFromDestination`, `BytesOutToDestination`, `PacketDropCount` và `ActiveConnectionCount`.
  * **EC2 & VPC Flow Logs:** Theo dõi lưu lượng bị từ chối (`REJECT`), mức sử dụng CPU và trạng thái mạng.
* **Cảnh báo & Dashboard:**
  * Thiết lập CloudWatch Alarm tích hợp Amazon SNS để gửi cảnh báo qua email khi xảy ra sự cố (ví dụ: số lượng gói tin bị drop vượt ngưỡng).
  * Tạo custom metric từ VPC Flow Logs để chủ động phát hiện kết nối bất thường hoặc hành vi dò quét cổng (port scanning).

