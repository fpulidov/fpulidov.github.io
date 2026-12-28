---
title: "PCI DSS on AWS: A Requirement-by-Requirement Checklist (v4.0.1)"
date: 2026-12-21
lastmod: 2026-12-28
draft: false
description: "PCI DSS v4.0.1 on AWS, one requirement at a time: what AWS covers, how to shrink scope, and the CLI checks and evidence for segmentation, MFA, logging and scanning."
summary: "A practitioner's PCI DSS v4.0.1 checklist for AWS: what AWS's attestation covers and what it doesn't, how to keep the cardholder data environment small, all twelve requirements mapped to AWS services, and the commands and evidence for segmentation, access, logging and vulnerability testing."
slug: "pci-dss-aws"
tags: ["aws", "compliance", "pci-dss", "governance", "logging", "iam"]
keywords: ["pci dss aws", "pci dss on aws", "aws pci compliance checklist", "pci dss 4.0.1 aws", "pci dss aws shared responsibility", "aws security hub pci dss", "pci dss cardholder data environment aws", "aws artifact pci aoc", "pci dss segmentation aws", "pci dss saq aws"]
categories: ["Cloud Security", "Compliance"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/pci-dss-aws/"
enable_comments: true
---

I'm running a PCI DSS program on AWS right now, through a self-assessment (SAQ). This is the checklist I wish I'd had at the start: what AWS covers for you, how to keep the scope small, and what each of the twelve requirements means in an AWS account, with the commands that produce the evidence.

It's written for a small team whose AWS accounts store, process or transmit card data, or can affect the security of the systems that do. I'm not a QSA. Your assessor, or your acquirer for a self-assessment, has the final word on how a requirement applies to you.

---

## The Short Answer

- **AWS is a PCI DSS Level 1 service provider.** Its Attestation of Compliance covers the physical data centres and the infrastructure under its services. Everything you configure on top is yours.
- **Scope is the decision that matters most.** Put the cardholder data environment (CDE) in its own AWS accounts, keep it as small as possible, and know what connects to it.
- **Since March 31, 2025, the v4.0 "future-dated" requirements are mandatory.** The ones that bite on AWS: MFA for everyone accessing the CDE, not just admins, automated log review, managing every vulnerability (not just critical and high), and authenticated internal scanning.
- **Security Hub CSPM has a PCI DSS v4.0.1 standard** with over a hundred automated controls. Turn it on, but it checks configuration, not compliance. Most of PCI DSS is process and evidence.
- **Some things AWS doesn't do for you at all:** external scans by an Approved Scanning Vendor (ASV), penetration tests, segmentation tests and file integrity monitoring on your instances.

---

## First: What AWS Covers, and What It Doesn't

AWS is assessed every year as a PCI DSS Level 1 service provider. Two documents in **AWS Artifact** (console → Artifact → Reports) matter:

- **The AWS PCI DSS Attestation of Compliance (AOC):** proof that AWS's side is assessed, and the list of services in scope. Check that every service your CDE uses is on it.
- **The PCI DSS Responsibility Summary:** requirement by requirement, what AWS owns, what you own and what's shared.

The rule of thumb: AWS covers the building, the hardware and the hypervisor. Physical security (Requirement 9) for the data centres is fully inherited. Almost everything else is shared or yours: how you configure security groups, who has access, what you log, how you patch, how you encrypt.

AWS is also one of your third-party service providers under Requirement 12.8. Keep the AOC on file and note the date you downloaded it; it's renewed every year.

---

## Step 1: Get the Scope Right

Everything else depends on this. The CDE is every system that stores, processes or transmits cardholder data, plus everything connected to it or able to affect its security. On AWS, "connected" reaches further than people expect:

- **The CI/CD pipeline** that deploys into the CDE can change it, so it's in scope.
- **The identity provider and the IAM Identity Center** setup that grants access to the CDE are in scope.
- **The log archive account** holding CDE logs is in scope, because it holds the audit trail.
- **A shared VPC, a transit gateway or VPC peering** into the CDE can pull the other side in unless it's segmented and tested.
- **Backups, snapshots and test environments** are in scope if they contain card data. Test data with real card numbers is a classic finding.

What keeps scope small:

1. **Don't store card data you don't need.** A hosted payment page or an iframe from your payment provider, with tokens instead of card numbers, can take most of your stack out of scope.
2. **Give the CDE its own AWS accounts** in a separate organizational unit, with SCPs that protect logging and detection. Account boundaries are the cleanest segmentation AWS offers.
3. **Keep shared services out of the CDE accounts' trust**, or accept that they're in scope and secure them to the same level.
4. **Write the scope down with a data-flow diagram**, and confirm it at least once a year (Requirement 12.5.2). Service providers have to do it every six months (12.5.2.1).

Here's the layout I'd start from:

```text
Organization
├── Security OU
│   ├── log-archive       (in scope: holds CDE audit logs)
│   └── security-tooling  (in scope: GuardDuty / Security Hub CSPM admin)
├── CDE OU                (SCPs: no disabling logging or detection)
│   ├── cde-prod
│   └── cde-nonprod       (no real card data, ever)
└── Workloads OU          (out of scope if segmented and tested)
    ├── app-prod
    └── app-dev
```

---

## The Twelve Requirements on AWS

| # | Requirement | AWS pieces | What's on you |
|---|---|---|---|
| 1 | Network security controls | Security groups, NACLs, AWS Network Firewall, VPC design | No direct public access to the CDE; rules justified and reviewed every six months (1.2.7) |
| 2 | Secure configurations | Hardened AMIs, AWS Config, Systems Manager | Configuration standards for every system type; no default passwords |
| 3 | Protect stored account data | KMS, tokenization, S3/EBS/RDS encryption | Don't store card data you don't need; card numbers unreadable where stored (3.5.1); key management |
| 4 | Encrypt card data in transit | ALB / CloudFront TLS policies, ACM | Strong TLS on public endpoints; an inventory of trusted keys and certificates (4.2.1.1) |
| 5 | Protect against malware | GuardDuty Malware Protection (partly) | Anti-malware where systems are at risk; anti-phishing controls (5.4.1) |
| 6 | Secure systems and software | Inspector, AWS WAF, CodeGuru/CI scanners | Critical patches within one month (6.3.3); WAF or equivalent on public web apps (6.4.2); payment page scripts (6.4.3) |
| 7 | Restrict access by need to know | IAM, Identity Center permission sets | Access reviews every six months (7.2.4); application and system accounts reviewed (7.2.5) |
| 8 | Identify and authenticate users | Identity Center, IAM, MFA | Unique IDs, MFA for all non-console access into the CDE (8.4.2), inactive accounts disabled after 90 days (8.2.6) |
| 9 | Physical access | Inherited from AWS for data centres | Your offices, devices and media, if relevant |
| 10 | Log and monitor | CloudTrail, VPC Flow Logs, CloudWatch, GuardDuty | 12 months of logs, 3 immediately available (10.5.1); automated log review (10.4.1.1); alerts when security controls fail (10.7.2) |
| 11 | Test security regularly | Inspector, GuardDuty, Network Firewall | ASV scans, penetration and segmentation tests, change detection |
| 12 | Policies and program | AWS Artifact (AOC, Responsibility Summary) | Targeted risk analyses, scope confirmation, incident response plan, vendor management |

The next sections cover the four areas where the AWS work is heaviest: segmentation, access, logging and testing.

---

## Segmentation and Network Controls (Requirements 1 and 11.4.5)

On AWS, network security controls are mostly security groups, NACLs and, if you need traffic inspection, AWS Network Firewall. The assessor wants three things: no unnecessary paths into the CDE, every allowed path justified, and proof that the segmentation works.

Start by looking for the obvious gaps in each CDE account:

```bash
# Security groups that allow inbound traffic from anywhere
aws ec2 describe-security-groups \
  --query "SecurityGroups[?IpPermissions[?IpRanges[?CidrIp=='0.0.0.0/0']]].[GroupId,GroupName,VpcId]" \
  --output table

# Default VPCs still present (delete them in CDE accounts)
aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[].VpcId"

# VPC Flow Logs: every CDE VPC should have one
aws ec2 describe-flow-logs --query "FlowLogs[].[ResourceId,LogDestination]" --output table
```

Run them in every region you use, not just your main one.

Then:

- **Only load balancers or CloudFront sit in public subnets.** Instances and databases in the CDE stay private.
- **Use security-group references, not CIDR ranges,** between tiers, so a rule says "the app tier can reach the database" rather than "this /16 can".
- **Use VPC endpoints for AWS services** so CDE traffic to S3, KMS or Secrets Manager doesn't need a route to the internet.
- **Document every rule's business reason.** The six-monthly review (1.2.7) is much faster when each rule has an owner and a reason.

**Segmentation testing (11.4.5)** proves that the out-of-scope networks really can't reach the CDE. It's required at least once a year and after changes to segmentation, and every six months for service providers (11.4.6). On AWS this usually means testing from each out-of-scope account and VPC toward the CDE, including peering and transit gateway paths. It's often done as part of the penetration test, but say so explicitly in the test's scope.

---

## Access and MFA (Requirements 7 and 8)

The future-dated requirement that changes the most on AWS is **8.4.2: MFA for all non-console access into the CDE**, for every user, not just administrators. "Non-console" means anything other than a physical console, so on AWS that's effectively all access. Two design choices make it straightforward:

1. **Humans come in through IAM Identity Center with MFA enforced,** using permission sets for the CDE accounts. No IAM users for people.
2. **Workloads use roles,** never long-term keys. Requirement 8.6 covers application and system accounts: interactive logins only in exceptional cases that are time-limited, documented and approved by management (8.6.1), and passwords changed periodically, based on your own risk analysis (8.6.3). Roles with temporary credentials make that easy to evidence.

**No passwords in code (8.6.2).** If a person could log in with an application or system account, its password can't be hard-coded in scripts, configuration files or source code. Like the rest of 8.6, this has been mandatory since March 31, 2025. Assessors are told to examine the code and config files for it, so look before they do. Check for access keys and tokens in the same pass, because they leak the same way, and search the full Git history: a deleted password is still in every clone. [Gitleaks](https://github.com/gitleaks/gitleaks) does this:

```bash
# Run inside a full (not shallow) clone of each in-scope repository
gitleaks git --redact --report-path gitleaks-report.json .
```

It's good at keys and tokens with a recognisable format, but it can miss short or simple passwords. Search for your service account names and database connection strings as well, and don't treat a clean report as proof. Change every password you find, including the deleted ones, move it to Secrets Manager, and keep the dated report as evidence. If an AWS key turns up, [this guide covers what to do next](/posts/leaked-aws-credentials/).

If IAM users still exist anywhere in scope, find the ones with a password and no MFA:

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d \
  | awk -F, 'NR>1 && $4=="true" && $8=="false" {print $1}'
```

And set the account password policy to the v4.0.1 minimum of 12 characters with letters and numbers (8.3.6):

```bash
aws iam update-account-password-policy \
  --minimum-password-length 12 \
  --require-numbers --require-uppercase-characters --require-lowercase-characters \
  --password-reuse-prevention 4
```

What else the assessor will ask for:

- **Access reviews every six months (7.2.4):** an export of who holds which permission set in each CDE account, signed off by someone who knows the job roles.
- **Inactive accounts disabled within 90 days (8.2.6),** including in your identity provider.
- **Unique IDs:** no shared logins, including for the root user. Root credentials locked away with MFA and an alert on use.

---

## Logging and Monitoring (Requirement 10)

This is where AWS gives you the most, and where the v4.0 changes add the most work.

**What to log:** an organization CloudTrail trail covering all regions, with log file validation; VPC Flow Logs for the CDE VPCs; load balancer and WAF logs; and your application's own logs for access to card data. Check the trail:

```bash
aws cloudtrail describe-trails \
  --query "trailList[].[Name,IsMultiRegionTrail,IsOrganizationTrail,LogFileValidationEnabled]" \
  --output table
aws cloudtrail get-trail-status --name <trail-name> --query IsLogging
```

**Keep logs for 12 months, with the last three immediately available (10.5.1).** An S3 lifecycle rule in the log-archive account does it: keep logs in S3 Standard for 90 days, where Athena can query them, then move them to a Glacier class, and expire them after a year or later. S3 Object Lock on the log bucket protects them from deletion (10.3).

**Automated log review (10.4.1.1).** Manual daily review isn't realistic, and v4.0 now requires automated mechanisms. On AWS that's GuardDuty for threat detection, Security Hub CSPM findings and your own alerts, routed somewhere a person actually reads.

**Alerts when security controls fail (10.7.2).** Someone stopping CloudTrail or deleting the GuardDuty detector should page you. An EventBridge rule in each CDE account and region catches it:

```json
{
  "source": ["aws.cloudtrail", "aws.guardduty", "aws.config"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": [
      "StopLogging", "DeleteTrail", "UpdateTrail",
      "DeleteDetector",
      "StopConfigurationRecorder", "DeleteConfigurationRecorder"
    ]
  }
}
```

An SCP on the CDE OU that denies those same actions is better still; the alert then tells you someone tried.

**Time sync (10.6):** EC2 instances use the Amazon Time Sync Service by default on current Amazon Linux AMIs. Check your own images and containers point at it, and keep the evidence.

**Keep card numbers out of logs.** It's an easy way to put a logging system into scope by accident. CloudWatch Logs data protection policies can detect and mask credit card numbers in log groups; it's worth turning on for CDE log groups as a safety net.

---

## Vulnerability Management and Testing (Requirements 6 and 11)

Four separate obligations, and AWS helps with two of them.

**Internal vulnerability scans (11.3.1).** Amazon Inspector scans EC2 instances, ECR images and Lambda functions continuously, which covers the "at least once every three months" cadence. Two v4.0 changes matter:

- **11.3.1.1:** vulnerabilities that aren't critical or high still have to be managed, on a schedule set by your targeted risk analysis.
- **11.3.1.2:** internal scans must be authenticated. Inspector's agent-based EC2 scanning reads the package inventory from inside the instance through Systems Manager; agree with your assessor how you'll present that.

```bash
aws inspector2 enable --resource-types EC2 ECR LAMBDA

