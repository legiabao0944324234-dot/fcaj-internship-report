---
title: "First Cloud AI Journey Meet-up (24/10/2026) – 5 sessions on Voice AI, AWS RAM, Security Agent, AgentCore and Kiro Crew"
menuTitle: "Event 3: FCAJ Meet-up"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
translationKey: "event-report-4-3"
---

**Date:** 24 October 2026 (Saturday), 09:00–12:00  
**Venue:** 26th Floor, Bitexco, Ho Chi Minh City  
**Format:** In-person attendance  
**Role:** Attendee

### Objectives

- Learn how voice agents are built and how a real deployment is architected on AWS.
- Understand how to share resources across AWS accounts with AWS Resource Access Manager (AWS RAM).
- Learn how AWS Security Agent supports penetration testing of web applications.
- Learn the infrastructure for taking AI agents to production with Amazon Bedrock AgentCore.
- See how Kiro Crew runs AI agents that help review code and check systems.

### Featured speaker

- Kiet Tran (Revve AI) – session 1: Hear, Think, Speak, building a Vietnamese voice-AI contact centre on AWS.
- Long Huynh (Styl Solutions) – session 2: AWS Resource Access Manager.
- Thinh Nguyen (DevSecOps/Cloud Engineer, Styl Solutions) – session 3: AWS Pentest with Security Agent.
- Xuan An (Leader, AWS Student Builder Group HCMUTE) – session 4: Amazon Bedrock AgentCore.
- Khoa Kieu (Tech Lead, ACB) and Nghia Danh (AWS Community Builder) – session 5: Kiro Crew.

### Highlights

#### Three ways to build a voice agent

According to the "Voice AI 101" slide, there are three approaches: **Cascade** (ASR → LLM → TTS), where the text in the middle is a checkpoint the builder controls; **Speech-to-Speech (S2S)**, which uses a single speech model such as Amazon Nova 2 Sonic and works half-duplex (turn-taking, barge-in stops the bot); and **full-duplex S2S**, which listens while it speaks, e.g. OpenAI Realtime or Gemini Live.

#### Anatomy of one call

The "Revve on AWS" slide shows the flow: caller (PSTN/web) → SIP server on EC2 with a static IP → media server (WebRTC room) → voice agent workers on EKS, consisting of noise cancellation, voice activity and turn detection (VAD), speech-to-text (STT), an LLM with a flow engine (calling Bedrock via PrivateLink), then text-to-speech (TTS) and the reply audio back to the caller. Figures shown on the slide: an end-of-turn wait of 0.3–1.8 s with the default Vietnamese endpointing; about 0.47 s to the first LLM token with prompt caching; and about 0.3 s of caller speech needed to count as a barge-in, while fillers such as "vâng" and "dạ" do not interrupt the bot. After the call, the recording is stored in S3, followed by a transcript, a summary, a QC scorecard and a webhook to the bank's CRM. According to the event recap, the session included a live demo of an AI phoning a candidate for a preliminary Cloud Engineer interview in Vietnamese.

#### Revve on AWS architecture

The diagram shows one Region inside the customer's AWS account. The bank network connects through Direct Connect or Site-to-Site VPN into a Transit Gateway; a multi-AZ VPC contains public subnets (WAF, ALB, NLB for TURN/WebRTC, SIP servers, NAT gateway), an EKS cluster, private data subnets (ElastiCache Redis, RDS PostgreSQL Multi-AZ) and Regional services such as Bedrock over PrivateLink, S3, ECR, Secrets Manager, KMS, CloudWatch and GuardDuty. The slide splits traffic into five flows: web and softphone, phone calls, LLM on Bedrock, data, and bank APIs.

#### AWS RAM: share, don't duplicate

