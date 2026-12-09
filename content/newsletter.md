---
title: "The Hidden Port Newsletter: One AWS Security Finding a Month"
description: "A monthly email with one AWS security problem I keep finding in real accounts, a quick way to check your own account, and the fix. Free, one email a month."
layout: "single"
author: "Javier Pulido"
url: "/newsletter/"
ShowToc: false
ShowReadingTime: false
ShowWordCount: false
ShowShareButtons: false
hideSubscribeCta: true
---

Once a month I send **one AWS security problem I keep finding in real accounts**, a way to check your own account in a few minutes, and the fix. That's the whole email.

{{< subscribe-form >}}

## What you get

- **One finding per email.** Something I actually run into in AWS environments: a risky IAM pattern, a detection gap, a guardrail that isn't doing what people think.
- **A check you can run today.** A CLI command, a Prowler check or a short script, so you know in minutes whether it applies to you.
- **The fix.** The policy, setting or config change, ready to copy.
- **One email a month.** No weekly digests and no link round-ups. Unsubscribe with one click anytime.

## What an issue looks like

> **The IAM permission that turns a CI role into an admin**
>
> In almost every IAM review I find a CI or developer policy that allows `iam:PassRole` with `"Resource": "*"`, next to `ec2:RunInstances` or `lambda:CreateFunction`. It never mentions admin, so it passes review. But a principal that can pass *any* role to new compute can pass your most powerful role and run code as it.
>
> **Check:** `prowler aws --checks iam_policy_allows_privilege_escalation` (customer-managed policies; [this script](/posts/aws-iam-review/#4-iampassrole-on-every-role) covers inline ones).
>
> **Fix:** scope `PassRole` to the roles the workload needs, with an `iam:PassedToService` condition.

## Who it's for

Engineers and tech leads who look after AWS security at a startup or small company, usually without a dedicated cloud security person. If you're the one who gets the GuardDuty alerts and the customer security questionnaires, it's for you.

## Who writes it

I'm [Javier Pulido](/about/), an AWS security consultant (AWS Certified Security – Specialty). The findings in this newsletter come from AWS environments I've worked on, anonymized.

Every email ends with a question. If you reply, I read it, and the most common answers become future emails.

I only use your email address to send this newsletter.
