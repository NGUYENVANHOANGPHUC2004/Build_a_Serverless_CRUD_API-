---
title: "Xóa Task (DELETE)"
linkTitle: "5.5.5 Xóa Task (DELETE)"
weight: 5
---

Ở task(DELETE) dán link:https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

Ở phần body chọn raw →JSON

| Body |
|---|
| `{ "id": "e5835126-3b0e-4b3f-94b3-601cb57155ef"}` |

→Kết quả đúng: 200 OK với {"message": "Deleted"}. Gọi lại Fetch Task để xác nhận task đã bị xóa.

![Kết quả DELETE](/images/aws-report/workshop-27.png)
