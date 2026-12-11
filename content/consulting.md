---
title: "AWS Security Consulting — Sevilla, Spain"
description: "AWS security consultant based in Sevilla, Spain. AWS security audits, IAM reviews, SOC 2 and ISO 27001 readiness, GuardDuty and incident response engineering. Fixed-scope, fixed-price engagements for startups and small teams across Europe."
layout: "single"
author: "Javier Pulido"
searchHidden: true
ShowToc: false
url: "/consulting/"
---

I'm **Javier Pulido**, an AWS security consultant based in Sevilla, Spain. I work remotely with startups and small engineering teams that run on AWS and don't have a cloud security engineer of their own.

Teams usually get in touch when one of these happens:

- **A customer asks for SOC 2 or ISO 27001**, and nobody knows what the auditor will want from AWS.
- **Nobody is sure who can do what in IAM** anymore: admin roles everywhere, old access keys, roles nobody recognizes.
- **GuardDuty is noisy or expensive**, or not set up at all, and alerts go nowhere.
- **Something already went wrong**: a leaked key, a suspicious login, a bill spike, and you want to know what happened and stop it happening again.

> **Start with a free 30-minute call.** You tell me what you're dealing with, I ask questions, and by the end you'll know what I'd do first and whether it's worth hiring someone for it. No pitch deck, no obligation.
>
> **[Book a slot on Calendly →](https://calendly.com/javier-thehiddenport/30min)** &nbsp;·&nbsp; or email [javier@thehiddenport.dev](mailto:javier@thehiddenport.dev)

## Why work with me

- **AWS Certified Security – Specialty**, and day-to-day work building and securing multi-account AWS environments with Terraform, Identity Center and continuous monitoring.
- **Audit preparation from the inside.** I've prepared an AWS environment for a real ISO 27001 audit and worked on PCI DSS preparation, so I know what auditors ask for, not just what the frameworks say.
- **Real incident response.** I've handled live incidents, like the [phishing and business email compromise case written up here](/posts/real-world-phishing-incident-response/).
- **You can see how I work before you call.** Every service below links to a guide on this site that shows the method. What I do for clients is the same work, done in your accounts and finished.

## What I do

Every engagement has a fixed scope and a fixed price, agreed before any work starts. Prices below are starting points in euros, excluding VAT; the exact figure depends on the number of accounts and what we find on the call.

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

I reply within 48 hours. I'm on CET/CEST and happy to fit other time zones for the call.

> **¿Buscas un consultor de seguridad AWS en España?** Trabajo con empresas en toda Europa desde Sevilla, en español e inglés. [Reserva una llamada gratuita](https://calendly.com/javier-thehiddenport/30min).

## Not ready for a call?

Two free ways to get something useful first:

- **GuardDuty cost review.** Send me last month's GuardDuty usage breakdown (a screenshot is fine) and I'll tell you what to trim. **[Email me for a cost review](mailto:javier@thehiddenport.dev?subject=GuardDuty%20cost%20review)**.
- **Credential exposure check.** I'll check whether your team's passwords or session cookies are already circulating in breach data and infostealer logs. **[Get the free exposure check](/monitoring/free-exposure-check/)**.

Or run a check yourself: the [30-minute AWS security checklist](/posts/aws-security-checklist-2026/) is a quick self-audit you can do today. For one finding a month like that, [get the newsletter](/newsletter/).
