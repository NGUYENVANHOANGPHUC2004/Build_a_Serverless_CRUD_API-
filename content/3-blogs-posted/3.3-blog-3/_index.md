---
title: "Blog 3: Architecture & Performance"
linkTitle: "3.3 Blog 3: Architecture & Performance"
weight: 3
---

The article begins by explaining Cold Starts and Warm Starts. On the first invocation (or after a period of inactivity), Lambda must initialize a new execution environment, resulting in higher latency. Subsequent calls may reuse the existing environment (Warm Start) and respond faster, which directly affects API latency.

The article then presents a Python optimization technique: initialize boto3.resource('dynamodb') outside the lambda_handler function. The connection and table object are then created once during initialization and reused across multiple invocations instead of being recreated for every request. This approach reduces processing time and saves resources.

The final section compares the performance of GetItem and Scan. GetItem queries directly by the primary key, so its latency remains nearly stable as the data grows. In contrast, Scan must read the whole table, so it becomes slower and more expensive as the amount of data increases. The article recommends preferring key-based queries and using Scan only when a complete listing is truly needed.

