---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tìm hiểu vai trò của AWS Identity and Access Management (IAM) trong việc quản lý người dùng và phân quyền.
* Khám phá các thành phần cốt lõi của IAM, bao gồm Users, Groups, Roles và Policies.
* Thực hành tạo và quản lý tài nguyên IAM trên AWS.
* Nắm vững các nguyên tắc bảo mật cơ bản của AWS về quản lý danh tính và truy cập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | - Ôn tập các khái niệm về AWS CLI và Amazon EC2 từ Tuần 1<br>- Nghiên cứu kiến thức nền tảng về AWS IAM và vai trò trong bảo mật tài nguyên đám mây. | 21/09 | 21/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 2 | - Tìm hiểu các thành phần chính của IAM, bao gồm Users, Groups, Roles và Policies<br>- Nghiên cứu nguyên tắc Đặc quyền tối thiểu (Principle of Least Privilege) và tầm quan trọng trong bảo mật đám mây. | 22/09 | 22/09 | https://000004.awsstudygroup.com/vi/2-prerequiste/ |
| 3 | - Tạo IAM Users và IAM Groups<br>- Gắn Policies cho Users và Groups<br>- Kiểm tra quyền hạn được cấp cho từng tài khoản. | 23/09 | 23/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 4 | - Tìm hiểu xác thực đa yếu tố (Multi-Factor Authentication - MFA)<br>- Tìm hiểu cách quản lý và bảo mật Access Keys<br>- Thực hành thiết lập MFA cho tài khoản AWS. | 24/09 | 24/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 5 | - Tạo và kiểm thử IAM Roles<br>- Thực hành cấp quyền giữa các dịch vụ AWS bằng IAM Roles<br>- Ôn tập bài tập trong tuần và tổng hợp kiến thức đã học. | 25/09 | 25/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |


### Kết quả đạt được tuần 2:

* Nắm được các khái niệm cốt lõi của Amazon EC2 với vai trò là dịch vụ máy chủ đám mây nền tảng, bao gồm cách chọn Instance Types phù hợp (như dòng T, M và R) dựa trên yêu cầu khối lượng công việc cụ thể về CPU, bộ nhớ, mạng và lưu trữ EBS.

* Thực hành cấu hình và bảo mật môi trường EC2:
  * Sử dụng Amazon Machine Images (AMIs) làm mẫu để triển khai hệ điều hành và phần mềm.
  * Quản lý Key Pairs (khóa công khai và khóa riêng tư) để bảo mật truy cập từ xa tới các instance.
  * Tạo và xử lý EBS Snapshots để sao lưu và khôi phục dữ liệu hiệu quả.

* Tìm hiểu mục đích của AWS Identity and Access Management (IAM) và vai trò then chốt trong việc kiểm soát truy cập tài nguyên AWS, nhấn mạnh nguyên tắc Đặc quyền tối thiểu (Principle of Least Privilege) nhằm tăng cường bảo mật.

* Nắm rõ chức năng và mục đích của các thành phần IAM chính, bao gồm:
  * IAM Users: Đại diện cho danh tính của từng người dùng hoặc ứng dụng riêng lẻ để tương tác với tài nguyên AWS.
  * IAM Groups: Nhóm các IAM Users lại theo từng vai trò hoặc phòng ban để gán và quản lý quyền hạn tập trung, đồng nhất.
  * IAM Roles: Cấp quyền tạm thời và an toàn cho người dùng, ứng dụng hoặc dịch vụ AWS (như EC2) mà không cần lưu trữ thông tin xác thực dài hạn.
  * IAM Policies: Tài liệu định dạng JSON định nghĩa rõ ràng các quyền được phép (Allow) hoặc bị từ chối (Deny) trên từng hành động và tài nguyên cụ thể.

* Tạo, quản lý và kiểm thử thành công:
  * IAM Users và Groups
  * IAM Roles để cấp quyền giữa các dịch vụ AWS
  * IAM Policies gắn với tài khoản nhằm kiểm tra và giới hạn quyền thao tác

* Tích lũy kinh nghiệm thực tế với các biện pháp bảo mật tài khoản nâng cao:
  * Tạo, cấu hình và kiểm thử thành công IAM Users, Groups và Roles, gắn các Policy phù hợp và kiểm tra quyền hạn vận hành trên các tài khoản khác nhau.
  * Thực hành bật xác thực đa yếu tố (MFA) để củng cố bảo mật tài khoản.
  * Hiểu cách quản lý và bảo mật Access Keys khi tương tác với AWS qua AWS CLI.

* Rà soát và hệ thống hóa toàn bộ bài tập cùng hoạt động học tập trong tuần, tạo nền tảng vững chắc cho các chủ đề triển khai hạ tầng và ứng dụng tiếp theo.

