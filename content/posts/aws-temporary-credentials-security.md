---
title: "AWS Temporary Credentials: Replace Access Keys with Roles & STS"
date: 2025-05-11T10:00:00+02:00
draft: false
description: "Kill long-term AWS access keys for good. A step-by-step playbook using IAM roles and STS to lock down access in under a day — with the mistakes to skip."
slug: "aws-temporary-credentials-security"
lastmod: 2026-12-18
tags: ["aws", "cloud security", "iam", "sts", "temporary credentials"]
keywords: ["aws temporary credentials", "iam temporary credentials", "temporary security credentials", "aws temporary security credentials", "aws iam best practices temporary credentials", "aws sts assume role", "aws access keys alternative", "aws least privilege temporary credentials", "github actions oidc aws", "temporary elevated access aws"]
aliases: ["/aws-temp-creds-security/"]
summary: "Kill long-term AWS access keys for good. A step-by-step playbook using IAM roles and STS to lock down access in under a day — with the mistakes to skip."
canonicalURL: "https://thehiddenport.dev/posts/aws-temporary-credentials-security/"
enable_comments: true
---

**Short answer:** AWS temporary credentials are an access key ID, a secret access key and a session token, issued by AWS STS when someone or something assumes an IAM role. They expire on their own, after between 15 minutes and 12 hours for a role, so a leaked set stops working without anyone having to notice and rotate it. Long-term access keys on IAM users never expire. Replacing them with temporary credentials is the single biggest IAM improvement most AWS accounts can make.

You can tell the two apart at a glance: long-term access key IDs start with `AKIA`, temporary ones with `ASIA`.

This post is the playbook: how temporary credentials improve security, which mechanism replaces each kind of access key, how to find and retire the keys you have, and the mistakes that turn temporary credentials into a new attack surface.

---

## How temporary credentials improve cloud access security

| | Long-term access keys (IAM users) | Temporary credentials (roles + STS) |
|---|---|---|
| **Lifetime** | Until someone deletes them | 15 minutes to 12 hours for roles (36 hours for `GetSessionToken`) |
| **If leaked** | Valid until detected and revoked | Valid only until they expire |
| **Rotation** | Manual, and usually skipped | Automatic: every session gets new credentials |
| **Where they live** | `~/.aws/credentials`, CI variables, `.env` files, old laptops | In memory, fetched when needed |
| **Attribution** | The IAM user, shared by whoever has the key | Role plus session name or source identity, per person or job |
| **Scope** | Everything the user's policies allow, all the time | The role's policies, optionally narrowed further per session |
| **Key ID prefix** | `AKIA` | `ASIA` |

The security gain comes from the first two rows. A large share of AWS credential incidents start with a long-term access key: committed to a repository, left in a CI system, or stolen from a laptop. A temporary credential in the same places is worth much less to an attacker, because it expires before most leaks are even found.

Temporary credentials are not risk-free, and the section on mistakes below covers where they go wrong. But they change the question from "has this key leaked in the last three years?" to "has this session leaked in the last hour?"

---

## Which mechanism replaces which access key

Every long-term key in an account exists because something needed AWS access. Each of those needs has a temporary-credential replacement:

| Who needs access | Replace access keys with | How credentials are issued |
|---|---|---|
| **People** (console and CLI) | IAM Identity Center | Sign-in through your identity provider, then role sessions per account |
| **EC2 instances** | Instance profile | Instance metadata service (use IMDSv2) |
| **Lambda functions, ECS tasks** | Execution role / task role | Injected by the service |
| **EKS pods** | EKS Pod Identity or IRSA | Per service account ([EKS guide](/posts/eks-security-best-practices/)) |
| **GitHub Actions, GitLab CI** | OIDC federation | `AssumeRoleWithWebIdentity` with the CI system's token |
| **Servers outside AWS** (on-prem, other clouds) | IAM Roles Anywhere | X.509 certificate from your own CA |
| **Another of your AWS accounts** | Cross-account role | `AssumeRole` |
| **A third-party SaaS vendor** | Role with an external ID | `AssumeRole` with `sts:ExternalId` |

If a key in your account doesn't fit any row, that's worth investigating on its own. It's usually a tool that was set up years ago and nobody remembers.

---

## How STS issues temporary credentials

All of these mechanisms end in an AWS Security Token Service (STS) call. The ones you'll meet:

