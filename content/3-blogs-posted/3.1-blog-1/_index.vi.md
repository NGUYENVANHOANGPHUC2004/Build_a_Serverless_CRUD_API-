---
title: "Blog 1: Security & IAM Best Practices"
linkTitle: "3.1 Blog 1: Security & IAM Best Practices"
weight: 1
---

Bài viết mở đầu bằng việc phân tích rủi ro khi gắn quyền quản trị rộng như AdministratorAccess hoặc AmazonDynamoDBFullAccess cho hàm Lambda. Nếu hàm bị khai thác hoặc mã nguồn có lỗi, kẻ tấn công hoặc chính sai sót của lập trình viên có thể đọc, sửa, xóa mọi bảng và thậm chí tác động đến các dịch vụ khác trong tài khoản. Vì vậy, việc cấp quyền vượt quá nhu cầu thực tế là rủi ro bảo mật lớn.

Phần tiếp theo giải thích cơ chế hoạt động của IAM Execution Role. Trust Policy cho phép dịch vụ Lambda đảm nhận role, còn Identity-based Policy quy định những gì role đó được làm. Policy chỉ giới hạn đúng 5 hành động là GetItem, PutItem, UpdateItem, DeleteItem và Scan, áp dụng trên đúng ARN của một bảng duy nhất thay vì dùng ký tự đại diện cho toàn bộ tài nguyên.

Phần cuối phân tích một tình huống lỗi thực tế: AccessDeniedException xuất hiện khi policy thiếu quyền dynamodb:Scan lúc liệt kê dữ liệu. Bài trình bày quy trình đọc thông báo lỗi, xác định hành động bị thiếu, bổ sung đúng quyền cần thiết rồi kiểm thử lại. Qua đó, người đọc thấy cách thu hẹp quyền hạn một cách an toàn mà vẫn giữ hệ thống hoạt động ổn định.

