---
title: "Blog 1: Security & IAM Best Practices"
linkTitle: "3.1 Blog 1: Security & IAM Best Practices"
weight: 1
---

The article opens by analyzing the risks of attaching broad administrative permissions, such as AdministratorAccess or AmazonDynamoDBFullAccess, to a Lambda function. If the function is exploited or the source code has a defect, an attacker—or a programming mistake—could read, modify, or delete every table and even affect other services in the account. Granting more permissions than necessary is therefore a major security risk.

The next section explains how an IAM Execution Role works. The Trust Policy allows the Lambda service to assume the role, while the identity-based policy defines what the role is allowed to do. The policy is limited to exactly five actions—GetItem, PutItem, UpdateItem, DeleteItem, and Scan—and applies to the ARN of one specific table instead of using a wildcard for all resources.

The final section analyzes a real error scenario: an AccessDeniedException appears when the policy lacks dynamodb:Scan permission during data listing. The article presents a process for reading the error message, identifying the missing action, adding only the required permission, and testing again. This shows readers how to narrow permissions safely while keeping the system working reliably.

