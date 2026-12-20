---
title: "Create Task (POST)"
linkTitle: "5.5.3 Create Task (POST)"
weight: 3
---

In task (POST), paste the URL: https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

In the body section, choose raw → JSON

| Body |
|---|
| `{ "name": "do dishes", "completed": false}` |

→Correct result: 201 Created, the response contains id, name, completed.

![POST result](/images/aws-report/workshop-25.png)


