---
title: "Xóa IAM role và policy"
linkTitle: "5.6.4 Xóa IAM role và policy"
weight: 4
---

## Xóa execution role của Lambda

Vào dịch vụ IAM → Roles.

Tìm role có tên dạng TaskCRUDHandler-role-xxxxxxxx → tick chọn → Delete.

Gõ tên role vào ô xác nhận → Delete.

![Xóa execution role](/images/aws-report/workshop-31.png)

## Xóa policy ghi log do Lambda tạo kèm

Vào IAM → Policies, ở bộ lọc Filter by Type chọn Customer managed.

Tìm policy AWSLambdaBasicExecutionRole-xxxxxxxx → tick chọn → Actions → Delete.

Gõ tên policy vào ô xác nhận → Delete.

![Xóa policy](/images/aws-report/workshop-32.png)
