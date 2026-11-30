---
title: "Week 2 — Access management with AWS IAM"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
translationKey: "worklog-week-2"
---

**Allocated period:** 21/09/2026 – 25/09/2026 (DD/MM/YYYY).  

### Week 2 Objectives:

- Understand the AWS permission model and apply least privilege.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 21/09/2026 | Studied IAM users, groups and the root account; why root is not for daily use | Explain why the root account is only for initial setup and a separate user should be created. |
| Tuesday | 22/09/2026 | Studied IAM policies (JSON): Effect, Action, Resource, Condition | Read a JSON policy and say who may do what on which resource, under which condition. |
| Wednesday | 23/09/2026 | Studied IAM roles and AWS STS: temporary credentials, service roles (for example an EC2 role) | Explain why an EC2 server should use a role instead of storing access keys in code. |
| Thursday | 24/09/2026 | Studied MFA, password policy and the least-privilege principle | List the layers protecting an account (MFA, password) and apply least privilege to a concrete example. |
| Friday | 25/09/2026 | Consolidated IAM notes and cross-checked with the official documentation | Cross-check each note against the official documentation and fix anything inaccurate. |

### Week 2 Achievements:

- Understood how access is organised with users, groups, roles and policies, and why the root account is not used for daily work.
- Can read an IAM JSON policy through its Effect, Action, Resource and Condition elements.
- Understood how roles and AWS STS issue temporary permissions, and why services (for example an EC2 server) should use a role rather than fixed access keys.
- Learned to protect an account with MFA and a password policy.
- Understood the least-privilege principle: grant only the needed actions on only the needed resources; cross-checked my notes against the official AWS documentation.