# Open critical findings, with the affected resource
aws inspector2 list-findings \
  --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"}],"findingStatus":[{"comparison":"EQUALS","value":"ACTIVE"}]}' \
  --query "findings[].[title,resources[0].id]" --output table
```

Pair it with **6.3.3**: patches for critical vulnerabilities installed within one month of release. Keep the Inspector export showing when each critical finding opened and closed.

**External scans (11.3.2)** must be done every three months by a PCI SSC Approved Scanning Vendor. Inspector is not an ASV. Point the ASV at every public IP and hostname in scope, and keep the passing reports.

**Penetration tests (11.4.1 to 11.4.4):** external and internal, at least once a year and after significant changes, with the segmentation test included. AWS lets you test most of your own resources without asking first; check its penetration testing policy for the list of permitted services.

**Intrusion detection and change detection (11.5).** GuardDuty covers much of 11.5.1 on AWS by analysing CloudTrail, VPC Flow Logs and DNS logs for the CDE accounts. Some assessors also want network inspection at the CDE perimeter, which is where AWS Network Firewall comes in. For **11.5.2, file integrity monitoring** of critical files, AWS has no native agent for instance file systems; you'll need a tool. Immutable images rebuilt on every deploy reduce how much there is to watch, but agree the approach with your assessor.

If you take card details on a web page, **6.4.3 and 11.6.1** require an inventory of the scripts on your payment pages and detection of unauthorized changes to them. That's outside AWS's tooling; it's a browser-side control.

---

## Automate the Checks: Security Hub CSPM and AWS Config

Security Hub CSPM's PCI DSS v4.0.1 standard runs over a hundred automated controls against your accounts. Enable it in the CDE accounts, preferably through central configuration from the delegated administrator. From the CLI, look up the standard's exact ARN first, then enable it:

```bash
aws securityhub describe-standards \
  --query "Standards[?contains(Name,'PCI')].[Name,StandardsArn]" --output table

