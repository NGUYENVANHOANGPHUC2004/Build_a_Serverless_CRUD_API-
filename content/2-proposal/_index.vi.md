---
title: "Đề xuất dự án"
linkTitle: "2. Đề xuất dự án"
weight: 2
---

# Build a Serverless CRUD API with API Gateway, Lambda, and DynamoDB

## Tóm tắt điều hành

Đề tài Building a CRUD API with API Gatewa,AWS Lambda and DynamoDB trình bày giải pháp thiết kế, triển khai và kiểm thử một hệ thống Backend API theo kiến trúc Serverless trên nền tảng điện toán đám mây AWS nhằm thực hiện đầy đủ 4 thao tác dữ liệu cơ bản (Create, Read, Update, Delete) cho tài nguyên Tasks.

Hệ thống kết hợp Amazon API Gateway (HTTP API) để tiếp nhận và định tuyến request HTTPS, AWS Lambda (Python 3.12) để xử lý logic nghiệp vụ và tương tác dữ liệu qua SDK boto3, cùng Amazon DynamoDB làm cơ sở dữ liệu NoSQL hiệu năng cao. Quyền truy cập giữa các dịch vụ được kiểm soát chặt chẽ theo nguyên tắc Least Privilege thông qua AWS IAM, kết hợp Amazon CloudWatch phục vụ giám sát và truy vết log.

## Tuyên bố vấn đề

### Vấn đề hiện tại

Trong mô hình phát triển Backend truyền thống, việc xây dựng và duy trì một dịch vụ API thường đòi hỏi cấu hình máy chủ ảo (như Amazon EC2), thiết lập môi trường chạy, quản lý khả năng mở rộng tài nguyên khi lưu lượng thay đổi và duy trì hạ tầng liên tục ngay cả khi hệ thống ít hoặc không có yêu cầu truy cập. Điều này làm tăng độ phức tạp vận hành và dễ gây lãng phí chi phí đối với các bài toán thử nghiệm, dự án học tập hoặc dịch vụ có lưu lượng không ổn định.

### Giải pháp

Đề tài giải quyết các vấn đề trên bằng cách xây dựng một hệ thống Serverless CRUD API hoàn chỉnh cho tài nguyên Items dựa trên sự kết hợp giữa Amazon API Gateway (HTTP API), AWS Lambda (Python 3.12 + boto3) và Amazon DynamoDB

### Lợi ích

Hệ thống mang lại hiệu quả về chi phí và vận hành nhờ không cần duy trì máy chủ liên tục, tận dụng hạn mức miễn phí của AWS để kiểm soát chi phí ở mức $0.00 trong quá trình thực hiện. Đồng thời, kiến trúc Serverless cho phép tự động mở rộng theo lưu lượng truy cập thực tế, kết hợp với AWS IAM để đảm bảo an toàn phân quyền và CloudWatch Logs để giám sát, xử lý sự cố. Đây cũng là nền tảng thuận lợi để phát triển thêm các tính năng như xác thực người dùng, kiểm soát lưu lượng và tích hợp giao diện ứng dụng thực tế.

## Kiến trúc giải pháp

Hệ thống được thiết kế theo mô hình hướng sự kiện (Event-driven Serverless) bên trong môi trường AWS Cloud, tách biệt rõ ràng giữa tầng tiếp nhận request, tầng xử lý logic nghiệp vụ và tầng lưu trữ dữ liệu:

![Sơ đồ kiến trúc](/images/aws-report/architecture.png)

## Triển khai kĩ thuật

Quá trình triển khai bắt đầu từ việc thiết kế cơ sở dữ liệu DynamoDB. Nhóm tạo bảng Tasks với Partition Key là id, đồng thời cấu hình thêm khóa hoặc thuộc tính phù hợp, chẳng hạn timestamp nếu dùng sort key hoặc các trường dữ liệu mở rộng. Cách thiết kế này giúp cấu trúc bản ghi rõ ràng và nhất quán giữa các thao tác đọc và ghi.

