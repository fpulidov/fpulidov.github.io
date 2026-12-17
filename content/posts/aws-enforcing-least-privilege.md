---
title: "IAM Least Privilege in AWS: Access Analyzer Guide"
description: "Audit and tighten IAM permissions using Access Analyzer, CloudTrail, and service last-accessed data. Step-by-step workflows for enforcing least privilege."
summary: "How to audit and refine IAM permissions using Access Analyzer, CloudTrail, and service access history — enforcing least privilege the right way in AWS."
date: 2025-06-09
tags: ["AWS", "IAM", "Least Privilege", "Access Analyzer", "Security"]
keywords: ["iam least privilege", "aws access analyzer", "iam policy generator", "least privilege aws", "iam access analyzer guide", "principle of least privilege aws", "aws least privilege", "aws access review", "over-permissioned iam roles"]
categories: ["Cloud Security"]
canonicalURL: "https://thehiddenport.dev/posts/aws-enforcing-least-privilege/"
lastmod: 2026-12-17
enable_comments: true
---

Least privilege in AWS means every user, role and service gets only the actions, on only the resources, under only the conditions it needs. Writing a tight policy for a new role is the easy part. The hard part is taking permissions away from roles that already have them, without breaking a job that runs once a quarter.

This guide is the workflow I'd follow to do that: find what's exposed, find what's unused, delete before trimming, right-size what's left, test the change, then put guardrails and alerts above it so it doesn't drift back. Every step has the CLI commands, and the free options are marked.

When I owned AWS security in-house for around 15 accounts at a B2B security software company, the biggest single win was the admin list: we went from about 15 people with admin access to 5. Most of the work below is about getting that kind of result for roles too, where nobody notices the excess until a key leaks.

---

## Least privilege in AWS: the layers

AWS evaluates several kinds of policy on every request, and least privilege applies to all of them. An action is allowed only if an identity or resource policy allows it and nothing above it denies or caps it.

| Layer | What it controls | Who usually owns it |
|---|---|---|
| Identity-based policies | What a user, group or role can do | Teams creating roles |
| Resource-based policies | Who can reach a bucket, key, queue or secret | Resource owners |
| Permission boundaries | The maximum an individual role or user can ever get | Platform or security team |
| Service control policies (SCPs) | The maximum any principal in an account can do | Organization admins |
| Resource control policies (RCPs) | The maximum access to resources in member accounts, including from outside the org | Organization admins |
| Session policies | Narrower permissions for one assumed-role session | The caller |

Identity and resource policies grant access. Boundaries, SCPs, RCPs and session policies never grant anything; they only cap it. A least-privilege program needs both kinds: tight grants, and caps for when a grant is wrong.

---

## Which tools reduce over-permissioned AWS roles

Most of the work can be done with AWS's own tools. Open-source tools fill specific gaps.