aws securityhub batch-enable-standards \
  --standards-subscription-requests StandardsArn=<v4.0.1-standard-arn>
```

Then list the failing controls, most common first. The filter takes the standard's ID, which is the part of its ARN after the `::`:

```bash
aws securityhub get-findings \
  --filters '{"ComplianceAssociatedStandardsId":[{"Value":"<standards-id>","Comparison":"EQUALS"}],"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}],"RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}]}' \
  --query "Findings[].Compliance.SecurityControlId" --output text \
  | tr '\t' '\n' | sort | uniq -c | sort -rn
```

AWS Config also has an "Operational Best Practices for PCI DSS 4.0" conformance pack if you'd rather work in Config.

Both are useful for keeping configuration from drifting between assessments. Neither one makes you compliant. A green dashboard says nothing about your access reviews, risk analyses, incident response plan, ASV scans or penetration tests, and that's most of the assessment.

---

## The Evidence Pack

With a self-assessment you sign the attestation yourself, but your acquirer can ask for the evidence behind it, and you'll want it if there's ever an incident. For each requirement, keep a dated export rather than a screenshot where you can:

- **Scope:** data-flow diagram, account and VPC inventory, the dated scope confirmation.
- **Network:** security group and NACL exports with the reason for each rule; the six-monthly review sign-off; segmentation test report.
- **Access:** permission-set assignments per CDE account; access review sign-offs; MFA enforcement setting; credential report; the dated secret-scan report for in-scope repositories, with what was found and when it was changed (8.6.2).
- **Logging:** trail configuration, lifecycle and Object Lock settings, the EventBridge rules, a sample alert that fired and what happened next.
- **Vulnerabilities:** Inspector exports, ASV passing reports for each quarter, penetration test report with retest results.
- **Program:** targeted risk analyses, incident response plan with the last test date, the AWS AOC and Responsibility Summary with download dates.

---

## Common Mistakes

- **One shared CI/CD account deploying everywhere.** It pulls every account it can deploy to, and itself, into the same conversation. Give the CDE its own pipeline role with its own boundaries.
- **Real card numbers in non-production.** Use the test card numbers your payment provider publishes.
- **Card data in logs, support tickets or analytics.** Each one is a new system in scope.
- **Treating Security Hub CSPM's score as the answer.** It covers configuration. The assessment covers process.
- **Leaving the future-dated requirements for later.** They've been mandatory since March 31, 2025.
- **Forgetting the six-monthly cadences.** Firewall rule reviews (1.2.7) and access reviews (7.2.4) are each twice a year; put them in the calendar on day one.

---

## What This Checklist Doesn't Cover

Security awareness training (12.6), the incident response plan and its annual test (12.10), third-party management beyond AWS (12.8), your software development process in detail (Requirement 6), card-present devices, and the paperwork of the SAQ or Report on Compliance itself. They're all required; they're just not AWS-specific.

> **Getting ready for PCI DSS with your card data on AWS?** Checking the scope, segmentation, access and logging in your AWS accounts against the requirements above is a focused, fixed-scope piece of work, agreed up front. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### Is AWS PCI DSS compliant?

AWS is assessed annually as a PCI DSS Level 1 service provider, and you can download its Attestation of Compliance from AWS Artifact. That covers AWS's side of the shared responsibility model only. Your own use of AWS still has to be assessed.

### Does running on AWS make my application PCI compliant?

No. AWS covers physical security and the underlying infrastructure. Network rules, access, encryption, logging, patching, scanning and your policies are yours. The PCI DSS Responsibility Summary in AWS Artifact lists the split requirement by requirement.

### Is Amazon Inspector an Approved Scanning Vendor?

No. Inspector covers internal vulnerability scanning. The quarterly external scans in Requirement 11.3.2 must be run by a PCI SSC Approved Scanning Vendor.

### Does GuardDuty satisfy the intrusion detection requirement?

It covers much of 11.5.1 for AWS accounts, because it analyses CloudTrail, VPC Flow Logs and DNS activity. Some assessors also expect network-level inspection at the CDE boundary. Agree it with your assessor before the assessment, not during it.

### Which Security Hub standard should I enable for PCI DSS?

PCI DSS v4.0.1. Security Hub CSPM still offers v3.2.1, but AWS recommends v4.0.1, and you can run both while you move across.

### Can I do a penetration test on AWS without permission?

For most services, yes: AWS's penetration testing policy lists the services you can test without prior approval. Some activities, such as simulated denial-of-service, have their own rules.

---

**Related guides:**
- [SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For](/posts/soc-2-aws/)
- [ISO 27001 for AWS: What Auditors Actually Ask For](/posts/iso-27001-aws-audit-prep/)
- [AWS Security Audit: What It Covers, How Long It Takes and What It Costs](/posts/aws-security-audit/)
- [AWS SCPs That Actually Work: Practical Guide for Real Teams](/posts/aws-scp-best-practices/)
- [AWS CloudTrail Log Analysis: How to Find Who Did What (And When)](/posts/aws-cloudtrail-log-analysis/)
- [AWS Temporary Credentials: Replace Access Keys with Roles & STS](/posts/aws-temporary-credentials-security/)
