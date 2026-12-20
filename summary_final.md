# Building a CRUD API with AWS Lambda and DynamoDB – Technical Summary

- **Tên nhóm:** UTE K22
- **Thành viên:** Nguyễn Văn Hoàng Phúc
- **Ngày:** 04/03/2004

---

## Problem Statement

### Bối cảnh

Hầu hết ứng dụng web và mobile đều cần backend để tạo, đọc, cập nhật và xóa dữ liệu (CRUD). Cách truyền thống là thuê và vận hành máy chủ (EC2 hoặc VPS) chạy 24/7, kèm cơ sở dữ liệu cần cài đặt, vá lỗi và sao lưu.

### Vấn đề

- Máy chủ chạy liên tục nên vẫn tốn tiền khi không có người dùng.
- Phải tự lo việc mở rộng (scale) khi lượng truy cập tăng đột biến.
- Tốn công vận hành: cập nhật hệ điều hành, bảo mật, giám sát, sao lưu.
- Với dự án nhỏ, sinh viên hoặc MVP, chi phí và công sức vận hành lớn hơn nhiều so với giá trị mang lại.

### Mục tiêu

- Xây dựng REST API hoàn chỉnh cho 4 thao tác Create, Read, Update, Delete.
- Không phải quản lý máy chủ (serverless).
- Tự động mở rộng và chỉ trả tiền theo mức sử dụng thực tế.
- Chi phí cho môi trường demo gần như bằng 0.

---

## Proposed Solution

### Tổng quan giải pháp

Dùng kiến trúc serverless trên AWS: **Amazon API Gateway** nhận request HTTP, chuyển đến **AWS Lambda** để xử lý logic CRUD, và Lambda đọc/ghi dữ liệu vào **Amazon DynamoDB** (cơ sở dữ liệu NoSQL được quản lý hoàn toàn). Quyền truy cập được kiểm soát bằng **IAM Role** theo nguyên tắc quyền tối thiểu, log được thu thập qua **Amazon CloudWatch**.

### Kiến trúc hệ thống

| Thành phần | Dịch vụ | Vai trò |
|------------|---------|---------|
| Cổng API | Amazon API Gateway (HTTP API) | Nhận request, định tuyến đến Lambda, xử lý CORS |
| Xử lý logic | AWS Lambda (Node.js hoặc Python) | Thực thi code CRUD, không cần máy chủ |
| Cơ sở dữ liệu | Amazon DynamoDB (on-demand) | Lưu trữ dữ liệu dạng key-value / document |
| Phân quyền | AWS IAM | Chỉ cấp cho Lambda đúng quyền trên bảng DynamoDB |
| Giám sát | Amazon CloudWatch | Ghi log, theo dõi lỗi và độ trễ |

### Thiết kế API

Bảng `Items` có partition key là `id` (String).

| Thao tác | Method | Đường dẫn | Thao tác DynamoDB |
|----------|--------|-----------|-------------------|
| Create | POST | `/items` | `PutItem` |
| Read (danh sách) | GET | `/items` | `Scan` |
| Read (một mục) | GET | `/items/{id}` | `GetItem` |
| Update | PUT | `/items/{id}` | `UpdateItem` |
| Delete | DELETE | `/items/{id}` | `DeleteItem` |

Ví dụ một bản ghi:

```json
{
  "id": "a1b2c3",
  "name": "Sản phẩm A",
  "price": 120000,
  "createdAt": "2026-12-08T10:00:00Z"
}
```

### Lý do chọn giải pháp

- Không cần quản lý máy chủ, giảm hẳn công sức vận hành.
- Tự động mở rộng từ 0 lên hàng nghìn request mà không cần cấu hình thêm.
- Trả tiền theo lượng dùng, phù hợp với dự án nhỏ và lưu lượng không đều.
- DynamoDB có độ trễ thấp và miễn phí 25 GB lưu trữ, đủ cho dự án demo.

### Giới hạn

