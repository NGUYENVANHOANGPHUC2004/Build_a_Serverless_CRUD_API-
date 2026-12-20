---
title: "Blog 2: Troubleshooting & Debugging"
linkTitle: "3.2 Blog 2: Troubleshooting & Debugging"
weight: 2
---

The article introduces three common groups of errors the team encountered during implementation. The first is a data key conflict, which occurs when a put_item call omits the Partition Key or Sort Key (such as timestamp) required by the table definition, causing DynamoDB to reject the write. The second is a data type conversion error: Python and JSON use the float type for decimal numbers, while the DynamoDB SDK (boto3) requires Decimal.

The third group of errors comes from testing tools on Windows. curl.exe and PowerShell's Invoke-RestMethod handle quotation marks and JSON payloads differently, so the same content may work in one tool and fail in the other. The article explains how to recognize this difference and send a correctly formatted payload with each tool.

The final section explains how to read Amazon CloudWatch Logs to quickly trace the cause. From the HTTP 4xx or 5xx code received by the client, the implementer can find the correct Lambda log stream, identify the error line, and distinguish a request issue from a problem in the handler code. This can significantly reduce troubleshooting time.