* Kết thúc tuần thứ hai, các kiến thức nền tảng về bảo mật đám mây và quản lý truy cập qua cả AWS Management Console lẫn AWS CLI đã được làm chủ, tạo nền tảng vững chắc cho các chủ đề triển khai hạ tầng và ứng dụng tiếp theo.

### Tóm tắt kiến thức lý thuyết: AWS IAM & Quản lý truy cập an toàn

#### Phần 1: Tổng quan về AWS Identity and Access Management (IAM)
* **Tổng quan IAM:** Dịch vụ web cốt lõi cho phép quản trị viên kiểm soát an toàn quyền truy cập vào các tài nguyên và dịch vụ AWS.
* **Nguyên tắc bảo mật cốt lõi:**
  * **Nguyên tắc Đặc quyền tối thiểu (Principle of Least Privilege - PoLP):** Chỉ cấp các quyền cần thiết để thực hiện tác vụ cụ thể, giảm thiểu rủi ro bảo mật và thu hẹp bề mặt tấn công.
  * **Mô hình Zero Trust:** Xác thực mọi yêu cầu và đảm bảo phân quyền chặt chẽ trước khi cấp quyền truy cập tài nguyên.
* **Lợi ích chính:** Quản lý tập trung danh tính người dùng, kiểm soát truy cập chi tiết và xử lý thông tin xác thực an toàn trên môi trường đám mây.

#### Phần 2: Các thành phần IAM cốt lõi và JSON Policies
* **IAM Users:** Thực thể danh tính cố định được tạo cho cá nhân hoặc ứng dụng để tương tác với tài nguyên AWS.
* **IAM Groups:** Tập hợp logic các IAM user dùng để gán và quản lý quyền hạn theo nhóm.
* **IAM Roles:** Danh tính tạm thời, an toàn được gán quyền và có thể được giả định (assume) bởi người dùng đáng tin cậy, ứng dụng hoặc dịch vụ AWS (như EC2).
* **IAM Policies:** Tài liệu định dạng JSON quy định rõ quyền (`Allow` hoặc `Deny`) cho các hành động, tài nguyên và điều kiện cụ thể.
* **Các loại Policy:** Phân loại thành Managed Policies (do AWS quản lý hoặc do khách hàng quản lý) và Inline Policies nhúng trực tiếp vào một user, group hoặc role duy nhất.

#### Phần 3: Bảo mật tài khoản và xác thực đa yếu tố (MFA)
* **Khái niệm MFA:** Cơ chế bảo mật nâng cao yêu cầu người dùng cung cấp từ hai yếu tố xác thực trở lên để truy cập tài khoản AWS.
* **Áp dụng & Thực hành tốt:**
  * Bắt buộc bật MFA cho tài khoản root và người dùng quản trị để chống rò rỉ thông tin xác thực.
  * Sử dụng thiết bị MFA ảo (ví dụ: Google Authenticator, Authy) hoặc khóa phần cứng.
* **Quản lý Access Keys:** Tạo, xoay vòng và sử dụng an toàn Access Keys (Access Key ID và Secret Access Key) khi tương tác với AWS qua AWS CLI, đảm bảo không bao giờ làm lộ công khai.

#### Phần 4: IAM Roles và phân quyền giữa các dịch vụ
* **Ủy quyền qua Role:** Dùng IAM Roles để cho phép dịch vụ AWS hoặc người dùng liên tài khoản (cross-account) truy cập tài nguyên an toàn mà không cần chia sẻ thông tin xác thực dài hạn.
* **Trust Policies & Permission Policies:** Một IAM Role cần cả chính sách quan hệ tin cậy (quy định ai có thể giả định role) và chính sách phân quyền (quy định hành động nào được phép).
* **Ứng dụng thực tế:** Gắn IAM Roles (như `AmazonSSMManagedInstanceCore`) cho các EC2 instance để vận hành quản trị an toàn và giao tiếp với AWS API.

#### Phần 5: Tích hợp AWS CLI và Management Console với IAM
* **Truy cập AWS Management Console:** Quản lý thông tin đăng nhập của user, tạo mật khẩu đăng nhập và cấu hình chính sách truy cập trực quan qua giao diện web.
* **Cấu hình AWS CLI:** Dùng `aws configure` để quản lý thông tin xác thực cục bộ và thực thi lệnh lập trình an toàn theo quyền hạn của IAM user hoặc role đã định nghĩa.
* **Kiểm toán thông tin xác thực:** Thường xuyên kiểm tra quyền hạn tài khoản, access key đang hoạt động và các policy đã gắn để duy trì tuân thủ và trạng thái bảo mật đám mây vững chắc.