| STS API | Used by | Duration |
|---|---|---|
| `AssumeRole` | Cross-account access, CLI profiles, role chaining | 15 min to the role's max session duration (1–12 h); default 1 h |
| `AssumeRoleWithWebIdentity` | OIDC: GitHub Actions, EKS IRSA, other OIDC providers | Same as `AssumeRole` |
| `AssumeRoleWithSAML` | SAML federation (Okta, Entra ID and others) | Same as `AssumeRole` |
| `GetSessionToken` | An IAM user adding MFA to their own session | 15 min to 36 h; default 12 h |
| `GetFederationToken` | Legacy custom federation proxies | 15 min to 36 h; default 12 h |

Two limits trip people up:

- **The role's maximum session duration caps every session.** It defaults to 1 hour. A pipeline that asks for 4 hours fails until someone raises the role's setting, and that setting then applies to everyone who assumes the role.
- **Role chaining is limited to 1 hour.** If you use temporary credentials from one role to assume another, the second session can't last longer than an hour, whatever the role allows.

---

## The playbook: replace long-term access keys in a day

### Step 1: Find every access key

The IAM credential report lists every user, whether each of their keys is active, when it was last rotated and when it was last used:

```bash
aws iam generate-credential-report
sleep 10
aws iam get-credential-report --query Content --output text | base64 -d > credential-report.csv

# Users with an active first key, with last-rotated and last-used dates
awk -F, 'NR==1 || $9=="true" {print $1","$9","$10","$11}' credential-report.csv
```

Columns 9–11 are `access_key_1_active`, `access_key_1_last_rotated` and `access_key_1_last_used_date`. Check the second key's columns too (`access_key_2_*`): the report covers two keys per user, the most IAM allows.

To see *what* each key is used for, look it up in CloudTrail. In Athena, against a standard CloudTrail table, this lists every long-term key used in the last 30 days and how much:

```sql
SELECT useridentity.arn,
       useridentity.accesskeyid,
       count(*)        AS calls,
       max(eventtime)  AS last_seen,
       array_agg(DISTINCT eventsource) AS services
FROM cloudtrail_logs
WHERE useridentity.accesskeyid LIKE 'AKIA%'
  AND eventtime > to_iso8601(current_timestamp - interval '30' day)
GROUP BY 1, 2
ORDER BY calls DESC;
```

The `services` column usually makes it obvious which row of the table above each key belongs to. For more CloudTrail queries, see [CloudTrail log analysis](/posts/aws-cloudtrail-log-analysis/).

### Step 2: Delete the keys nobody uses

Keys with no use in 90 days, or never used at all, don't need a replacement. Deactivate them first, wait a couple of weeks for anything to break, then delete:

```bash
aws iam update-access-key --user-name old-backup-script \
  --access-key-id AKIAEXAMPLEKEYID0001 --status Inactive

# Two weeks later, if nothing complained
aws iam delete-access-key --user-name old-backup-script \
  --access-key-id AKIAEXAMPLEKEYID0001
```

Deactivating is reversible; deleting isn't. In many accounts this step alone removes a good share of the keys.

### Step 3: Move people to IAM Identity Center

Engineers with access keys in `~/.aws/credentials` are the most common source of leaked keys. IAM Identity Center gives them the same CLI experience with temporary credentials:

```bash
aws configure sso
# Prompts for the start URL, Region, account and permission set, then writes a profile

aws sso login --profile prod-readonly
aws s3 ls --profile prod-readonly
```

Sessions follow the permission set's session duration (1 hour by default, up to 12), and MFA is enforced by your identity provider at sign-in. Once everyone has a working profile, deactivate their user keys. [IAM users alternatives](/posts/aws-iam-users-alternatives/) covers the Identity Center setup in more depth.

### Step 4: Move CI/CD to OIDC

CI pipelines are the second most common home for long-term keys. GitHub Actions, GitLab and most other CI systems can issue an OIDC token per job, which AWS exchanges for temporary credentials.

Create the identity provider once per account:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

The thumbprint list is optional; AWS validates GitHub's certificate against its own library of trusted certificate authorities.

