---
title: "AWS Security Consulting — Sevilla, Spain"
description: "AWS security consultant based in Sevilla, Spain. AWS security audits, IAM reviews, SOC 2 and ISO 27001 readiness, GuardDuty and incident response engineering. Fixed-scope, fixed-price engagements for startups and small teams across Europe."
layout: "single"
author: "Javier Pulido"
searchHidden: true
ShowToc: false
url: "/consulting/"
---

I'm **Javier Pulido**, an AWS security consultant based in Spain. I work remotely with startups and small engineering teams across Europe, the US and the UAE that run on AWS and don't have a cloud security engineer of their own.

Teams usually get in touch when one of these happens:

- **A customer asks for SOC 2 or ISO 27001**, and nobody knows what the auditor will want from AWS.
- **Nobody is sure who can do what in IAM** anymore: admin roles everywhere, old access keys, roles nobody recognizes.
- **GuardDuty is noisy or expensive**, or not set up at all, and alerts go nowhere.
- **Something already went wrong**: a leaked key, a suspicious login, a bill spike, and you want to know what happened and stop it happening again.

> **Start with a free 30-minute call.** You tell me what you're dealing with, I ask questions, and by the end you'll know what I'd do first and whether it's worth hiring someone for it. No pitch deck, no obligation.
>
> **[Book a slot on Calendly →](https://calendly.com/javier-thehiddenport/30min)** &nbsp;·&nbsp; or email [javier@thehiddenport.dev](mailto:javier@thehiddenport.dev)

## Founding-client offer: AWS Security Baseline Check, €1,500

I'm opening my consulting practice to outside clients, and the first three get a smaller, fixed-price package at a price I won't offer again. In return, I ask for a short testimonial and permission to publish an anonymized case study, both approved by you before anything goes live.

**What I check**, read-only, in up to 3 AWS accounts:

- **Root and admin access:** root MFA and recent root use, who holds admin rights, and whether people sign in through IAM Identity Center or IAM users.
- **Access keys:** every long-term key, how old it is, when it was last used, and what should replace it.
- **Logging:** whether CloudTrail covers every account and Region, and whether the logs are protected from deletion.
- **Detection:** whether GuardDuty and Security Hub are on, and whether their findings reach anyone.
- **Public exposure:** public S3 buckets, snapshots and AMIs, security groups open to the internet, and instances still allowing IMDSv1.
- **Guardrails:** which service control policies exist, and the ones that are missing.

**What you get:** a findings report ranked by real risk, the fix for each finding (with the CLI command or Terraform where it applies), and a 45-minute call to walk your team through it. The report arrives within two weeks of getting access.

**Access:** a cross-account role with the AWS-managed `SecurityAudit` and `ViewOnlyAccess` policies. I can't change anything in your accounts.

**€1,500, excluding VAT. 3 places, available until March 31, 2027.**

> **[Book a free 30-minute call to claim a place →](https://calendly.com/javier-thehiddenport/30min)** &nbsp;·&nbsp; or email [javier@thehiddenport.dev](mailto:javier@thehiddenport.dev?subject=Founding%20client%3A%20AWS%20Security%20Baseline%20Check)

## What I've done in-house

I don't name the companies I've worked for, but this is the work.

**At a B2B security software company** (about 250 people, two years), whose customers included banks, healthcare providers, defence and government, I was the security engineer responsible for the entire AWS infrastructure:

- **Took the company through ISO 27001 certification on the AWS side.** About six months of preparation. I collected all the evidence for AWS security, infrastructure and secure development, and defended it in front of the auditor. The company was certified.
- **Security tooling across about 15 AWS accounts.** GuardDuty and Security Hub in every account, with a dedicated security account as delegated administrator, findings sent to the SIEM, and detection rules that cut alert noise drastically.
- **Admin access cut from about 15 people to 5,** with every admin login monitored and audited.
- **SCP guardrails I wrote and maintained:** blocking unused services, IAM user creation and the disabling of security tools, and enforcing encryption.
- **Everything as code.** Every change to AWS, including the security baseline, went through Terraform.
- **Incident response and disaster recovery:** handling live security incidents and running DR exercises.

**In my current role:**

- **Built an automated vulnerability management program from scratch,** taking the company from no visibility to fix deadlines met consistently. *How it works: [the vulnerability management series](/posts/why-vulnerability-management-programs-fail/).*
- **Leading PCI DSS preparation** for a tightly scoped AWS and GitHub environment: policies, evidence collection and audit readiness.

**AWS Certified Security – Specialty** and **eJPTv2**. Every service below links to a guide on this site that shows the method, so you can see how I work before you call.

## What I do

Every engagement has a fixed scope and a fixed price, agreed before any work starts. Prices below are starting points in euros, excluding VAT; the exact figure depends on the number of accounts and what we find on the call.

**AWS Security Baseline Check** · founding-client offer · up to 3 accounts · €1,500\
A read-only check of root and admin access, access keys, logging, detection, public exposure and guardrails, with a ranked report and a walkthrough call. Limited to three clients until March 31, 2027; [details above](#founding-client-offer-aws-security-baseline-check-1500).

**AWS security audit** · 1–2 weeks · 1–5 accounts · from €5,000\
A full review of account structure, IAM, network exposure, logging, detection and data protection. You get a findings report ranked by real risk, the fix for each finding, and a call to walk your team through it. *Method: [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/). What the audit involves, step by step: [AWS Security Audit: What It Covers and What It Costs](/posts/aws-security-audit/).*

**IAM review** · about 1 week · from €3,500\
The ten IAM checks I run in every account, across all your accounts: root, access keys, trust policies, privilege escalation paths, unused roles, permission boundaries and alerting. You get a prioritized fix list plus the policies and Terraform to fix it. *Method: [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/).*

**SOC 2 and ISO 27001 readiness on AWS** · about 3–4 weeks · from €9,500\
Scoping which accounts are in the audit, closing the AWS-side gaps an auditor would find, and setting up evidence collection before your observation period starts. I cover the technical controls and work alongside your auditor or compliance platform. *Method: [SOC 2 on AWS](/posts/soc-2-aws/) and [ISO 27001 for AWS](/posts/iso-27001-aws-audit-prep/).*

**Detection and incident response engineering** · quoted after the call\
GuardDuty and Security Hub set up properly across the organization: findings routed by severity to Slack, PagerDuty or your SIEM, noise suppressed without hiding real threats, and an incident response playbook your team can actually follow. *Method: [GuardDuty setup](/posts/aws-guardduty-setup/) and [the AWS incident response guide](/posts/incident-response-aws-guide/).*

**Landing zone and governance** · quoted after the call\
A multi-account structure with Control Tower or plain AWS Organizations, secure baselines in every account, and SCP guardrails that block the dangerous actions without slowing engineering down. *Method: [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/).*

**Vulnerability management program** · quoted after the call\
Building a program from scratch or fixing one that isn't working: scanning, prioritization beyond CVSS, and fix deadlines engineering will actually meet. *Method: [Vulnerability Management SLAs](/posts/vulnerability-management-sla-design/).*

## Who I work with

- **Startups** past product-market fit that need security in place before enterprise customers or auditors start asking.
- **Small and mid-size engineering teams** on AWS with 1–20 accounts and no dedicated cloud security engineer.
- **DevOps and platform teams** that own security alongside infrastructure and want a second pair of eyes or hands-on help.

I don't work with large enterprises that have their own security teams. A consultancy with a full bench will serve you better.

## How it works

1. **Free 30-minute call.** [Book a slot](https://calendly.com/javier-thehiddenport/30min). You describe the situation; I ask about your accounts, your deadline and what's worrying you. You leave with my view of what to do first, whether or not you hire me.
2. **Fixed-price proposal.** Within a couple of days you get the scope, the deliverables, the timeline and the price, starting from the figures above. You know the full cost before anything starts. No open-ended retainers unless you want one.
3. **The work.** Remote and async-friendly, with regular check-ins. I work in your accounts through a cross-account role with the access the scope needs, and nothing more.
4. **Handover.** Everything I build comes with documentation and Terraform, so your team owns it after I leave.

## Availability

I take a small number of engagements at a time so each one gets proper depth. If I can't start when you need me, I'll tell you on the call.

## Get in touch

**Book a free 30-minute call:** [calendly.com/javier-thehiddenport/30min](https://calendly.com/javier-thehiddenport/30min)

**Or email:** [javier@thehiddenport.dev](mailto:javier@thehiddenport.dev). It helps if you include:

- What you're dealing with, or want to prevent
- Your rough AWS footprint (number of accounts, main services)
- Any deadline you're working against (audit date, customer deadline, launch)

I reply within 48 hours. I'm on CET/CEST, which overlaps with Gulf working hours and US East Coast mornings.

> **¿Buscas un consultor de seguridad AWS en España?** Trabajo con empresas en toda Europa desde España, en español e inglés. [Reserva una llamada gratuita](https://calendly.com/javier-thehiddenport/30min).

## Not ready for a call?

Two free ways to get something useful first:

- **GuardDuty cost review.** Send me last month's GuardDuty usage breakdown (a screenshot is fine) and I'll tell you what to trim. **[Email me for a cost review](mailto:javier@thehiddenport.dev?subject=GuardDuty%20cost%20review)**.
- **Credential exposure check.** I'll check whether your team's passwords or session cookies are already circulating in breach data and infostealer logs. **[Get the free exposure check](/monitoring/free-exposure-check/)**.

Or run a check yourself: the [30-minute AWS security checklist](/posts/aws-security-checklist-2026/) is a quick self-audit you can do today. For one finding a month like that, [get the newsletter](/newsletter/).
