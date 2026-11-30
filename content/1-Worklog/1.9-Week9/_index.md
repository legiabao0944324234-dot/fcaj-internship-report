---
title: "Week 9 — Defining AWS services and budget for the project"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
translationKey: "worklog-week-9"
---

**Allocated period:** 09/11/2026 – 13/11/2026 (DD/MM/YYYY).  

### Week 9 Objectives:

- Identify the AWS services needed for Alphabet Universe and plan the deployment within the 200 USD credit budget.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 09/11/2026 | Reviewed the architecture and features of Alphabet Universe to decide which function needs which AWS service | Each application feature maps to a specific AWS service. |
| Tuesday | 10/11/2026 | Listed the AWS services for the project, grouped as required, recommended and not used | Each service in the list has a reason for its group. |
| Wednesday | 11/11/2026 | Estimated the cost of each service (Free Tier, Billing, CloudFront, RDS, Cognito) and compared it with the 200 USD credit budget | The estimated total stays within the 200 USD credit budget. |
| Thursday | 12/11/2026 | Planned the deployment steps in order (network, server, authentication, storage, monitoring) and wrote the progress report for the mentor | The plan has a clear order; the report states what is done and what remains. |
| Friday | 13/11/2026 | Turned on CloudTrail to record account activity with logs in a separate S3 bucket; studied where the browser-based hand-gesture recognition sits in the architecture | CloudTrail records new actions with logs in the right bucket; show that gesture recognition runs in the browser. |

### Week 9 Achievements:

- A list of AWS services for the project, grouped as required, recommended and not used, with reasons.
- A cost estimate within the 200 USD credit budget.
- A deployment plan in order from network to monitoring, and a progress report for the mentor.
- Turned on CloudTrail with a separate S3 bucket for its logs.
- An understanding of the browser-based hand-gesture recognition and where it sits in the architecture, needing no AWS AI service.
