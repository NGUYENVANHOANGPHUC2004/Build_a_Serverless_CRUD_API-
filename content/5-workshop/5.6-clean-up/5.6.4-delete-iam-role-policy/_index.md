---
title: "Delete the IAM role and policy"
linkTitle: "5.6.4 Delete the IAM role and policy"
weight: 4
---

## Delete the Lambda execution role

Go to the IAM service → Roles.

Find a role with a name in the form TaskCRUDHandler-role-xxxxxxxx → select it → Delete.

Type the role name in the confirmation box → Delete.

![Delete execution role](/images/aws-report/workshop-31.png)

## Delete the logging policy created with Lambda

Go to IAM → Policies, and choose Customer managed in the Filter by Type filter.

Find the AWSLambdaBasicExecutionRole-xxxxxxxx policy → select it → Actions → Delete.

Type the policy name in the confirmation box → Delete.

![Delete policy](/images/aws-report/workshop-32.png)
