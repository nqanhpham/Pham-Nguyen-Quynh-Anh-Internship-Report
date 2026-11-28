---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “First Cloud AI Journey Meetup at Bitexco”

### Mục Đích Của Sự Kiện

- Tham dự buổi meetup "First Cloud AI Journey" tại tầng 26 tòa nhà Bitexco Financial Tower để học hỏi từ các Tech Leads và kỹ sư đang làm việc thực tế
- Khám phá các kiến trúc vận hành thực tế (production) cho Cloud và AI Agents qua năm phiên chia sẻ chuyên sâu liên tiếp
- Tìm hiểu các chiến lược thực tiễn về rào chắn bảo mật AI (guardrails), quản lý bộ nhớ và token, cũng như đưa bảo mật vào sớm trong quy trình làm việc đám mây

### Danh Sách Diễn Giả

- **Kiệt Trần** – Revve AI
- **Long Huỳnh** – Styl Solution   
- **Thịnh Nguyễn** – Styl Solution
- **Xuân An** - Leader AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead ACB 
- **Nghi Danh** - AWS Community Builder

### Tổng quan sự kiện

Sáng thứ Bảy ngày 24 tháng 10, tôi lên tầng 26 của tòa nhà Bitexco Financial Tower để tham dự buổi meetup "First Cloud AI Journey". Gói gọn chỉ trong ba tiếng đồng hồ (từ 9:00 sáng đến 12:00 trưa), sự kiện mang đến năm phiên chia sẻ liên tiếp về Cloud và AI Agents do các Tech Leads và kỹ sư đang trực tiếp làm việc trong ngành dẫn dắt.

Là một sinh viên, ban đầu tôi đến đây chỉ để lắng nghe và cảm nhận không khí thực tế của ngành. Không gian buổi chia sẻ khá thoải mái, nhưng ngay khoảnh khắc phần demo trực tiếp hoặc hỏi đáp (Q&A) bắt đầu, cả căn phòng lập tức im phăng phắc khi mọi người đồng loạt cắm cúi ghi chép.

### Điểm nhấn chính

#### Bản Demo Voice AI

- **Tổng đài giọng nói tiếng Việt trên AWS**: Được xây dựng với trọng tâm tối ưu độ trễ (latency), vì chỉ một nhịp trễ nhỏ cũng khiến cuộc hội thoại trở nên thiếu tự nhiên
- **Demo gọi điện phỏng vấn trực tiếp**: AI đã thực hiện một cuộc gọi điện thoại thực tế để phỏng vấn sàng lọc vòng đầu cho vị trí kỹ sư đám mây bằng tiếng Việt, chứng minh công nghệ này đã vượt xa những trang slide lý thuyết để bước vào vận hành thực tế

#### Hai phiên chuyên đề về Bảo mật

- **Chia sẻ tài nguyên liên tài khoản (Cross-account)**: Quản lý quyền truy cập tài nguyên trong AWS Organization bằng các ranh giới phân quyền nghiêm ngặt để không người dùng nào vượt quá phạm vi cho phép
- **Đưa bảo mật hạ tầng vào giai đoạn đầu (Shift-left security)**: Quét mã nguồn Hạ tầng dưới dạng mã (IaC) ngay tại bước pull request và triển khai một agent đóng vai người dùng tấn công (adversarial user-persona) để rà soát môi trường thử nghiệm (staging) trước khi đưa lên hệ thống chính thức
- **Thông điệp cốt lõi về bảo mật**: Phát hiện rủi ro càng sớm trong vòng đời phát triển thì chi phí khắc phục càng thấp

#### Đưa AI Agents vào môi trường Production

- **Amazon Bedrock AgentCore**: Hướng dẫn chi tiết cách vận hành AI Agents ổn định trong môi trường thực tế (production)
- **Quản lý bộ nhớ của Agent**: Tách biệt bộ nhớ ngắn hạn và dài hạn để agent ghi nhớ đúng ngữ cảnh của người dùng xuyên suốt các lần tương tác

#### Kiro Crew và phiên Hỏi đáp (Q&A) cuối giờ

- **AI Agents chạy liên tục trong quy trình kỹ thuật**: Sử dụng Kiro Crew để hỗ trợ rà soát mã nguồn (code review) và kiểm tra hệ thống
- **Vận hành thực tế qua phiên Q&A**: Các diễn giả chia sẻ cách xử lý khi tràn cửa sổ ngữ cảnh (context window), theo dõi lượng token tiêu thụ theo từng thành phần, dọn dẹp bộ nhớ cũ để kiểm soát chi phí, và thiết lập các rào chắn (guardrails) để AI không bao giờ vô tình xóa nhầm hạ tầng hay làm rò rỉ dữ liệu nhạy cảm