| Tool | What it does | Cost |
|---|---|---|
| Access Analyzer, external access | Finds resource policies that share buckets, keys, roles and more outside your account or organization | Free |
| Access Analyzer, unused access | Finds unused roles, access keys, passwords and permissions, and suggests a trimmed policy | Charged per role or user analyzed each month |
| Access Analyzer policy generation | Builds a policy from up to 90 days of CloudTrail activity | Free |
| Last accessed data (Access Advisor) | Shows when each service, and for many services each action, was last used | Free |
| Access Analyzer custom policy checks | CI gate: fails if a policy change grants new access or a specific forbidden action | Charged per API call |
| Access Analyzer policy validation | Lints a policy for errors and bad practice | Free |
| [iamlive](https://github.com/iann0036/iamlive) | Records the calls your code makes and writes a matching policy, useful in development | Open source |
| [Policy Sentry](https://github.com/salesforce/policy_sentry) | Writes resource-scoped policies from a short template | Open source |
| [Parliament](https://github.com/duo-labs/parliament) | Lints IAM policies | Open source |
| [Cloudsplaining](https://github.com/salesforce/cloudsplaining) | Reports risky permissions (privilege escalation, data exfiltration, resource exposure) in existing policies | Open source |
| [PMapper](https://github.com/nccgroup/PMapper) | Maps which principals can become which other principals | Open source |

Prices change, so check the [Access Analyzer pricing page](https://aws.amazon.com/iam/access-analyzer/pricing/) before turning on the paid analyzers. At the time of writing, AWS's own example prices unused access at $0.20 per role or user per month, which is cheap for most small organizations. Check how recently each open-source repo was updated before you depend on it.

Commercial CNAPP and CIEM platforms do the same analysis across clouds. If you're only on AWS, the native tools above cover most of it.

---

## Before you start

Run the commands from CloudShell or a terminal with read access to IAM and Access Analyzer. The `SecurityAudit` managed policy covers the read side. Creating analyzers needs `access-analyzer:CreateAnalyzer`.

If you use AWS Organizations, run the analyzers from the management account or, better, a delegated administrator account (your security tooling account), so one analyzer covers every member account.

```bash
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
```

---

## Step 1: Close external and public access first (free)

Unused permissions are a risk. A bucket or KMS key shared with the internet or an unknown account is an active exposure, so it goes first. The external access analyzer is free and finds resource policies that grant access to anyone outside your zone of trust.

```bash
# Analyzers are regional; use --type ORGANIZATION from the delegated admin account
aws accessanalyzer create-analyzer \
  --analyzer-name external-access \
  --type ACCOUNT

ANALYZER=$(aws accessanalyzer list-analyzers --type ACCOUNT \
  --query 'analyzers[0].arn' --output text)

aws accessanalyzer list-findings-v2 \
  --analyzer-arn "$ANALYZER" \
  --filter '{"status": {"eq": ["ACTIVE"]}}' \
  --query 'findings[].[resourceType, resource]' --output table
```

Analyzers are regional, so create one in every Region you use. For each finding, either fix the policy or archive the finding with a note on why the access is intended (a partner account, a public website bucket). An archived finding with a reason is evidence for an auditor. An active one nobody looked at is a gap.

The [IAM Access Analyzer deep dive](/posts/iam-access-analyzer-least-privilege/) covers setting this up in Terraform.

---

## Step 2: Find what's unused

There are two ways to see which permissions nobody uses: the paid unused access analyzer, or the free last accessed data that IAM already collects.

### Paid and easier: the unused access analyzer

```bash
aws accessanalyzer create-analyzer \
  --analyzer-name unused-access \
  --type ACCOUNT_UNUSED_ACCESS \
  --configuration '{"unusedAccess": {"unusedAccessAge": 90}}'
```

`unusedAccessAge` is the number of days without use before something counts as unused (1 to 365). 90 is a sensible start. Use `ORGANIZATION_UNUSED_ACCESS` from the delegated admin account to cover the whole organization.

It reports four things: unused roles, unused access keys, unused console passwords, and unused permissions inside roles and users that *are* active. List what it found:

```bash
UNUSED=$(aws accessanalyzer list-analyzers --type ACCOUNT_UNUSED_ACCESS \
  --query 'analyzers[0].arn' --output text)

aws accessanalyzer list-findings-v2 \
  --analyzer-arn "$UNUSED" \
  --filter '{"status": {"eq": ["ACTIVE"]}}' \
  --query 'findings[].[findingType, resource]' --output table
```

### Free: last accessed data

IAM tracks when each principal last used each service, going back at least 400 days. For many services (including S3, EC2, IAM, Lambda, DynamoDB and KMS) it also tracks individual actions.

```bash
ROLE_ARN="arn:aws:iam::${ACCOUNT}:role/app-role"

JOB=$(aws iam generate-service-last-accessed-details \
  --arn "$ROLE_ARN" --granularity ACTION_LEVEL \
  --query JobId --output text)

# Wait a few seconds for the job, then list services the role can use but never has
aws iam get-service-last-accessed-details --job-id "$JOB" \
  --query 'ServicesLastAccessed[?LastAuthenticated==`null`].ServiceNamespace' \
  --output text
```

Every service in that list is permission you can remove with almost no risk. For services the role does use, look at `TrackedActionsLastAccessed` inside each entry to see which actions were used and when.

---

## Step 3: Delete before you trim

Trimming a policy action by action is slow. Deleting a role nobody uses is one command. Start with the deletions:

- **Unused roles.** No use in 90 days and no owner who can explain them. `get-role` returns `RoleLastUsed`, which covers the last 400 days; the [IAM review guide](/posts/aws-iam-review/) has a loop that lists it for every role.
- **Unused access keys and passwords.** Deactivate first, wait two weeks, then delete. Deactivating is reversible if something breaks.
- **Unused services in a policy.** The empty-`LastAuthenticated` list from Step 2. Remove whole service blocks before touching individual actions.

Leave the roles under `/aws-service-role/` and `/aws-reserved/sso.amazonaws.com/` alone. Service-linked roles belong to AWS services, and Identity Center roles are managed through permission sets.

---

## Step 4: Right-size the roles you keep

For roles that are used but over-permissioned, you want a policy that matches what they actually do. AWS gives you two ways to get one.

### From an unused access finding

The unused access analyzer can turn an unused-permissions finding into a recommended policy:

```bash
aws accessanalyzer generate-finding-recommendation \
  --analyzer-arn "$UNUSED" --id <finding-id>

aws accessanalyzer get-finding-recommendation \
  --analyzer-arn "$UNUSED" --id <finding-id>
```

The result says, for each attached policy, whether to detach it or replace it, and includes the recommended policy document.

### From CloudTrail activity

Policy generation reads up to 90 days of CloudTrail and writes a policy from the actions the role called. It's free, but needs a trail and a service role that can read the trail's S3 bucket. The console walks you through creating that role; from the CLI:

```bash
aws accessanalyzer start-policy-generation \
  --policy-generation-details '{"principalArn": "'"$ROLE_ARN"'"}' \
  --cloud-trail-details '{
    "trails": [{"cloudTrailArn": "arn:aws:cloudtrail:eu-west-1:'"$ACCOUNT"':trail/org-trail", "allRegions": true}],
    "accessRole": "arn:aws:iam::'"$ACCOUNT"':role/AccessAnalyzerPolicyGeneration",
    "startTime": "2026-09-18T00:00:00Z"
  }'

aws accessanalyzer get-generated-policy --job-id <job-id> \
  --include-resource-placeholders
```

Read the result before you use it:

- **It only knows what happened in the window.** A role that runs a quarterly report or a yearly key rotation won't show those actions in a 30-day sample. Use the full 90 days, and ask the role's owner what runs rarely.
- **It doesn't see data events at action level.** Calls like `s3:GetObject` or `dynamodb:GetItem` are data events, so add the object-level actions the role needs yourself.
- **Not every service has action-level data.** For those, it gives you a service-level template and you pick the actions.
- **Resources come back as placeholders.** Replace them with real ARNs. A generated policy with `"Resource": "*"` is only half done.

The [Access Analyzer deep dive](/posts/iam-access-analyzer-least-privilege/) shows the console flow and deploying the result with Terraform.

---

## Step 5: Test the change before you swap it

A trimmed policy that breaks production gets rolled back to `*` the same afternoon, and nobody tries again. Test first.

Simulate the actions the role must still be able to do:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn "$ROLE_ARN" \
  --action-names s3:GetObject sqs:SendMessage \
  --resource-arns "arn:aws:s3:::app-bucket/*" \
  --query 'EvaluationResults[].[EvalActionName, EvalDecision]' --output table
```

Then make it hard to grow back. Custom policy checks can run in CI on every pull request that touches IAM:

```bash
# Fails if the new version grants anything the old one didn't
aws accessanalyzer check-no-new-access \
  --existing-policy-document file://policy-main.json \
  --new-policy-document file://policy-pr.json \
  --policy-type IDENTITY_POLICY

# Fails if the policy allows a specific action you never want granted
aws accessanalyzer check-access-not-granted \
  --policy-document file://policy-pr.json \
  --access '[{"actions": ["iam:PassRole", "iam:CreateAccessKey"]}]' \
  --policy-type IDENTITY_POLICY
```

Both return `PASS` or `FAIL`, so a pipeline can block the merge. `aws accessanalyzer validate-policy` is free and catches syntax errors and wildcard warnings; run it too.

Roll out on one environment first, and watch CloudTrail for `AccessDenied` from that role for a week before promoting the change.

---

## Step 6: Put guardrails above the policies

Tight policies drift. Guardrails make sure that when someone grants too much, the worst parts are still blocked.

- **SCPs** deny dangerous actions for every principal in an account: leaving the organization, disabling CloudTrail or GuardDuty, creating IAM users with keys. See [SCP best practices](/posts/aws-scp-best-practices/).
- **Permission boundaries** let teams create their own roles without being able to create an admin. This is what makes it safe to give developers `iam:CreateRole`. See [the permission boundary pattern](/posts/aws-iam-permission-boundaries/).
- **RCPs** cap access to resources such as S3 buckets, KMS keys and secrets in member accounts, for example limiting access to principals inside your organization.

None of these replace tight policies. They limit the damage when a policy is wrong.

---

## Step 7: Alert on permission changes

A role you trimmed last month can be given `AdministratorAccess` today. Alert on the IAM changes that widen access. IAM is a global service and its CloudTrail events arrive in `us-east-1`, so create the EventBridge rule there:

```json
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": [
      "AttachRolePolicy", "PutRolePolicy", "CreatePolicyVersion",
      "AttachUserPolicy", "PutUserPolicy", "AddUserToGroup",
      "UpdateAssumeRolePolicy", "CreateAccessKey", "CreateLoginProfile"
    ]
  }
}
```

Send matches to SNS or your chat tool. Expect noise from your deployment pipeline at first; filter its role out once you trust it. [Detecting IAM privilege escalation](/posts/aws-detecting-privilege-escalation/) covers which of these events matter most and how to tell an attack from a deploy.

---

## Step 8: Run an access review every quarter

Least privilege isn't a project you finish. A quarterly AWS access review keeps it from drifting back:

1. **Humans.** Export Identity Center assignments and IAM users. Check every person still works there and still needs the access. Cross-check against your HR leavers list.
2. **Admins.** List everyone with `AdministratorAccess` or an admin permission set. Each one needs a reason. This list grows quietly.
3. **Unused access.** Work through new unused access findings, or rerun the last accessed loop from Step 2.
4. **External access.** Review new external access findings and re-confirm the archived ones.
5. **Keys.** Pull the credential report (`aws iam generate-credential-report`, then `get-credential-report`) and chase any access key older than 90 days.

Write down what you reviewed, what you removed and who approved the rest. That record is what ISO 27001, PCI DSS and SOC 2 auditors ask for.

---

## Common mistakes

**Starting broad and planning to tighten later.** A role launched with `s3:*` "for now" keeps it. Start from a generated policy or a Policy Sentry template. Adding a missing action after an `AccessDenied` is easier than working out which of `s3:*` is safe to remove six months later.

**Ignoring resources and conditions.** `dynamodb:GetItem` on a table lets the caller read any item, not just their own. Use condition keys like `dynamodb:LeadingKeys` or `s3:prefix` to scope access to the caller's data. The [IDOR prevention guide](/posts/aws-preventing-idor/) shows why this matters at the application layer too.

**Checking only identity policies.** A role with no `s3:GetObject` permission doesn't protect a bucket whose policy allows `*`. Resource policies are half the picture, which is why Step 1 comes first.

**Trimming from 30 days of data.** Short windows miss monthly and quarterly jobs. Use 90 days, and talk to the role's owner before removing anything that runs on a schedule.

**Trimming without testing.** One broken deploy and the policy goes back to `*`. Simulate, roll out to one environment, and watch for `AccessDenied` first.

---

## What this guide doesn't cover

- **Kubernetes RBAC and pod roles.** EKS adds its own layer; see [EKS security best practices](/posts/eks-security-best-practices/).
- **Application-level authorization.** IAM decides what your code can do in AWS, not what your users can do in your app.
- **Cross-cloud permissions.** If you also run Azure or GCP, a CIEM tool covering all three may be worth it.

> **Want someone to do this with you?** Finding the over-permissioned roles, ranking which ones matter, and planning the trims without breaking production is part of an [AWS security audit](/posts/aws-security-audit/). [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### What is the principle of least privilege in AWS?

Each user, role and service gets only the actions, resources and conditions it needs, and nothing more. In AWS that means tight identity and resource policies, plus caps like permission boundaries, SCPs and RCPs for when a policy is wrong.

### Which AWS tools help enforce least privilege?

IAM Access Analyzer (external access, unused access, policy generation, custom policy checks and validation), last accessed data in IAM, the IAM policy simulator, and SCPs, RCPs and permission boundaries in AWS Organizations. Open-source tools like iamlive, Policy Sentry, Parliament and Cloudsplaining fill specific gaps.

### Is IAM Access Analyzer free?

Partly. External access analysis, policy generation and policy validation are free. Unused access analysis is charged per role or user analyzed each month, custom policy checks per API call, and internal access analysis per resource monitored. Check the [pricing page](https://aws.amazon.com/iam/access-analyzer/pricing/) for current prices.

### How often should I review AWS access?

Quarterly works for most teams, with alerts on IAM changes in between. Review sooner after a reorganization, when people leave, or when a new team gets its own account.

---

## Related Reading

- [What I Fix in Every AWS IAM Review](/posts/aws-iam-review/) — ten IAM findings to check, from root keys to unused roles and PassRole on `*`
- [AWS Misconfigurations I Find in Every Security Audit](/posts/aws-security-misconfigurations-guide/) — the recurring findings across environments, including IAM
- [IAM Access Analyzer Deep Dive](/posts/iam-access-analyzer-least-privilege/) — the detailed walkthrough of policy generation and external access findings
- [Detect AWS IAM Privilege Escalation with CloudTrail](/posts/aws-detecting-privilege-escalation/) — what to monitor when least privilege fails
- [Securing Temporary AWS Credentials](/posts/aws-temporary-credentials-security/) — the foundation least privilege builds on
- [AWS Incident Response Toolkit](/posts/aws-ir-toolkit/) — templates and automation for when a permission gap gets exploited
- [AWS Security Checklist: 30-Minute Account Review](/posts/aws-security-checklist-2026/) — quick self-audit you can run today
