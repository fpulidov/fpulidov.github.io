---
title: "Stop Using IAM Users: What to Use Instead & How to Migrate (2026)"
aliases: ["/posts/stop-using-iam-users/"]
date: 2026-07-07
tags: ["aws", "iam", "zero-trust", "sso", "sts", "ci-cd"]
keywords: ["stop using iam users", "aws iam alternatives", "aws iam alternative", "iam users vs roles", "aws access key alternatives", "replace iam users with identity center", "aws identity center", "aws sso migration", "github actions oidc aws", "iam roles anywhere"]
categories: ["Cloud Security"]
description: "IAM users mean long-lived keys that leak. What to use instead for people, workloads, CI/CD and on-prem servers, and a step-by-step plan to migrate and lock it in."
summary: "A practical guide to getting rid of IAM users: the replacement for every use case (Identity Center, roles, Pod Identity, GitHub OIDC, IAM Roles Anywhere, external-ID roles), the few cases where an IAM user is still needed, and a four-phase migration with commands, Terraform and an SCP to stop new users being created."
slug: "aws-iam-users-alternatives"
lastmod: 2026-12-03
draft: false
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-iam-users-alternatives/"
enable_comments: true
---

Almost every AWS account I review still has IAM users. A few belong to people who left a year ago, one is called `deploy` or `jenkins` with an access key from 2021, and someone's personal user has `AdministratorAccess` because it was faster at the time. None of them were a bad decision when they were created. Together, they're usually the easiest way into the account.

The fix isn't complicated: every IAM user has a replacement that hands out temporary credentials instead. This guide maps each use case to its replacement, covers the few places an IAM user is still the right answer, and gives a migration plan you can run one account at a time.

---

## Why IAM users are the problem

AWS's own IAM best practices say it directly: humans should use **federation with temporary credentials**, and workloads should use **IAM roles**. IAM users go against both, for concrete reasons:

- **Access keys never expire.** An `AKIA…` key created in 2021 still works today unless someone rotated it. Leaked keys are scanned for and tested within minutes of landing in a public repo, and old ones stay valuable for years. [Leaked AWS Credentials](/posts/leaked-aws-credentials/) covers how they get out and what happens next.
- **They're per account.** Ten accounts means ten places to create, audit and offboard the same person. Offboarding misses one, and that user lives on.
- **MFA is optional per user.** You can require it with policy, but each user enrolls their own device, and access keys used from the CLI skip MFA entirely unless you add conditions.
- **Passwords get reused.** An IAM user's console password is just a password; if it was reused somewhere that got breached, it's in a list. [How to check if your company's credentials are already leaked](/posts/check-company-credentials-leaked/) covers that side.
- **Keys spread.** They end up in `~/.aws/credentials` on laptops, in CI variables, in `.env` files and in old container images. Infostealer malware collects exactly those files.

Roles and federation fix all of this at once: credentials last hours rather than years, access is managed in one place, and there's nothing permanent to leak.

---

## What to use instead

| Who or what needs access | Replace the IAM user with |
|---|---|
| People: console and CLI | **IAM Identity Center** (SSO) with your identity provider |
| EC2, ECS, Lambda | **IAM roles**: instance profile, task role, execution role |
| Pods on EKS | **EKS Pod Identity** (or IRSA on older clusters) |
| CI/CD: GitHub Actions, GitLab, Bitbucket | **OIDC federation** to a role scoped to the repo and branch |
| Servers outside AWS: on-prem, other clouds | **IAM Roles Anywhere** with X.509 certificates |
| Another of your AWS accounts | **Cross-account role** with `sts:AssumeRole` |
| A third-party SaaS vendor | **Cross-account role with an external ID** |

Each is covered below.

---

## 1. People: IAM Identity Center

Identity Center gives every person one login (from Entra ID, Okta, Google Workspace, or Identity Center's own directory) and access to the accounts and roles they're assigned, with short-lived credentials for both the console and the CLI.

**Setup, in short:**

1. Enable Identity Center in the organization's management account, then delegate administration to a security or identity account.
2. Connect your identity provider with SAML, and turn on **SCIM provisioning** so users and groups sync automatically. Offboarding in the IdP then removes AWS access everywhere.
3. Create **permission sets** (for example `ReadOnly`, `Developer`, `Admin`) and assign them to **groups**, never to individuals, per account.
4. Set a session duration on each permission set; 8 hours for developers and 1–2 hours for admin is a reasonable start.

The same model in Terraform:

```hcl
data "aws_ssoadmin_instances" "this" {}

locals {
  sso_instance_arn  = tolist(data.aws_ssoadmin_instances.this.arns)[0]
  identity_store_id = tolist(data.aws_ssoadmin_instances.this.identity_store_ids)[0]
}

resource "aws_ssoadmin_permission_set" "developer" {
  name             = "Developer"
  instance_arn     = local.sso_instance_arn
  session_duration = "PT8H"
}

resource "aws_ssoadmin_managed_policy_attachment" "developer_poweruser" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}

data "aws_identitystore_group" "developers" {
  identity_store_id = local.identity_store_id

  alternate_identifier {
    unique_attribute {
      attribute_path  = "DisplayName"
      attribute_value = "Developers"
    }
  }
}

resource "aws_ssoadmin_account_assignment" "developers_dev" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  principal_id       = data.aws_identitystore_group.developers.group_id
  principal_type     = "GROUP"
  target_id          = "111122223333" # dev account
  target_type        = "AWS_ACCOUNT"
}
```

**On the CLI**, people stop using access keys and log in through the browser instead. Run `aws configure sso` once, which writes this to `~/.aws/config`:

```ini
[sso-session my-org]
sso_start_url = https://my-org.awsapps.com/start
sso_region = eu-west-1
sso_registration_scopes = sso:account:access

[profile dev]
sso_session = my-org
sso_account_id = 111122223333
sso_role_name = Developer
region = eu-west-1
```

Then each day:

```bash
aws sso login --profile dev
aws s3 ls --profile dev
```

Terraform, the SDKs and most tools read the same profile, so nobody needs a long-lived key on their laptop. For finer control over who can reach which accounts, see [IAM Identity Center account access](/posts/iam-identity-center-account-access-optional/).

## 2. Workloads on AWS: IAM roles

Code running on AWS should never carry access keys. Attach a role and the SDK picks up temporary credentials on its own:

- **EC2:** an instance profile. Enforce IMDSv2 so the role's credentials can't be stolen through SSRF ([EC2 hardening](/posts/aws-ec2-hardening/) covers it).
- **ECS:** a task role for the application, separate from the task execution role used to pull images and write logs.
- **Lambda:** the execution role.
- **EKS:** **EKS Pod Identity** to give each service account its own role (IRSA still works on older clusters). Don't rely on the node's instance role, which every pod on the node can reach.

If you find `AWS_ACCESS_KEY_ID` set in a task definition, a Lambda environment variable or a Kubernetes secret, that's an IAM user waiting to be replaced. One role per workload, scoped to what it uses; [Temporary Credentials in AWS](/posts/aws-temporary-credentials-security/) goes deeper on the patterns.

## 3. CI/CD: OIDC federation

Pipelines are where the oldest, most powerful keys tend to live. GitHub Actions, GitLab CI and Bitbucket Pipelines can all exchange a signed OIDC token for temporary AWS credentials, so there's no secret to store at all.

For GitHub Actions, create the identity provider and a role that only trusts one repo and branch:

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  # Older AWS provider versions also require thumbprint_list;
  # AWS no longer uses it to validate GitHub's tokens.
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:my-org/my-app:ref:refs/heads/main"]
    }
  }
}

resource "aws_iam_role" "github_deploy" {
  name               = "github-deploy-my-app"
  assume_role_policy = data.aws_iam_policy_document.github_trust.json
}
```

And in the workflow:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy-my-app
          aws-region: eu-west-1
      - run: aws sts get-caller-identity
```