### Áp dụng vào công việc

- **Thiết lập rào chắn chặt chẽ và nguyên tắc đặc quyền tối thiểu (least privilege)**: Rà soát toàn bộ khóa truy cập (access keys) trong dự án trợ lý lập trình nhỏ của tôi, đảm bảo không để lọt bất kỳ thông tin bí mật (secrets) nào trong kho mã nguồn, và giới hạn quyền của các công cụ ở mức tối thiểu nhất
- **Quản lý ngữ cảnh và bộ nhớ như tài nguyên đắt đỏ**: Chia nhỏ các tác vụ, mở phiên làm việc mới cho từng tác vụ, và chỉ cung cấp những ngữ cảnh thực sự liên quan thay vì dán cả khối dữ liệu khổng lồ
- **Đưa bước kiểm tra bảo mật lên đầu quy trình**: Rà soát cấu hình hạ tầng và danh sách phân quyền trước mọi lần triển khai—kể cả với các bản dựng thử nghiệm—thay vì đợi hệ thống chạy xong mới lo sửa lỗi bảo mật
- **Học hỏi từ những người xây dựng hệ thống thực tế**: Chọn một chủ đề từ buổi meetup—như xây dựng một agent gọn nhẹ có ghi nhật ký (logging) đầy đủ—và ghi chép lại những gì học được trong quá trình làm
- **Chủ động hơn trong việc kết nối (networking)**: Đặt ít nhất một câu hỏi trong phiên Q&A và chủ động giới thiệu bản thân với hai người bạn mới tại các sự kiện cộng đồng sắp tới

### Trải nghiệm sự kiện

#### Tư duy kỹ thuật quan trọng hơn công cụ cụ thể
Tôi rời khỏi Bitexco với cái đầu hơi quá tải, nhưng theo hướng tích cực nhất. Điều đọng lại trong tôi không phải là một công cụ cụ thể nào, mà là tư duy làm kỹ thuật: làm cho AI chạy được mới chỉ là bước một; giữ cho nó an toàn, tối ưu chi phí và nằm trong tầm kiểm soát mới là công việc thực sự.

#### Bài học chính về thực hành và phát triển bản thân
- **Thiết kế ưu tiên sự an toàn**: Những người làm kỹ thuật nghiêm túc luôn tự hỏi *"Điều gì sẽ xảy ra nếu hệ thống gặp sự cố?"* trước khi hỏi *"Nó có thể làm được gì?"*
- **Kỷ luật giữ ngữ cảnh tinh gọn**: Ngữ cảnh cồng kềnh vừa gây tốn kém chi phí vừa dễ làm giảm độ chính xác của mô hình.
- **Phát hiện rủi ro từ sớm**: Phát hiện sai sót về cấu hình và phân quyền trước khi triển khai giúp tránh những hậu quả đắt giá về sau.
- **Thu hẹp khoảng cách giữa lớp học và thực tế**: Lắng nghe các kỹ sư chia sẻ về những nút thắt thực tế giúp nhận ra những thói quen cần thiết ngoài phạm vi bài tập trên lớp.

#### Bước tiếp theo

Tuần này, tôi sẽ bắt đầu bằng hai hành động cụ thể: rà soát lại quyền truy cập và thông tin bảo mật trong dự án hiện tại, đồng thời rèn luyện thói quen quản lý ngữ cảnh tinh gọn hơn mỗi khi làm việc với AI. Với những ai cũng mới bắt đầu hành trình điện toán đám mây, việc tham dự một buổi meetup như thế này mang lại lượng giá trị thực tiễn khổng lồ chỉ trong một buổi sáng.

#### Một số hình ảnh sự kiện
![First Cloud AI Journey Meetup tại Bitexco - Ảnh 1](FCJ.jpg)
![First Cloud AI Journey Meetup tại Bitexco - Ảnh 2](FCJ1.jpg) 

> Nhìn chung, ba tiếng đồng hồ sáng thứ Bảy tại Bitexco đã định hình lại cách tôi tiếp cận kỹ thuật AI—chuyển trọng tâm từ việc chỉ làm cho bản demo hoạt động sang xây dựng các hệ thống an toàn, tối ưu chi phí và có thể kiểm soát được trong môi trường thực tế.
