---
title: "Blog 2: Troubleshooting & Debugging"
linkTitle: "3.2 Blog 2: Troubleshooting & Debugging"
weight: 2
---

Bài viết giới thiệu ba nhóm lỗi điển hình mà nhóm gặp trong quá trình triển khai. Nhóm đầu tiên là lỗi xung đột khóa dữ liệu, xảy ra khi lệnh put_item thiếu Partition Key hoặc Sort Key (như timestamp) so với định nghĩa của bảng, khiến DynamoDB từ chối ghi bản ghi. Nhóm thứ hai là lỗi chuyển đổi kiểu dữ liệu, do Python và JSON dùng kiểu số thực float trong khi DynamoDB SDK (boto3) bắt buộc dùng kiểu Decimal.

Nhóm lỗi thứ ba đến từ công cụ kiểm thử trên Windows. curl.exe và Invoke-RestMethod trong PowerShell xử lý dấu ngoặc kép và payload JSON theo cách khác nhau, nên cùng một nội dung có thể chạy được ở công cụ này nhưng lỗi ở công cụ kia. Bài viết nêu cách nhận biết sự khác biệt này và cách gửi payload đúng định dạng cho từng công cụ.

Phần cuối hướng dẫn đọc log trên Amazon CloudWatch Logs để truy vết nhanh nguyên nhân. Từ mã lỗi HTTP 4xx hoặc 5xx mà client nhận được, người triển khai có thể tìm đúng log stream của Lambda, xác định dòng lỗi và phân biệt lỗi do request hay lỗi trong mã xử lý. Nhờ đó, thời gian gỡ lỗi được rút ngắn đáng kể.