**The mistake to avoid:** a `sub` condition like `repo:my-org/*`, or none at all. That lets any repository (and with no condition, any GitHub user's repository) assume your deploy role. Pin it to the repo, and to the branch or environment that deploys.

## 4. Servers outside AWS: IAM Roles Anywhere

On-prem servers, other clouds and a lot of "legacy" cases used to be the excuse for keeping IAM users. **IAM Roles Anywhere** lets a machine with an X.509 certificate from your CA (or AWS Private CA) get temporary role credentials instead.

You create a **trust anchor** (your CA), a **profile**, and a role that trusts `rolesanywhere.amazonaws.com`. On the server, the AWS signing helper plugs into the standard config:

```ini
[profile onprem]
credential_process = aws_signing_helper credential-process --certificate /etc/pki/app.pem --private-key /etc/pki/app.key --trust-anchor-arn arn:aws:rolesanywhere:eu-west-1:111122223333:trust-anchor/TA_ID --profile-arn arn:aws:rolesanywhere:eu-west-1:111122223333:profile/PROFILE_ID --role-arn arn:aws:iam::111122223333:role/onprem-backup
```

The certificate still has to be protected, but it's tied to one machine and expires on your PKI's schedule, and the AWS credentials it produces last an hour.

## 5. Other accounts and vendors: cross-account roles

Between your own accounts, people and workloads assume a role in the target account; no IAM user is needed in each one.

For a **third-party vendor** (a monitoring tool, a cost platform, a security scanner), create a role they can assume from *their* account, with the **external ID** they give you so another of their customers can't trick them into using your role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::VENDOR_ACCOUNT_ID:root" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "sts:ExternalId": "unique-id-from-vendor" }
      }
    }
  ]
}
```

If a vendor still asks you for an access key in 2026, ask them why. Most support role-based access; it's often just further down the setup page.

---

## When an IAM user is still the answer

A few cases still need one:

- **Amazon SES SMTP credentials** are derived from an IAM user's access key.
- **Tools that only accept a static key** and run somewhere Roles Anywhere can't reach.
- **A break-glass user** for when Identity Center or your IdP is down, if you choose to have one instead of relying on root.

For those, keep the user and box it in:

- **No console password** unless it's the break-glass user; one access key at most.
- **Scope the policy** to the exact actions and resources (SES's `ses:SendRawEmail` on one identity, not `ses:*`).
- **Restrict where it can be used from** with `aws:SourceIp` or `aws:SourceVpce` conditions.
- **Store the key** in Secrets Manager, not in a config file, and **rotate it** every 90 days.
- **Alert on its use** from anywhere unexpected; GuardDuty flags anomalous use of IAM user credentials, and CloudTrail tells you everything it did.
- **Watch for it leaking**, since a static key is exactly what [credential exposure monitoring](/monitoring/) is for.

The root user is a separate topic, but the same logic applies: in an organization you can now remove root credentials from member accounts centrally, and you should [alert on any root usage](/posts/detect-root-account-usage/).

---

## The migration plan

Run this per account, starting with the ones that matter most.

### Phase 1: Find every IAM user and what it does

The credential report lists every user, whether they have a password and MFA, and when each key was last used:

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d > credential-report.csv
```

Look at `password_last_used`, `mfa_active`, `access_key_1_last_used_date` and `access_key_2_last_used_date`. Anything unused for 90 days is a candidate for immediate deactivation.

For each key still in use, find out what it actually does before you replace it:

```bash
aws iam get-access-key-last-used --access-key-id AKIAEXAMPLEKEY123456

aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIAEXAMPLEKEY123456 \
  --max-results 50 \
  --query 'Events[].[EventTime,EventSource,EventName]' --output table
```

