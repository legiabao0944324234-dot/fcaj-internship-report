---
title: "VPC, subnets, routing and Security Groups"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
translationKey: "workshop-5-3-1"
---

### Implemented configuration
**alphabet-lab-vpc** uses **10.20.0.0/16**. The backend public subnet is **10.20.1.0/24**. The DB subnet group covers **10.20.11.0/24** and **10.20.13.0/24** in two AZs. EC2-to-RDS communication uses local VPC routing.

{{< workshop-image file="5.3.1-vpc-map.png" alt="Existing VPC and subnets" caption="Figure 5.3.1.1. Existing VPC and subnets" >}}

### Routing evidence
Open the existing **VPC → Route tables**, inspect Routes and associations for the public subnet, then inspect the private DB subnet tables. Capture the actual Internet Gateway route and private routing configuration.

{{< workshop-image file="5.3.1-routes.png" alt="Active route tables" caption="Figure 5.3.1.2. Active route tables" >}}

### Connectivity evidence
Inspect backend/RDS **Security Groups → Inbound rules**, recording actual sources and ports. The recorded backend configuration allows **TCP 8080 from 0.0.0.0/0** without SSH 22. RDS uses **5432**; capture its actual authorised source.

{{< workshop-image file="5.3.1-security-groups.png" alt="Actual inbound rules" caption="Figure 5.3.1.3. Actual inbound rules" >}}

### S3 gateway VPC endpoint
The VPC has a **gateway endpoint** named **alphabet-lab-s3-gateway** (`vpce-01b53ae0f9f90ca02`) for **com.amazonaws.us-east-1.s3**, status **Available**, attached to the route table of the backend public subnet (**alphabet-lab-public-rt**), which now has the routes `pl-63a5400a → vpce-01b53ae0f9f90ca02` (S3 prefix list to the endpoint), `0.0.0.0/0 → igw-…` and `10.20.0.0/16 → local`, all Active. EC2 requests to S3 (topic images and vocabulary audio) are routed to the endpoint and stay on the AWS network. AWS documents that there is no additional charge for gateway endpoints, so the cost estimate is unchanged.

{{< workshop-image file="5.3.1-s3-vpc-endpoint.png" alt="S3 gateway VPC endpoint of alphabet-lab-vpc" caption="Figure 5.3.1.4. S3 gateway VPC endpoint alphabet-lab-s3-gateway (Available) in alphabet-lab-vpc" >}}

### Project role
The public subnet supports the API origin and EC2 egress; the database remains private. Preserve any existing direct-8080 path in the diagram/report and describe WAF's actual coverage.
