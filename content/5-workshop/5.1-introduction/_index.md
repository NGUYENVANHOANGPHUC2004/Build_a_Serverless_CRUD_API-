---
title: "Introduction"
linkTitle: "5.1 Introduction"
weight: 1
---


In this workshop, we build a Task management CRUD API using a serverless architecture on AWS. It consists of the following components:

- Amazon API Gateway (HTTP API): receives HTTP requests from the client and forwards them to Lambda.
- AWS Lambda: runs code for Create, Read, Update, and Delete without managing servers.
- Amazon DynamoDB: a NoSQL database that stores tasks.
- AWS IAM: grants Lambda permission to access DynamoDB.
- Amazon CloudWatch Logs: records logs for monitoring and debugging.
- Postman: used to test the API.

## Workshop overview

### Request flow

![Workshop request flow](/images/aws-report/workshop-01.png)

### API routes

| Method | Route | Function |
|---|---|---|
| POST | /task | Create a new task |
| GET | /task | Get the task list |
| GET | /task/{id} | Get one task by id |
| PATCH | /task/{id} | Update a task |
| DELETE | /task/{id} | Delete a task |



