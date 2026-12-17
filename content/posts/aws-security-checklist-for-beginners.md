---
title: "AWS Security Checklist: The 30-Minute Audit I Run on Every Account"
date: 2026-07-07
tags: ["aws", "cloud-security", "checklist", "beginner-guide", "iam", "s3", "cloudtrail"]
keywords: ["aws security checklist", "aws security best practices checklist", "aws cloud security checklist", "aws security audit checklist", "aws account security review", "aws compliance checklist", "aws security checklist startups", "aws security quick review", "aws security best practices 2026"]
categories: ["Cloud Security"]
description: "The baseline I verify on every AWS security engagement — 10 checks with CLI commands covering IAM, S3, logging, and network hardening. Takes 30 minutes, catches 80% of what goes wrong."
summary: "The 30-minute security baseline I run on every AWS account — 10 sections with copy-paste CLI commands covering IAM, S3, CloudTrail, network hardening, and cost monitoring."
slug: "aws-security-checklist-2026"
aliases: ["/posts/aws-security-checklist-2025/", "/aws-security-checklist-2025/"]
image: "/images/checklist.png"
draft: false
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-security-checklist-2026/"
lastmod: 2026-12-17
enable_comments: true
---

This is the first thing I check on any AWS account: ten controls, each with read-only CLI commands, in about 30 minutes. I built it while I owned AWS security for around 15 accounts at a B2B security software company, and the same handful of gaps kept coming back. A root user with an old access key. A security group with SSH open to the world "just for a test". A trail that stopped logging months ago and nobody noticed.

It's not a full audit and it won't tell you everything. It tells you whether the baseline is in place, which is where most real incidents start. Each check lists the **Security Hub CSPM control** that covers the same thing, so you can map the result to the CIS and AWS Foundational Security Best Practices standards later.

---

## The checklist at a glance

| # | Check | What good looks like | Security Hub CSPM control |
|---|-------|----------------------|---------------------------|
| 1 | Root user | MFA on, no access keys, not used day to day | IAM.4, IAM.6, IAM.9 |
| 2 | S3 public access | Block Public Access on at account level, no public buckets | S3.1, S3.8 |
| 3 | IAM users and admins | No old access keys, MFA on every console user, few admins | IAM.3, IAM.5 |
| 4 | CloudTrail | One multi-region trail, logging, read and write events | CloudTrail.1 |
| 5 | Threat detection | GuardDuty in every enabled region, findings routed to a person | GuardDuty.1 |
| 6 | Network exposure | No SSH or RDP from 0.0.0.0/0, flow logs on | EC2.13, EC2.14, EC2.6 |
| 7 | EC2 defaults | IMDSv2 required, EBS encrypted by default | EC2.8, EC2.7 |
| 8 | Secrets | Rotation on, nothing in Lambda environment variables or code | SecretsManager.1, SecretsManager.4 |
| 9 | Account hygiene | Security contact set, budget alerts in place | Account.1 |
| 10 | Continuous checks | AWS Config recording, a posture tool running on a schedule | Config.1 |

If you're short on time, do 1, 3 and 4 first. They're the ones that decide how bad a credential leak gets.

---

## Before you start

Run everything from **AWS CloudShell** or a terminal with AWS CLI v2. The commands only read. The AWS managed policy `SecurityAudit` is enough for nearly all of them. A few use `jq`, and the date math assumes GNU `date` (CloudShell has it; on macOS use `gdate`).

Most checks are per region, so set the list of enabled regions once:

```bash
REGIONS=$(aws ec2 describe-regions --query 'Regions[].RegionName' --output text)
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
```

`describe-regions` returns only the regions enabled for the account, which is what you want. In AWS Organizations, repeat the checks per account or, better, use the org-wide options mentioned in each section.

---

## 1. Secure the root user

The root user can do things no IAM policy can stop, including closing the account. If it's compromised, nothing else on this list matters.

- **MFA on**, ideally a hardware key or passkey. AWS enforces MFA for root users by default, but someone still has to register the device, so check it's actually there.
- **No root access keys.** There's no good reason for them to exist.
- **Not used for daily work.** People sign in through IAM Identity Center instead.

```bash
aws iam get-account-summary \
  --query 'SummaryMap.{RootMFA:AccountMFAEnabled,RootAccessKeys:AccountAccessKeysPresent}'
```

