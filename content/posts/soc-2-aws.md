---
title: "SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For"
date: 2026-12-07
lastmod: 2026-12-07
draft: false
description: "What SOC 2 actually requires from your AWS environment: which Trust Services Criteria land on AWS, what AWS's own SOC 2 report covers, and the commands that produce the evidence for access, encryption, logging, vulnerabilities, change management and backups."
summary: "A practical map from the SOC 2 Trust Services Criteria to AWS: what AWS covers for you, what you have to prove yourself, the CLI and Athena queries that produce the evidence, and how to keep collecting it through a Type II observation period."
slug: "soc-2-aws"
tags: ["aws", "soc-2", "compliance", "audit", "governance", "security"]
keywords: ["soc 2 aws", "soc 2 on aws", "aws soc 2 compliance", "soc 2 aws controls", "soc 2 aws checklist", "soc 2 evidence aws", "soc 2 type 2 aws", "soc 2 trust services criteria aws", "aws soc 2 report", "soc 2 change management evidence"]
categories: ["Cloud Security", "Compliance"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/soc-2-aws/"
enable_comments: true
---

SOC 2 usually arrives the same way for a small SaaS company: an enterprise prospect sends a [security questionnaire](/posts/aws-security-questionnaire/), the questionnaire asks for a SOC 2 report, and the deal stalls until you have one. Then someone has to work out what SOC 2 means for an AWS environment that was built for shipping features, not for audits.

Most "SOC 2 on AWS" guides answer that with a list of AWS services. That isn't what the auditor tests. The auditor tests whether your controls **operated** over a period, and they do it by sampling: pick five people who joined, show me their access was approved; pick five who left, show me their access was removed; pick ten production changes, show me each was reviewed. The AWS work is building controls that produce that proof as a side effect.

This post maps the SOC 2 criteria that land on AWS to the evidence that satisfies them, with the commands that produce it. The evidence overlaps heavily with [ISO 27001 audit prep](/posts/iso-27001-aws-audit-prep/), so if you've been through one, much of this will look familiar.

---

## SOC 2 in five minutes

SOC 2 is an attestation report from a CPA firm, built on the AICPA's **Trust Services Criteria**. There are five categories:

| Category | Required? | What it adds |
|---|---|---|
| **Security** (the Common Criteria, CC1–CC9) | Always | Access, monitoring, incident response, change management, risk |
| Availability | Optional | Capacity, backups, disaster recovery |
| Confidentiality | Optional | Classification and protection of confidential data |
| Processing Integrity | Optional | Processing is complete, accurate and timely |
| Privacy | Optional | Personal information handling |

Most first reports cover Security alone, or Security plus Availability. Add categories only when customers ask for them; each one adds controls to operate and evidence to produce.

There are two report types:

- **Type I:** your controls are suitably designed at a point in time. Faster, and useful to unblock a deal.
- **Type II:** your controls operated effectively over an observation period, often 3 to 6 months for a first report and 12 months after that. This is the one enterprise buyers actually want.

The Type II is what changes how you run AWS. A control you set up the week before the audit has no history, and a Type II needs history.

Note that most of the criteria are not about AWS at all. CC1 to CC5 cover governance, risk assessment, policies, HR (background checks, security training) and oversight. This post covers the part that lives in your AWS accounts: mostly CC6 (logical access), CC7 (system operations), CC8 (change management) and, if you include Availability, A1.

---

## What AWS covers, and what it doesn't

AWS has its own SOC 2 Type II report. Your auditor will almost certainly treat AWS as a **subservice organization** using the **carve-out method**: AWS's controls are excluded from your report's scope, and your report describes what you rely on AWS for. In practice that means:

- **AWS covers** the physical data centres, hardware, hypervisor and the underlying infrastructure. Physical access (CC6.4) and disposal of physical media (CC6.5) are largely AWS's job.
- **You cover** everything you configure: IAM, network exposure, encryption settings, logging, patching your instances and containers, backups, and how changes reach production.

Two practical tasks come out of this:

1. **Download AWS's SOC 2 report** from AWS Artifact (in the console, Artifact → Reports, search "SOC 2"; you accept the report's terms before downloading). Do this every year, since AWS publishes new reports on a regular cycle.
2. **Read the Complementary User Entity Controls (CUECs) section.** These are the controls AWS's report assumes its customers operate. Your auditor may ask you to show that you reviewed AWS's report and that you operate the CUECs that apply to you. A short memo with the date, the report period, any exceptions AWS's auditor noted, and a table mapping each relevant CUEC to your own control is enough. It also doubles as evidence for vendor management (CC9.2).

