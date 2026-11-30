---
title: "Week 4 — Compute and storage: EC2, EBS, Systems Manager"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
translationKey: "worklog-week-4"
---

**Allocated period:** 05/10/2026 – 09/10/2026 (DD/MM/YYYY).  

### Week 4 Objectives:

- Understand the lifecycle and administration of an EC2 server.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 05/10/2026 | Studied AMIs, instance types and how to choose a suitable size | Prepare an instance configuration checklist and tell an AMI from CPU/RAM capacity. |
| Tuesday | 06/10/2026 | Studied key pairs, instance Security Groups and Elastic IPs | Explain the path to a server: key pair, Security Group and a fixed IP address. |
| Wednesday | 07/10/2026 | Studied Amazon EBS: volume types, snapshots and attaching volumes | State whether EBS data survives stopping or terminating an instance and how to check DeleteOnTermination. |
| Thursday | 08/10/2026 | Studied AWS Systems Manager and Session Manager: administering servers without opening SSH | Explain why Session Manager is safer than opening the SSH port and which permissions it needs. |
| Friday | 09/10/2026 | Consolidated notes on EC2, EBS and Systems Manager | Write out the operating workflow of a server from launch to a safe connection. |

### Week 4 Achievements:

- Understood how to choose a suitable EC2 configuration: the AMI sets the starting operating system and software, the instance type sets CPU and RAM.
- Understood the roles of the key pair, the instance Security Group and an Elastic IP when connecting to a server.
- Understood Amazon EBS: volume types, snapshots and attaching a volume to an instance; EBS data differs from an instance's temporary data.
- Learned to manage a server through Systems Manager Session Manager without opening the SSH port, reducing the attack surface.
- Wrote notes linking EC2, EBS and Systems Manager into one safe server-operation workflow.
