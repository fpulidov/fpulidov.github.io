---
title: "EC2 Hardening Guide: 12 AWS Security Best Practices (2026 Checklist)"
description: "Harden AWS EC2 step by step: IMDSv2, Session Manager instead of SSH, least-privilege roles, EBS encryption, patching and detection. CLI, Terraform and audit commands."
date: 2025-05-29
lastmod: 2026-12-02
tags: ["AWS", "EC2", "Security", "Hardening", "Cloud Security", "AWS Security Best Practices", "EC2 Compliance", "CIS Benchmark AWS"]
keywords: ["ec2 hardening", "aws hardening guidelines", "aws ec2 security best practices", "aws security hardening", "secure ec2 instance", "ec2 imdsv2", "aws instance hardening", "ec2 hardening checklist"]
categories: ["Cloud Security", "Guides"]
summary: "A practitioner's EC2 hardening checklist: the 12 controls that actually matter (IMDSv2, SSM instead of SSH, scoped instance roles, no public IPs, EBS encryption, patching, Inspector, GuardDuty), how to apply each with CLI and Terraform, and how to audit an existing fleet in ten minutes."
canonicalURL: "https://thehiddenport.dev/posts/aws-ec2-hardening/"
enable_comments: true
---

When I audit an AWS account, EC2 is where the quick wins are. Not because EC2 is insecure, but because instances get launched by hand, copied from old templates, and then left running for years. The same handful of gaps show up every time: SSH open to the internet, IMDSv1 still allowed, an instance role with `*` permissions, unencrypted volumes, and nobody patching.

This guide is the checklist I actually use. Twelve controls, in roughly the order I'd fix them, each with the command or Terraform to apply it. At the end there's a set of read-only commands to audit the instances you already have, and how to enforce all of it so new instances can't drift back.

---

## The checklist at a glance

| # | Control | Why it matters | Security Hub / Config check |
|---|---|---|---|
| 1 | Session Manager instead of SSH | No open port 22, no keys to leak, every session logged | `restricted-ssh`, EC2.13 |
| 2 | Enforce IMDSv2 | Blocks SSRF-based credential theft from the metadata service | `ec2-imdsv2-check`, EC2.8 |
| 3 | Least-privilege instance role | A compromised instance only gets what its role allows | IAM Access Analyzer |
| 4 | No public IPs, no open admin ports | Removes the instance from internet scanning | `ec2-instance-no-public-ip`, EC2.9 |
| 5 | EBS encryption by default | Snapshots and volumes are useless outside your account | `ec2-ebs-encryption-by-default`, EC2.7 |
| 6 | Block public snapshots and AMIs | Stops the most common accidental data leak | EC2.1 |
| 7 | Automated patching | Most EC2 compromises use known, patched vulnerabilities | `ec2-managedinstance-patch-compliance-status-check` |
| 8 | Vulnerability scanning | Tells you what's exploitable before an attacker does | Amazon Inspector |
| 9 | Hardened image and OS | Fewer services, fewer defaults to abuse | CIS benchmarks |
| 10 | No secrets in user data | User data is readable from the instance and the API | — |
| 11 | Logging and threat detection | You can't respond to what you can't see | GuardDuty, CloudTrail |
| 12 | Backups in a separate account | Ransomware and mistakes can't delete your only copy | AWS Backup |

---

## 1. Replace SSH with Session Manager

The single biggest improvement for most fleets. With [SSM Session Manager](/posts/aws-securing-ec2-access-with-ssm/) you get a shell through the SSM agent over HTTPS, so:

- **no inbound port 22 or 3389** in any security group;
- **no SSH keys** to distribute, rotate, or find in someone's Downloads folder years later;
- **every session is authorized by IAM** and can be logged to CloudWatch Logs or S3.

The instance needs the SSM agent (preinstalled on Amazon Linux, Ubuntu and Windows AMIs) and permission to talk to Systems Manager. You can give it that either through an instance profile with [AmazonSSMManagedInstanceCore](/posts/amazonssmmanagedinstancecore-iam-policy-explained/), or account-wide with **Default Host Management Configuration**, which makes every instance in the region managed without touching its role (it requires IMDSv2, which is control 2 anyway).

Private subnets without a NAT gateway need VPC interface endpoints for `ssm`, `ssmmessages` and `ec2messages`.

Once Session Manager works for everyone, remove the SSH rules. If you genuinely still need SSH (some tooling insists on it), tunnel it through Session Manager instead of opening the port.

