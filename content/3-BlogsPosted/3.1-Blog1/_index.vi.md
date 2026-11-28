---
title: "Blog 1"
date: 2026-11-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# SESSION POLICIES TRONG AMAZON EKS POD IDENTITY

Mã hóa y khoa (medical coding) là quá trình chuyển đổi các cụm từ lâm sàng viết tự do như `"migrane"` (lỗi gõ sai) hay `"flutters in my chest sometimes"` thành mã chuẩn trong các bộ từ điển như MedDRA (biến cố bất lợi) và WHODrug (thuốc). Đây là tác vụ nhạy cảm về an toàn vì một mã sai có thể đưa biến cố vào nhầm tín hiệu an toàn, nhưng phần lớn khối lượng công việc lại lặp đi lặp lại và được các coder rà soát từng thuật ngữ một. Nếu giao toàn bộ quy trình cho một agent duy nhất, đường chạy thực thi sẽ phụ thuộc vào lập luận của mô hình, gây khó khăn cho việc kiểm toán và tái hiện.

AWS giới thiệu một giải pháp mẫu giải quyết thách thức này bằng cách để workflow kiểm soát thứ tự thực thi, đồng thời giới hạn agent chỉ thực hiện phán đoán trong một bước có phạm vi xác định.

## Các điểm chính cần nắm:

* AWS Step Functions: Điều phối quy trình (Standard Workflow), trong đó mỗi execution xử lý một thuật ngữ duy nhất và lưu giữ lịch sử thực thi phục vụ kiểm toán.
* AWS Lambda: Thực thi các bước xác định (deterministic) như tra cứu trực tiếp và ghi nhận kết quả.
* Amazon Bedrock AgentCore (harness và Gateway): Vận hành agent và cung cấp hai công cụ qua MCP: `search_dictionary` và `get_study_info`.
* Amazon Aurora PostgreSQL + pgvector: Lưu trữ dữ liệu từ điển tham chiếu và vector embedding trong cùng một cơ sở dữ liệu.
* Amazon Bedrock: Cung cấp Claude Sonnet 5 cho agent và Amazon Titan Text Embeddings V2 cho tác vụ tìm kiếm.

## Quy trình vận hành tối ưu chi phí

Quy trình tuân thủ nguyên tắc tối ưu hóa chi phí — ưu tiên phương thức xử lý có chi phí thấp nhất trước và chỉ leo thang sang các thành phần phức tạp hơn khi cần thiết:

1. **Tra cứu trực tiếp (Direct Lookup):** Hệ thống đối chiếu đầu vào với cơ sở dữ liệu từ điển hoặc danh sách thuật ngữ định nghĩa sẵn (ví dụ thông qua hàm Lambda `CheckDirect`), thực hiện khớp chính xác hoặc tra cứu từ đồng nghĩa để giải quyết các trường hợp đơn giản ngay từ đầu mà không cần gọi mô hình ngôn ngữ lớn.
2. **Kích hoạt AI Agent (Agentic Invocation):** Chỉ được kích hoạt khi bước tra cứu trực tiếp không thành công. Coding Agent trên Amazon Bedrock AgentCore tiến hành phân tích sâu hơn, tìm kiếm các ứng viên trong từ điển và gọi các công cụ MCP để truy xuất siêu dữ liệu nghiên cứu khi cần phân biệt các lựa chọn phức tạp.
3. **Định tuyến theo điểm số tin cậy (Route on Confidence Score):** Các quyết định xử lý được phân loại dựa trên điểm tự tin của agent:
  - **Từ 0,90 trở lên:** Tự động hóa quá trình xử lý và mã hóa thuật ngữ.
  - **Từ 0,70 đến dưới 0,90:** Chuyển giao cho người kiểm duyệt (human-in-the-loop).
  - **Dưới 0,70:** Giữ trạng thái mở để tiếp tục xem xét.
4. **Ghi nhận kết quả (Outcome Persistence):** Trước khi ghi dữ liệu (thông qua hàm Lambda `WriteBack`), hệ thống xác thực mã được chọn có tồn tại trong từ điển, sau đó lưu trữ cấu trúc cây phân cấp kèm theo lời giải thích rõ ràng về cơ sở lý luận của quyết định.

