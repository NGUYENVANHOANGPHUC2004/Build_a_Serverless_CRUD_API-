---
title: "Tạo Task (POST)"
linkTitle: "5.5.3 Tạo Task (POST)"
weight: 3
---

Ở task(POST) dán link:https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

Ở phần body chọn raw→JSON

| Body |
|---|
| `{ "name": "do dishes", "completed": false}` |

→Kết quả đúng: 201 Created, response có id, name, completed.

![Kết quả POST](/images/aws-report/workshop-25.png)