You want `RootMFA: 1` and `RootAccessKeys: 0`. To see when root was last used, look at the `<root_account>` row of the credential report in check 3.

**If you use AWS Organizations**, go one step further and remove root credentials from member accounts altogether with centralized root access management. From the management account:

```bash
aws organizations enable-aws-service-access --service-principal iam.amazonaws.com
aws iam enable-organizations-root-credentials-management
aws iam enable-organizations-root-sessions
```

After that, the few tasks that truly need root in a member account (like unlocking a misconfigured S3 bucket policy) are done as short privileged sessions from the management account, and member accounts don't need a root password at all. To get alerted when root is used anyway, see [detecting root account usage](/posts/detect-root-account-usage/).

---

## 2. Block public S3 access

Since April 2023 new buckets block public access by default, but the **account-level** Block Public Access setting is a separate switch, and older buckets keep whatever they had. Don't assume either is on.

```bash
# Account-level Block Public Access: all four values should be true
aws s3control get-public-access-block --account-id "$ACCOUNT"

# Buckets whose policy makes them public
for b in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  pub=$(aws s3api get-bucket-policy-status --bucket "$b" \
        --query 'PolicyStatus.IsPublic' --output text 2>/dev/null)
  [ "$pub" = "True" ] && echo "PUBLIC POLICY: $b"
done
```

An error from `get-public-access-block` saying no configuration exists means the account-level block has never been set. The old approach of grepping ACLs misses public bucket policies, which is how most buckets end up public today.

If a bucket really must be public (a static website behind no CDN, say), document it and keep it in an account of its own. Everywhere else, turn the block on. In AWS Organizations you can enforce it centrally with an **S3 policy**, which applies all four Block Public Access settings at the organization, OU or account level and overrides what each account sets.

---

## 3. Review IAM users, keys and admins

Long-lived access keys are behind most AWS breaches I've read about: a key in a public repo, a laptop, a CI log. This check finds the keys, the console users without MFA, and who has full admin.

```bash
aws iam generate-credential-report > /dev/null; sleep 5
aws iam get-credential-report --query Content --output text | base64 -d > cred-report.csv

CUTOFF=$(date -u -d '90 days ago' +%Y-%m-%dT%H:%M:%S)

# Active access keys older than 90 days
awk -F, -v cutoff="$CUTOFF" '
  NR==1 { for (i=1; i<=NF; i++) col[$i]=i; next }
  ($col["access_key_1_active"]=="true" && $col["access_key_1_last_rotated"] < cutoff) ||
  ($col["access_key_2_active"]=="true" && $col["access_key_2_last_rotated"] < cutoff) { print "OLD KEY:", $1 }
' cred-report.csv

# Console users without MFA
awk -F, '
  NR==1 { for (i=1; i<=NF; i++) col[$i]=i; next }
  $col["password_enabled"]=="true" && $col["mfa_active"]=="false" { print "NO MFA:", $1 }
' cred-report.csv

# Who has full admin
aws iam list-entities-for-policy \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess \
  --query '{Users:PolicyUsers[].UserName,Groups:PolicyGroups[].GroupName,Roles:PolicyRoles[].RoleName}'
```

The awk reads column positions from the header row, so it keeps working if AWS adds columns.

Then look for customer managed policies that allow every action:

```bash
for arn in $(aws iam list-policies --scope Local --query 'Policies[].Arn' --output text); do
  v=$(aws iam get-policy --policy-arn "$arn" --query 'Policy.DefaultVersionId' --output text)
  aws iam get-policy-version --policy-arn "$arn" --version-id "$v" \
      --query 'PolicyVersion.Document' --output json |
    jq -e '[.Statement] | flatten | any(.[]; .Effect=="Allow" and
           any(.Action | if type=="array" then .[] else . end; . == "*"))' > /dev/null &&
    echo "WILDCARD ACTION: $arn"
done
```

The admin list is usually the surprise. When I went through it in-house, we started with about 15 admins and got it down to 5. The [least privilege guide](/posts/aws-enforcing-least-privilege/) and [IAM Access Analyzer guide](/posts/iam-access-analyzer-least-privilege/) cover how to do that without breaking things, and [alternatives to IAM users](/posts/aws-iam-users-alternatives/) covers getting rid of the keys.