## 2. Enforce IMDSv2

The instance metadata service hands out the instance role's temporary credentials. With IMDSv1, any server-side request forgery bug in an app on the instance can fetch them with a plain GET request. That's how the 2019 Capital One breach worked. IMDSv2 requires a session token obtained with a PUT, which SSRF bugs almost never can do.

Find out who still uses IMDSv1 first: the CloudWatch metric `MetadataNoToken` (namespace `AWS/EC2`) counts IMDSv1 calls per instance. If it's zero, enforce:

```bash
# One instance
aws ec2 modify-instance-metadata-options \
  --instance-id i-0123456789abcdef0 \
  --http-tokens required \
  --http-put-response-hop-limit 1 \
  --http-endpoint enabled

# Default for every new instance in this region
aws ec2 modify-instance-metadata-defaults \
  --http-tokens required \
  --http-put-response-hop-limit 2
```

Use a hop limit of **1** for plain instances. Use **2** when containers on the instance need metadata access (Docker, ECS on EC2, EKS nodes); otherwise the extra network hop drops the response. Amazon Linux 2023 AMIs already launch with IMDSv2 required.

## 3. Scope the instance role down

Never put access keys on an instance; that's what the instance role is for. But the role itself is the prize an attacker gets on a compromised instance, so treat it like any other credential:

- Give it **only the actions and resources the workload uses**, not `s3:*` on `*`:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["s3:GetObject"],
        "Resource": "arn:aws:s3:::my-app-config/*"
      }
    ]
  }
  ```

- **One role per workload**, not one shared "ec2-role" across the fleet.
- Run **IAM Access Analyzer** unused-access findings to trim permissions the role never uses ([deep dive here](/posts/iam-access-analyzer-least-privilege/)).
- For sensitive roles, the global condition keys `aws:Ec2InstanceSourceVpc` and `aws:Ec2InstanceSourcePrivateIPv4` let a policy reject role credentials used from anywhere other than the instance's own VPC and IP.

If an instance's credentials do get stolen and used elsewhere, GuardDuty flags it as `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` (or `.InsideAWS` from another account). More on that in [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/). The broader pattern is in [Enforcing Least Privilege in AWS](/posts/aws-enforcing-least-privilege/).

## 4. Take instances off the internet

Most instances never need a public IP. Put them in private subnets behind a load balancer, and give them outbound access through a NAT gateway or VPC endpoints.

- Set `map_public_ip_on_launch = false` on application subnets so nothing gets a public IP by accident.
- **No `0.0.0.0/0` or `::/0` on admin ports** (22, 3389) or database ports. With Session Manager you don't need them at all.
- Reference **security groups instead of CIDRs** between tiers: the app SG allows 443 from the ALB's SG, the database SG allows 5432 from the app SG.
- Restrict egress where you can. An instance that only talks to S3 and one API doesn't need `0.0.0.0/0` outbound on every port, and tight egress is what stops a compromised box from reaching its command-and-control server.

Network ACLs are a coarse second layer, useful for blocking a known-bad range at the subnet edge, but security groups do the real work.

## 5. Encrypt EBS by default

Turn on default encryption once per region and every new volume and snapshot is encrypted, with no change to how anyone launches instances:

```bash
aws ec2 enable-ebs-encryption-by-default
aws ec2 get-ebs-encryption-by-default   # verify
```

```hcl
resource "aws_ebs_encryption_by_default" "this" {
  enabled = true
}
```

The default uses the AWS-managed `aws/ebs` key. Use a customer-managed KMS key (`aws_ebs_default_kms_key`) if you need to share encrypted snapshots across accounts or control who can decrypt them, and enable automatic rotation on it.

Existing unencrypted volumes can't be encrypted in place: snapshot the volume, copy the snapshot with encryption enabled, create a volume from the copy, and swap it in during a maintenance window.

## 6. Block public snapshots and AMIs

A snapshot shared publicly is a full copy of the disk for anyone who looks. Researchers keep finding thousands of them, with databases, source code and credentials inside. Two region-level switches stop it:

```bash
aws ec2 enable-snapshot-block-public-access --state block-all-sharing
aws ec2 enable-image-block-public-access --image-block-public-access-state block-new-sharing
```

Run both in every region you use. Encrypted snapshots can't be shared publicly anyway, which is one more reason for control 5.

## 7. Patch automatically

Most real-world EC2 compromises use known vulnerabilities that already had a patch. Manual `yum update` doesn't scale past a handful of instances; **SSM Patch Manager** does:

1. Create a **patch policy** in Systems Manager Quick Setup (or a patch baseline plus a maintenance window).
2. Target instances by tag or by the whole account/OU.
3. Scan daily, install weekly; for critical CVEs, run `AWS-RunPatchBaseline` with `Operation=Install` on demand.

Patch compliance then shows up in Systems Manager and in AWS Config. For immutable fleets (Auto Scaling groups, EKS nodes), the better pattern is to rebuild the AMI with patches and roll the group, rather than patching running instances.

## 8. Scan for vulnerabilities with Inspector

Patching tells you what you installed; **Amazon Inspector** tells you what's still exploitable. It scans EC2 instances continuously for OS and language-package CVEs, either through the SSM agent or agentless (from EBS snapshots), and scores each finding by whether the instance is actually reachable from the network.

Turn it on for the organization from a delegated admin account, then route critical findings the same way you route GuardDuty alerts. How it differs from GuardDuty, and what each costs, is covered in [Amazon Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/).

## 9. Start from a hardened image

Hardening the OS by hand on every instance doesn't last. Bake it into the image:

- Build from a **CIS-hardened base** or apply the CIS Level 1 controls yourself in **EC2 Image Builder**. [Building a hardened Amazon Linux AMI](/posts/aws-ami-hardening/) walks through it, and [Meeting CIS Benchmarks for EC2](/posts/ec2-cis-benchmarks-guide/) maps the controls.
- **Remove what you don't run**: unused packages, compilers on production hosts, enabled-but-idle services (`systemctl list-unit-files --state=enabled`).
- Run **auditd** and ship its logs off the box.
- If SSH stays enabled anywhere, at minimum:

  ```bash
  # /etc/ssh/sshd_config
  PermitRootLogin no
  PasswordAuthentication no
  ```

  then validate and reload with `sudo sshd -t && sudo systemctl reload sshd`.

- Keep the EC2 serial console disabled at the account level unless you actively use it for recovery.

## 10. Keep secrets out of user data

User data looks like a convenient place for a database password or an API token. It isn't. User data is readable by anything on the instance through the metadata service, and by anyone with `ec2:DescribeInstanceAttribute` through the API, and it's kept for the life of the instance.

Fetch secrets at boot from **Secrets Manager** or **SSM Parameter Store** (SecureString) using the instance role instead. The role can then be scoped to just that secret's ARN.

## 11. Log everything and detect threats

Hardening reduces the chance of a compromise; detection decides how long it lasts.

- **CloudTrail** in every region, organization-wide, to S3 in a separate log account. That's the record of every API call made with the instance role. [Analyzing CloudTrail logs](/posts/aws-cloudtrail-log-analysis/) covers how to use it in an investigation.
- **GuardDuty** for threat detection on EC2: SSH brute force, crypto-mining, command-and-control traffic, and credential exfiltration. Add **Runtime Monitoring** for visibility inside the OS (process execution, privilege escalation), covered in [GuardDuty Runtime Monitoring](/posts/aws-guardduty-runtime-monitoring/). If you haven't wired alerts anywhere yet, start with the [GuardDuty setup guide](/posts/aws-guardduty-setup/).
- **VPC Flow Logs** on the VPCs that matter, so you can answer "what did this instance talk to?"
- **Session Manager logging** to CloudWatch Logs or S3, so interactive sessions are auditable.
- **CloudWatch agent** for OS logs and metrics you want off the instance before an attacker can wipe them.

## 12. Back up to a separate account

Snapshots in the same account as the instance die with the account. Use **AWS Backup** with:

- backup plans assigned by tag, so new instances are covered automatically;
- **cross-account copies** into a dedicated backup account;
- **Backup Vault Lock** on that vault so backups can't be deleted early, even by an admin;
- a restore you've actually tested, at least once a quarter.

---

## A hardened instance in Terraform

Most of the controls above come down to a handful of arguments on the instance:

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "app" {
  ami                         = data.aws_ami.al2023.id
  instance_type               = "t3.small"
  subnet_id                   = aws_subnet.private_a.id
  vpc_security_group_ids      = [aws_security_group.app.id]
  iam_instance_profile        = aws_iam_instance_profile.app.name
  associate_public_ip_address = false

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required" # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  root_block_device {
    encrypted   = true
    kms_key_id  = aws_kms_key.ebs.arn
    volume_type = "gp3"
  }

  tags = {
    Name        = "app"
    PatchGroup  = "production"
    BackupPlan  = "daily"
  }
}

# No ingress at all: access is through Session Manager
resource "aws_security_group" "app" {
  name_prefix = "app-"
  vpc_id      = aws_vpc.main.id

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Tighten that egress rule further once you know what the workload talks to; VPC endpoints let you drop internet egress entirely for AWS APIs.

---

## Audit your existing fleet in ten minutes

These are all read-only. Run them per region (add `--region`), or across accounts with your usual tooling.

```bash
# Instances still allowing IMDSv1
aws ec2 describe-instances \
  --filters Name=metadata-options.http-tokens,Values=optional \
  --query 'Reservations[].Instances[].InstanceId' --output text

