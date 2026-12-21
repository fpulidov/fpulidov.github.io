---
title: "How to Answer a Customer Security Questionnaire When You Run on AWS"
date: 2026-12-10
lastmod: 2026-12-10
draft: false
description: "A practical guide to answering enterprise security questionnaires (SIG Lite, CAIQ, custom spreadsheets) for a SaaS on AWS: what AWS covers for you, the questions that always come up, the commands that back each answer, and how to answer honestly when the answer is no."
summary: "Security questionnaires stall deals for small SaaS companies on AWS. This guide covers which parts AWS answers for you, the twelve topics every questionnaire asks about with the AWS evidence for each, how to handle the questions where the honest answer is no, and when it's time to get a SOC 2 report instead."
slug: "aws-security-questionnaire"
tags: ["aws", "compliance", "security-questionnaire", "soc-2", "vendor-risk", "governance"]
keywords: ["security questionnaire aws", "how to answer security questionnaire", "customer security questionnaire", "vendor security questionnaire aws", "sig lite questionnaire", "caiq questionnaire", "security questionnaire saas", "aws shared responsibility security questionnaire", "aws artifact soc 2 report", "enterprise security review saas"]
categories: ["Cloud Security", "Compliance"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-security-questionnaire/"
enable_comments: true
---

It usually arrives at the worst moment. A deal with a large customer is nearly done, and then procurement sends a spreadsheet with 150 security questions and a note that legal can't sign until it's complete. Nobody on the team has filled one in before, the questions don't map neatly onto how your AWS setup works, and the sales lead wants it back by Friday.

This guide is for small SaaS teams on AWS in that position. It covers what AWS already answers for you, the topics every questionnaire asks about, the AWS commands that back each answer with evidence, and how to answer honestly when the true answer is "not yet."

---

## What You're Likely to Receive

Most questionnaires are one of a few standard formats, or a custom spreadsheet built from pieces of them:

- **SIG Lite**, from Shared Assessments: roughly 125–130 questions covering the whole security program. Its big sibling, **SIG Core**, runs to several hundred and usually goes to vendors handling sensitive data.
- **CAIQ**, from the Cloud Security Alliance: 261 yes/no questions in version 4, mapped to the Cloud Controls Matrix. Common with cloud-heavy buyers.
- **A custom spreadsheet** from the customer's security team. Often 50–200 questions, sometimes with a few very specific ones about their own concerns.
- **A portal** where you answer the same kind of questions online instead of in Excel.

The format matters less than you'd think. Across all of them, the same dozen topics come up again and again. Answer those well once, keep the answers, and every questionnaire after the first takes a fraction of the time.

---

## First: What AWS Answers for You

A good chunk of every questionnaire is about physical data centers, hardware, environmental controls and the virtualization layer. On AWS, those are AWS's responsibility under the [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/), and AWS has audit reports that cover them.

- **AWS's SOC 2 Type II report** is in **AWS Artifact** in the console. You accept an NDA to download it. Each report's first page sets out whether and how you can share it, and AWS's own recommendation is that your customer downloads it from their own AWS account.
- **AWS's SOC 3 report** is a public summary of the SOC 2, which you can link to freely.
- **AWS's ISO 27001 certificate** and other certifications are listed on AWS's compliance pages.

So for questions like "describe physical access controls at your data center" or "how is hardware disposed of," the honest and accepted answer is something like:

> Our production infrastructure is hosted on Amazon Web Services in the eu-west-1 (Ireland) region. Physical and environmental security, hardware lifecycle and the virtualization layer are AWS's responsibility under its shared responsibility model and are covered by AWS's SOC 2 Type II report and ISO 27001 certification. AWS's SOC 3 report is publicly available, and the SOC 2 report is available to AWS customers through AWS Artifact.

What AWS's reports **don't** cover is everything you build on top: who in your company can access production, whether your databases are encrypted, whether you'd notice an attacker. That's the rest of the questionnaire, and it's where the work is.

---

## The Twelve Topics Every Questionnaire Asks About

For each one: what they're really asking, what a good answer contains, and how to check it on AWS before you write it down. Run the commands in every account and region that holds customer data. A "yes" that turns out to be true in only one of three accounts is a problem waiting for the first audit.

### 1. Encryption at rest

**They're asking:** is customer data encrypted on disk, and who controls the keys?

```bash
# Is EBS encryption on by default in this region?
aws ec2 get-ebs-encryption-by-default

# Which RDS instances are encrypted?
aws rds describe-db-instances \
  --query "DBInstances[].[DBInstanceIdentifier,StorageEncrypted,KmsKeyId]" --output table

# Bucket default encryption (S3 has encrypted new objects by default since January 2023)
aws s3api get-bucket-encryption --bucket your-bucket-name
```

A good answer names the mechanism ("AES-256 via AWS KMS"), the scope ("all databases, volumes and object storage holding customer data") and who manages the keys. If one old RDS instance is unencrypted, fix it before you answer; the questionnaire is a good forcing function.

### 2. Encryption in transit

**They're asking:** is traffic to and within your service protected with TLS?

```bash
# Every load balancer listener, its protocol and TLS policy
for lb in $(aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerArn' --output text); do
  aws elbv2 describe-listeners --load-balancer-arn "$lb" \
    --query 'Listeners[].[Port,Protocol,SslPolicy]' --output text
done
```

Look for HTTP listeners that serve content instead of redirecting, and for old TLS policies that still allow TLS 1.0 or 1.1. State the minimum version you enforce.

### 3. Access control, SSO and MFA

**They're asking:** how do your people get into production, and is MFA enforced?

```bash
# IAM users, whether they have a console password, and whether MFA is active
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d | cut -d, -f1,4,8
```

The answer customers want to read: people sign in through a single identity provider with MFA (IAM Identity Center or your IdP), there are no shared accounts, and production access is limited to named roles. Long-lived IAM users for people are the most common thing that makes this answer untrue. [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/) covers how to find and remove them.

### 4. Access reviews

**They're asking:** do you regularly check that only the right people still have access, and remove leavers promptly?

There's no single command for this; it's a process. A good answer gives a frequency (quarterly is the norm), who performs the review, and how leavers are offboarded (ideally by disabling them in the identity provider, which removes AWS access in the same step). Keep the exported review with a sign-off date: that's your evidence if they ask.

### 5. Logging and monitoring

**They're asking:** would you know who did what in production, and would you notice an attack?

```bash
# Trails: multi-region? organization-wide? log file validation on?
aws cloudtrail describe-trails \
  --query 'trailList[].[Name,IsMultiRegionTrail,IsOrganizationTrail,LogFileValidationEnabled]' --output table

# Is GuardDuty enabled in this region?
aws guardduty list-detectors
```

A good answer: an organization-wide CloudTrail with log file validation, logs kept in a separate account for a stated period (one year is common), threat detection with GuardDuty, and alerts that reach a named person or on-call rotation. [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) and [CloudTrail log analysis](/posts/aws-cloudtrail-log-analysis/) go deeper.

### 6. Vulnerability management and penetration testing

**They're asking:** do you find and fix vulnerabilities on a schedule, and has anyone tested you from the outside?

```bash
# Is Amazon Inspector scanning EC2, ECR and Lambda in this account?
aws inspector2 batch-get-account-status
```

Give your fix deadlines by severity (for example, critical within 7 days, high within 30) only if you actually meet them. For penetration testing, say when the last third-party test was and whether critical findings were fixed. If you've never had one, say so and give a date if one is planned; don't imply one exists. [Vulnerability Management SLAs](/posts/vulnerability-management-sla-design/) covers setting deadlines engineering will keep.

### 7. Network security

**They're asking:** is your infrastructure exposed to the internet more than it needs to be?

```bash
# Security groups allowing SSH from anywhere
aws ec2 describe-security-groups \
  --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query 'SecurityGroups[].[GroupId,GroupName]' --output table

# Databases reachable from the internet
aws rds describe-db-instances \
  --query "DBInstances[?PubliclyAccessible].DBInstanceIdentifier"
```

Both should come back empty. The answer to write: databases in private subnets, no direct SSH from the internet (Systems Manager Session Manager instead), and only load balancers exposed publicly.

### 8. Backups and disaster recovery

**They're asking:** if you lose a region, an account or a database, how much data do you lose and how long are you down?

```bash
aws backup list-backup-plans
```

State your backup frequency, retention, whether backups are copied to a separate account (so a compromised production account can't delete them), and when you last tested a restore. Give a recovery point objective and recovery time objective you can actually meet. "RPO 24 hours, RTO 8 hours, last restore test in October" is a far better answer than an aspirational "RPO 15 minutes" that nobody has ever tested.

### 9. Data location and residency

**They're asking:** where does our data physically live, and can it leave that region?

Name the regions that hold customer data. If you promise a region, enforce it: a service control policy using the `aws:RequestedRegion` condition stops anyone from creating resources elsewhere by accident. [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/) has the policy.

### 10. Incident response and breach notification

**They're asking:** do you have a plan, and how quickly will you tell us if our data is affected?

You need a written incident response plan and, ideally, evidence that you've practised it once (a tabletop exercise write-up is enough). Be careful with the notification window. Customers often ask for 24 or 48 hours; whatever you write here frequently ends up in the contract or data processing agreement, so commit only to what you can meet. [The AWS incident response guide](/posts/incident-response-aws-guide/) is a starting point for the plan.

### 11. Subprocessors and vendors

**They're asking:** who else touches our data?

Keep a list of subprocessors with what each one does and where it processes data: AWS, your email provider, error tracking, support desk, analytics. AWS goes on that list. If you're in the EU or sell to EU customers, this list is usually already required for your data processing agreement, so write it once and reuse it.

### 12. People and policies

**They're asking:** do you have written security policies, security training, and background checks?

This part isn't about AWS at all, and small teams often have nothing written down. A short information security policy, an acceptable use policy, and a record that everyone completed security awareness training this year cover most of it. Answer background checks honestly; they're not legal or standard everywhere.

{{< newsletter-box >}}

---

## When the Honest Answer Is "No"

Every small company has gaps. The mistake is answering "yes" to something you intend to do. Questionnaire answers are often referenced in the final contract, and if there's ever an incident, the customer's lawyers will read them again.

A better pattern for anything you don't fully do yet is **partial, compensating control, and date**:

> **Do you perform annual third-party penetration tests?**\
> Not yet. We run continuous automated configuration scanning across all AWS accounts and dependency scanning on every build. Our first third-party penetration test is scheduled for Q2 2027, and we can share the executive summary once it's complete.

Buyers' security teams see these every day. A specific "not yet, here's what we do instead, here's when" reads as a team that knows its own environment. A questionnaire full of unqualified "yes" answers from a 10-person startup reads as one that doesn't.

A few other rules that save trouble:

- **Answer the question asked.** If it asks about MFA for administrators, don't write two paragraphs about encryption.
- **Don't attach evidence unless they ask.** Offer it ("screenshots available on request"). Every document you send is one more thing to keep consistent.
- **Mark not-applicable answers as N/A with a reason**, for example "N/A: we don't process card data; payments are handled by Stripe."
- **Keep one master copy.** Save every final answer in a shared document or spreadsheet, with the date and who approved it. The second questionnaire then takes hours instead of days.

---

## When It's Time for a SOC 2 or ISO 27001 Report

If you're answering more than a handful of questionnaires a year, or the same customers ask again every renewal, it's worth looking at a SOC 2 or ISO 27001 report. Many security teams will accept a current report in place of most of their questionnaire, and the questions that remain get much shorter.

The work overlaps almost completely: everything in the twelve topics above is also what an auditor will test. So the answer library you build for questionnaires is the first draft of your audit evidence. [SOC 2 on AWS](/posts/soc-2-aws/) and [ISO 27001 for AWS](/posts/iso-27001-aws-audit-prep/) cover what the auditor will want on top.

---

## Checklist

- [ ] Hosting statement written once: AWS, regions, and a pointer to AWS's SOC 2 (Artifact) and SOC 3
- [ ] Encryption at rest checked in every account and region holding customer data
- [ ] No HTTP-only listeners; minimum TLS version known
- [ ] People sign in through SSO with MFA; no IAM users for humans
- [ ] Quarterly access review exported and signed off
- [ ] Organization CloudTrail with log file validation; GuardDuty on everywhere
- [ ] Inspector on; fix deadlines by severity written down and met
- [ ] No SSH or databases open to the internet
- [ ] Backups copied to a separate account; last restore test dated
- [ ] Customer-data regions listed and enforced with an SCP
- [ ] Incident response plan written; notification window you can meet
- [ ] Subprocessor list current
- [ ] Every answer stored in one master copy with a date

> **Got a questionnaire on your desk and not sure your AWS setup backs up the answers?** I help small teams check and fix the AWS side before they answer: encryption, access, logging, backups and the evidence behind each one. [Book a free 30-minute call](/consulting/) and we'll go through the questions that worry you.

---

**Related guides:**
- [SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For](/posts/soc-2-aws/)
- [ISO 27001 for AWS: What Auditors Actually Ask For](/posts/iso-27001-aws-audit-prep/)
- [PCI DSS on AWS: A Requirement-by-Requirement Checklist (v4.0.1)](/posts/pci-dss-aws/)
- [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/)
- [AWS Security Checklist: The 30-Minute Audit I Run on Every Account](/posts/aws-security-checklist-2026/)
- [AWS CSPM Tools Compared: What a Small Team Actually Needs](/posts/aws-cspm-tools/)
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/)
