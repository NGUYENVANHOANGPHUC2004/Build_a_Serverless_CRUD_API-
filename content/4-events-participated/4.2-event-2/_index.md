---
title: "Event 2"
linkTitle: "4.2 Event 2"
weight: 2
---

Event Name: From Coding Agents towards the Software Factory

Speakers: Mr. Anurag (Anu), CEO of DurrowJones, and Mr. Nguyễn Hoài Nhân, AI Engineering Lead

Date & Time: 09:00, December 19, 2026

Location: 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

Role: Attendee

## Event photos

![Event photo 11](/images/aws-report/event-11.png)

![Event photo 12](/images/aws-report/event-12.png)

![Event photo 13](/images/aws-report/event-13.png)

![Event photo 14](/images/aws-report/event-14.png)

![Event photo 15](/images/aws-report/event-15.png)

![Event photo 16](/images/aws-report/event-16.png)

![Event photo 17](/images/aws-report/event-17.png)

## Content

### Part 1, agents write code and verification is the bottleneck

The bottleneck in software development has shifted from infrastructure (before 2001) to people (2001–2022), and now to trust and governance, because AI generates code faster than people can review it. Engineers work in the "outer harness" layer around the agent (CLAUDE.md, Skills, MCP, Hooks, Governance), and design a Goal, Act, Observe, Adjust, Stop loop instead of writing each prompt separately. The risks mentioned include speed gap, security gap, compliance gap, cost gap, comprehension debt, intent debt, and, greatest of all, "cognitive surrender" (stopping thinking and trusting everything AI says).

### Part 2, five trade-offs

Speed and quality, autonomy and control, code generation and verification, power and safety (for example, PostHog once built 44 fixed tools and then let the agent write code in a sandbox), productivity and learning. There is no universal answer; the balance must be chosen for the project context.

### Part 3, the Software Factory

Work arrives from a queue, each agent has an isolated environment, and verification runs before human review. StrongDM's model follows two laws, "no human writes code, no human reviews code"; DurrowJones adds Law 3: the business must approve. DurrowJones' process goes from interview, triage, plan, test-driven, build, review, UAT, and release to production, with five human approval gates. The level of autonomy depends on the project: keep more gates when risk is high, allow more agent autonomy when risk is low, and start with more gates and remove them only after the results are trusted.

### Part 4, the next generation of engineers

Three capabilities are illustrated with a feature to refund one item ($20 in a $60 order). First is systems thinking (seeing that a refund touches payments, inventory, the ledger, and notifications, and recording the decision in an ADR). Second is technical judgment (12 passing tests are not enough, because validation shows that only 2 of 4 acceptance criteria have been proven; for example, an order discounted by 10% is refunded $20 instead of $18). Third is system ownership (leaving an as-built note, decision log, and runbook).

## Results and value gained

Knowledge: understand that when AI generates code quickly, an engineer's value shifts to system design, verification, and governance. Learn the risks of using AI agents and how to use a goal-oriented loop with a stopping point.

Key lesson: the person or system that writes code should not be the only one checking it, and "green tests" do not mean that requirements have been met. Technical decisions and operating instructions should be recorded so someone else can take over.

Connection to the team project: when using AI to help write Lambda code and workshop documentation, the team reran each request in Postman for verification instead of fully trusting the result. The resource cleanup section and common-errors table in the report also follow the same principles as a runbook and decision log.

## Evidence photo

![Event 2 evidence photo](/images/aws-report/event-18.png)