- `Scan` đọc toàn bộ bảng nên chỉ phù hợp với dữ liệu nhỏ; dữ liệu lớn cần phân trang hoặc dùng `Query` với index.
- Lambda có độ trễ khởi động nguội (cold start) ở những request đầu tiên.
- Các truy vấn phức tạp (join, tìm kiếm toàn văn) cần thêm index hoặc dịch vụ khác.

---

## End-to-End Workflow

```text
Client -> API Gateway -> Lambda -> DynamoDB
```

1. **Client gửi request**: web, mobile hoặc Postman gọi HTTPS đến endpoint của API Gateway (ví dụ `POST /items`).
2. **API Gateway tiếp nhận**: kiểm tra route, xử lý CORS, rồi chuyển request thành event gửi tới Lambda.
3. **Lambda xử lý**: đọc method và đường dẫn, kiểm tra dữ liệu đầu vào, rồi gọi thao tác DynamoDB tương ứng bằng AWS SDK.
4. **DynamoDB lưu hoặc trả dữ liệu**: thực hiện `PutItem`, `GetItem`, `UpdateItem`, `DeleteItem` hoặc `Scan` và trả kết quả về cho Lambda.
5. **Lambda trả phản hồi**: đóng gói kết quả thành JSON kèm mã HTTP (200, 201, 400, 404, 500), đi qua API Gateway về client.
6. **Giám sát**: Lambda và API Gateway tự ghi log vào CloudWatch.

---

## Additional (Optional)

- **Bảo mật:** thêm xác thực bằng Amazon Cognito hoặc API key; giới hạn tốc độ (throttling) trên API Gateway.
- **Hướng phát triển:** phân trang, thêm Global Secondary Index để tìm theo trường khác, thêm CI/CD và frontend (S3 + CloudFront).
- **Rủi ro:** cold start gây chậm (có thể dùng provisioned concurrency); chi phí phát sinh ngoài ý muốn (đặt AWS Budgets để cảnh báo).

---

## Cost

### Giả định

- Region US East (N. Virginia), giá niêm yết của AWS.
- 1 triệu request mỗi tháng: 30% ghi, 70% đọc.
- Lambda 256 MB, thời gian chạy trung bình 100 ms.
- Dữ liệu khoảng 1 GB; mỗi lần đọc dưới 4 KB, mỗi lần ghi dưới 1 KB.

### Chi phí ước tính mỗi tháng (chưa tính gói miễn phí)

| Hạng mục | Cách tính | Thành tiền |
|----------|-----------|------------|
| Lambda – request | 1 triệu × $0.20 | $0.20 |
| Lambda – thời gian chạy | 25.000 GB-giây × $0.0000166667 | $0.42 |
| DynamoDB – ghi | 0,3 triệu × $0.625 | $0.19 |
| DynamoDB – đọc | 0,7 triệu × $0.125 | $0.09 |
| DynamoDB – lưu trữ | 1 GB (trong 25 GB miễn phí) | $0.00 |
| API Gateway (HTTP API) | 1 triệu × $1.00 | $1.00 |
| **Tổng** | | **khoảng $1.89** |

Với tài khoản AWS mới, Lambda, lưu trữ DynamoDB và API Gateway nằm trong hạn mức miễn phí, nên chi phí thực tế chỉ còn khoảng **$0.28 mỗi tháng** (phần đọc/ghi DynamoDB).

### Ghi chú

- Chưa tính phí log CloudWatch, truyền dữ liệu ra Internet và các dịch vụ tùy chọn (Cognito, S3, CloudFront).
- Giá thay đổi theo Region và thời điểm; nên kiểm tra lại bằng AWS Pricing Calculator.
- Nguồn giá: [Lambda](https://aws.amazon.com/lambda/pricing/), [DynamoDB](https://aws.amazon.com/dynamodb/pricing/on-demand), [API Gateway](https://aws.amazon.com/api-gateway/pricing/).