---

## Step 0: decide which accounts are in scope

Before any control work, decide which AWS accounts belong to "the system" in your report. Every in-scope account has to meet every control, so scope is the biggest lever on cost and effort.

The pattern that works: production workloads in dedicated accounts under AWS Organizations, separate from dev, sandbox and experiments. Then the system description says "production accounts A and B, plus the security and log archive accounts", and nobody has to prove that a developer's sandbox meets change-management controls.

If production and dev share one account today, splitting them before the audit is usually worth it, even though it's more work up front.

---

## CC6.1–CC6.3: who can access production, and the proof

**What the auditor tests:** access is granted only after approval, matches the person's role, is removed promptly when they leave, and is reviewed periodically. For a Type II, expect sampling: the auditor takes your HR list of joiners and leavers during the period, picks some, and asks for evidence for each.

**What to build:**

- Human access through **IAM Identity Center** connected to your identity provider, with MFA enforced at the IdP. No long-lived IAM users for people (see [Stop Using IAM Users](/posts/aws-iam-users-alternatives/) for the migration).
- Permission sets that map to roles (read-only, developer, on-call, admin) instead of one admin set for everyone.
- Access requests in a ticketing system, so "approved by whom, when" exists as a record.
- Offboarding tied to the IdP: disabling the user there removes AWS access everywhere.

**Evidence:** an export of who can access which account with which permission set, taken at least quarterly and signed off by a manager as your access review.

```bash
INSTANCE_ARN=$(aws sso-admin list-instances --query "Instances[0].InstanceArn" --output text)

# Every permission set, every account it's provisioned to, and who is assigned
for ps in $(aws sso-admin list-permission-sets --instance-arn "$INSTANCE_ARN" \
    --query "PermissionSets[]" --output text); do
  name=$(aws sso-admin describe-permission-set --instance-arn "$INSTANCE_ARN" \
    --permission-set-arn "$ps" --query "PermissionSet.Name" --output text)
  for acct in $(aws sso-admin list-accounts-for-provisioned-permission-set \
      --instance-arn "$INSTANCE_ARN" --permission-set-arn "$ps" \
      --query "AccountIds[]" --output text); do
    aws sso-admin list-account-assignments --instance-arn "$INSTANCE_ARN" \
      --account-id "$acct" --permission-set-arn "$ps" \
      --query "AccountAssignments[].['$name', AccountId, PrincipalType, PrincipalId]" \
      --output text
  done
done > "access-review-$(date +%F).tsv"
```

`PrincipalId` is an Identity Store ID. Resolve groups and users to names with `aws identitystore describe-group` and `aws identitystore describe-user` before handing the file to a reviewer.

Then add the IAM side, because Identity Center doesn't show IAM users, their keys or roles that other accounts can assume:

```bash
aws iam generate-credential-report > /dev/null
aws iam get-credential-report --query Content --output text | base64 -d \
  > "credential-report-$(date +%F).csv"
```

The usual exceptions an auditor finds here: a leaver who still has an active access key on an old IAM user, a shared "deploy" user nobody owns, and an admin permission set assigned to half the company. My [IAM review checklist](/posts/aws-iam-review/) covers how to find all three.

