---
title: "AWS Security Audit: What It Covers, How Long It Takes and What It Costs"
date: 2026-12-11
lastmod: 2026-12-11
draft: false
description: "What an AWS security audit actually involves for a small team: what gets checked, how access works, what the report should contain, how long it takes, what drives the price, and when a free scanner is enough instead."
summary: "Thinking about getting an AWS security audit? This guide explains what one covers, how it differs from a pen test or a SOC 2 audit, how the auditor gets access, what a useful report looks like, what drives the price, how to prepare, and when running a free scanner yourself is enough."
slug: "aws-security-audit"
tags: ["aws", "security-audit", "security-assessment", "consulting", "iam", "governance"]
keywords: ["aws security audit", "aws security assessment", "aws security audit cost", "aws security review", "aws cloud security audit", "aws security audit checklist", "aws account security review", "securityaudit managed policy", "aws penetration testing vs audit", "hire aws security consultant"]
categories: ["Cloud Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-security-audit/"
enable_comments: true
---

Most small teams start thinking about an AWS security audit after something specific happens. A big customer asks how production is secured. An investor's due diligence list includes "last security review." A new CTO inherits five accounts and no idea who set them up. Or something already went wrong, like a leaked key or a strange bill, and nobody is sure what else is out there.

This guide is for the person deciding whether to pay for one. It covers what an AWS security audit is (and isn't), what gets checked, how the auditor gets into your accounts, what the report should look like, what drives the price, and when a free scanner you run yourself is all you need.

---

## What an AWS Security Audit Is (and Isn't)

An AWS security audit is a **configuration and architecture review** of your AWS accounts. Someone with read-only access looks at how your organization, identities, network, logging, detection and data protection are set up, works out which weaknesses an attacker could actually use, and tells you how to fix them, in order.

It's often confused with three other things:

| | What it answers | Who it's for | Touches your workloads? |
|---|---|---|---|
| **AWS security audit** | How is our AWS environment configured, and what would an attacker use first? | Your engineering team | No, read-only API access |
| **Penetration test** | Can someone break into our application from the outside? | You, and customers who ask for a pen test report | Yes, active testing |
| **SOC 2 / ISO 27001 audit** | Do our controls meet a standard, consistently, over time? | Your customers | No, evidence review |
| **AWS Well-Architected review** | Does our architecture follow AWS's pillars, including security? | Your engineering team | No, a structured interview |

They overlap, but one doesn't replace another. An audit won't produce the pen test report a customer asked for, and a pen test won't notice that your CI role can make itself an administrator. If you're heading for SOC 2 or ISO 27001, an audit is usually the step *before* it: it finds the gaps while fixing them is still cheap. [SOC 2 on AWS](/posts/soc-2-aws/) covers what the auditor will check after that.

---

## What Gets Checked

A good audit covers every account in the organization, in every region you use (and the ones you don't, because that's where an attacker mines crypto). These are the eight areas I cover, and the kind of thing each one turns up.

**1. Organization and account structure.** Is production separated from development by account, not just by tags? Is the management account used for workloads? Are there service control policies, and do they block anything that matters? A typical finding: every environment lives in one account, so a developer's test credentials can reach production data. [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/) covers the guardrails.

**2. Identity and access.** Root account usage and MFA, long-lived access keys, people signing in as IAM users, roles anyone can assume, admin access handed out by default, and privilege escalation paths like `iam:PassRole` on `*`. This is where the most serious findings usually are. [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/) goes through the ten IAM checks in detail.

**3. Logging.** Is there an organization-wide CloudTrail, is it multi-region, are the logs in a separate account that production admins can't delete, and are they kept long enough to investigate something you discover months later?

**4. Detection and response.** Is GuardDuty on in every account and region, and does anyone actually see its findings? Would you notice a root login, a disabled trail or a new access key on an admin user? Is there a plan for what happens next? A detector whose findings go nowhere counts as a finding.

**5. Network exposure.** Security groups open to the internet, databases with public endpoints, SSH and RDP reachable from anywhere, load balancers serving plain HTTP, forgotten test instances with public IPs.

**6. Data protection.** Public or cross-account S3 buckets, unencrypted databases and volumes, snapshots shared publicly, secrets in environment variables or user data instead of Secrets Manager, and KMS key policies that grant more than they should.

**7. Compute and vulnerabilities.** Instances still using IMDSv1, unpatched AMIs, container images with known critical vulnerabilities, EKS clusters with public API endpoints, and Lambda functions running with admin roles. Whether Amazon Inspector or something similar is scanning at all.

**8. Backup and recovery.** Whether backups exist, whether they're copied to a separate account where a compromised production account can't delete them, and whether anyone has ever restored one.

Most of these are quick to check one at a time. The value of an audit is checking all of them across every account and region, then deciding which three matter this week and which thirty can wait. [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/) shows the ones that come up most.

---

## How the Auditor Gets Into Your Accounts

You shouldn't hand anyone an IAM user with a password, and you shouldn't need to. The standard approach is a **read-only cross-account role** in each account, which the auditor assumes from their own AWS account. AWS provides two managed policies built for this:

- **`SecurityAudit`** reads security configuration and metadata across services.
- **`ViewOnlyAccess`** adds read access to resource lists and descriptions.

Neither can change anything, and neither can read the *contents* of your data: S3 objects, database rows and secret values all stay out of reach. An auditor doesn't need to see your customers' data to review how it's protected.

```hcl
# Read-only role for an external security audit. Deploy to every account
# (for example with CloudFormation StackSets) and delete it when the audit ends.
resource "aws_iam_role" "external_audit" {
  name                 = "external-security-audit"
  max_session_duration = 3600

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:aws:iam::AUDITOR_ACCOUNT_ID:root" }
      Action    = "sts:AssumeRole"
      Condition = {
        StringEquals = { "sts:ExternalId" = "value-you-agree-with-the-auditor" }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "security_audit" {
  role       = aws_iam_role.external_audit.name
  policy_arn = "arn:aws:iam::aws:policy/SecurityAudit"
}

resource "aws_iam_role_policy_attachment" "view_only" {
  role       = aws_iam_role.external_audit.name
  policy_arn = "arn:aws:iam::aws:policy/job-function/ViewOnlyAccess"
}
```

The external ID stops anyone else who knows the role name from using the auditor's account to assume it. Every call the auditor makes appears in your CloudTrail under that role, so you can see exactly what they looked at. When the audit ends, delete the role and confirm in CloudTrail that nothing has used it since.

If an auditor asks for write access, admin access or long-lived keys for a configuration review, ask why. For an audit, the answer should be "we don't need it."

---

## What the Report Should Contain

The report is what you're paying for, so it's worth knowing what a useful one looks like before you buy. A useful report has:

- **A one-page summary** a founder or investor can read: overall state, the few findings that matter most, and what to do first.
- **Findings ranked by real risk**, not by a scanner's default severity. A public S3 bucket holding your marketing site's images and a public bucket holding database exports are both "public bucket," and they don't belong in the same row.
- **For each finding:** what's wrong, where (account, region, resource), why it matters in *your* environment, and the fix, ideally as the Terraform or CLI change rather than a link to AWS documentation.
- **What's already good.** You need to know which controls to keep, not just which to add.
- **A walkthrough call** with your engineers, and a retest of the critical findings after you've fixed them.

Here's an example of a single finding written that way:

> **High: CI deployment role can grant itself administrator access**\
> **Where:** `prod` account, role `github-actions-deploy`\
> **Why it matters:** the role has `iam:PassRole` on `*` and can create Lambda functions. Anyone who can change your pipeline (a compromised dependency, a leaked GitHub token) can create a function that runs with your administrator role and do anything in the account.\
> **Fix:** limit `iam:PassRole` to the two execution roles the pipeline deploys, and add an `iam:PassedToService` condition. Terraform change attached.

What you don't want is a 300-row spreadsheet exported from a scanner, with every row marked "medium." You can produce that yourself for free (see below), and it's exactly the problem an audit should solve.

---

## How Long It Takes

For a small team with one to five accounts, an audit takes about **one to two weeks** from access to report:

1. **Scoping call (before the start).** Which accounts and regions, what runs where, any deadline, and what you're worried about.
2. **Days 1–2.** Access set up, automated scans across every account and region, inventory of what actually exists (often a surprise).
3. **Days 3–7.** Manual review: IAM policies and trust relationships, escalation paths, network paths to data, logging and detection coverage. This is where the scanner's output gets confirmed, discarded or ranked.
4. **Days 8–10.** Report written, walkthrough call with your team.
5. **Later, on your schedule.** Retest of the critical and high findings once you've fixed them.

The time on your side is small: an hour for scoping, an hour to deploy the role, a few answers by message during the review, and the walkthrough call.

---

## What It Costs, and What Drives the Price

My [AWS security audit](/consulting/) starts at **€5,000** for one to five accounts, and an [IAM-only review](/consulting/) starts at €3,500. Whoever you hire, these are the things that move the price:

| Factor | Why it matters |
|---|---|
| **Number of accounts and regions** | Each one has to be reviewed, not just scanned. Twenty accounts that share a Terraform baseline take less time than five built by hand. |
| **What runs inside** | EC2 and RDS are quick to review. EKS clusters, complex networking (Transit Gateway, VPNs, peering) and many Lambda functions each add time. |
| **Depth on IAM** | Mapping every privilege escalation path across dozens of roles is the slowest and most valuable part of most audits. |
| **Compliance mapping** | Mapping findings to SOC 2, ISO 27001 or CIS controls adds time, and is worth it only if you're heading for one of those audits. |
| **Fixes included or not** | A report you fix yourself costs less than an engagement where the auditor also writes and applies the fixes. |
| **Retest** | A retest of the critical findings should be included. Ask. |

A fixed price agreed before the work starts is normal for this kind of engagement. If someone can only quote by the hour with no estimate, that tells you something about how well they know the work.

---

## Or Do It Yourself First

You can get a long way for free, and for a very small environment it may be all you need:

- **[The 30-minute AWS security checklist](/posts/aws-security-checklist-2026/)** covers the ten checks that catch most of what goes wrong, with the commands.
- **Prowler** (open source) runs hundreds of checks across your accounts and costs only the compute you run it on. [AWS CSPM Tools Compared](/posts/aws-cspm-tools/) covers Prowler, Security Hub and the paid options.
- **AWS Security Hub** has a 30-day trial and gives you a continuous view after that.
- **IAM Access Analyzer** finds resources shared outside your account or organization, free for that use.
- **The Well-Architected Tool** in the console walks you through AWS's security pillar questions at no cost.

Doing this first is never wasted. If you then hire someone, they start from a cleaner environment, and you'll be able to judge their report better.

**When the DIY route stops being enough:** you have more findings than time and can't tell which matter; you have several accounts nobody fully understands; a customer, investor or auditor wants an independent review; or you suspect something has already gone wrong and need someone who will look at CloudTrail, not just configuration.

{{< newsletter-box >}}

---

## How to Prepare

A little preparation makes an audit faster and the report more useful:

- **List your accounts** and what each one is for. Include the ones you think are unused.
- **Say what's in scope and what isn't.** Production only, or staging too? Customer-data regions only?
- **Share any architecture diagram**, even an old one. A whiteboard photo is fine.
- **Name who owns what.** Who to ask about IAM, the network, the pipeline.
- **Tell the auditor your deadline and your worries.** "A customer wants answers by March" and "I think an ex-contractor still has keys" both change where the time goes.
- **Don't rush to fix things the week before.** Fixing something obvious is fine, but tell the auditor. A finding you fixed in a hurry is still worth understanding, because the process that created it is still there.

---

## Questions to Ask Any Auditor

Whoever you talk to, including me, these questions separate a real review from a scanner export:

1. **What access do you need?** The answer should be read-only, through a role you control.
2. **Can I see a sample report?** Redacted is fine. Look for ranked findings with concrete fixes.
3. **How much is manual review?** A scanner is the start, not the audit.
4. **Who does the work?** The person on the sales call, or someone you'll never speak to?
5. **Is a retest included?** And for how long after the report?
6. **What happens if you find an active compromise?** They should stop and tell you immediately, not save it for the report.
7. **Is the price fixed?** And what would make it change?

---

## A Note on Penetration Testing

If a customer specifically asks for a **penetration test report**, an audit doesn't replace it. That's a separate engagement against your application, usually from a firm whose report the customer will recognize. AWS lets you pen test your own resources on its main services (EC2, RDS, Lambda, API Gateway, CloudFront and others) without asking for permission first, as long as the testing follows its published policy.

Many small teams find the audit is the better first step anyway. Pen testers often get in through a weakness an audit would have found, and fixing those first makes the pen test report shorter and cleaner.

---

## Key Takeaway

An AWS security audit is a read-only review of how your accounts are configured, ranked by what an attacker would use first. For a small team it takes one to two weeks and needs a few hours of your time. Run the free tools first. Pay for an audit when you need judgement on top of the findings, an independent view for someone else, or certainty before an audit or a deal.

> **Want someone to look at your AWS accounts properly?** My AWS security audit covers everything above for one to five accounts, in one to two weeks, from €5,000 at a fixed price agreed up front. You get a ranked report with the fix for every finding and a walkthrough call with your team. [See the details and book a free 30-minute call](/consulting/).

---

**Related guides:**
- [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/)
- [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/)
- [AWS Security Checklist: The 30-Minute Audit I Run on Every Account](/posts/aws-security-checklist-2026/)
- [AWS CSPM Tools Compared: What a Small Team Actually Needs](/posts/aws-cspm-tools/)
- [SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For](/posts/soc-2-aws/)
- [How to Answer a Customer Security Questionnaire When You Run on AWS](/posts/aws-security-questionnaire/)
