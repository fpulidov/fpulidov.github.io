---
title: "AWS Audit Manager vs Security Hub (2026): What to Use Now"
date: 2026-12-16
lastmod: 2026-12-16
draft: false
description: "Security Hub runs security checks; Audit Manager collected the evidence for an auditor. Audit Manager can't be set up in new accounts since April 30, 2026. What each does, and what to use instead."
summary: "Audit Manager and Security Hub were never alternatives: one runs the checks, the other packaged evidence for auditors. Since April 30, 2026 Audit Manager can't be set up in new accounts. What each does, what changed, and the replacement stack for SOC 2, ISO 27001, PCI DSS, HIPAA and NIST."
slug: "aws-audit-manager-vs-security-hub"
tags: ["aws", "audit-manager", "security-hub", "compliance", "audit", "aws-config"]
keywords: ["audit manager vs security hub", "aws audit manager vs security hub", "aws audit manager", "aws audit manager alternative", "audit manager maintenance mode", "audit manager no longer available", "security hub cspm standards", "aws config conformance packs", "security hub vs audit manager"]
categories: ["Cloud Security", "Compliance"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-audit-manager-vs-security-hub/"
enable_comments: true
---

"Audit Manager or Security Hub?" usually comes up the week someone is told to get ready for an audit. The two names sound like competitors. They aren't, and in 2026 the question changed anyway.

**The short answer:**

- **Security Hub** *runs* automated security checks against standards such as AWS Foundational Security Best Practices, CIS, NIST 800-53 and PCI DSS, and gives you findings and a score.
- **Audit Manager** *collected evidence* for an audit. It mapped evidence, including Security Hub results, to a framework's controls (SOC 2, ISO 27001, HIPAA, GDPR and others) and packaged it into reports for the auditor. It never decided whether you were compliant.
- **Since April 30, 2026, Audit Manager can't be set up in new accounts.** It's in maintenance mode: no new features, frameworks or framework versions. It hasn't been shut down, and accounts that already use it can keep going.

So if you're starting audit prep today, the real question is what replaces Audit Manager's half of the job. That's most of this post.

*Checked against AWS's documentation and pricing pages in December 2026.*

---

## Side by side

| | Security Hub (CSPM) | Audit Manager |
|---|---|---|
| What it does | Runs configuration checks, aggregates findings | Collects and organizes evidence for an audit |
| Output | Findings, a security score per standard | Assessments mapped to controls, exportable PDF reports |
| Frameworks | FSBP, CIS, NIST 800-53 Rev 5, NIST 800-171 Rev 2, PCI DSS, AI Security Best Practices, Resource Tagging, CRI Profile | 35 managed frameworks, including SOC 2, ISO 27001:2013, HIPAA, GDPR, PCI DSS, NIST 800-53, FedRAMP, CIS |
| Judges compliance? | Pass/fail per check; AWS says it doesn't guarantee compliance with any framework | No. AWS says it doesn't assess your compliance |
| Manual evidence (policies, procedures) | No | Yes, uploads and questionnaire answers |
| Pricing | Essentials plan per resource unit (AWS's example uses $3.75 per unit per month) | $1.25 per 1,000 resource assessments |
| Available in new accounts in 2026 | Yes | No, since April 30, 2026 |

The overlap is that Audit Manager used Security Hub as one of its evidence sources. A Security Hub control failing became a piece of non-compliant evidence under the matching Audit Manager control. They were designed to run together, not instead of each other.

---

## What Audit Manager does

Audit Manager takes a framework, breaks it into controls, and attaches evidence to each control automatically. It collects from four sources:

1. **AWS Config rules**: the result of a rule evaluation against a resource
2. **Security Hub controls**: the result of a Security Hub check
3. **CloudTrail events**: user activity, for controls like "who changed this"
4. **AWS API calls**: snapshots of a resource's configuration

You can also upload **manual evidence**, such as a policy PDF, a screenshot from a system outside AWS, or answers to questions defined in a custom control. That's the part no configuration checker can do. AWS's own documentation puts it plainly: no Config rule can verify that you've documented your security policies.

When the audit comes, you choose the evidence that matters and generate an **assessment report**, a set of folders and a PDF summary you hand to the auditor.

What it never did was decide whether you pass. AWS is explicit that Audit Manager collects evidence but doesn't assess your compliance. An auditor still reads it and decides.

**Pricing** is $1.25 per 1,000 resource assessments, plus the Config, Security Hub and S3 costs underneath. First-time customers got 35,000 free resource assessments a month for two calendar months.

---

## What changed in 2026

AWS moved Audit Manager into maintenance mode. In AWS's words, customers can no longer set the service up in new accounts from April 30, 2026. The service team won't build new features, add new frameworks, add new versions of existing frameworks, or add new regions.

What that means in practice:

- **It isn't shut down.** AWS's FAQ answers "Is the AWS Audit Manager service being shutdown?" with a no. Existing assessments keep collecting evidence.
- **It doesn't grow with you.** Existing customers can keep creating assessments, but can't extend Audit Manager to new accounts or regions. If you add accounts to your organization, they're outside it.
- **Frameworks are frozen.** The ISO 27001 framework is the 2013 Annex A. The certification transition to ISO 27001:2022 ended on October 31, 2025, so a frozen 2013 mapping no longer matches what your auditor tests against.

To see whether an account has it turned on:

```bash
aws auditmanager get-account-status
# {"status": "ACTIVE"} means it's enabled in this account and region
```

**If you already use it:** keep running current assessments to finish the audit you're in, export the assessment reports you need to keep, and plan the move before your next audit cycle. Don't build anything new on it.

---

## What Security Hub does in 2026

Security Hub has changed too. AWS rebuilt it into a product sold as plans. The **Essentials** plan bundles posture checks, Inspector vulnerability scanning and exposure findings, priced per "resource unit" a month (AWS's pricing example uses $3.75 per unit), with a 30-day free trial. The configuration checks and compliance standards inside it are now called **Security Hub CSPM**. [AWS CSPM Tools Compared](/posts/aws-cspm-tools/#aws-security-hub-after-the-2025-changes) has the unit weights and a cost example.

The standards Security Hub CSPM offers right now:

- AWS Foundational Security Best Practices (FSBP)
- CIS AWS Foundations Benchmark
- NIST SP 800-53 Revision 5
- NIST SP 800-171 Revision 2
- PCI DSS
- AI Security Best Practices
- AWS Resource Tagging
- CRI Profile v2.2
- The service-managed AWS Control Tower standard

There's **no SOC 2, ISO 27001, HIPAA or GDPR standard**. And AWS's own wording is that Security Hub CSPM standards and controls don't guarantee compliance with any regulatory framework or audit.

To see what's available in your region and turn one on:

```bash
# List standards and their ARNs in this region
aws securityhub describe-standards \
  --query 'Standards[].[Name,StandardsArn]' --output table

# Enable one, using the ARN from the list above
aws securityhub batch-enable-standards \
  --standards-subscription-requests StandardsArn=<arn-from-the-list>
```

Security Hub answers "is this account configured safely, measured against a standard?" It doesn't answer "can I prove to an auditor that our controls operated for the last six months?" That second question was Audit Manager's job.

---

## What to use instead of Audit Manager

AWS's recommendation is **AWS Config conformance packs**, with two caveats it states itself: conformance packs are not a direct replacement for Audit Manager frameworks, and the sample templates are not designed to ensure compliance with any standard. AWS also names partner platforms such as Vanta and Drata as a complement.

A conformance pack is a bundle of Config rules deployed as one unit, with a compliance summary per pack. There are sample templates for some frameworks, and none for others:

| Framework | Security Hub CSPM standard | Config conformance pack template | What covers the rest |
|---|---|---|---|
| SOC 2 | None | None | Compliance platform (Vanta, Drata, Secureframe) or Prowler's SOC 2 mapping, plus scheduled evidence exports |
| ISO 27001 | None | None | Same as SOC 2; most Annex A controls are policies and processes, not AWS configuration |
| PCI DSS | Yes | 3.2.1 and 4.0 | A QSA still tests the process controls |
| HIPAA | None | HIPAA Security | Policies, BAAs and risk analysis are outside AWS |
| NIST 800-53 / 800-171 | Yes (Rev 5 / Rev 2) | Yes, plus NIST CSF | The non-technical control families |
| CIS AWS Foundations | Yes | v1.4 Level 1 and Level 2, plus CIS Controls v8 | Mostly technical, so the check tools cover most of it |
| GDPR | None | None | Mostly legal and process; AWS checks support a few articles at most |

Deploying a sample pack takes one command. The templates are in the [awslabs/aws-config-rules](https://github.com/awslabs/aws-config-rules/tree/master/aws-config-conformance-packs) repository:

```bash
# Deploy the HIPAA Security sample pack (AWS Config recording must already be on)
aws configservice put-conformance-pack \
  --conformance-pack-name hipaa-security \
  --template-body file://Operational-Best-Practices-for-HIPAA-Security.yaml

# Later: how many rules are compliant vs non-compliant
aws configservice get-conformance-pack-compliance-summary \
  --conformance-pack-names hipaa-security
```

Conformance packs cost $0.001 per conformance pack evaluation for the first 100,000 evaluations a month per region, on top of Config's recording charges ($0.003 per configuration item recorded continuously). For a small environment that's a few dollars a month. In large accounts with a lot of churn, recording is usually the bigger number, so check your Config bill before adding packs to every region.

### The part none of the check tools do

Conformance packs and Security Hub replace Audit Manager's automated technical checks. Neither replaces the rest of what it did:

- **Mapping evidence to the framework's controls.** You need a spreadsheet or a platform that says "control CC6.2 → this export, this ticket, this review."
- **Manual evidence.** Access reviews, policy approvals, the incident response tabletop, the restore test. Someone has to produce them on a schedule.
- **Evidence over time.** A SOC 2 Type II or ISO 27001 surveillance audit wants proof across a period, not a snapshot on audit day. Scheduled exports to an S3 bucket with Object Lock give you dated, unmodifiable evidence for cents a month.

If you have no security person, a compliance platform is usually the shortest route, because the policy templates and the auditor workflow matter more than the AWS checks. If you have someone technical and a tight budget, Security Hub CSPM or a conformance pack for the technical baseline, Prowler's framework mappings for audit-day snapshots (`prowler aws --list-compliance` shows them), and a small scheduled job that writes evidence to S3 will cover the AWS side. [SOC 2 on AWS](/posts/soc-2-aws/) lists the evidence commands control by control, and [ISO 27001 for AWS](/posts/iso-27001-aws-audit-prep/) does the same for Annex A.

---

## Which one do you need?

- **You want to know if your AWS accounts are configured safely:** Security Hub CSPM (or Prowler). Audit Manager was never the tool for this.
- **You're preparing for SOC 2 or ISO 27001 and starting now:** not Audit Manager, which you can't enable. Use Security Hub or Prowler for the technical checks, and a compliance platform or a disciplined evidence process for the rest.
- **You're preparing for PCI DSS, HIPAA or NIST:** Security Hub CSPM's standard where one exists, a conformance pack where it doesn't, and your assessor's request list for the process controls.
- **You already run Audit Manager:** finish the current cycle on it, export your reports, and move before the next audit or the next time you add accounts.

---

## FAQ

**Is AWS Audit Manager being discontinued?**
Not discontinued. It's in maintenance mode: since April 30, 2026 it can't be set up in new accounts, and AWS won't add features, frameworks, framework versions or regions. Existing assessments keep working.

**Can Security Hub replace Audit Manager?**
Only for the automated technical checks, and only for the frameworks it has a standard for (CIS, NIST 800-53, NIST 800-171, PCI DSS). It doesn't collect manual evidence, map evidence to SOC 2 or ISO 27001 controls, or produce auditor-ready reports.

**Does Security Hub have a SOC 2 standard?**
No. Security Hub CSPM has no SOC 2, ISO 27001, HIPAA or GDPR standard. Its FSBP and CIS checks cover a lot of the technical baseline auditors look at, but the mapping to the criteria is up to you.

**What does AWS recommend instead of Audit Manager?**
AWS Config conformance packs, while saying they're not a direct replacement, and partner platforms such as Vanta and Drata for full evidence management.

---

> **Getting ready for SOC 2 or ISO 27001 and not sure what to set up on AWS?** Choosing the checks, closing the gaps an auditor would find, and setting up evidence collection before the audit period starts is what SOC 2 and ISO 27001 readiness covers. Fixed price agreed up front. [See the details and book a free 30-minute call](/consulting/).

---

**Related guides:**
- [SOC 2 on AWS: The Technical Controls and the Evidence Auditors Ask For](/posts/soc-2-aws/)
- [ISO 27001 for AWS: What Auditors Actually Ask For](/posts/iso-27001-aws-audit-prep/)
- [GuardDuty vs Security Hub: Key Differences & When to Use Both](/posts/aws-guardduty-vs-security-hub/)
- [AWS CSPM Tools Compared](/posts/aws-cspm-tools/)
- [Prowler vs AWS Security Hub: Why They're Not Actually Alternatives](/posts/prowler-vs-aws-security-hub/)
- [How to Answer a Customer Security Questionnaire When You Run on AWS](/posts/aws-security-questionnaire/)