---

## 4. Confirm CloudTrail is logging

Without CloudTrail you can't answer "who did this?", and every other investigation depends on that.

```bash
# Multi-region trails (one is enough; an organization trail is better)
aws cloudtrail describe-trails \
  --query 'trailList[?IsMultiRegionTrail].{Name:Name,Home:HomeRegion,Org:IsOrganizationTrail,Validation:LogFileValidationEnabled,Arn:TrailARN}' \
  --output table

# Pick the first multi-region trail (or set TRAIL to the one you care about)
TRAIL=$(aws cloudtrail describe-trails --query 'trailList[?IsMultiRegionTrail] | [0].TrailARN' --output text)

# Is it actually logging, and when did it last deliver?
aws cloudtrail get-trail-status --name "$TRAIL" \
  --query '{Logging:IsLogging,LastDelivery:LatestDeliveryTime,LastError:LatestDeliveryError}'

# Does it record both read and write management events?
aws cloudtrail get-event-selectors --trail-name "$TRAIL"
```

What to look for:

- **At least one multi-region trail**, logging, with no delivery error. A trail that exists but stopped delivering (bucket policy changed, KMS key disabled) is common and looks fine at a glance.
- **Read and write management events.** Write-only trails miss reconnaissance like `ListBuckets` and `GetSecretValue`.
- **Log file validation on**, so you can prove the logs weren't changed.
- The bucket the logs go to is **not writable or deletable** by the people whose actions it records. In Organizations, send it to a separate log archive account.

The [CloudTrail log analysis guide](/posts/aws-cloudtrail-log-analysis/) covers what to do with the logs once you have them.

---

## 5. Turn on threat detection and route the alerts

Logging tells you what happened. GuardDuty tells you when something looks wrong now: credentials used from an unusual place, an instance talking to a mining pool, an S3 access pattern that looks like exfiltration.

```bash
for r in $REGIONS; do
  d=$(aws guardduty list-detectors --region "$r" --query 'DetectorIds[0]' --output text 2>/dev/null)
  if [ -z "$d" ] || [ "$d" = "None" ]; then echo "GUARDDUTY OFF: $r"; fi
done

# Security Hub CSPM (posture checks), in the current region
aws securityhub describe-hub --query '{Enabled:SubscribedAt,Arn:HubArn}' 2>/dev/null \
  || echo "SECURITY HUB CSPM NOT ENABLED"
```

Enable GuardDuty in **every enabled region**, not just the ones you use. Attackers with stolen keys go straight to regions nobody watches. With Organizations, use a delegated administrator and auto-enable it for new accounts.

The step most teams skip is the last one: **a person has to see the findings**. Route high and critical findings to Slack, email or your ticketing tool with EventBridge. The [GuardDuty setup guide](/posts/aws-guardduty-setup/) shows how, and [GuardDuty finding types](/posts/aws-guardduty-finding-types/) explains what each alert means. If cost is the concern, [GuardDuty pricing](/posts/aws-guardduty-pricing/) breaks down what drives the bill.

Security Hub has also changed. The configuration checks now live in **Security Hub CSPM**, sold as part of an Essentials plan priced per resource. The [CSPM tools comparison](/posts/aws-cspm-tools/) covers what that costs and when open-source Prowler is enough.

---

## 6. Close network exposure

An SSH or RDP port open to the internet gets scanned within minutes of going live.

```bash
# Inbound rules that open SSH, RDP or all traffic to the whole internet
for r in $REGIONS; do
  aws ec2 describe-security-group-rules --region "$r" \
    --query 'SecurityGroupRules[?IsEgress==`false` && (CidrIpv4==`0.0.0.0/0` || CidrIpv6==`::/0`)].[GroupId,IpProtocol,FromPort,ToPort]' \
    --output text |
  awk -v r="$r" '$2=="-1" || ($3<=22 && $4>=22) || ($3<=3389 && $4>=3389) { print "OPEN:", r, $0 }'
done

# VPCs without flow logs
for r in $REGIONS; do
  for vpc in $(aws ec2 describe-vpcs --region "$r" --query 'Vpcs[].VpcId' --output text); do
    fl=$(aws ec2 describe-flow-logs --region "$r" --filter "Name=resource-id,Values=$vpc" \
         --query 'FlowLogs[0].FlowLogId' --output text)
    if [ -z "$fl" ] || [ "$fl" = "None" ]; then echo "NO FLOW LOGS: $r $vpc"; fi
  done
done
```

