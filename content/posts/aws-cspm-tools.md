---
title: "AWS CSPM Tools Compared: What a Small Team Actually Needs (2026)"
date: 2026-12-09
lastmod: 2026-12-09
draft: false
description: "AWS CSPM tools compared for teams with 1–50 accounts: Security Hub's new per-resource pricing, Prowler and Prowler Cloud, Steampipe, Cloud Custodian, and CNAPPs like Wiz, Orca and Defender for Cloud. What each costs, what it's good at, and which one fits your situation."
summary: "A practical comparison of AWS cloud security posture management tools in 2026: open-source scanners, AWS Security Hub after its move to per-resource pricing, Prowler Cloud, and the big CNAPPs. Real pricing, a cost example for ten accounts, and a decision framework by team size and situation."
slug: "aws-cspm-tools"
tags: ["aws", "cspm", "security-hub", "prowler", "cloud-security", "compliance"]
keywords: ["aws cspm tools", "cspm tools for aws", "best cspm for aws", "aws cloud security posture management", "aws security hub alternatives", "prowler alternatives", "open source cspm aws", "security hub pricing 2026", "wiz vs security hub", "cspm vs cnapp"]
categories: ["Cloud Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-cspm-tools/"
enable_comments: true
---

Most teams start looking for a CSPM tool for one of two reasons. A customer or an auditor asked how you monitor your AWS configuration, and "we check it sometimes" isn't an answer. Or someone ran a scanner once, got 3,000 findings, and now wants a tool that makes the list manageable.

Both are good reasons. The trap is that the CSPM market is sold as if every team needs a platform built for a 500-account enterprise. Most teams with fewer than 20 AWS accounts don't. They need something that checks their configuration continuously, puts the important findings in front of a person, and produces evidence that it's happening.

This post compares the options in four groups: open-source scanners, AWS's own Security Hub, managed Prowler, and the big CNAPP platforms. For each: what it does, what it costs, and when it's the right pick.

---

## What a CSPM Tool Does (and Doesn't)

A cloud security posture management tool reads your cloud configuration and compares it against a set of rules: S3 buckets that allow public access, security groups open to the internet on SSH, IAM users without MFA, CloudTrail disabled in a region, unencrypted RDS instances. Each failed rule becomes a finding. Most tools map their rules to frameworks like CIS, the AWS Foundational Security Best Practices, SOC 2, ISO 27001 and PCI DSS, so the same scan doubles as compliance evidence.

What a CSPM doesn't do on its own:

- **Threat detection.** A CSPM tells you a door is unlocked. It doesn't tell you someone walked through it. That's GuardDuty's job ([GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) covers the split).
- **Vulnerability scanning.** Outdated packages in your EC2 instances and container images are Inspector's territory ([Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/)).
- **Fixing anything.** A few tools can auto-remediate, but in practice almost every finding needs a person to decide whether it's real and who should fix it.

The lines are blurring. The big platforms (CNAPPs, "cloud-native application protection platforms") bundle posture, vulnerability scanning, identity analysis and runtime detection into one product, and AWS has done the same thing with the new Security Hub. That bundling is most of what you're paying for when prices jump.

---

## The Short Answer

| Tool | Type | Pricing | Best for | Watch out for |
|---|---|---|---|---|
| **Prowler** (open source) | Scanner, CLI + self-hosted UI | Free (Apache-2.0) | Audits, CI checks, tight budgets | You run and schedule it |
| **Prowler Cloud** | Managed Prowler | $79/account/month (annual) | Multi-cloud teams, no ops time | Per-account price adds up past ~30 accounts |
| **AWS Security Hub** | AWS-native, bundled | Per resource unit, monthly | AWS-only teams who want it built in | Bill depends on EC2 count; AWS only |
| **Steampipe + Powerpipe** | SQL over cloud APIs + compliance dashboards | Free (open source) | Teams who want custom queries and reports | More DIY than Prowler |
| **Cloud Custodian** | Policy-as-code engine | Free (Apache-2.0) | Auto-remediation, enforcing rules | You write the policies |
| **Wiz, Orca, Defender for Cloud, Cortex Cloud** | CNAPP platforms | Annual contracts, quote-based | 50+ accounts, multi-cloud, a security team to run it | Cost, and paying for features you won't use |

---

## Open-Source Scanners

### Prowler

[Prowler](https://github.com/prowler-cloud/prowler) is the default open-source CSPM for AWS, and the most actively developed one by a distance. Its README lists 662 AWS checks across 86 services and 50 compliance frameworks, and it also covers Azure, Google Cloud, Kubernetes, GitHub and Microsoft 365.

You can run it three ways:

```bash
# One-off scan of the current account, all checks
prowler aws

# Only what a SOC 2 auditor would care about
prowler aws --compliance soc2_aws

# A single check, e.g. privilege escalation paths in customer-managed policies
prowler aws --checks iam_policy_allows_privilege_escalation
```

Beyond the CLI there's a self-hosted web app (Prowler Local Server, run with Docker Compose) that stores scan history and shows findings in a UI. For a small team, a monthly scheduled scan from CI or a Fargate task, with the results going to a shared dashboard, is a perfectly good posture program.

The cost is your time: scheduling scans across accounts, deciding where results go, and keeping it upgraded. If you already use Security Hub, Prowler can send its findings there, which is the setup I describe in [Prowler vs AWS Security Hub](/posts/prowler-vs-aws-security-hub/).

### Steampipe and Powerpipe

[Steampipe](https://steampipe.io) lets you query cloud APIs with SQL (`select * from aws_s3_bucket where ...`), and Powerpipe runs packs of those queries as compliance benchmarks with dashboards. The AWS compliance mod covers CIS, AWS Foundational Security Best Practices, SOC 2, PCI DSS and more.

It's the right pick if your team thinks in SQL and wants custom reports, for example "every security group open to the internet, joined with the EC2 instances using it and their owner tag." It takes more assembly than Prowler to get a basic posture program running.

### Cloud Custodian

[Cloud Custodian](https://cloudcustodian.io) is different in kind: it's a policy engine, not a scanner. You write YAML policies ("find S3 buckets without encryption and turn it on", "stop EC2 instances without an owner tag after 24 hours"), and it can act on what it finds. It's the strongest open-source option for automatic remediation, and the least useful as an out-of-the-box compliance report, because you write the rules yourself.

### CloudSploit and ScoutSuite

CloudSploit, the open-source version of Aqua's CSPM, is still maintained but sees far less activity than Prowler. ScoutSuite, which a lot of older guides still recommend, hasn't had a commit since May 2024. I wouldn't start anything new on it.

---

## AWS Security Hub (After the 2025 Changes)

If you last looked at Security Hub a couple of years ago, it has changed. AWS rebuilt it into a bundled product sold as plans, and the old posture-checking feature is now one capability inside it, called **Security Hub CSPM**.

The **Essentials** plan, which is the base you have to enable, includes:

- Security Hub CSPM (the configuration checks and compliance standards)
- Inspector standard scanning for EC2, ECR images and Lambda, plus Inspector's CIS benchmark assessments
- Exposure findings and risk analytics that combine signals into "this resource is actually exploitable" findings
- Unused access findings, network scanning, and an AI resource inventory
- The AWS Config recorder that the checks depend on
- Findings ingestion, aggregation and automation rules

GuardDuty threat detection is an add-on (Threat Analytics), and some Inspector features, like Lambda code scanning and EC2 AMI scanning, are add-ons too.

**Pricing changed with it.** Instead of paying per security check, you pay per "resource unit" per month, with unlimited checks and findings included. Only four resource types count:

| Resource | Weight |
|---|---|
| EC2 instance | 1 unit |
| Lambda function | 1/12 unit (12 functions = 1 unit) |
| ECR container image | 1/18 unit (18 images = 1 unit) |
| IAM user or role | 1/125 unit (125 identities = 1 unit) |

Everything else you run, such as S3 buckets, RDS databases and security groups, is monitored at no extra cost. At the time of writing the Essentials price is about $3.75 per resource unit per month in us-east-1. Run your own numbers in AWS's cost estimator before you budget, because the total swings with your EC2 count. There's a 30-day free trial per account and region.

**Where it fits:** AWS-only teams that want posture, vulnerability scanning and exposure analysis without running anything themselves, and want it on the AWS bill. Turning it on through AWS Organizations with a delegated admin account takes an afternoon.

**Where it doesn't:** anything outside AWS, and environments with large fleets of EC2 instances, where the per-instance unit makes it expensive compared with per-account pricing.

---

## Managed Prowler: Prowler Cloud

Prowler Cloud is the same scanner run for you as a SaaS. The list price is $79 per cloud account per month billed annually, or $99 month to month, where a "cloud account" is an AWS account, Azure subscription, GCP project, GitHub repository or Microsoft 365 tenant. It includes 50,000 resources pooled across your tenant, organization-wide onboarding, attack paths, Jira and Slack integrations, and SSO. There's a 7-day free trial.

Because it charges per account instead of per resource, it's predictable. A ten-account AWS organization costs the same whether you run 20 EC2 instances or 500. That makes it a strong option for multi-cloud teams and for EC2-heavy environments. It gets less attractive as account counts climb, because many of those accounts will be sandboxes with almost nothing in them.

---

## CNAPP Platforms: Wiz, Orca, Defender for Cloud and Others

This is the enterprise end: Wiz (now part of Google Cloud, after an acquisition that closed in March 2026), Orca, Microsoft Defender for Cloud, Palo Alto's Prisma Cloud (now part of Cortex Cloud), Sysdig and Fortinet's FortiCNAPP. They connect agentlessly through a cross-account role, build a graph of your resources, identities, vulnerabilities and network paths, and show you which findings combine into a real attack path. That graph is the genuine differentiator: "this EC2 instance has a critical CVE, is reachable from the internet, and has a role that can read your customer data bucket" is much more useful than three separate findings.

Prices are mostly unpublished and negotiated annually. One public data point: Orca's AWS Marketplace listing prices a one-month contract at $7,000 for up to 100 concurrent workloads. Defender for Cloud is the exception on entry cost: its Foundational CSPM tier is free and covers AWS accounts, with paid Defender CSPM billed per server, database and storage resource. That makes it worth a look if you're already a Microsoft shop.

**When a CNAPP makes sense:** dozens of accounts or several clouds, heavy Kubernetes, a security team of at least a couple of people who will work the findings every day, and an attack surface where prioritization across signals is worth real money.

**When it doesn't:** a 5-account startup with no security engineer. The tool will find more than anyone has time to fix, and you'll pay for depth nobody uses. Most of the value of any of these tools comes from someone acting on the findings, not from the number of checks.

---

## What Ten Accounts Actually Costs

A realistic small-company organization: 10 AWS accounts (production, staging, dev, a few sandboxes, logging, security), 30 EC2 instances, 240 Lambda functions, 360 ECR images and 500 IAM roles.

| Option | Monthly cost (approx.) | How it's calculated |
|---|---|---|
| Prowler open source | Under $10 compute, plus your time | A scheduled Fargate task scanning each account |
| Security Hub Essentials | About $280 | 30 + 20 + 20 + 4 = 74 resource units × ~$3.75 |
| Prowler Cloud | $790 | 10 accounts × $79 (annual billing) |
| Orca (public Marketplace tier) | $7,000 | Up to 100 workloads, one-month contract |

Two things change the picture. With 300 EC2 instances instead of 30, Security Hub rises to roughly $1,300 a month while Prowler Cloud stays at $790. And the Security Hub figure includes Inspector vulnerability scanning, which you'd otherwise pay for separately, so it isn't a like-for-like comparison with a pure CSPM.

{{< newsletter-box >}}

---

## What Auditors Actually Look For

If the trigger is SOC 2 or ISO 27001, it helps to know that auditors don't care which tool you use. They look for three things:

1. **Monitoring is continuous.** A scan that runs on a schedule (or a service that's always on), not a one-off before the audit.
2. **Findings reach a person.** High and critical findings create a ticket or an alert with an owner, not just a dashboard nobody opens.
3. **There's a record of what happened.** Fixed, accepted as a risk with a reason, or suppressed as a false positive, with dates.

A free Prowler scan that feeds Jira and gets reviewed every week passes that test. An expensive CNAPP that nobody logs into doesn't. [SOC 2 on AWS](/posts/soc-2-aws/) and [ISO 27001 for AWS](/posts/iso-27001-aws-audit-prep/) go through the rest of the evidence auditors ask for.

---

## Mistakes That Make Any Tool Useless

The tool choice matters less than how it's rolled out. These are the mistakes I see most often:

- **Enabling every standard on day one.** CIS, AWS Foundational Security Best Practices, PCI DSS and NIST together produce thousands of overlapping findings. Start with one standard (AWS Foundational Security Best Practices is a good default) and only critical and high severity.
- **No owner for findings.** If findings land in a shared channel, nobody owns them. Route them by account or tag to the team that runs the resource.
- **Suppressing without a reason.** Suppressing a finding is fine; doing it without a written reason and a date to revisit is how real problems disappear.
- **Scanning only production.** Attackers like dev and sandbox accounts precisely because nobody watches them. Enroll every account in the organization automatically.
- **Treating the score as the goal.** A 95% compliance score with the one public S3 bucket holding customer data still unfixed is a bad result. Sort by impact, not by count.

---

## Decision Framework

**You have 1–10 AWS accounts, AWS only, no security engineer:**
Turn on Security Hub Essentials through AWS Organizations with one standard, and add GuardDuty. If budget is very tight, run open-source Prowler monthly instead and track the findings in your issue tracker.

**You're on AWS plus Azure, GCP, GitHub or Microsoft 365:**
Prowler Cloud. One tool and one price model across all of them, without running infrastructure.

**You have a large EC2 fleet but few accounts:**
Compare Prowler Cloud's per-account price against Security Hub's per-instance units with your real numbers. Per-account pricing usually wins.

**You want rules enforced automatically, not just reported:**
Cloud Custodian for the remediation, alongside Prowler or Security Hub for reporting.

**You want custom queries and reports across everything:**
Steampipe and Powerpipe.

**You have 50+ accounts, multiple clouds, heavy Kubernetes and a security team:**
Now a CNAPP is worth evaluating. Run proofs of concept with two vendors against your real environment, and judge them on how well they prioritize, not how many findings they produce.

---

## Key Takeaway

For most small and mid-size AWS teams, the realistic choice is between AWS Security Hub and Prowler, open source or managed. Security Hub is the easiest if you're AWS-only and your EC2 count is modest; Prowler Cloud is the most predictable if you're multi-cloud or EC2-heavy; open-source Prowler is the cheapest if you have the time to run it. The enterprise platforms are good products aimed at a bigger problem than most teams have yet.

Whichever you pick, the work is the same: one standard to start, findings routed to owners, and a record of what was fixed and why.

> **Not sure which setup fits your accounts, or drowning in findings from the one you have?** I set up posture monitoring for small teams on AWS: picking the tool, rolling it out across the organization, cutting the noise and routing findings to the people who own them. [Book a free 30-minute call](/consulting/) and we'll work out what you need.

---

**Related guides:**
- [Prowler vs AWS Security Hub: Why They're Not Actually Alternatives](/posts/prowler-vs-aws-security-hub/)
- [GuardDuty vs Security Hub: Key Differences & When to Use Both](/posts/aws-guardduty-vs-security-hub/)
- [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/)
- [AWS Security Checklist: The 30-Minute Audit I Run on Every Account](/posts/aws-security-checklist-2026/)
- [SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For](/posts/soc-2-aws/)
- [AWS Security Monitoring Tools & Services: A Real Stack From $25/Month](/posts/affordable-aws-security-monitoring/)
