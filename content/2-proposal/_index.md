---
title: "Proposal"
linkTitle: "2. Proposal"
weight: 2
---

# Build a Serverless CRUD API with API Gateway, Lambda, and DynamoDB

## Executive Summary

The project Building a CRUD API with API Gateway, AWS Lambda, and DynamoDB presents a solution for designing, implementing, and testing a Backend API system using a Serverless architecture on the AWS cloud platform. It performs the four basic data operations (Create, Read, Update, Delete) for the Tasks resource.

The system combines Amazon API Gateway (HTTP API) to receive and route HTTPS requests, AWS Lambda (Python 3.12) to handle business logic and access data through the boto3 SDK, and Amazon DynamoDB as a high-performance NoSQL database. Access between services is tightly controlled according to the Least Privilege principle through AWS IAM, with Amazon CloudWatch for monitoring and log tracing.

## Problem Statement

### Current Problem

In traditional Backend development, building and maintaining an API service often requires configuring virtual servers (such as Amazon EC2), setting up the runtime environment, managing resource scaling as traffic changes, and maintaining infrastructure continuously even when the system receives few or no requests. This increases operational complexity and can waste costs for experiments, learning projects, or services with inconsistent traffic.

### Solution

The project addresses these problems by building a complete Serverless CRUD API system for the Items resource using Amazon API Gateway (HTTP API), AWS Lambda (Python 3.12 + boto3), and Amazon DynamoDB.

### Benefits

The system improves cost and operational efficiency because it does not require continuously maintained servers and uses AWS Free Tier allowances to keep costs at $0.00 during implementation. The Serverless architecture can also scale automatically with actual traffic, while AWS IAM helps secure permissions and CloudWatch Logs supports monitoring and troubleshooting. This provides a foundation for adding features such as user authentication, traffic control, and integration with a production application interface.

## Solution Architecture

The system is designed as an event-driven Serverless architecture within the AWS Cloud environment, with clear separation between the request reception layer, business logic processing layer, and storage layer:

![Architecture diagram](/images/aws-report/architecture.png)

## Technical Implementation

Implementation begins with designing the DynamoDB database. The team creates a Tasks table with `id` as the Partition Key and configures additional keys or suitable attributes, such as `timestamp` if a sort key is used, or other extended data fields. This design keeps records clear and consistent across read and write operations.

Next, the team builds the AWS Lambda function in Python 3.12. The source code uses boto3 and separates the flow for each HTTP method. `POST /tasks` creates a record in the Tasks table. `GET /tasks` lists records, and `GET /tasks/{id}` retrieves a task by its id. `PUT /tasks/{id}` updates fields of an existing task, while `DELETE /tasks/{id}` removes a record from the table by id.

For permissions, the team creates an Execution Role for Lambda with a least-privilege policy on the Tasks table, avoiding overly broad global permissions. During this work, the team also resolves permission errors, such as a missing `dynamodb:Scan` permission when listing data.

The team then configures routes in API Gateway as an HTTP API and integrates them directly with the Lambda function. Routes for POST, GET, PUT, and DELETE are created, then tested end to end with PowerShell, curl, or Postman to ensure the full flow works correctly.

Finally, the team monitors execution logs in CloudWatch Logs whenever data errors or request syntax errors occur.

## Timeline and Implementation Plan

| Phase | Main Work Items | Deliverables and Milestones |
|---|---|---|
| Phase 1: Initiation & Design | Define the CRUD API problem, design the Serverless architecture and DynamoDB table structure (Tasks) | Architecture design & system flow diagram |
| Phase 2: Lambda & IAM Development | Write the Python 3.12 Lambda function (boto3), configure the IAM Execution Role according to Least Privilege | Completed Lambda function & properly permissioned IAM Role |
| Phase 3: API Gateway Integration & Testing | Configure HTTP API routes (POST, GET, PUT, DELETE), test with PowerShell/curl/Postman, debug through CloudWatch Logs | Stable API, all 4 CRUD operations successfully tested |
| Phase 4: Cost Control & Cleanup | Review AWS Billing, confirm the $0.00 charge, and clean up resources after testing is complete | Screenshot confirming $0.00 cost & clean environment |

## Budget Estimate

The system uses AWS Free Tier allowances, lightweight testing, and resource cleanup after completion to keep the target cost at $0.00.

## Risk Assessment

| Risk | Severity | Mitigation |
|---|---|---|
| AWS charges incurred | Medium | Monitor Billing, avoid continuously running background resources, delete resources after testing |
| IAM permission errors | Medium | Grant only the required permissions (GetItem, PutItem, UpdateItem, DeleteItem, Scan) on the correct Items table ARN |
| DynamoDB key / data type errors | Medium | Carefully check keys (id, timestamp) and convert data types (Decimal) before calling boto3 |
| Test syntax errors (PowerShell/CLI) | Low | Standardize the JSON payload and check CloudWatch Logs when errors occur |

### Expected Outcomes

- Fully functional API: Complete the 4 POST, GET, PUT, DELETE operations for the Tasks resource through HTTP API, Lambda, and DynamoDB.
- Secure and observable: Clearly scoped IAM permissions and transparent monitoring of execution logs in CloudWatch.
- Optimized cost ($0.00): Operate within safe allowances and clean up resources after testing.