Checking rule by rule matters. Filtering `describe-security-groups` by port and CIDR together can match a group where port 22 is open to your office and some other port is open to the world, and it misses rules that open all traffic.

The fix for open admin ports is rarely a tighter CIDR. Use **SSM Session Manager** and close the port entirely: see [securing EC2 access with Session Manager](/posts/aws-securing-ec2-access-with-ssm/). For the rest of the instance-level work, the [EC2 hardening guide](/posts/aws-ec2-hardening/) has twelve more checks.

---

## 7. Set safe EC2 defaults

Two account-level settings stop whole classes of problems before anyone launches an instance.

```bash
for r in $REGIONS; do
  ebs=$(aws ec2 get-ebs-encryption-by-default --region "$r" --query EbsEncryptionByDefault --output text)
  imds=$(aws ec2 get-instance-metadata-defaults --region "$r" --query AccountLevel.HttpTokens --output text)
  echo "$r  EBS-encryption-default=$ebs  IMDS-default-tokens=$imds"
done

# Running instances that still accept IMDSv1
for r in $REGIONS; do
  aws ec2 describe-instances --region "$r" \
    --filters Name=metadata-options.http-tokens,Values=optional Name=instance-state-name,Values=running \
    --query 'Reservations[].Instances[].InstanceId' --output text | sed "s/^/IMDSv1 ($r): /" | grep -v ': $'
done
```

- **EBS encryption by default** should be `True` in every region. It only affects new volumes, so check existing ones separately.
- **IMDS default tokens** should be `required`. `None` means no account default is set, so each launch decides. IMDSv1 is what turns a server-side request forgery bug into stolen instance credentials.

---

## 8. Get secrets out of code and rotate them

Hardcoded credentials end up in Git history, container images and Lambda configuration, and they outlive the people who put them there.

```bash
# Secrets with rotation off (RotationEnabled is missing when it was never set)
aws secretsmanager list-secrets \
  --query 'SecretList[?RotationEnabled!=`true`].Name' --output table

# Secrets not rotated (or created) in the last 90 days
aws secretsmanager list-secrets --output json |
  jq -r --arg cutoff "$CUTOFF" \
    '.SecretList[] | select((.LastRotatedDate // .CreatedDate) < $cutoff) | .Name'

# Lambda environment variables that look like credentials
for r in $REGIONS; do
  aws lambda list-functions --region "$r" --output json |
    jq -r --arg r "$r" '.Functions[] | select(.Environment.Variables != null) |
      .FunctionName as $f | .Environment.Variables | keys[] |
      select(test("SECRET|PASSWORD|TOKEN|API_KEY|ACCESS_KEY"; "i")) | "\($r) \($f): \(.)"'
done
```

Move what you find into **Secrets Manager** (or SSM Parameter Store `SecureString` for simpler cases) and have the code read it at runtime. Turn on rotation for database credentials, and scan your repositories' history with a tool like gitleaks or TruffleHog, because deleting a key from the latest commit doesn't remove it. To get told when a secret is changed outside your normal process, see [Secrets Manager EventBridge notifications](/posts/aws-secrets-manager-eventbridge-notifications/).

---

## 9. Fix account hygiene: security contact and cost alerts

Two quick ones that teams forget.

```bash
# Who does AWS contact about a security issue in this account?
aws account get-alternate-contact --alternate-contact-type SECURITY

# Are there any budgets at all?
aws budgets describe-budgets --account-id "$ACCOUNT" \
  --query 'Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount,Actual:CalculatedSpend.ActualSpend.Amount}' \
  --output table
```

- If `get-alternate-contact` returns an error saying the contact wasn't found, AWS's abuse and security notices go only to the root email, which is often a former employee's inbox or an unread alias. Set a **security contact** that reaches a team.
- A sudden cost spike is often the first visible sign of a compromise: GPU instances in a region you don't use, or crypto mining. Set at least one **budget** that alerts at 80% and 100% of normal spend, and an **AWS Cost Anomaly Detection** monitor for unusual service or region spend.

---

## 10. Make the checks continuous

Everything above is a snapshot. A security group opened on Friday won't wait for next quarter's review.

