---
title: "Cập nhật Task (PATCH)"
linkTitle: "5.5.4 Cập nhật Task (PATCH)"
weight: 4
---

Ở task(PATCH) dán link:https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

Ở phần body chọn raw →JSON

| Body |
|---|
| `{ "id": "e5835126-3b0e-4b3f-94b3-601cb57155ef", "name": "wash car", "completed": true}` |

→Kết quả đúng: 200 OK, trường completed đổi thành true.

![Kết quả PATCH](/images/aws-report/workshop-26.png)