The role's trust policy is where the security lives. It must restrict **which repository and which branch or environment** can assume the role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:my-org/my-app:environment:production"
      }
    }
  }]
}
```

Check the exact `sub` format in a job's token before you rely on it. GitHub's format depends on whether the job uses an environment, a branch or a tag, and repositories created since mid-2026 can use a format that includes numeric owner and repository IDs.

In the workflow:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::111122223333:role/github-deploy-my-app
          aws-region: eu-west-1
          role-duration-seconds: 900
      - run: aws sts get-caller-identity
```

Then delete the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets from the repository, and the IAM user behind them.

### Step 5: Move servers outside AWS to IAM Roles Anywhere

For on-premises servers or workloads in another cloud, IAM Roles Anywhere exchanges an X.509 certificate from your own certificate authority for temporary credentials. You create a trust anchor (your CA) and a profile (which roles it can use), then point the AWS CLI or SDK at the credential helper in `~/.aws/config`:

```ini
[profile onprem-backup]
credential_process = aws_signing_helper credential-process \
  --certificate /etc/pki/backup.crt \
  --private-key /etc/pki/backup.key \
  --trust-anchor-arn arn:aws:rolesanywhere:eu-west-1:111122223333:trust-anchor/TA_ID \
  --profile-arn arn:aws:rolesanywhere:eu-west-1:111122223333:profile/PROFILE_ID \
  --role-arn arn:aws:iam::111122223333:role/onprem-backup
```

The server still holds a long-lived secret (the private key), but it's one you issue, can revoke through your CA, and can keep in a hardware module. It's never an AWS credential that works on its own.

### Step 6: Give third parties a role, not a key

If a vendor (a monitoring tool, a backup service, a security scanner) asks for an access key, ask for their cross-account role setup instead; almost all of them support it. The trust policy names their AWS account and requires the external ID they give you:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::999988887777:root" },
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": { "sts:ExternalId": "vendor-supplied-unique-id" }
  }
}
```

The external ID stops another customer of the same vendor from tricking the vendor into accessing your account (the "confused deputy" problem).

### Step 7: Stop new access keys from appearing

Once the keys are gone, make sure they don't come back. A service control policy can block access key creation everywhere except for a named administrator role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyAccessKeyCreation",
    "Effect": "Deny",
    "Action": "iam:CreateAccessKey",
    "Resource": "*",
    "Condition": {
      "ArnNotLike": {
        "aws:PrincipalArn": "arn:aws:iam::*:role/iam-admin"
      }
    }
  }]
}
```

Test it in a non-production OU first. [SCP best practices](/posts/aws-scp-best-practices/) covers rollout and the other guardrails worth adding alongside it.

---

## Where temporary credentials go wrong

Temporary credentials remove the biggest risk of access keys, but they bring their own failure modes.

**OIDC trust policies without a `sub` condition.** A GitHub OIDC role that only checks the audience can be assumed by a workflow in *any* GitHub repository, including an attacker's. Always pin the repository, and ideally the branch or environment. A wildcard like `repo:my-org/*` is better than nothing but lets every repository in the organization deploy to production.

**Over-broad trust policies.** A trust policy with `"Principal": {"AWS": "arn:aws:iam::<other-account>:root"}` lets *any* principal in that account with `sts:AssumeRole` permission assume the role. Name the specific roles that should, or add conditions.

**Long maximum session durations.** Raising a role's maximum to 12 hours "because a job needed it once" means every session can last 12 hours, including a stolen one. Keep the default 1 hour unless there's a reason, and set long-running jobs to request exactly what they need:

```bash
aws iam update-role --role-name github-deploy-my-app --max-session-duration 3600
```

**Powerful roles with temporary credentials.** A 1-hour session with `AdministratorAccess` is still an administrator for an hour. Temporary credentials limit *how long* a leak matters, not *how much*. That's what least privilege is for; [enforcing least privilege in AWS](/posts/aws-enforcing-least-privilege/) walks through trimming roles from real usage.

**Stolen instance credentials.** Any code running on an EC2 instance can read its role's credentials from the metadata service, so a compromised application (or an SSRF bug, if IMDSv1 is still enabled) hands them to the attacker. Require IMDSv2, and watch for GuardDuty's `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` and `.InsideAWS` findings, which fire when an instance's credentials are used from somewhere other than the instance. The [GuardDuty finding types guide](/posts/aws-guardduty-finding-types/) covers what to do with them. For stricter control, AWS's data perimeter guidance uses the `aws:Ec2InstanceSourceVpc` condition key to deny instance credentials used outside the VPC they were delivered to.

