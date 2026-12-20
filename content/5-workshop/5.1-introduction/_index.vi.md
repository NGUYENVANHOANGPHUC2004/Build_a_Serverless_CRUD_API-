---
title: "Giới thiệu"
linkTitle: "5.1 Giới thiệu"
weight: 1
---


Trong workshop này, chúng ta xây dựng một CRUD API quản lý công việc (Task) theo kiến trúc serverless trên AWS, gồm các thành phần:

- Amazon API Gateway (HTTP API): nhận request HTTP từ client và chuyển đến Lambda.
- AWS Lambda: chạy code xử lý Create, Read, Update, Delete mà không cần quản lý máy chủ.
- Amazon DynamoDB: cơ sở dữ liệu NoSQL lưu các task.
- AWS IAM: cấp quyền để Lambda truy cập DynamoDB.
- Amazon CloudWatch Logs: ghi log để theo dõi và gỡ lỗi.
- Postman: kiểm thử API.

## Tổng quan về workshop

### Luồng hoạt động

![Luồng hoạt động của workshop](/images/aws-report/workshop-01.png)

### Các route của API

| Method | Route | Chức năng |
|---|---|---|
| POST | /task | Tạo task mới |
| GET | /task | Lấy danh sách task |
| GET | /task/{id} | Lấy 1 task theo id |
| PATCH | /task/{id} | Cập nhật task |
| DELETE | /task/{id} | Xóa task |