---

## CC6.1 and CC6.7: encryption at rest and in transit

**What the auditor tests:** data is encrypted at rest and in transit, and keys are managed.

Most of this is cheap to satisfy on AWS, but you still need the evidence:

```bash
# EBS: default encryption is per region, check every region you use
for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  echo "$r $(aws ec2 get-ebs-encryption-by-default --region "$r" \
    --query EbsEncryptionByDefault --output text)"
done

# RDS: storage encryption per instance
aws rds describe-db-instances \
  --query "DBInstances[].{DB:DBInstanceIdentifier,Encrypted:StorageEncrypted,KMS:KmsKeyId}" \
  --output table

# TLS: listeners and the TLS policy on each load balancer
for lb in $(aws elbv2 describe-load-balancers \
    --query "LoadBalancers[].LoadBalancerArn" --output text); do
  aws elbv2 describe-listeners --load-balancer-arn "$lb" \
    --query "Listeners[].{Port:Port,Protocol:Protocol,Policy:SslPolicy}" --output table
done
```

S3 has encrypted new objects by default (SSE-S3) since January 2023, so buckets are covered unless your policy requires KMS keys. If it does, `aws s3api get-bucket-encryption --bucket <name>` per bucket is the evidence. For customer-managed KMS keys, turn on automatic rotation and keep the output of `aws kms get-key-rotation-status --key-id <key>`.

The finding that shows up here is rarely "not encrypted". It's an HTTP listener on port 80 that serves content instead of redirecting, or an old TLS policy on a load balancer nobody has touched in years.

---

## CC7.2: monitoring, and proof that someone looks at it

**What the auditor tests:** you monitor the system for anomalies and security events, and alerts are evaluated.

The tooling is the easy half:

```bash
# CloudTrail: organization trail, all regions, log file validation on
aws cloudtrail describe-trails \
  --query "trailList[].{Name:Name,Org:IsOrganizationTrail,MultiRegion:IsMultiRegionTrail,Validation:LogFileValidationEnabled,Bucket:S3BucketName}" \
  --output table
aws cloudtrail get-trail-status --name <trail-name> --query IsLogging

# GuardDuty: enabled, and every member account attached (run in the delegated admin)
DETECTOR=$(aws guardduty list-detectors --query "DetectorIds[0]" --output text)
aws guardduty get-detector --detector-id "$DETECTOR" --query Status
aws guardduty list-members --detector-id "$DETECTOR" \
  --query "Members[].{Account:AccountId,Status:RelationshipStatus}" --output table

# Config: recorder running
aws configservice describe-configuration-recorder-status
```

If GuardDuty isn't set up yet, [the setup guide](/posts/aws-guardduty-setup/) gets findings into Slack in about ten minutes. Add an SCP that stops anyone from turning off CloudTrail, GuardDuty or Config ([examples here](/posts/aws-scp-best-practices/)); "the logging can't be disabled" is a strong answer to the auditor's follow-up questions.

The hard half is the **operating** evidence. A Type II auditor will ask for a sample of alerts from the period and what happened to each. GuardDuty findings archived without a note don't count. What works: every alert that reaches a human creates a ticket, and the ticket gets a one-line resolution ("expected: pentest from vendor IP, approved in TICKET-123"). Twelve months of those tickets is your evidence, and it costs a minute per alert.

---

## CC7.1: vulnerability management

**What the auditor tests:** you detect vulnerabilities and configuration problems, and you fix them within the timelines your policy sets.

Turn on Amazon Inspector for EC2, ECR images and Lambda in every in-scope account ([how it differs from GuardDuty](/posts/amazon-inspector-vs-guardduty/)), and write a policy with fix deadlines by severity. Then the evidence is simple: findings were fixed inside the deadline, or there's a documented exception.

The query an auditor's sample will expose, so run it before they do. These are critical findings still open after 30 days:

```bash
aws inspector2 list-findings --filter-criteria '{
    "findingStatus": [{"comparison": "EQUALS", "value": "ACTIVE"}],
    "severity": [{"comparison": "EQUALS", "value": "CRITICAL"}],
    "firstObservedAt": [{"endInclusive": "2026-11-07T00:00:00Z"}]
  }' \
  --query "findings[].{Title:title,Resource:resources[0].id,First:firstObservedAt}" \
  --output table
```

Change the date to 30 days before today, or whatever your critical deadline is. Every row is either a fix to make now or an exception to document with an owner and a date. Setting deadlines your team can actually meet matters more than setting strict ones; a policy that says "critical in 7 days" and a history of 40-day fixes is a finding. I wrote about [designing SLAs that hold up](/posts/vulnerability-management-sla-design/).

For configuration (not CVE) findings, Prowler maps its AWS checks to SOC 2: `prowler aws --compliance soc2_aws` gives you a report per criterion. Run it monthly and keep the output.

---

## CC7.3–CC7.5: incident response

**What the auditor tests:** you have an incident response plan, you follow it, and you learn from incidents.

The usual gap: the plan exists, and there's no evidence anyone has ever used it. If you had no real incidents during the period, the auditor will want to see a **tabletop exercise**: a scenario walked through with the people who'd respond, with a short write-up of what you found and what you changed.

Good tabletop scenarios for an AWS shop are a leaked access key, a public S3 bucket, and a compromised CI/CD role. The [five scenarios in this post](/posts/aws-incident-response-scenarios/) work as ready-made exercises, and the [incident response guide](/posts/incident-response-aws-guide/) covers the plan itself.

---

## CC8.1: change management, the control engineering teams fail most

**What the auditor tests:** changes to production are authorized, tested, approved and implemented in a controlled way. For a Type II, the auditor samples changes from the period and asks you to show the approval for each.

For a team that deploys through CI/CD, this is mostly a GitHub (or GitLab) setting plus an AWS guarantee:

- **In the repository:** branch protection on the main branch, at least one approving review required, the author can't approve their own pull request, and status checks (tests) must pass before merging. Screenshot the settings and export a sample of merged pull requests with their reviewers.
- **In AWS:** the pipeline's role is the only thing that changes production. Humans get read-only access to production by default, with a documented break-glass process for emergencies.

That second point is where auditors find exceptions, because it's the one nobody checks. If an engineer can fix production in the console, sooner or later one does, and that change has no review. This Athena query (using the CloudTrail table from my [CloudTrail log analysis guide](/posts/aws-cloudtrail-log-analysis/)) lists write actions in a production account by people signed in through Identity Center:

```sql
SELECT eventtime,
       useridentity.arn,
       eventsource,
       eventname
FROM cloudtrail_logs
WHERE recipientaccountid = '111122223333'          -- production account
  AND readonly = 'false'
  AND useridentity.sessioncontext.sessionissuer.arn LIKE '%AWSReservedSSO_%'
  AND eventsource NOT IN ('signin.amazonaws.com', 'sso.amazonaws.com')
  AND eventtime > '2026-09-01'
ORDER BY eventtime DESC;
```

Every row should match a break-glass ticket. Run it monthly during the observation period and attach the result, with the matching tickets, to your change-management evidence. If the result is long, that's the most important thing to fix before your audit window starts, and the fix is mostly removing write permissions from the human permission sets in production.

Infrastructure changes count too. If Terraform runs from laptops with admin credentials, move it into the pipeline so infrastructure changes get the same pull request review as application code.

---

## A1.2 and A1.3: backups and recovery (if Availability is in scope)

**What the auditor tests:** data is backed up, and recovery is tested against your stated RTO and RPO.

AWS Backup with plans that cover every production data store, copies to a separate account, and **a documented restore test**. The restore test is the control teams miss: backups that have never been restored are a finding. The commands for backup coverage and job history, and the restore drill, are the same as for ISO 27001; they're in the [DR section of the ISO post](/posts/iso-27001-aws-audit-prep/).

