---
title: "Event 1"
linkTitle: "4.1 Event 1"
weight: 1
---

Event Name: Building Resilient Cloud Architecture with DevOps and Chaos Engineering on AWS

Date & Time: 09:00, December 12, 2026

Location: 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

Role: Attendee

## Event photos

![Event photo 1](/images/aws-report/event-01.png)

![Event photo 2](/images/aws-report/event-02.png)

![Event photo 3](/images/aws-report/event-03.png)

![Event photo 4](/images/aws-report/event-04.png)

![Event photo 5](/images/aws-report/event-05.png)

![Event photo 6](/images/aws-report/event-06.png)

![Event photo 7](/images/aws-report/event-07.png)

![Event photo 8](/images/aws-report/event-08.png)

![Event photo 9](/images/aws-report/event-08.png)

![Event photo 10](/images/aws-report/event-09.png)

## Content

### Build (safe construction)

+ Platform Engineering: developers follow the "Golden Path" through the Backstage portal to deploy to ECS Fargate, treating infrastructure as a product.

+ Ephemeral Environments: each pull request has its own temporary environment (PR #01, #02, #03). When the PR is merged or closed, the environment is automatically cleaned up and is not kept long term.

+ Snyk with four scan types (source code, libraries, containers, and IaC) follows the shift-left approach, detecting errors in the IDE, at the PR step, and in CI.

### Deploy (safe deployment)

Compare three strategies: Rolling (gradual updates, requiring little additional infrastructure), Blue/green (immediate rollback), and Canary (gradually opening traffic).

### Release (safe release)

Use LaunchDarkly with feature flags and a kill switch that can turn off a feature in seconds, following the principle "Deploy ≠ Release": deploy the code first and enable the feature later.

### Break

Intentionally cause controlled failures. The process consists of defining a steady state, stating a hypothesis, and then running a controlled experiment using AWS FIS (Fault Injection Service).

### Heal

The system self-recovers through the sequence CloudWatch (detect) → EventBridge (trigger) → Step Functions (orchestrate) → Lambda and SSM Automation (execute the fix).

### Guardrails

Least privilege, human approval, and an audit trail, applied to all three stages.

## Results and value gained

Knowledge: understand how to separate code deployment from feature release, know three deployment strategies and when to use each, and understand why security should be checked early (shift-left) instead of waiting until the end.

Connection to the team project: the CRUD API workshop with Lambda and DynamoDB includes resource cleanup, which is similar to the idea of automatically cleaning temporary environments. Possible future improvements include security scanning for Lambda code, narrowing IAM permissions, and using IaC to create and delete environments faster.

## Evidence photo

![Event evidence photo](/images/aws-report/event-10.png)