**No way to tell who did what.** When ten engineers assume the same role, CloudTrail shows ten sessions of the same role. Require a meaningful session name, or better, a **source identity**: it's set when the session starts, can't be changed during the session, and persists when that role assumes another role. Require it in the trust policy with the `sts:SetSourceIdentity` action and the `sts:SourceIdentity` condition key.

**Assuming expiry is enough after a compromise.** A stolen session stays valid until it expires. If you know a role's credentials were stolen, revoke the active sessions (in the IAM console, *Revoke active sessions* on the role), which denies everything issued before that moment. The [AWS incident response guide](/posts/incident-response-aws-guide/) covers this in the first-15-minutes checklist.

---

## Temporary elevated access for people

The same idea applies to human privileges: instead of giving engineers standing administrator access, give them read-only access by default and **time-bound elevation** when they need it.

- **IAM Identity Center permission sets** already give temporary credentials, with a session duration you set per permission set (1 hour by default, up to 12).
- For approval-based elevation, AWS publishes **TEAM** (Temporary Elevated Access Management), an open-source solution in the `aws-samples` GitHub organization: users request access to an account for a set period, an approver accepts, and the access is removed automatically when the period ends.
- Commercial privileged access tools do the same with more workflow features.

For **emergencies** (identity provider down, Identity Center misconfigured), keep a break-glass path: a small number of IAM users with a console password and hardware MFA, **no access keys**, credentials stored offline, and an alert on every sign-in. It's the one place long-term credentials still make sense, because it has to work when everything else doesn't. [Detecting root and break-glass usage](/posts/detect-root-account-usage/) covers the alerting.

---

## Common mistakes

1. **Deleting keys before finding their users.** Deactivate first; delete after a quiet period.
2. **Moving CI to OIDC without pinning the repository.** The trust policy is the security boundary; the audience check alone isn't enough.
3. **Raising maximum session durations globally.** Raise them per role, only where a job needs it.
4. **Using `GetSessionToken` as the "temporary credentials" solution.** It still depends on the IAM user's long-term key and produces sessions of up to 36 hours. It's an MFA add-on for IAM users, not a replacement for them.
5. **Treating temporary as least privilege.** A short session with broad permissions is still broad.
6. **Leaving the old IAM user in place after migrating.** Delete the user, not just the key, or someone will create a new key on it.

---

> **Want to know how many long-term keys your accounts still have, and what replaces each one?** Finding the keys, mapping them to their users, and moving people, CI and vendors to roles is a focused, fixed-scope piece of work, agreed up front. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### What are AWS temporary security credentials?

A set of three values: an access key ID (starting with `ASIA`), a secret access key and a session token, with an expiration time. AWS STS issues them when a person, service or workload assumes an IAM role. They work like regular access keys until they expire, then stop working.

### How long do AWS temporary credentials last?

For roles, from 15 minutes up to the role's maximum session duration, which you can set between 1 and 12 hours; the default request is 1 hour. Role chaining is capped at 1 hour. `GetSessionToken` and `GetFederationToken` sessions can last up to 36 hours, or 1 hour for the root user.

### Can temporary credentials be revoked?

Not individually, but you can revoke all of a role's active sessions at once. *Revoke active sessions* in the IAM console adds a policy that denies every request made with credentials issued before that moment. New sessions keep working.

### Are temporary credentials safe to put in environment variables?

For the length of a job, yes; that's how CI integrations and the AWS SDKs pass them. The risk is persisting them: writing them to files, logs or images that outlive the session. Because they expire, a leaked set is far less damaging than a leaked long-term key, but treat it as an incident while it's still valid.

---

**Related guides:**
- [IAM Users Are Dead: Modern AWS Access Control for 2026](/posts/aws-iam-users-alternatives/)
- [IAM Least Privilege in AWS: Access Analyzer Guide](/posts/aws-enforcing-least-privilege/)
- [Detect AWS IAM Privilege Escalation with CloudTrail](/posts/aws-detecting-privilege-escalation/)
- [Leaked AWS Credentials: How Access Keys End Up for Sale](/posts/leaked-aws-credentials/)
- [Credential Exposure Monitoring](/monitoring/): catch leaked logins and stolen sessions before an attacker uses them
