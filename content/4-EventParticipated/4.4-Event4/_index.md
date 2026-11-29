---
title: "Cloud Mastery"
menuTitle: "Event 4: Cloud Mastery"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
translationKey: "event-report-4-4"
---

**Date:** 14 November 2026 (Saturday)  
**Venue:** 26th Floor, Bitexco, Ho Chi Minh City  
**Format:** In-person attendance  
**Role:** Attendee

### Objectives

- Understand the gap between academic AI and enterprise AI.
- Learn the four pillars of running AI applications in production: security, scalability, reliability and cost.
- See how Amazon Bedrock AgentCore operates AI agents (Runtime, Identity, Gateway, Memory, Observability).
- Get to know multi-agent system design patterns.

### Highlights

#### Academic AI vs enterprise AI

The slide uses a restaurant analogy: cooking one great dish for a few people (academic) is very different from serving hundreds of guests daily at consistent quality and price (enterprise). A model that works in a notebook is not yet a product.

#### Four pillars of enterprise AI

According to the slides, the pillars are **security** (encryption with KMS, access control with IAM, content guardrails with Guardrails), **elastic scalability** (Lambda, Auto Scaling, Load Balancer), **reliability** and **cost**.

#### The role of cloud and the AWS toolbox

The cloud provides infrastructure that scales on demand with pay-as-you-go pricing. The slides introduce the AWS toolbox for AI, including Lambda, Amazon Bedrock and AgentCore.

#### Using AI wisely

The slides propose a large model as orchestrator, delegating simple tasks to smaller, cheaper models, plus caching to cut model-call costs. Cox Automotive was used as a real-world example.

#### AgentCore Identity and Gateway

AWS documentation describes AgentCore Runtime inbound auth (IAM SigV4 or OAuth) and outbound auth for agents to reach third-party services; AgentCore Identity manages credentials securely, avoiding exposure in agent code or logs. The slides illustrate Gateway authorization with OAuth2 and Amazon Cognito.

#### AgentCore Memory and Observability

Per AWS documentation, Memory lets agents retain context across interactions, covering short-term and long-term memory; Observability provides real-time logging and monitoring for debugging and optimization.

#### Multi-agent patterns

The slides present four patterns: routing/supervisor, sequential, parallel, and evaluator–optimizer. Each trades off complexity, latency and cost.

### What I learned

- Bringing AI to production is a systems problem: security, scalability, reliability and cost matter as much as model quality.
- The IAM, Cognito, KMS and CloudWatch services I used in **Alphabet Universe** are pieces of these four pillars.
- Model-call cost must be designed in from the start (small models, caching), not fixed afterwards.

### Personal experience

The session made me look at our group project from an operations angle: a working app is not enough; it also needs correct permissions, monitoring and cost control. (Draft; I will adjust it to my own experience.)

### Event photos

{{< event-photo file="event-04-01.jpg" alt="Check-in photo at the event (14 November 2026, Bitexco, Ho Chi Minh City)" caption="Check-in photo at the event (14 November 2026, Bitexco, Ho Chi Minh City)" >}}

{{< event-photo file="event-04-02.jpg" alt="Check-in photo at the event (14 November 2026, Bitexco, Ho Chi Minh City)" caption="Check-in photo at the event (14 November 2026, Bitexco, Ho Chi Minh City)" >}}
