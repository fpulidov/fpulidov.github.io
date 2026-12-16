---
title: "AWS GuardDuty Pricing Explained: What Drives the Bill & How to Cut It (2026)"
date: 2026-11-30
draft: false
description: "GuardDuty bills by volume — CloudTrail events, flow and DNS logs, S3 data events, vCPUs — not by how much security you get. What each line costs in 2026, a worked monthly example, and the levers that actually lower the bill."
summary: "A practical breakdown of Amazon GuardDuty pricing in 2026: every billing dimension and tier, a worked example for a typical AWS environment, how to find what's driving your bill, and the cost levers that work (including the Runtime Monitoring flow-log offset) without switching off detection you need."
slug: "aws-guardduty-pricing"
lastmod: 2026-12-16
tags: ["AWS", "GuardDuty", "Cost Optimization", "Threat Detection", "Security Monitoring"]
keywords: ["aws guardduty pricing", "guardduty pricing", "guardduty cost", "aws guardduty price", "guardduty cost optimization", "reduce guardduty cost", "is guardduty expensive", "guardduty runtime monitoring pricing", "guardduty malware protection for s3 pricing", "guardduty rds protection pricing", "how much does guardduty cost"]
categories: ["AWS Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-guardduty-pricing/"
enable_comments: true
---

GuardDuty is one of the few AWS security services almost everyone should turn on, and it's also one that regularly produces a "wait, why is *that* line so big?" moment on the bill.

The reason is how it's priced. GuardDuty doesn't charge for how much protection you get; it charges for **how much data it has to read** — API events, network logs, DNS queries, storage access, and the compute it watches. A quiet account costs a few dollars a month. A busy data platform with the same security needs can cost thousands.

This post covers what each billing line costs in 2026, a worked example, how to find what's actually driving *your* bill, and the levers that cut it without turning off detection you need.

*Prices below are US East (N. Virginia), from the [GuardDuty pricing page](https://aws.amazon.com/guardduty/pricing/) checked in December 2026. Other regions differ slightly; the structure is the same.*

---

## The short answer

| Billing line | What you pay for | US East price |
|---|---|---|
| **CloudTrail management events** | Every AWS API call in the account | $4.00 per million events |
| **VPC Flow Logs + DNS query logs** | Network and DNS traffic GuardDuty analyzes | $1.00/GB (first 500 GB), $0.50/GB (next 2,000 GB), $0.25/GB after that, lower again above 10 TB |
| **S3 Protection** | S3 data events (GetObject, PutObject, …) | $0.80 per million (first 500M), $0.40 per million after that, lower again at very high volume |
| **EKS Protection** | Kubernetes audit log events | $1.60 per million (first 100M), $0.80 per million (next 100M), lower after |
| **Runtime Monitoring** | vCPUs running the GuardDuty agent (EC2, EKS, ECS/Fargate) | $1.50 per vCPU/month (first 500), $0.75 (next 4,500), lower above 5,000 |
| **Malware Protection — EC2** | GB of EBS data scanned | $0.03 per GB scanned (plus short-lived snapshot storage at EBS rates) |
| **Malware Protection — S3** | New objects scanned in protected buckets | $0.09 per GB scanned + $0.215 per 1,000 objects (free tier: 1 GB and 1,000 objects a month) |
| **Malware Protection — AWS Backup** | Backup data scanned | $0.05 per GB |
| **RDS Protection** | vCPUs (or Aurora Serverless ACUs) monitored | $1.00/vCPU/month for login activity; $3.00/vCPU/month for data activity; $0.25/ACU for Serverless v2 login activity |
| **Lambda Protection** | VPC Flow Logs from Lambda functions | $1.00/GB (first 500 GB), like flow logs |
| **AI Protection** | CloudTrail data events from AI workloads | $1.00/GB (first 500 GB) |

Three things worth knowing up front:

- **There's a 30-day free trial** per account and region — and a fresh 30-day trial for each protection plan you haven't enabled before. Use it: the console shows what you'd be paying, which beats any estimate.
- **The volume discounts are per account, per region.** Spread across many accounts, each one starts at the top tier again.
- **You don't pay CloudTrail, VPC Flow Logs, or Route 53 for GuardDuty's copies.** GuardDuty reads its own independent stream of these logs; you don't need to enable (or pay for) them separately for GuardDuty to work. The GuardDuty analysis charge is the only one.

---

## How much does GuardDuty cost per month?

It depends almost entirely on how much data your accounts produce. Three typical sizes, with the foundational plan plus the protection plans most teams turn on:

| Environment | What's in it | Monthly cost |
|---|---|---|
| **Small startup account** | A handful of instances, light traffic: 2M API events, 20 GB flow/DNS logs, 5M S3 events | **≈ $32** |
| **Mid-size production account** | A few dozen EC2 instances, one EKS cluster, an analytics bucket, two RDS databases | **≈ $1,160** (breakdown below) |
| **Large platform account** | 100M API events, 3 TB flow/DNS logs, 1B S3 events, 200M EKS audit events, 800 vCPUs with Runtime Monitoring, six RDS instances | **≈ $3,900** |

The large example adds up as: management events $400, flow and DNS logs $1,625, S3 data events $600, EKS audit logs $240, Runtime Monitoring $975, RDS login activity $48 and a few malware scans $15. Before any of the cost levers below.

A sandbox or dormant account with almost no activity costs a few dollars, often under $5. That's why there's no good reason to leave GuardDuty off in any account.

---

## What each line really means

**CloudTrail management events.** Every control-plane API call: `DescribeInstances`, `AssumeRole`, `GetParameter`, console clicks. This is the backbone of GuardDuty's credential-misuse detection, and it's rarely the biggest line — but automation that polls AWS APIs every few seconds (monitoring agents, CI systems, Terraform drift checks, badly written Lambdas) can push it into the tens of millions of events.

**VPC Flow Logs and DNS logs.** Usually **the biggest line** for EC2-heavy environments. Volume follows network traffic, so the drivers are busy NAT gateways, chatty microservices, data pipelines, Kafka, and anything that moves a lot of bytes between instances. Two instances doing the same job can cost very differently depending on how much they talk.

**S3 data events.** Object-level reads and writes. This is the line that surprises data teams: an analytics bucket that Athena, Glue, Spark, or a log shipper hits millions of times a day generates millions of data events, all of which GuardDuty's S3 Protection analyzes. Nothing about those reads is suspicious; they're just numerous.

**EKS audit logs.** Every request to the Kubernetes API server. Controllers, operators, and service meshes that constantly watch and update resources inflate it.

**Runtime Monitoring.** A flat per-vCPU price for workloads running the GuardDuty agent, prorated by how long the agent is active. Predictable, and — as you'll see below — sometimes the thing that *lowers* the bill.

**Malware Protection.** For EC2, GuardDuty only scans when a finding suggests malware (plus any on-demand scans you trigger), so it's usually small. For S3, you choose which buckets to protect, and every new object in them is scanned.

**RDS Protection.** Login-activity monitoring is cheap; data-activity monitoring costs three times as much per vCPU. Worth deciding per database rather than enabling everywhere by default.

**Extended Threat Detection** — the attack-sequence findings that correlate signals across IAM, S3, EKS, EC2 and ECS — is included at no extra cost.

---

## GuardDuty Runtime Monitoring pricing

Runtime Monitoring is priced per vCPU per month, with the same rate for EC2 instances, EKS nodes and ECS tasks (including Fargate):

| vCPUs covered per month | Price per vCPU |
|---|---|
| First 500 | $1.50 |
| Next 4,500 | $0.75 |
| Above 5,000 | Lower again |

It's prorated by how long the agent runs, so autoscaled nodes that live for a few hours cost a fraction of a full month. AWS's own examples:

- **Small EKS cluster:** 4 nodes, 16 vCPUs → 16 × $1.50 = **$24/month**
- **Larger EKS cluster:** 800 vCPUs → 500 × $1.50 + 300 × $0.75 = **$975/month**
- **ECS on Fargate:** 100 tasks, 600 vCPUs → 500 × $1.50 + 100 × $0.75 = **$825/month**

**When it pays for itself.** While the agent is active on an EC2 instance, GuardDuty doesn't charge for that instance's VPC Flow Log analysis. Covering an instance costs $1.50 per vCPU; its flow logs cost $0.50–$1.00 per GB. So any instance producing more than roughly **1.5–3 GB of flow logs per vCPU per month** is cheaper *with* the agent than without it. NAT instances, proxies, Kafka brokers and data-processing nodes usually clear that easily. The [Runtime Monitoring guide](/posts/aws-guardduty-runtime-monitoring/) covers the setup.

---

## Malware Protection pricing

GuardDuty has three malware scanning features, each priced differently.

**Malware Protection for S3** scans new objects uploaded to the buckets you choose:

- $0.09 per GB scanned (cut from $0.60 in February 2025)
- $0.215 per 1,000 objects evaluated
- Free tier: 1 GB and 1,000 objects a month, per account and region. No time limit.
- S3 API calls for the scans are billed separately at normal S3 rates.

AWS's example: 4,000 uploads totalling 350 GB → 350 × $0.09 + 4 × $0.215 = **$32.36/month**.

Watch the object count, not only the size. A bucket receiving 100,000 small files a month (200 GB total) costs $18 for the data and $21.50 for the objects: with small files, the per-object charge is the bigger half. That's another reason to protect only the buckets that receive files from users, partners or the internet.

**Malware Protection for EC2** scans EBS volumes when GuardDuty finds signs of malware on an instance, or when you start a scan yourself:

- $0.03 per GB scanned, plus the short-lived EBS snapshots at normal EBS rates
- Volumes over 2 TB aren't scanned
- AWS's example: 540.75 GB scanned → **$16.22**

Because GuardDuty-initiated scans only run after a suspicious finding, this line is small in most accounts.

**Malware Protection for AWS Backup** scans backups for malware before you restore them:

- $0.05 per GB scanned, with no free tier
- AWS's example: a 1,250 GB full scan ($62.50) plus a 275 GB incremental scan ($13.75) → **$76.25**

---

## RDS Protection pricing

RDS Protection watches database logins, and optionally data access, for Aurora and RDS:

| What's monitored | Price |
|---|---|
| Login activity, provisioned instances | $1.00 per vCPU per month |
| Data activity, provisioned instances (requires login activity) | $3.00 per vCPU per month |
| Login activity, Aurora Serverless v2 | $0.25 per ACU per month |

AWS's examples: three 4-vCPU instances cost **$12/month** for login monitoring, or **$48/month** with data activity added. Login monitoring catches brute force and logins from unusual places, cheaply. Pay for data activity on the databases where unusual data access would be a reportable incident.

---

## A worked example

A typical small-to-mid production account: a few dozen EC2 instances behind a NAT gateway, one EKS cluster, an analytics bucket, two RDS databases.

| Line | Monthly volume | Cost |
|---|---|---|
| CloudTrail management events | 30 million events | 30 × $4.00 = **$120** |
| VPC Flow + DNS logs | 800 GB | 500 × $1.00 + 300 × $0.50 = **$650** |
| S3 data events | 300 million events | 300 × $0.80 = **$240** |
| EKS audit logs | 20 million events | 20 × $1.60 = **$32** |
| Runtime Monitoring (EKS nodes only) | 64 vCPUs | 64 × $1.50 = **$96** |
| RDS Protection (login activity) | 2 × 8 vCPUs | 16 × $1.00 = **$16** |
| Malware Protection (EC2) | 2 scans, ~300 GB | 300 × $0.03 = **$9** |
| **Total** | | **≈ $1,163/month** |

More than half of that is flow logs. That's the usual pattern — and it's also the line with the best lever.

For contrast, a small startup account with a handful of instances and little traffic — say 2 million API events, 20 GB of flow/DNS logs, and 5 million S3 events — lands around **$32/month**. Same detections, a fraction of the data.

---

## How to find what's driving *your* bill

Don't guess; GuardDuty tells you.

1. **GuardDuty console → Usage.** It shows estimated cost for the period broken down by account, by data source / protection plan, and the top resources contributing — for example the S3 buckets generating the most data events or the instances generating the most flow-log volume. In an organization, the delegated administrator account sees this for every member account.
2. **Cost Explorer.** Filter by service *Amazon GuardDuty* and group by *Usage type* to see which billing dimension is growing month over month, and by *Linked account* to see which account.
3. **Check for a spike's cause before trimming.** A sudden jump in management events or S3 data events is occasionally the first sign of something actually wrong — a script stuck in a loop, or someone enumerating your buckets. Look at *what* the extra events are before you treat it as a pure cost problem.

---

## The levers that actually lower it

**1. Put the Runtime Monitoring agent on your noisiest EC2 instances.** This is the one most people miss. When the GuardDuty agent is active on an EC2 instance, **GuardDuty stops charging VPC Flow Log analysis for that instance.** The agent costs $1.50 per vCPU per month. An 8-vCPU instance costs $12/month to cover — while the same instance pushing 200 GB of flow logs a month was costing $100–200 in flow-log analysis. For high-traffic instances (NAT instances, proxies, data-processing nodes), you get deeper detection *and* a smaller bill. Check the Usage page's top resources for flow logs, and start there.

**2. Decide where S3 Protection belongs, per account.** S3 Protection is enabled per account (or org-wide by default). Keep it where sensitive data lives. In accounts that are mostly analytics or log storage, where tens of millions of routine reads hit non-sensitive buckets, it's a reasonable call to turn it off — and to compensate with tight bucket policies, Block Public Access, and CloudTrail alerts on policy changes. Don't turn it off org-wide to save money; that removes one of the main data-exfiltration detections.

**3. Fix the noisy automation.** If management events or EKS audit logs are large, find the caller. A monitoring tool polling `Describe*` every 10 seconds across every region, or an operator reconciling thousands of objects per minute, is usually fixable — and fixing it also cuts API throttling and log noise elsewhere.

**4. Scope Malware Protection for S3 to upload buckets.** Scan buckets that receive files from users, partners, or the internet. Buckets that only ever receive your own pipeline's output rarely need it.

**5. Choose RDS data-activity monitoring per database.** Login-activity monitoring is cheap and catches credential attacks; data-activity monitoring triples the per-vCPU cost. Use it on the databases where unusual data access would matter most.

**6. Turn optional plans off in genuinely empty accounts — but keep the foundation on everywhere.** The sandbox account with nothing in it doesn't need EKS or RDS protection. It *does* need foundational detection: unused accounts are exactly where stolen credentials get used to mine crypto. In a quiet account, foundational GuardDuty costs a few dollars.

**What doesn't work:** replacing GuardDuty with a third-party tool to save money. Every CNAPP or XDR alternative costs multiples of GuardDuty for the same environment, and most of them still want GuardDuty findings as an input. The [GuardDuty alternatives](/posts/aws-guardduty-alternatives/) post goes through why.

---

## GuardDuty and the new Security Hub plans

If you've moved to AWS Security Hub's 2026 plans, part of this changes on paper. The **Threat Analytics** add-on to Security Hub's Essentials plan is powered by GuardDuty; when it's enabled, the GuardDuty capabilities it includes are billed through Security Hub instead of on a separate GuardDuty line (CloudTrail management events are listed at the same $4.00 per million). GuardDuty capabilities the plan *doesn't* include keep their normal GuardDuty pricing.

The practical upshot: the cost drivers above don't change — flow-log volume and S3 data events still dominate — but they may appear under Security Hub on your bill. Security Hub has a **cost estimator** that compares the plans against standalone pricing for your numbers; run it before switching. The [Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/) post covers how the plans bundle the two services.

---

## Is GuardDuty worth what it costs?

For almost every AWS account: yes. It's the cheapest way to get detection for the incidents that actually happen in AWS — stolen access keys, crypto-mining, data exfiltration, compromised instances talking to known-bad infrastructure. The bill only gets large when your *traffic* is large, and then the levers above usually take a third or more off it without losing coverage.

The mistake isn't paying for GuardDuty. It's paying for it without ever looking at the Usage page.

---

## FAQ

**Is GuardDuty free?**
No, but it has a 30-day free trial per account and region, plus a new 30-day trial for each protection plan you haven't used before. During the trial the Usage page shows what you'd be paying. Malware Protection for S3 also has a small permanent free tier.

**How much does GuardDuty cost per account?**
From a few dollars a month for a quiet account to thousands for a busy data platform. It scales with API events, network traffic, S3 activity and covered vCPUs, not with the number of accounts. Volume discounts apply per account and region, so many small accounts each pay the top-tier rate.

**Does turning on GuardDuty increase my CloudTrail or VPC Flow Logs bill?**
No. GuardDuty reads its own copy of those logs. You don't need to enable CloudTrail, VPC Flow Logs or DNS logging for it, and you don't pay for them twice.

**Is Runtime Monitoring worth the extra cost?**
For EKS and ECS, yes: it's the only way GuardDuty sees what happens inside containers. On busy EC2 instances it can lower the total bill, because covered instances stop paying for flow-log analysis.

---

## Not sure what's driving your bill?

> **Send me last month's GuardDuty usage breakdown** (console → **Usage**, by data source and account — a screenshot is fine) and I'll tell you what to trim, free. **[Email me for a GuardDuty cost review](mailto:javier@thehiddenport.dev?subject=GuardDuty%20cost%20review)**.

If you'd rather go further — setting up GuardDuty properly across an organization, wiring findings into alerting, or deciding what to add on top — that's the kind of work I do through [The Hidden Port consulting](/consulting/).

---

**Related guides:**
- [AWS GuardDuty Setup: Route Findings to Slack & Your SIEM](/posts/aws-guardduty-setup/) — enabling it and getting findings in front of people
- [GuardDuty Runtime Monitoring: Setup, Cost & When to Use It](/posts/aws-guardduty-runtime-monitoring/) — the agent, and the flow-log offset in detail
- [GuardDuty Alternatives](/posts/aws-guardduty-alternatives/) — why replacing it to save money rarely works
- [Amazon Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/) — what each catches, and how the Security Hub plans bundle them
- [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) — detection vs. aggregation and posture
- [AWS Security Monitoring Tools: A Real Stack From $25/Month](/posts/affordable-aws-security-monitoring/) — a full detection stack on a small budget
