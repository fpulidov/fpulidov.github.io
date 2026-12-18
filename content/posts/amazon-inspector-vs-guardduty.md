---
title: "Amazon Inspector vs GuardDuty: What Each Catches & When You Need Both (2026)"
date: 2026-11-26
draft: false
description: "Inspector finds the vulnerabilities an attacker could use; GuardDuty catches the attacker using them. What each scans, where they overlap, what they cost in 2026, and which to turn on first."
summary: "A practitioner's comparison of Amazon Inspector and Amazon GuardDuty — vulnerability management vs. threat detection. What each one scans, how they overlap on EC2, containers, and Lambda, how the 2026 Security Hub plans change the buying decision, and which to enable first."
slug: "amazon-inspector-vs-guardduty"
lastmod: 2026-12-18
tags: ["AWS", "Security", "GuardDuty", "Inspector", "Vulnerability Management", "Threat Detection"]
keywords: ["aws inspector vs guardduty", "amazon inspector vs guardduty", "inspector vs guardduty", "guardduty vs inspector", "aws guardduty vs inspector", "amazon inspector", "aws vulnerability scanning", "do i need inspector and guardduty", "amazon inspector pricing", "amazon inspector price", "guardduty vs inspector vs macie", "aws detective vs guardduty vs inspector"]
categories: ["Cloud Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/amazon-inspector-vs-guardduty/"
enable_comments: true
---

**Short answer:** Amazon Inspector finds the vulnerabilities in your workloads, such as CVEs in packages, container images, Lambda code and exposed ports. Amazon GuardDuty detects someone actively attacking your account or workloads, such as stolen credentials, reverse shells, crypto miners and malware. Inspector works *before* exploitation, GuardDuty *during and after*. They don't compete, and most AWS accounts that run EC2 or containers should have both. If you can only start with one, start with GuardDuty.

The two get confused because they sit in the same part of the console, both produce "findings," and both can run an agent on your EC2 instances. The rest of this post covers what each one actually scans, where they only *look* like they overlap, what they cost with real 2026 rates, how to turn both on from the CLI, and how to route their findings so they don't drown each other.

---

## The 30-second comparison

| | Amazon Inspector | Amazon GuardDuty |
|---|---|---|
| **Job** | Vulnerability management | Threat detection |
| **Question it answers** | "What's exploitable?" | "Is someone attacking me right now?" |
| **Looks at** | Software inventories, code, network paths, OS configuration | CloudTrail events, VPC Flow Logs, DNS logs, EKS audit logs, runtime telemetry, malware scans |
| **Covers** | EC2, ECR images, Lambda, GitHub/GitLab repos, CI/CD pipelines | Accounts and IAM, EC2, EKS, ECS (incl. Fargate), S3, RDS, Lambda, backups |
| **Typical finding** | `CVE-2021-44228` in `log4j-core` on 12 instances, network-reachable, exploit available | `Execution:Runtime/ReverseShell` on an EC2 instance |
| **When it fires** | When a new CVE is published or new software appears | When behavior looks malicious |
| **Agent?** | Optional (SSM Agent); agentless EC2 scanning also available | Optional (GuardDuty security agent, for Runtime Monitoring only) |
| **Free trial** | 15 days | 30 days |
| **Cost driver** | Number of instances, images and functions scanned | Volume of events and logs analyzed, plus vCPUs for runtime |
| **Severity format** | `CRITICAL` / `HIGH` / `MEDIUM` / `LOW` plus an Inspector score | Numeric, 1.0–10.0 |

If you remember one line: **Inspector shrinks the attack surface; GuardDuty watches the attack surface you have left.**

---

## Inspector vs GuardDuty vs Macie, Detective, Security Hub and Trusted Advisor

These two are usually compared alongside the rest of the AWS security services. Each one has a single job:

| Service | Job | One-line answer |
|---|---|---|
| **Inspector** | Vulnerability management | "This instance has a critical CVE and port 22 is open to the internet." |
| **GuardDuty** | Threat detection | "This access key is being used from a Tor exit node." |
| **Macie** | Sensitive data discovery in S3 | "This bucket contains 4,000 files with personal data." |
| **Detective** | Investigation | "Here's everything this role did in the 24 hours around the finding." |
| **Security Hub** | Aggregation and posture (CSPM) | "Here are all findings from every service, plus configuration checks against standards like CIS." |
| **Trusted Advisor** | Best-practice checks (cost, limits, some security) | "Your root account has no MFA." |

The pattern: Inspector and Macie tell you what is *at risk*, GuardDuty tells you what is *happening*, Detective helps you *investigate* it, and Security Hub puts it all in one place. If you're choosing between GuardDuty and Security Hub specifically, [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) covers that decision.

---

## What Amazon Inspector actually does in 2026

Inspector is a continuous scanner. You enable it, it discovers your resources, and it rescans automatically when new CVEs are published. There are no scheduled scans to configure. It covers:

- **EC2 instances.** Agent-based scanning uses the SSM Agent you probably already run (if you use Session Manager, you're set; see [the SSM setup guide](/posts/aws-securing-ec2-access-with-ssm/)). Instances without it can use **agentless scanning**: Inspector takes an EBS snapshot, inventories the software, and deletes the snapshot. In *hybrid* scan mode it does this for instances the agent doesn't cover. In 2026 AWS expanded agentless coverage to more application software and to Windows, and Windows findings are now grouped by Microsoft KB instead of one finding per CVE.
- **Network reachability.** For EC2, Inspector also reports open network paths to your instances: which ports are reachable from the internet through your security groups, NACLs and gateways. This is what turns "has a CVE" into "has a CVE *and* is exposed."
- **CIS scans.** On-demand or scheduled CIS benchmark checks against the instance OS. Useful audit evidence; pairs with [the EC2 CIS benchmarks guide](/posts/ec2-cis-benchmarks-guide/).
- **Container images in ECR.** Scanned on push and then continuously rescanned for a duration you configure, so an image you pushed six months ago gets flagged when a new CVE hits its base layer.
- **Lambda functions.** Standard scanning checks the function's package dependencies; Lambda code scanning looks for vulnerabilities in your own code.
- **Code repositories and CI/CD.** Inspector code security connects to GitHub and GitLab for SAST, dependency (SCA) and infrastructure-as-code scanning, and there are CI/CD integrations to scan images before they're pushed at all.

Findings come with an **Inspector score** that adjusts the CVSS base score for your environment (network reachability, exploit availability), which is a big step up from raw CVSS. It's still not a full prioritization model; [Vulnerability Prioritization Beyond CVSS](/posts/vulnerability-prioritization-beyond-cvss/) covers what belongs in one.

**What Inspector won't tell you:** whether anyone is exploiting those vulnerabilities. A critical, reachable CVE and an active intrusion through it look identical in Inspector.

---

## What Amazon GuardDuty actually does in 2026

GuardDuty is a managed detector. It reads data sources you don't have to configure or pay to store (CloudTrail management events, VPC Flow Logs and DNS query logs) and runs AWS's threat intelligence and ML models over them. On top of that foundation you enable protection plans:

- **S3 Protection**: suspicious data-plane access to your buckets.
- **EKS Protection**: Kubernetes audit log analysis.
- **Runtime Monitoring**: an agent on EC2, EKS and ECS (including Fargate) that sees process execution, file access and network connections inside the workload. ([Full walkthrough here](/posts/aws-guardduty-runtime-monitoring/).)
- **Malware Protection**: scans EBS volumes of EC2 instances that trigger suspicious findings, new objects uploaded to S3 buckets you choose, and, since late 2025, your AWS Backup recovery points.
- **RDS Protection** and **Lambda Protection**: suspicious database logins and suspicious network activity from functions.

The big recent change is **Extended Threat Detection**: GuardDuty correlates individual signals into a single Critical *attack sequence* finding. It started with IAM and S3, added EKS in June 2025, and EC2 and ECS (`AttackSequence:EC2/CompromisedInstanceGroup`, `AttackSequence:ECS/CompromisedCluster`) in December 2025. It's included at no extra cost.

**What GuardDuty won't tell you:** that you're one unpatched library away from the incident it's about to detect. It doesn't inventory software or look at CVEs. For what the individual findings mean, see [GuardDuty finding types explained](/posts/aws-guardduty-finding-types/).

---

## Where they overlap (and where they only look like they do)

Several areas look like overlap but aren't:

**EC2 agents.** Inspector's agent-based scanning uses the **SSM Agent**. GuardDuty Runtime Monitoring uses its **own security agent**. Different agents, different jobs: one reports what software is installed, the other reports what that software is *doing*. You can run both on the same instance.

**EBS snapshots.** Both services can scan EBS snapshots without an agent: Inspector to inventory packages and find CVEs, GuardDuty to look for malware. Inspector does it on a schedule; GuardDuty Malware Protection for EC2 is mostly triggered by a suspicious finding (or run on demand).

**Containers.** Inspector scans the *image* in ECR, before and between deployments. GuardDuty watches the *running container* through Runtime Monitoring and EKS audit logs. Image hygiene vs. live behavior.

**Lambda.** Inspector scans the function's dependencies and code. GuardDuty Lambda Protection watches the network activity of invocations, for example a function suddenly talking to a crypto-mining pool.

**Where they genuinely meet:** both are regional, both support AWS Organizations with a delegated administrator, and both send findings to Security Hub and EventBridge. That last part is how you connect them, covered in the routing section below.

---

## How they work together: one vulnerability, two services

Take any Log4Shell-style library bug:

1. **A new CVE is published.** Inspector re-evaluates your inventory automatically and raises findings on the ECR images and EC2 instances that include the affected package. The ones that are network-reachable with a public exploit float to the top.
2. **You have a window.** This is where vulnerability management earns its keep: patch, rebuild the image, redeploy. If you have a remediation SLA, this is where it applies; [Vulnerability Management SLAs](/posts/vulnerability-management-sla-design/) covers how to design realistic ones.
3. **Something didn't get patched in time and gets exploited.** GuardDuty Runtime Monitoring flags the reverse shell (`Execution:Runtime/ReverseShell`), then the miner calling home (`CryptoCurrency:EC2/BitcoinTool.B!DNS`). Extended Threat Detection rolls the steps into one attack sequence.
4. **You respond.** Isolate the instance, preserve evidence, rotate whatever its role could reach. The [AWS incident response guide](/posts/incident-response-aws-guide/) has the first-15-minutes checklist, and the [cryptomining scenario](/posts/aws-incident-response-scenarios/) walks through containment.

Inspector gives you the chance to avoid step 3. GuardDuty makes sure step 3 doesn't go unnoticed. Neither replaces the other, which is the whole answer to "Inspector vs GuardDuty."

---

## What they cost: real 2026 rates

Each service has its own pay-as-you-go price. These are the US East (N. Virginia) rates from the AWS pricing pages as of December 2026; other Regions differ slightly.

**Amazon Inspector** bills per resource scanned:

| What's scanned | Price |
|---|---|
| EC2 instance, agent-based | $1.2528 per instance per month |
| EC2 instance, agentless | $1.75 per instance per month |
| ECR image, initial scan | $0.09 per image |
| ECR image, rescan | $0.01 per rescan |
| Lambda function, standard scanning | $0.30 per function per month |
| Lambda function, standard + code scanning | $0.90 per function per month |
| CIS scan | $0.03 per instance per assessment |

**Amazon GuardDuty** bills by volume:

| What's analyzed | Price |
|---|---|
| CloudTrail management events | $4.00 per million events |
| VPC Flow Logs and DNS logs | $1.00 per GB for the first 500 GB, then $0.50 and $0.25 at higher volumes |
| S3 data events (S3 Protection) | $0.80 per million events for the first 500 million |
| Runtime Monitoring on EC2 | $1.50 per vCPU per month for the first 500 vCPUs |

**A worked example.** A small production account with 20 EC2 instances (80 vCPUs in total), 50 container images in ECR and 30 Lambda functions:

- **Inspector:** 20 × $1.2528 ≈ $25 for EC2, about $5 for the initial ECR scans plus a few dollars of rescans, and 30 × $0.30 = $9 for Lambda. Roughly **$40 a month**.
- **GuardDuty:** depends on log volume. With 5 million management events ($20) and 30 GB of flow and DNS logs ($30), the foundational detection is about $50. Runtime Monitoring on all 80 vCPUs adds $120.

The surprise is usually on the GuardDuty side: Runtime Monitoring on large fleets, and S3 Protection on very busy buckets. Inspector's cost is predictable because it scales with resource counts you already know. For a line-by-line breakdown of the GuardDuty bill, see [AWS GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/).

### Standalone or through Security Hub

The new **AWS Security Hub** adds a second way to buy them:

- The **Essentials plan** bundles posture management (Security Hub CSPM) and vulnerability management *powered by Inspector* into a single per-resource price, counted across EC2 instances, ECR images, Lambda functions, and IAM users and roles.
- The **Threat Analytics plan** adds GuardDuty-powered threat detection on top. As of October 2026, GuardDuty Runtime Monitoring is billed through Security Hub in accounts where it's enabled.

Which is cheaper depends entirely on your resource counts and log volume; there's no universal answer. The Security Hub console has a **cost estimator** that compares the bundled plans against standalone pricing for your actual numbers. Use it before committing, and use the free trials (15 days for Inspector, 30 for GuardDuty) to get real figures instead of guesses.

### Cost controls worth setting on day one

- **Inspector:** set the ECR rescan duration to how long images actually stay in use, scope enhanced scanning to the repositories that matter, and exclude throwaway EC2 instances with the `InspectorEc2Exclusion` tag.
- **GuardDuty:** check the usage page at the end of the trial before rolling S3 Protection and Runtime Monitoring out org-wide. (More in [AWS Security Monitoring Tools & Services](/posts/affordable-aws-security-monitoring/).)

---

## Turning both on from the CLI

In a multi-account setup, enable both from the management account by delegating them to your security tooling account, then configure them there:

```bash
# From the management account: delegate both services (once per Region)
aws guardduty enable-organization-admin-account --admin-account-id 111122223333
aws inspector2 enable-delegated-admin-account --delegated-admin-account-id 111122223333
```

In a single account, or in the delegated admin account itself:

```bash
# GuardDuty: one detector per account per Region
aws guardduty create-detector --enable

# Inspector: choose what to scan
aws inspector2 enable --resource-types EC2 ECR LAMBDA

# Inspector: agentless fallback for instances without SSM, and a 30-day ECR rescan window
aws inspector2 update-configuration \
  --ec2-configuration scanMode=EC2_HYBRID \
  --ecr-configuration rescanDuration=DAYS_30
```

`EC2_HYBRID` scans instances with the SSM Agent through the agent and the rest agentlessly; the other option, `EC2_SSM_AGENT_BASED`, skips instances that don't have the agent. Add `LAMBDA_CODE` or `CODE_REPOSITORY` to `--resource-types` if you want code scanning too.

**Check what Inspector is actually scanning.** The most common gap is EC2 instances that Inspector can't reach, usually because the SSM Agent isn't running or the instance profile lacks permissions. `list-coverage` shows them:

```bash
aws inspector2 list-coverage \
  --filter-criteria '{"scanStatusCode":[{"comparison":"EQUALS","value":"INACTIVE"}]}' \
  --query 'coveredResources[].{id:resourceId,type:resourceType,reason:scanStatus.reason}' \
  --output table
```

The `reason` column tells you why each resource isn't being scanned.

**Pull the findings that matter first.** Critical vulnerabilities with a known exploit, and GuardDuty findings rated High or above:

```bash
# Inspector: active, critical, exploit available
aws inspector2 list-findings \
  --filter-criteria '{
    "findingStatus":[{"comparison":"EQUALS","value":"ACTIVE"}],
    "severity":[{"comparison":"EQUALS","value":"CRITICAL"}],
    "exploitAvailable":[{"comparison":"EQUALS","value":"YES"}]
  }' \
  --query 'findings[].{title:title,score:inspectorScore,resource:resources[0].id}' \
  --output table

# GuardDuty: severity 7 and above
DETECTOR_ID=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws guardduty list-findings --detector-id "$DETECTOR_ID" \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'
```

If you're starting from scratch, [the GuardDuty setup guide](/posts/aws-guardduty-setup/) covers the console path and the first findings to expect.

---

## Route their findings to different places

The fastest way to make both services useless is to send all their findings to one Slack channel. Inspector produces a steady stream of things to *fix this week*; GuardDuty produces occasional things to *look at now*. They need different destinations.

**Inspector → your patching workflow** (tickets with an SLA). This EventBridge pattern matches new or updated Critical and High findings that are still open:

```json
{
  "source": ["aws.inspector2"],
  "detail-type": ["Inspector2 Finding"],
  "detail": {
    "severity": ["CRITICAL", "HIGH"],
    "status": ["ACTIVE"]
  }
}
```

Inspector also emits events when a finding is closed after you patch, so filtering on `ACTIVE` matters; without it you'll open a ticket for every fix too.

**GuardDuty → your alerting** (Slack or pager). GuardDuty severity is numeric, so use a numeric match:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7] }]
  }
}
```

Severity 7 and above is High and Critical. Send Medium findings to a daily digest instead of a pager, or the pager stops being taken seriously.

Both services also send findings to Security Hub, which is the right place to *review* them together. EventBridge is the right place to *act* on them.

---

## Which should you turn on first?

**GuardDuty first, for almost everyone.** It needs no agents and no configuration, it covers your whole account from day one, and it catches the thing behind most AWS incidents: a stolen credential being used. Even an all-serverless account with nothing for Inspector to scan benefits from GuardDuty.

**Then Inspector, as soon as you have EC2 instances or container images you're responsible for patching.** If you run workloads on instances or ship images through ECR, unscanned CVEs are your largest attack surface, and Inspector is the lowest-effort way to see them.

**Inspector moves up the list if** you're heading into an audit. SOC 2, ISO 27001 and PCI DSS assessors all ask for vulnerability-scanning evidence, and Inspector (plus its CIS scans) produces it. ([ISO 27001 audit prep on AWS](/posts/iso-27001-aws-audit-prep/) covers what else they'll ask for.)

**You probably don't need Inspector yet if** you're fully serverless with managed runtimes and few dependencies, or everything runs on managed services where AWS does the patching.

---

## What neither of them covers

Even with both on, there are gaps worth knowing about:

- **Misconfigurations.** Public buckets, overly broad IAM, disabled logging: that's posture management, Security Hub CSPM or Prowler. See [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) and [Prowler vs Security Hub](/posts/prowler-vs-aws-security-hub/).
- **Over-permissioned roles.** Neither service tells you that a role has far more access than it uses. That's IAM Access Analyzer's job; [enforcing least privilege in AWS](/posts/aws-enforcing-least-privilege/) walks through it.
- **Investigation.** GuardDuty tells you *that* something happened; reconstructing *what* happened is still CloudTrail work. [CloudTrail log analysis](/posts/aws-cloudtrail-log-analysis/) covers the queries.
- **Credentials that leaked outside AWS.** Both services work on what's inside your account. A developer's console session stolen by an infostealer, or a password reused from a breach, is invisible to both until someone *uses* it. Catching that earlier means watching outside your account; that's what [credential exposure monitoring](/monitoring/) is for, and [this post on leaked AWS credentials](/posts/leaked-aws-credentials/) explains the timeline.

---

## The short version

- **Inspector = vulnerability management.** Continuous CVE scanning for EC2, ECR, Lambda and code, with network reachability and CIS checks. Prevents incidents.
- **GuardDuty = threat detection.** Managed analysis of account, network, runtime and malware signals, with multi-step attack correlation. Detects incidents.
- **They don't compete.** The apparent overlaps (agents, snapshots, containers, Lambda) are two different views of the same resources.
- **Turn on GuardDuty first**, add Inspector when you have instances or images to patch, route their findings to different places, and compare standalone pricing against the Security Hub plans with your own numbers.

> **Want help deciding how these fit your AWS setup?** Turning both services on takes an afternoon. Making their findings actually get acted on (what to enable where, how to route findings, what SLAs your team can realistically meet) is the part that takes thought. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### Do I need both Amazon Inspector and GuardDuty?

If you run EC2 instances, container images or Lambda functions with third-party dependencies, yes. Inspector finds the vulnerabilities in those workloads; GuardDuty detects someone exploiting them or using stolen credentials. If your account is fully serverless on managed runtimes, GuardDuty alone is a reasonable start.

### Does GuardDuty scan for vulnerabilities?

No. GuardDuty doesn't inventory software or report CVEs. It looks for malicious behavior in logs and runtime activity, and it scans for malware (not vulnerabilities) on EBS volumes, S3 objects and backups. Vulnerability scanning is Inspector's job.

### Is Inspector worth it for one small server?

Usually yes, if the server runs software you patch yourself. Agent-based scanning for one EC2 instance is about $1.25 a month in US East, and the 15-day free trial shows you what it finds before you pay anything. For a single instance, the bigger question is whether you'll act on the findings; if nobody patches, the scanner only produces a list.

### What's the difference between Inspector, GuardDuty and Macie?

Inspector finds vulnerabilities in workloads, GuardDuty detects active threats, and Macie finds sensitive data (such as personal data) stored in S3. Macie answers "what would hurt if it leaked"; the other two answer "how could it be attacked" and "is it being attacked."

---

**Related guides:**
- [GuardDuty vs Security Hub: Key Differences & When to Use Both](/posts/aws-guardduty-vs-security-hub/): how both services feed into Security Hub
- [GuardDuty Runtime Monitoring: Setup, Cost & When to Use It](/posts/aws-guardduty-runtime-monitoring/): the runtime agent in depth
- [GuardDuty Alternatives: AWS Threat Detection Tools Compared](/posts/aws-guardduty-alternatives/): when GuardDuty alone isn't enough
- [Vulnerability Prioritization Beyond CVSS](/posts/vulnerability-prioritization-beyond-cvss/): what to fix first once Inspector starts producing findings
- [Vulnerability Scanner Architecture: What to Scan, How to Dedupe, When to Build](/posts/vulnerability-scanner-architecture/): where a managed scanner like Inspector fits in a full program
- [AWS Incident Response Guide](/posts/incident-response-aws-guide/): what to do when a GuardDuty finding turns out to be real