# Instances with a public IP
aws ec2 describe-instances \
  --query 'Reservations[].Instances[?PublicIpAddress].[InstanceId,PublicIpAddress]' \
  --output table

# Security groups open to the world on port 22
aws ec2 describe-security-groups \
  --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query 'SecurityGroups[].[GroupId,GroupName]' --output table

# Unencrypted EBS volumes, and the instance they're attached to
aws ec2 describe-volumes --filters Name=encrypted,Values=false \
  --query 'Volumes[].[VolumeId,Attachments[0].InstanceId]' --output table

# Is default EBS encryption on in this region?
aws ec2 get-ebs-encryption-by-default

# Instances Systems Manager can see (compare with your instance list)
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName]' --output table
```

The security group filter only matches rules whose range *starts* at 22; rules like "all ports from 0.0.0.0/0" won't show up. Check port 3389 the same way, and look for protocol `-1` rules open to the world. Security Hub's EC2 controls (or [Prowler](/posts/prowler-vs-aws-security-hub/)) will catch the ranges these quick filters miss.

---

## Enforce it so new instances can't drift

Fixing the current fleet is half the job. The other half is making sure the next instance someone launches by hand is compliant too:

- **SCP or EC2 declarative policy for IMDSv2.** An SCP that denies `ec2:RunInstances` on `arn:aws:ec2:*:*:instance/*` when `ec2:MetadataHttpTokens` is not `required` stops IMDSv1 instances at launch, across the organization. EC2 declarative policies can enforce the same IMDS defaults org-wide without writing deny statements. [SCP Best Practices](/posts/aws-scp-best-practices/) covers rolling out guardrails like this safely.
- **AWS Config rules** for continuous checks: `ec2-imdsv2-check`, `restricted-ssh`, `restricted-common-ports`, `ec2-instance-no-public-ip`, `ec2-ebs-encryption-by-default`, `encrypted-volumes` and `ec2-instance-managed-by-systems-manager`.
- **Security Hub** with the AWS Foundational Security Best Practices standard enabled: controls like EC2.8 (IMDSv2), EC2.9 (no public IPv4), EC2.7 (default EBS encryption) and SSM.1 (managed by Systems Manager) give you one compliance view across accounts.
- **Launch templates** with IMDSv2, encryption and the right instance profile baked in, so the secure option is also the easiest one.

---

## The short version

If you only do four things this week: move access to **Session Manager** and close port 22, **enforce IMDSv2**, turn on **EBS encryption by default** and **snapshot block public access**, and enable **GuardDuty and Inspector**. Those four close the paths I see used most often against EC2, and none of them requires touching application code.

> **Want a second pair of eyes on your EC2 fleet?** Checking IMDS, instance roles, exposed ports, encryption and patch coverage across every account is a standard part of the AWS security audits I run for small teams. [Book a free 30-minute call](/consulting/) and we'll go through what you have.

---

**Related guides:**
- [Meeting CIS Benchmarks for EC2: A Practical Guide](/posts/ec2-cis-benchmarks-guide/)
- [Hardened Amazon Linux 2 AMI with EC2 Image Builder](/posts/aws-ami-hardening/)
- [AWS Session Manager Setup: Secure EC2 Access Without SSH](/posts/aws-securing-ec2-access-with-ssm/)
- [AmazonSSMManagedInstanceCore: What It Grants & How to Scope It Down](/posts/amazonssmmanagedinstancecore-iam-policy-explained/)
- [Amazon Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/)
- [How to Detect AWS Root Account Usage](/posts/detect-root-account-usage/)
- [AWS Security Monitoring Without the Enterprise Price Tag](/posts/affordable-aws-security-monitoring/)
- [Credential Exposure Monitoring](/monitoring/): hardening shrinks the attack surface; this catches the leaked console and SSO logins that bypass it entirely