```bash
# AWS Config recording, per region
for r in $REGIONS; do
  rec=$(aws configservice describe-configuration-recorder-status --region "$r" \
        --query 'ConfigurationRecordersStatus[0].recording' --output text 2>/dev/null)
  [ "$rec" = "True" ] || echo "CONFIG NOT RECORDING: $r"
done

# If Security Hub CSPM is on: top failing controls right now
aws securityhub get-findings --filters '{
  "ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}],
  "RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}],
  "WorkflowStatus":[{"Value":"NEW","Comparison":"EQUALS"}]}' \
  --query 'Findings[].Compliance.SecurityControlId' --output text |
  tr '\t' '\n' | sort | uniq -c | sort -rn | head -20
```

Pick one way to run these checks on a schedule:

- **Security Hub CSPM** with the AWS Foundational Security Best Practices standard, if you want it managed and in the console. Every control ID in the table above comes from it.
- **Prowler**, open source, if budget is tight. A monthly run with the results in your issue tracker beats a paid tool nobody opens. See [Prowler vs Security Hub](/posts/prowler-vs-aws-security-hub/).

Then make the important controls impossible to undo with [service control policies](/posts/aws-scp-best-practices/): deny turning off CloudTrail, GuardDuty and Config, deny leaving the organization, and deny unused regions.

---

## What this checklist doesn't cover

Thirty minutes buys you the baseline. It doesn't cover:

- **Your application.** Broken access control in your own APIs is invisible from the AWS side. See [IDOR in AWS APIs](/posts/aws-preventing-idor/).
- **Vulnerabilities in your workloads.** That's Amazon Inspector or a scanner. See [Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/).
- **Backups and recovery.** Whether you can restore after ransomware or a deleted account is a question for a restore test, not a CLI check.
- **Incident response.** Knowing what to do in the first hour. See [AWS incident response scenarios](/posts/aws-incident-response-scenarios/).
- **Leaked staff credentials** outside AWS, which is often how attackers get in. See [credential exposure monitoring](/monitoring/).

---

> **Want a second pair of eyes on the results?** Going through every account and region, ranking what's actually exploitable, and writing the fixes is what an [AWS security audit](/posts/aws-security-audit/) covers. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### What should an AWS security checklist include?

At minimum: root user protection, S3 public access, IAM keys and admin access, CloudTrail, GuardDuty, network exposure, EC2 defaults like IMDSv2 and EBS encryption, secrets handling, a security contact and cost alerts, and some form of continuous checking. Those ten cover most of the AWS Foundational Security Best Practices controls that matter for a small team.

### How often should I run it?

Run it in full once a quarter and after any big change, like a new account or a new team getting access. Between runs, let Security Hub CSPM or a scheduled Prowler scan catch drift.

### Is this the same as the CIS AWS Foundations Benchmark?

No, but it overlaps heavily. CIS has more controls and is more prescriptive about things like password policy and specific CloudWatch alarms. If you need CIS for a customer or auditor, enable the CIS standard in Security Hub CSPM or run Prowler's CIS check, and use this list to decide what to fix first.

### What's the difference between this checklist and an AWS security audit?

This checklist confirms the baseline is in place in one account. An audit covers every account and region, looks at how the pieces fit together (who can assume which role, where a leaked key leads), ranks findings by real risk and ends with a fix plan. The [AWS security audit guide](/posts/aws-security-audit/) explains what one covers and costs.

---

## Related Reading

- [AWS Security Audit: What It Covers, How Long It Takes and What It Costs](/posts/aws-security-audit/) — when the 30-minute check isn't enough
- [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/) — the longer version of what this checklist catches
- [EC2 Hardening Guide: 12 AWS Security Best Practices (2026 Checklist)](/posts/aws-ec2-hardening/) — the instance-level checklist
- [AWS CSPM Tools Compared: What a Small Team Actually Needs (2026)](/posts/aws-cspm-tools/) — running these checks continuously
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/) — org-level guardrails that keep these controls on
- [CloudTrail Log Analysis: How to Find Who Did What](/posts/aws-cloudtrail-log-analysis/) — investigate when a check fails
- [How I Passed the AWS Security Specialty (SCS-C02)](/posts/aws-scs-c02-exam-experience/) — the cert that covers these topics in depth