AWS documentation describes AWS RAM as a way to securely share resources across AWS accounts, within an organization or its organizational units (OUs). The takeaway slide lists five points: share, don't duplicate (one resource, one owner, one policy set); know the anatomy of a resource share (resources, managed permission and principals, per Region); lean on AWS Organizations (OU-targeted, invitation-free); apply layered least privilege (customer managed permissions, consumer-side IAM and SCP guardrails); and operate it like code with IaC, EventBridge and CloudTrail.

#### Two multi-account network architectures

**Architecture 1 – Shared VPC with subnet sharing:** the network account (VPC owner) owns the VPC, subnets, route tables, NACLs and gateways and pays for NAT, Transit Gateway, endpoints and public IPv4; application accounts launch EC2, RDS and Lambda into the shared subnets, manage their own security groups and cannot see each other's resources. Benefits on the slide: fewer VPCs, better IPv4 utilization, no peering inside one trust boundary and a clear separation of duties. AWS documentation adds the prerequisites: the accounts must be managed by AWS Organizations and resource sharing must be enabled from the management account. **Architecture 2 – Hub-and-spoke:** the network account builds the Transit Gateway, Resolver rules and prefix lists once and shares them through RAM with the Workloads OU; spoke accounts attach their VPCs to the shared Transit Gateway, and the network team owns the route tables so Prod and Dev stay segmented. The "Enterprise blueprint" slide places RAM in the landing zone: the Infrastructure and Security OUs share down to the Workloads OU, and a newly created account receives the shared baseline automatically.

#### AWS Security Agent and the security bottleneck

The "The Security Bottleneck" slide lists four drawbacks of manual testing: penetration tests take weeks, they are expensive because of specialists' daily rates, results are inconsistent because coverage depends on the tester, and each third-party audit costs about $5k–$20k. According to AWS documentation, AWS Security Agent delivers on-demand penetration testing using specialized AI agents that discover, validate and report vulnerabilities through multi-step attack scenarios. The event recap says the session covered early security assessment: reviewing Terraform code, hooking into GitLab/GitHub pull requests to catch errors, and letting Security Agent act as a real user to pentest automatically in SIT/UAT environments before deployment.

#### Amazon Bedrock AgentCore

According to the event recap, this session gave an overall view of the two layers for taking AI agents to production: Agent Runtime (running MicroVMs on EC2 Spot to save cost) and a Memory system, tiered into synchronous short-term and asynchronous long-term memory so the agent understands the user's context in depth.

#### Kiro Crew and the PR Standard Reviewer demo

According to the recap, this session focused on running an AI agent around the clock to help review code and check systems, with three technical parts: Artifacts (automatically collecting real data and drawing statistical charts inside the chat), context-window management (Auto Compact when context reaches a 70–90% threshold, and a breakdown view showing the tokens used by each component), and memory and guardrails management (clearing old cache to avoid cost growth, and blocking the AI from deleting infrastructure or leaking credentials). In my screenshot of the Kiro Crew demo with the "PR Standard Reviewer" feature, each finding came with a reason and a suggested fix, for example: a returned status code that did not follow HTTP semantics (401 for a missing or invalid token, 403 for an authenticated user without permission) and a response that did not follow the standard structure of status, code, message, data and metadata.

### What I learned

- In a Cascade design the text in the middle is a point to control and inspect; Amazon Polly in the Alphabet Universe project is the text-to-speech block in such a chain.
- Sharing resources through AWS RAM, combined with least privilege and CloudTrail logging, shows a tidier way to manage many accounts, and relates to the IAM and CloudTrail topics I studied.
- Security testing should run frequently, not only periodically; automated tools widen coverage, but results still need human evaluation.

### Personal experience

The meet-up showed me how services I had studied separately (VPC, S3, IAM, CloudTrail, Polly...) are combined in real systems, from a bank's voice-calling platform to multi-account networking, security testing and AI agent infrastructure.

### Event photos

{{< event-photo file="event-03-01.jpg" alt="Check-in photo at the event (24 October 2026, Bitexco, Ho Chi Minh City)" caption="Check-in photo at the event (24 October 2026, Bitexco, Ho Chi Minh City)" >}}