## Điểm nổi bật về định tuyến và ngữ cảnh

Một ưu điểm chính của kiến trúc này là định tuyến dựa trên độ tự tin của agent thay vì chỉ dựa thuần túy vào độ tương đồng embedding thô:

- `"migrane"` có độ tương đồng embedding chỉ **0,37** nhưng độ tự tin của agent đạt **0,97**, trong khi `"flutters in my chest sometimes"` có độ tương đồng **0,65** nhưng độ tự tin chỉ **0,75** — nghĩa là chỉ dựa vào độ tương đồng thô sẽ xếp sai thứ tự hai trường hợp này.
- Cùng một thuật ngữ `"cramps"` được mã hóa thành `"muscle spasms"` (**0,92**, tự động mã hóa) trong nghiên cứu ung thư, và thành `"abdominal pain"` (**0,85**, chuyển người kiểm duyệt) trong nghiên cứu trào ngược axit, nhờ agent đọc mô tả nghiên cứu qua MCP.

## Bài học rút ra và lưu ý thiết kế

- Không dùng cho lâm sàng: Mẫu này chỉ mang tính minh họa; cần được kiểm chứng trên các bộ dữ liệu chuẩn (ground-truth) để đo lường độ chính xác và tỷ lệ tự động mã hóa sai trước khi triển khai thực tế.
- Biến động điểm tự tin giữa các lần chạy: Điểm tự tin có thể dao động giữa các lần chạy (ví dụ trường hợp `"cramps"` trong nghiên cứu ung thư dao động từ 0,75 đến 0,92 qua sáu lần chạy — 2 lần tự động mã hóa, 4 lần chuyển duyệt — mặc dù mã được chọn không thay đổi). Việc kiểm thử nên đánh giá chính mã được chọn và cân nhắc đặt ngưỡng có biên độ dưới `0,90`.
- Điểm nghẽn ở bước truy xuất: Agent chỉ có thể chọn từ các ứng viên được bước truy xuất đưa ra; ví dụ `"Palpitations"` xếp hạng 19 nên không bao giờ được xem xét. Khuyến nghị sử dụng tìm kiếm lai (hybrid search).
- Bản quyền, tuân thủ và chi phí: MedDRA và WHODrug là các từ điển có bản quyền yêu cầu đăng ký sử dụng, và dữ liệu sức khỏe yêu cầu ký BAA đối với các dịch vụ AWS đủ điều kiện HIPAA. Yếu tố chi phí lớn nhất là cụm Aurora Serverless v2 (tối thiểu `0,5 ACU`, tính phí ngay cả khi nhàn rỗi; bài viết không nêu tổng chi phí cụ thể).
- Giới hạn phạm vi: Mô hình workflow có cấu trúc chặt chẽ này không phù hợp cho các cuộc hội thoại mở nơi agent phải tự do quyết định bước tiếp theo.

Góc nhìn cá nhân: đây là một mẫu kiến trúc gọn gàng — giao phần phán đoán theo ngữ cảnh cho agent trong khi vẫn giữ chặt thứ tự thực thi, các ngưỡng quyết định và dấu vết kiểm toán dưới sự kiểm soát của workflow.

![Kiến trúc Mã hóa Y tế tự động với AWS Step Functions và Amazon Bedrock AgentCore](https://nqanhpham.github.io/Pham-Nguyen-Quynh-Anh-Internship-Report/3-blogsposted/3.1-blog1/AmazonBedrockAgentCore.png)

- **Nguồn:** Automate medical coding with Step Functions and Amazon Bedrock AgentCore — Sachin Doshi, Andrei Maksimov, Rostislav Markov, AWS Architecture Blog (21/10/2026): https://aws.amazon.com/blogs/architecture/automate-medical-coding-with-step-functions-and-amazon-bedrock-agentcore/

`#AWS` `#FCAJ` `#AmazonBedrock` `#AgentCore` `#StepFunctions` `#GenerativeAI` `#AIAgents` `#MedicalCoding`