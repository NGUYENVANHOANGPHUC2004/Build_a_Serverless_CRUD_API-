---
title: "Delete Task (DELETE)"
linkTitle: "5.5.5 Delete Task (DELETE)"
weight: 5
---

In task (DELETE), paste the URL: https://vao05eh9c8.execute-api.us-east-1.amazonaws.com/production/task

In the body section, choose raw → JSON

| Body |
|---|
| `{ "id": "e5835126-3b0e-4b3f-94b3-601cb57155ef"}` |

→The correct result is 200 OK with {"message": "Deleted"}. Call Fetch Task again to confirm that the task was deleted.

![DELETE result](/images/aws-report/workshop-27.png)