Tiếp theo, nhóm xây dựng hàm xử lý trên AWS Lambda bằng Python 3.12. Mã nguồn sử dụng thư viện boto3 và tách biệt luồng xử lý cho từng phương thức HTTP. Phương thức POST /tasks tạo mới một bản ghi trong bảng Tasks. Hai phương thức GET /tasks và GET /tasks/{id} lấy danh sách bản ghi hoặc truy xuất chi tiết một task theo id. Phương thức PUT /tasks/{id} cập nhật các trường dữ liệu của task hiện có, còn DELETE /tasks/{id} xóa bản ghi khỏi bảng theo id.

Về phân quyền, nhóm tạo Execution Role cho Lambda với chính sách quyền tối thiểu trên bảng Tasks, tránh cấp quyền toàn cục quá rộng. Trong quá trình này, nhóm cũng xử lý triệt để các lỗi phân quyền phát sinh, điển hình là lỗi thiếu quyền dynamodb:Scan khi liệt kê dữ liệu.

Sau đó, nhóm cấu hình định tuyến trên API Gateway dạng HTTP API, tích hợp trực tiếp với hàm Lambda. Các route tương ứng với POST, GET, PUT và DELETE được tạo đầy đủ, rồi kiểm thử end-to-end bằng PowerShell, curl hoặc Postman để đảm bảo toàn bộ luồng hoạt động đúng.

Cuối cùng, nhóm theo dõi log thực thi trên CloudWatch Logs mỗi khi phát sinh lỗi dữ liệu hoặc lỗi cú pháp request.

## Lộ trình và hướng triển khai

| Giai đoạn | Hạng mục công việc chính | Sản phẩm và mốc bàn giao |
|---|---|---|
| Giai đoạn 1: Khởi tạo & Thiết kế | Xác định bài toán CRUD API, thiết kế kiến trúc Serverless và cấu trúc bảng DynamoDB (Tasks) | Bản thiết kế kiến trúc & sơ đồ luồng hệ thống |
| Giai đoạn 2: Xây dựng Lambda & IAM | Viết hàm Lambda Python 3.12 (boto3), cấu hình IAM Execution Role theo Least Privilege | Hàm Lambda hoàn chỉnh & IAM Role phân quyền chuẩn |
| Giai đoạn 3: Kết nối API Gateway & Kiểm thử | Cấu hình HTTP API routes (POST, GET, PUT, DELETE), kiểm thử bằng PowerShell/curl/Postman, gỡ lỗi qua CloudWatch Logs | API hoạt động ổn định, kiểm thử thành công 4 thao tác CRUD |
| Giai đoạn 4: Kiểm soát chi phí & Dọn dẹp | Kiểm tra hóa đơn AWS Billing, xác nhận mức phí $0.00 và dọn dẹp tài nguyên sau khi hoàn tất kiểm thử | Ảnh chụp xác nhận chi phí $0.00 & môi trường sạch |

## Ước tính ngân sách

Hệ thống tận dụng hạn mức AWS Free Tier, kiểm thử gọn nhẹ và dọn dẹp tài nguyên sau khi hoàn tất để giữ chi phí mục tiêu ở mức $0.00.

## Đánh giá rủi ro

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Phát sinh phí AWS | Trung bình | Theo dõi Billing, tránh tài nguyên chạy nền liên tục, xóa tài nguyên sau khi test |
| Lỗi quyền IAM | Trung bình | Cấp đúng quyền tối thiểu (GetItem, PutItem, UpdateItem, DeleteItem, Scan) trên đúng ARN bảng Items |
| Lỗi khóa / kiểu dữ liệu DynamoDB | Trung bình | Kiểm tra kỹ khóa (id, timestamp) và ép kiểu dữ liệu (Decimal) trước khi gọi boto3 |
| Sai cú pháp test (PowerShell/CLI) | Thấp | Chuẩn hóa JSON payload và kiểm tra log trên CloudWatch Logs khi có lỗi |

### Kết quả kỳ vọng

- API hoạt động đầy đủ: Hoàn thiện 4 thao tác POST, GET, PUT, DELETE cho tài nguyên Tasks qua HTTP API, Lambda và DynamoDB.
- Bảo mật & dễ giám sát: Phân quyền IAM rõ ràng, theo dõi log thực thi minh bạch trên CloudWatch.
- Chi phí tối ưu ($0.00): Vận hành trong hạn mức an toàn và dọn dẹp tài nguyên sau khi kiểm thử.

