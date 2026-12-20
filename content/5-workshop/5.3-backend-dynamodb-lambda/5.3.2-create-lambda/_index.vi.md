---
title: "Tạo hàm Lambda và cấp quyền"
linkTitle: "5.3.2 Tạo hàm Lambda và cấp quyền"
weight: 2
---

![Tạo hàm Lambda](/images/aws-report/workshop-11.png)

Sau đó bấm Create Function

![Create Function](/images/aws-report/workshop-12.png)

Cấp quyền truy cập DynamoDB

Trong hàm, vào tab Configuration → Permissions.

![Configuration → Permissions](/images/aws-report/workshop-13.png)

Chọn vào Execution role để chuyển sang IAM

Add permissions → Attach policies, gõ AmazonDynamoDBFullAccess vào ô tìm kiếm rồi tick

→Sau đó bấm Add permissions để cấp quyền cho policy

![Add permissions](/images/aws-report/workshop-14.png)



