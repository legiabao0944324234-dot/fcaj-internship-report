---
title: "Week 3 — Networking on AWS with Amazon VPC"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
translationKey: "worklog-week-3"
---

**Allocated period:** 28/09/2026 – 02/10/2026 (DD/MM/YYYY).  

### Week 3 Objectives:

- Understand how to design a virtual private network and control traffic.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 28/09/2026 | Studied VPC and CIDR ranges; splitting subnets across Availability Zones | Choose a CIDR range and subnet split for a small application, explaining the number of addresses. |
| Tuesday | 29/09/2026 | Studied public and private subnets and route tables | Show which subnet is public by its route table and which is private. |
| Wednesday | 30/09/2026 | Studied the Internet Gateway and NAT Gateway; the Internet path of each subnet type | Draw the Internet path of a server in a public subnet and of one in a private subnet. |
| Thursday | 01/10/2026 | Studied Security Groups and Network ACLs: stateful versus stateless | Explain why a Security Group only needs the inbound rule while a Network ACL must declare both directions. |
| Friday | 02/10/2026 | Redrew a sample VPC diagram with subnets, route tables, an Internet Gateway and Security Groups | Redraw a sample VPC and read out the role of each component in the diagram. |

### Week 3 Achievements:

- Understood how to build a basic VPC: choose a CIDR range and split subnets across Availability Zones.
- Distinguished public from private subnets and the role of route tables in deciding where traffic goes.
- Understood how an Internet Gateway and a NAT Gateway allow Internet traffic from each type of subnet.
- Distinguished Security Groups (stateful, attached to resources) from Network ACLs (stateless, applied to subnets) for access control.
- Redrew a sample VPC diagram with subnets, route tables, an Internet Gateway and a Security Group.
