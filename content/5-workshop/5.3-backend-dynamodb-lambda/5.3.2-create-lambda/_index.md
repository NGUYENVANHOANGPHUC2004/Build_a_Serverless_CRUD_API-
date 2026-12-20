---
title: "Create a Lambda function and grant permissions"
linkTitle: "5.3.2 Create a Lambda function and grant permissions"
weight: 2
---

![Create a Lambda function](/images/aws-report/workshop-11.png)

Then click Create Function

![Create Function](/images/aws-report/workshop-12.png)

Grant DynamoDB access

In the function, go to the Configuration → Permissions tab.

![Configuration → Permissions](/images/aws-report/workshop-13.png)

Choose the Execution role to go to IAM

Add permissions → Attach policies, type AmazonDynamoDBFullAccess in the search box, then tick it

→Then click Add permissions to attach the policy

![Add permissions](/images/aws-report/workshop-14.png)


