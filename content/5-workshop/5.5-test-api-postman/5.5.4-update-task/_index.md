---
title: "Update Task (PATCH)"
linkTitle: "5.5.4 Update Task (PATCH)"
weight: 4
---

In task (PATCH), paste the URL: https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

In the body section, choose raw → JSON

| Body |
|---|
| `{ "id": "e5835126-3b0e-4b3f-94b3-601cb57155ef", "name": "wash car", "completed": true}` |

→Correct result: 200 OK, the completed field changes to true.

![PATCH result](/images/aws-report/workshop-26.png)