`lookup-events` covers the last 90 days of management events in one region; for more history or data events, query your CloudTrail trail as in [CloudTrail log analysis](/posts/aws-cloudtrail-log-analysis/). Across an organization, an **IAM Access Analyzer unused-access analyzer** finds unused users, passwords and keys for every account at once ([deep dive](/posts/iam-access-analyzer-least-privilege/)).

### Phase 2: Replace, one use case at a time

Sort every user into the table above (person, workload, pipeline, external server, vendor) and move each to its replacement. Do pipelines early: their keys tend to be the most powerful and the least watched. For each one, switch to the new access path, confirm it works, and check that the old key's last-used date stops moving.

### Phase 3: Deactivate, wait, then delete

Don't delete straight away. Deactivate first, so anything you missed fails loudly and can be switched back in seconds:

```bash
aws iam update-access-key --user-name deploy \
  --access-key-id AKIAEXAMPLEKEY123456 --status Inactive
```

Wait two to four weeks while watching CloudTrail for `AccessDenied` errors or `InvalidClientTokenId` from that key. Then delete the user. The console handles everything in one step; from the CLI you first remove the user's access keys, login profile, MFA devices, group memberships, attached and inline policies, SSH keys, signing certificates and service-specific credentials, then call `delete-user`.

### Phase 4: Stop new IAM users from appearing

Without a guardrail, IAM users creep back the first time someone is in a hurry. An SCP that only a break-glass role can bypass:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyIAMUserCredentials",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateAccessKey",
        "iam:CreateLoginProfile"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:role/BreakGlassAdmin"
        }
      }
    }
  ]
}
```

Test it on a sandbox OU before attaching it widely; [SCP Best Practices](/posts/aws-scp-best-practices/) covers the rollout. Then keep watching:

- **Security Hub** controls IAM.3 (access keys rotated within 90 days), IAM.5 (MFA for console users) and IAM.8 (unused credentials removed).
- **AWS Config** rules `iam-user-unused-credentials-check`, `access-keys-rotated` and `iam-user-mfa-enabled`.
- An **EventBridge rule** on `CreateUser` and `CreateAccessKey` events, so any exception is visible the day it happens.

---

## Checklist

- [ ] Credential report reviewed in every account
- [ ] People on Identity Center, assigned by group, with SCIM from the IdP
- [ ] No access keys in workloads: roles, task roles and Pod Identity instead
- [ ] CI/CD on OIDC, trust policies pinned to repo and branch
- [ ] External servers on IAM Roles Anywhere
- [ ] Vendors on cross-account roles with external IDs
- [ ] Remaining IAM users scoped, IP-restricted, rotated and monitored
- [ ] Old keys deactivated, then deleted after a quiet period
- [ ] SCP blocking new IAM users and access keys
- [ ] Alerts on `CreateUser` / `CreateAccessKey`

> **Want a second pair of eyes on your IAM?** Finding the IAM users and keys nobody remembers, mapping what they do, and moving them to roles without breaking production is the core of the IAM reviews I run for small teams. [Book a free 30-minute call](/consulting/) and we'll go through your accounts.

---

**Related guides:**
- [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/): the other nine IAM findings I check, with commands to run them on your own account
- [Stop Using Access Keys: AWS Temporary Credentials Done Right](/posts/aws-temporary-credentials-security/): the credential model that replaces IAM user keys
- [IAM Identity Center: Account Access Is Now Optional](/posts/iam-identity-center-account-access-optional/): a cleaner permission model for multi-account orgs
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/): enforce identity guardrails at the org level
- [IAM Access Analyzer Deep Dive](/posts/iam-access-analyzer-least-privilege/): find unused users, keys and permissions
- [CloudTrail Log Analysis: How to Find Who Did What](/posts/aws-cloudtrail-log-analysis/): trace what a key has been doing
- [Leaked AWS Credentials](/posts/leaked-aws-credentials/): how keys leak and how to catch it early
- [Credential Exposure Monitoring](/monitoring/): know the moment a work login or session leaks, before it's used against you