---

## Collecting evidence for a Type II without a scramble

The observation period is the difference between SOC 2 and a one-off assessment. Evidence has to exist **for the whole period**, so it has to be collected on a schedule, not assembled at the end.

Options for the automation:

- **A compliance automation platform** (Vanta, Drata, Secureframe and similar). They connect to AWS with a read-only role, run continuous tests, collect evidence, and come with policy templates and auditor introductions. For a team without a security person, the policy templates and the workflow often matter more than the AWS checks.
- **Prowler plus scheduled scripts.** `prowler aws --compliance soc2_aws` on a monthly schedule, plus the commands in this post run by a Lambda or a CI job that writes dated output to an evidence bucket with Object Lock. Cheap, and you control the format.
- **AWS Config conformance packs** for continuous configuration checks. There's no SOC 2-specific pack, but the CIS and NIST 800-53 sample packs cover much of the technical baseline. AWS is clear that they're templates, not a guarantee of compliance with anything.

Two AWS options you'll see in older guides are no longer good choices. **AWS Audit Manager**, which had a SOC 2 framework, stopped accepting new customers on April 30, 2026. **Security Hub CSPM** has no SOC 2 standard: its Foundational Security Best Practices and CIS standards are a useful baseline, but they don't map to the criteria for you.

Whatever you use, the evidence that still needs a person (access reviews, alert tickets, the tabletop, the restore test, the CUEC memo) needs an owner and a calendar reminder. These are the items that are missing when the auditor's request list arrives.

---

## Checklist

- [ ] In-scope accounts decided; production separated from dev and sandbox
- [ ] AWS SOC 2 report downloaded from Artifact this year; CUECs mapped to your controls
- [ ] Human access through Identity Center with MFA; no IAM users for people
- [ ] Quarterly access review exported, reviewed and signed off
- [ ] Joiner and leaver access tied to tickets and the IdP
- [ ] EBS default encryption on in every region; RDS encrypted; no plain-HTTP listeners serving content
- [ ] Organization CloudTrail with log file validation; GuardDuty and Config in every in-scope account
- [ ] SCP prevents disabling CloudTrail, GuardDuty and Config
- [ ] Every alert reaching a human creates a ticket with a resolution
- [ ] Inspector on; fix deadlines by severity written down and met, or exceptions documented
- [ ] IR plan plus at least one tabletop exercise written up during the period
- [ ] Branch protection with required reviews; pipeline is the only writer to production
- [ ] Monthly check for human write actions in production, each matched to a break-glass ticket
- [ ] Backups copied to a separate account; restore test documented
- [ ] Evidence collected on a schedule, with an owner for each manual item

> **Facing a SOC 2 and not sure where your AWS setup stands?** The AWS side of SOC 2 is what SOC 2 readiness covers: scoping the accounts, closing the gaps an auditor would find, and setting up evidence collection before the observation period starts. [Book a free 30-minute call](/consulting/) and we'll go through where you are and what to fix first.

---

**Related guides:**
- [ISO 27001 for AWS: What Auditors Actually Ask For](/posts/iso-27001-aws-audit-prep/)
- [PCI DSS on AWS: A Requirement-by-Requirement Checklist (v4.0.1)](/posts/pci-dss-aws/)
- [How to Answer a Customer Security Questionnaire When You Run on AWS](/posts/aws-security-questionnaire/)
- [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/)
- [CloudTrail Log Analysis: How to Find Who Did What](/posts/aws-cloudtrail-log-analysis/)
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/)
- [Prowler vs AWS Security Hub: Why They're Not Actually Alternatives](/posts/prowler-vs-aws-security-hub/)
- [Vulnerability Management SLAs: Design, Enforcement, and Rollout](/posts/vulnerability-management-sla-design/)
