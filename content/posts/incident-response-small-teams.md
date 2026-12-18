---
title: "AWS Incident Response Guide: The Framework for Cloud-Native IR (2026)"
date: 2025-05-04
lastmod: 2026-12-18
tags: ["aws", "incident-response", "cloud-security", "forensics", "ssm", "security-hub"]
keywords: ["aws incident response guide", "aws incident response framework", "cloud incident response process", "aws ir maturity", "incident response tabletop aws", "aws ir process", "small team incident response", "aws forensics", "aws incident response playbook", "aws security incident response", "aws incident response plan", "aws first responder checklist"]
categories: ["Cloud Security", "Guides"]
description: "Most small teams write an IR plan and never test it. Here's the framework for cloud-native AWS incident response — from preparation and forensics to tabletop exercises that expose the gaps."
summary: "The full framework for AWS incident response — why cloud IR is fundamentally different, how to build maturity progressively, and how to actually test your plan with tabletop exercises."
slug: "incident-response-aws-guide"
draft: false
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/incident-response-aws-guide/"
enable_comments: true
---

Most incident response guides were written for a datacenter. They assume you can walk to a rack, pull a cable and image a disk. In AWS you can't do any of that. Containment is an API call, evidence can be deleted by an Auto Scaling group 90 seconds after the alert, and the attacker is usually holding a stolen credential, not sitting on your network.

This guide is a framework for small teams building incident response in AWS from scratch: what to set up first, what the first responder does in the first 15 minutes, and how to isolate, collect evidence, analyze and recover without destroying what you need. It also covers how to test the plan with tabletop exercises, which is where most plans turn out to be broken.

For ready-to-use templates and Terraform, see the [AWS Incident Response Toolkit](/posts/aws-ir-toolkit/). For containment steps per incident type, see [AWS Incident Response: 5 Scenarios](/posts/aws-incident-response-scenarios/).

---

## Why cloud IR is different

**No physical isolation.** You can't unplug a cable. Containment happens through API calls: security group changes, IAM policy changes, snapshots. If responders don't have those permissions ready, containment stalls while someone hunts for admin credentials at 2am.

**Evidence disappears on its own.** An instance in an Auto Scaling group can be terminated and replaced automatically, taking its disk and memory with it. If you don't stop that first, you lose the evidence before you look at it.

**Logs are scattered.** Evidence lives in CloudTrail, VPC Flow Logs, GuardDuty findings, load balancer logs, S3 access logs, WAF logs, DNS logs and application logs in CloudWatch. Each has its own retention and its own way to query it.

**Identity is the perimeter.** Most AWS incidents start with a credential: a leaked access key, a stolen session, an over-permissioned role abused from a compromised workload. Your playbook should treat "an IAM principal did something it shouldn't" as the main incident type, not an edge case.

**Everything is an API.** Every containment step can be scripted and tested in advance. Teams that only have a written runbook are leaving their biggest advantage unused.

---

## First responder checklist: the first 15 minutes

Whoever gets paged first does this, in this order, before deep investigation. The goal is to stop the damage without destroying evidence.

1. **Open a case and a channel.** Give the incident an ID (`IR-2026-042`), open a dedicated chat channel and write down the time. Every command you run from now on goes in that channel.
2. **Read the finding, not just the title.** Note the resource, the principal, the source IP, the Region and the first and last seen times.
3. **Check whether it's you.** A deploy, a scanner like Prowler, a new team member or a backup job explains a lot of alerts. Ask in the team channel before you escalate. If you can't rule it out in five minutes, treat it as real.
4. **Find out what the principal did.** CloudTrail event history keeps 90 days of management events in each Region, even without a trail:

    ```bash
    aws cloudtrail lookup-events \
      --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIA... \
      --start-time 2026-12-17T00:00:00Z \
      --query 'Events[].[EventTime, EventName, EventSource]' --output table
    ```

    Run it in each Region the finding mentions. Look for IAM changes, new access keys, new roles and `AssumeRole` calls: those tell you whether the attacker has already created a second way in.

5. **Contain the identity.** For a leaked access key, deactivate it (don't delete it, you'll want it for the investigation):

    ```bash
    aws iam update-access-key --user-name <user> --access-key-id AKIA... --status Inactive
    ```

    For a role, use **Revoke active sessions** in the IAM console. It attaches an inline policy named `AWSRevokeOlderSessions` that denies everything to sessions issued before that moment, using the `aws:TokenIssueTime` condition key. It doesn't work on service-linked roles, and roles from IAM Identity Center permission sets are revoked from Identity Center instead.

6. **Contain the workload**, if an instance is involved, using the isolation steps below. Protect it from Auto Scaling first.
7. **Decide who else needs to know.** If customer data might be involved, legal and leadership need to hear it now, not after the investigation. For a personal data breach under GDPR, the clock for notifying the regulator is generally 72 hours from when you become aware of it.

Write down what you did and when. That log is your timeline for the post-mortem and, if it comes to that, for the regulator.

---

## IR maturity: what to build when

Small teams often try to build the complete program on day one: dedicated forensic accounts, automated evidence collection, a 24/7 rota. Then they burn out before anything is usable. Build in stages.

### Month 1 — The Bare Minimum

- CloudTrail enabled in all Regions, logging to an S3 bucket in a separate account (or at least with Object Lock)
- GuardDuty enabled in all Regions
- One EventBridge rule that sends HIGH and CRITICAL GuardDuty findings to Slack, email or your pager
- A one-page response process: who gets paged, who decides, where the runbook lives
- Root user MFA on a hardware key, or root credentials removed from member accounts with centralized root access if you use AWS Organizations
- The first responder checklist above, printed or pinned where on-call can find it

If you have this, you can respond to an incident. Slowly and imperfectly, but you can.

### Month 3 — Making It Work Under Pressure

- Security Hub CSPM running the AWS Foundational Security Best Practices standard, so you know your posture before an incident, not during it
- A pre-provisioned IR role in every account (see below)
- SSM Agent working on every instance, so you can run commands on a compromised instance without SSH
- The quarantine security group and evidence bucket created and tested
- The [IR toolkit's notification pipeline](/posts/aws-ir-toolkit/) deployed so alerts land in the right channel by severity
- Your first tabletop exercise (see below), which usually surfaces three to five gaps that seemed obvious afterwards

### Month 6+ — Scaling and Automation

- A dedicated IR account for evidence storage and analysis
- Automated evidence collection triggered by high-severity findings: protect from termination, snapshot volumes, capture memory
- Runtime detection with [GuardDuty Runtime Monitoring](/posts/aws-guardduty-runtime-monitoring/) for EKS, ECS and EC2
- GuardDuty and CloudTrail in a SIEM (Wazuh on a budget, a commercial SIEM otherwise)
- Quarterly tabletops with rotating scenarios

Skipping stages usually fails. A team without CloudTrail in every Region doesn't need automated response. It needs CloudTrail in every Region.

---

## Phase 1: Preparation

### Where evidence lives

Where you store evidence and run analysis is the first design decision. Three options, from best to worst:

**Option A — Dedicated IR account (best).** A separate account in your organization used only for forensic snapshots, memory captures and analysis instances. Security engineers reach it through cross-account roles. An attacker with admin in a production account can't touch evidence in another account.

Use it when you already use AWS Organizations. Adding one more account is cheap.

**Option B — Locked-down Region (workable).** One Region reserved for IR, protected by an SCP that denies everyone except the IR role. Not as clean as a separate account, but it makes it harder for an attacker with production credentials to reach the evidence. Remember that SCPs don't apply to the management account.

**Option C — Same account, same Region (better than nothing).** A dedicated evidence bucket with Object Lock in Compliance mode and its own KMS key. Use it only until you can do A.

### Pre-provision what you'll need under pressure

Nobody remembers where the memory capture tool is or which role can take snapshots at 2am. Set these up in advance and test them:

- **IR role** in every account, assumable only from the security account with MFA. It needs to read logs (`cloudtrail:LookupEvents`, read access to the CloudTrail and VPC Flow Logs buckets, `logs:StartQuery` and `logs:GetQueryResults`), contain (`ec2:ModifyNetworkInterfaceAttribute`, `ec2:ModifyInstanceAttribute`, `autoscaling:DetachInstances`, `iam:UpdateAccessKey`, `iam:PutRolePolicy`), collect (`ec2:CreateSnapshot`, `ec2:CreateVolume`, `ec2:AttachVolume`, `ec2:ModifySnapshotAttribute`, `ssm:SendCommand`) and write to the evidence bucket. Don't use `AdministratorAccess` for IR: it'll be the first thing your post-mortem questions.
- **Quarantine security group** in every VPC, with no inbound rules and only one outbound rule: HTTPS to the security group of your Systems Manager VPC endpoints (`ssm`, `ssmmessages`, `ec2messages`). Without that, Run Command and Session Manager stop working the moment you isolate the instance, and you can't capture memory.
- **AVML** ([Microsoft's Linux memory capture tool](https://github.com/microsoft/avml)) as a static binary in your base AMIs or in a bucket the IR role can read. It needs no kernel module and writes LiME-format captures.
- **Forensic analysis AMI** with Volatility 3, its Linux symbol tables, and your log tools, launched only in the IR account and terminated after each case.
- **Evidence bucket** with versioning and Object Lock in Compliance mode, encrypted with a customer managed KMS key that only the IR role can use.
- **Customer managed KMS key for EBS** that you can share with the IR account. Snapshots encrypted with the AWS managed `aws/ebs` key can't be shared with another account, so you'd have to re-encrypt them mid-incident.

The [AWS IR Toolkit](/posts/aws-ir-toolkit/) has the checklist and Terraform for the notification side.

---

## Phase 2: Detection and triage

The goal isn't to detect everything. It's to detect what matters with little enough noise that people act on it.

### What each source tells you

| Source | What it's good for | Use it for |
|---|---|---|
| GuardDuty | Threat findings: credential misuse, crypto mining, malicious IPs, runtime threats | Paging |
| GuardDuty Extended Threat Detection | Multi-step attack sequences, always rated Critical | Paging, top priority |
| Security Hub CSPM | Configuration and compliance posture | A review queue, not pages |
| CloudTrail | Every API call | Investigation and scoping |
| VPC Flow Logs | Network connections | Scoping lateral movement and exfiltration |
| Route 53 Resolver query logs | DNS lookups, including tunneling and malicious domains | Investigation; underused |
| Amazon Detective | Graphs of related activity around a finding | Speeding up investigation |

### Severity filtering that works

GuardDuty severities are Low (1.0–3.9), Medium (4.0–6.9), High (7.0–8.9) and Critical (9.0–10.0). If you page on everything, the team stops reading pages within a week. Filter at the EventBridge rule:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7] }]
  }
}
```

That pages on High and Critical only. Send Medium to a channel or ticket queue someone reviews daily, and suppress known-good activity with GuardDuty suppression rules rather than by ignoring the channel.

### Should you use AWS Security Incident Response?

AWS sells a managed service called **AWS Security Incident Response**. It triages threat findings from GuardDuty and from third-party tools through Security Hub, engages you only when something needs action, and gives you 24/7 access to AWS's incident response engineers. It doesn't generate findings itself, so you still need GuardDuty. At the time of writing it's priced per finding ingested, with the first 10,000 findings a month free, and included with Enterprise Support. Check the [pricing page](https://aws.amazon.com/security-incident-response/pricing/) for current rates.

For a small team without anyone on call for security, it's worth a look. It doesn't replace knowing your own environment: someone on your side still decides what to isolate and when.

---

## Phase 3: Isolation

### Protect the instance from Auto Scaling first

If the instance is in an Auto Scaling group, a failed health check after isolation gets it terminated and replaced, with your evidence. Detach it first and turn on termination protection:

```bash
# The group launches a clean replacement; the detached instance keeps running
aws autoscaling detach-instances \
  --instance-ids i-xxxx \
  --auto-scaling-group-name prod-api \
  --no-should-decrement-desired-capacity

aws ec2 modify-instance-attribute --instance-id i-xxxx --disable-api-termination
```

Also make sure its volumes won't be deleted if someone terminates it anyway:

```bash
aws ec2 modify-instance-attribute --instance-id i-xxxx \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"DeleteOnTermination":false}}]'
```

Use the instance's real device names from `describe-instances`.

### Swap the security groups, and know its limit

Replace the instance's security groups with the quarantine group. The instance keeps running, so memory is preserved:

```bash
aws ec2 modify-network-interface-attribute \
  --network-interface-id eni-xxxx \
  --groups sg-quarantine
```

The catch: **changing security groups doesn't cut connections that are already open.** AWS tracks connections, and tracked connections aren't interrupted when the rule that allowed them goes away. An attacker with an open reverse shell keeps it. You have two ways to cut existing connections:

- **A network ACL** on the subnet that denies the traffic. This breaks existing connections immediately, but affects every instance in the subnet, so it's often too blunt for production.
- **The two-step swap.** First move the instance to a security group that allows all traffic in and out from `0.0.0.0/0` (and `::/0` if you use IPv6). Connections allowed by such rules aren't tracked. Then swap to the quarantine group: untracked flows stop as soon as the rule that allowed them is removed. The instance is wide open for a few seconds, so script both calls together. Some traffic is always tracked whatever the rules say (for example, traffic through a NAT gateway or a Network Load Balancer), so test this in your own VPC before you rely on it.

### Other options

**Remove it from the load balancer.** Stops public exposure without touching the instance. Detaching from the Auto Scaling group usually does this for you.

**Stop the instance.** Last resort only. You lose memory, which is often the most valuable evidence. Do it only if the instance is causing active harm and network isolation isn't working.

**For IAM compromise**, isolation means deactivating keys, revoking sessions and, if needed, attaching a deny-all policy to the principal. The [scenarios post](/posts/aws-incident-response-scenarios/#scenario-1-compromised-iam-access-keys) covers this step by step.

---

## Phase 4: Evidence collection

Collect in order of volatility: memory first, then disk. Logs already exist, as long as you set up retention beforehand.

### Memory first

Memory holds running processes, open connections, decrypted secrets and code that never touched disk. Don't write the capture to the instance's own root volume: that overwrites free space that may hold deleted attacker files. Attach a fresh, empty volume and write there:

```bash
aws ec2 create-volume --availability-zone eu-west-1a --size 32 --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=CaseId,Value=IR-2026-042}]'
aws ec2 attach-volume --volume-id vol-evidence --instance-id i-xxxx --device /dev/sdf
```

Size it larger than the instance's RAM. Then run AVML through Run Command (the device name inside the instance may differ, such as `/dev/nvme1n1`; check with `lsblk` first):

```bash
aws ssm send-command \
  --instance-ids i-xxxx \
  --document-name AWS-RunShellScript \
  --comment "IR-2026-042 memory capture" \
  --parameters 'commands=["sudo mkfs.ext4 -q /dev/nvme1n1","sudo mkdir -p /mnt/ir","sudo mount /dev/nvme1n1 /mnt/ir","sudo /opt/avml/avml /mnt/ir/memdump.lime","sha256sum /mnt/ir/memdump.lime","sudo umount /mnt/ir"]'
```

Record the hash from the command output in your case notes, then detach the volume and snapshot it. AVML won't work if the kernel's lockdown mode is enabled, so test it on your AMIs in advance.

### Disk snapshots

Snapshot every attached volume and tag it with the case ID:

```bash
aws ec2 create-snapshot \
  --volume-id vol-xxxx \
  --description "IR-2026-042 evidence snapshot" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=CaseId,Value=IR-2026-042},{Key=Evidence,Value=true}]'
```

Then share the snapshots with the IR account and copy them there. This only works if they're encrypted with a customer managed key that the IR account is allowed to use. If they're encrypted with `aws/ebs`, copy them first with `aws ec2 copy-snapshot --kms-key-id <your shareable key>`, then share the copy.

### Chain of custody in the cloud

Traditional chain of custody means evidence bags and signatures. In AWS, most of it comes from the platform, if you set it up right:

- **CloudTrail records of the snapshot, copy and share calls** show who created which evidence, when and from where
- **SHA-256 hashes** of each artifact, stored in your case notes, not next to the evidence
- **KMS key usage in CloudTrail** shows who decrypted the evidence and when
- **S3 Object Lock** shows the evidence hasn't been changed or deleted since it was stored

---

## Phase 5: Analysis

You can collect perfect evidence and still miss the incident if you don't know what to look for.

### Memory analysis

Analyze the capture with Volatility 3 on a forensic instance in the IR account. Volatility 3 doesn't use profiles like Volatility 2 did. For Linux it needs a symbol table (ISF file) that matches the exact kernel of the captured instance. Get it from the Volatility symbols repository or generate it, and place it under `volatility3/symbols`. This is much easier if you build symbol tables for your standard AMI kernels in advance.

```bash
vol -f memdump.lime linux.pslist
vol -f memdump.lime linux.pstree
vol -f memdump.lime linux.bash
vol -f memdump.lime linux.malfind
```

What to look for:

- **Unexpected processes**: a `python3` running from `/tmp`, anything running from `/dev/shm`, or a process whose parent is your web server but shouldn't be
- **Shell history**: `linux.bash` recovers commands from memory even if the attacker deleted `.bash_history`
- **Injected code**: `linux.malfind` flags memory regions that look like injected code

Match suspicious process IDs against your VPC Flow Logs for the instance to see where they connected.

### Disk analysis

Create a volume from the snapshot in the IR account, attach it to the forensic instance and mount it **read-only**:

```bash
aws ec2 create-volume --snapshot-id snap-xxxx --availability-zone eu-west-1a --volume-type gp3
# attach it to the forensic instance, then:
sudo mount -o ro,noexec,nosuid,noload /dev/nvme1n1p1 /mnt/evidence
```

`noload` stops ext4 from replaying its journal, which would otherwise write to the volume even when mounted read-only. For XFS (the Amazon Linux default), use `-o ro,norecovery,nouuid` instead: `nouuid` is needed when the forensic instance was built from the same AMI and already has a filesystem with that UUID.

Focus on:

- `/var/log/auth.log` or `/var/log/secure`: logins, `sudo` use, failed attempts
- `/tmp`, `/var/tmp` and `/dev/shm`: dropped tools
- `/etc/cron*`, systemd units and timers: persistence
- Web server access logs: often the initial exploitation
- Home directories: `.ssh/authorized_keys` for planted keys, shell history

### CloudTrail analysis

Every API call is logged, which is the biggest advantage cloud IR has. Patterns that point to compromise:

- **`GetCallerIdentity` from an unusual IP**: often the first thing an attacker runs with stolen credentials
- **`ConsoleLogin` followed quickly by IAM changes**: new access keys, new users, new roles
- **Bursts of `Describe*`, `List*` and `Get*` calls**: reconnaissance
- **`AssumeRole` chains**: moving between roles or accounts
- **`StopLogging`, `DeleteTrail`, `DeleteDetector`, `PutBucketPolicy` on log buckets**: covering tracks
- **`ScheduleKeyDeletion` or `DisableKey`**: an attacker trying to make your evidence or backups unreadable

For queries, see [AWS CloudTrail Log Analysis for Security](/posts/aws-cloudtrail-log-analysis/).

### Common false positives

Before you wake anyone up, rule out:

- **Deployments and migrations**: a burst of unusual API calls from a new service
- **Security scanners**: Prowler, Steampipe and CNAPP tools make lots of `Describe` calls that look like reconnaissance
- **New team members**: legitimately touching things they never have before
- **Backup and DR jobs**: cross-Region snapshot copies can look like exfiltration

Document these expected patterns so responders can rule them out quickly.

---

## Phase 6: Recovery and lessons learned

- **Rotate credentials**: every access key, secret and long-lived credential the attacker could have seen. When in doubt, rotate.
- **Remove what the attacker created**: new users, access keys, roles, trust policy changes, Lambda functions, instances in Regions you don't use. Your CloudTrail timeline is the list.
- **Find the root cause**: "they got in over SSH" is the vector; "a security group allowed SSH from the internet and nobody reviewed it" is the cause. Fix the class of problem.
- **Rebuild, don't clean**: terminate the compromised workload and redeploy from known-good code and AMIs. Don't trust a system after compromise, however well you think you cleaned it.
- **Run a blameless retro**: the person whose mistake caused the incident is often the one who noticed it. Blame stops people reporting the next one.
- **Change the runbook**: every incident and every tabletop should change at least one thing in your process.

---

## Tabletop exercises: how to test your plan

The highest-value IR activity, and the one most teams skip. A plan that looks complete on paper often falls apart in the first 20 minutes of a walkthrough, not because it's wrong but because nobody has followed it under pressure.

### What a tabletop is

A tabletop is a facilitated discussion where the team walks through a realistic scenario step by step, saying what they'd do at each point. No systems are touched. It tests the people, the process and the assumptions, which is where real incidents break.

### The format

- **Facilitator**: one person, ideally not on the responding team. Runs the scenario, adds complications, keeps it moving.
- **Participants**: the people who would actually respond. Three to six is ideal.
- **Observers**: managers and leadership. They watch and don't speak. Seeing a response up close often unlocks budget for the gaps.
- **Duration**: 90 minutes. 15 to set up the scenario, 60 to walk through it, 15 for the retro.

### Scenarios that find the most gaps

1. **Leaked access key**: an engineer's key was pushed to a public GitHub repo and GuardDuty fires. Who can deactivate it? Do you know what it can access?
2. **Crypto mining on a production server**: GuardDuty flags your main API instance. Isolate it and lose availability, or wait? Who decides? Does the instance survive its Auto Scaling group?
3. **Public bucket reported by a stranger**: a security researcher emails you that a bucket is public and holds customer data. Who owns the bucket? Who decides on notification, and is the 72-hour GDPR clock already running?
4. **Departed employee**: someone who left last month used their credentials yesterday. How did they still have access? Can you revoke every session they have?
5. **Compromised pod in EKS**: a pod is running a miner and calling the instance metadata service. Do you know which IAM role it can reach? Can you isolate one pod without taking down the cluster?

Change at least one scenario each quarter. Repeating a scenario teaches that scenario; varying them teaches the process.

### Questions to ask at every step

- Who owns this decision?
- What tool or command would you use?
- What permission do you need, and do you have it right now?
- Where would you find this information?
- What happens if the answer is "I don't know"?

Every "I don't know" and "we should probably" becomes a follow-up item with an owner.

### Gaps tabletops usually find

- Nobody knows who can approve isolating a production workload, so everyone waits for the CTO
- The IR role doesn't exist, or nobody on call can assume it
- The runbook is in a wiki nobody can find under stress
- The contact list is out of date
- Everyone assumes GuardDuty is on in a Region where it isn't
- Nobody has tested writing to the evidence bucket with the IR role
- Nobody has restored a snapshot and doesn't know how long it takes

### Cadence

Quarterly at minimum, monthly while you're building the process for the first time.

---

## Common mistakes small teams make

**1. Building the perfect plan before shipping any of it.** Three months writing the playbook means three months with no IR capability. Ship the month 1 basics, then improve from tabletops and real incidents.

**2. Confusing detection with response.** Turning on GuardDuty is notification, not response. Response is what happens after the alert, and most teams have no written answer for that.

**3. Storing evidence in the compromised account.** Object Lock in Compliance mode stops anyone deleting the objects, root included. But an attacker with admin in the same account can still schedule deletion of the KMS key that encrypts them (with a waiting period of 7 to 30 days) or lock you out with a bucket policy. Keep evidence in another account.

**4. Isolating without protecting.** Swapping security groups on an instance in an Auto Scaling group often gets it terminated by the next health check. Detach it and enable termination protection first.

**5. Trusting the security group swap.** It doesn't cut open connections. Use the two-step swap or a network ACL if you need them cut.

**6. Over-relying on automation.** Automated isolation is great until it fires on a false positive at 3am and takes down production. Early on, automate evidence collection and notification, and keep a human in the loop for isolation.

**7. Treating IR as a security-team-only concern.** Real incidents pull in engineering, legal, leadership and customer support. If they first meet during an incident, it's chaos. Invite them to tabletops.

---

## Long-term evidence storage

Once the case is closed, keep the evidence for as long as your legal and contractual obligations require.

### S3 Object Lock in Compliance mode

Object Lock needs versioning on the bucket. Set a default retention so every object is locked as it's written:

```bash
aws s3api put-object-lock-configuration \
  --bucket ir-evidence-storage \
  --object-lock-configuration '{
    "ObjectLockEnabled": "Enabled",
    "Rule": {
      "DefaultRetention": {
        "Mode": "COMPLIANCE",
        "Days": 365
      }
    }
  }'
```

In Compliance mode, no user, root included, can delete or overwrite a locked object version or shorten its retention. Test with short retention first: the only way to remove Compliance-locked data early is to close the account.

### Lifecycle to Glacier Deep Archive

Evidence you rarely read belongs in Glacier Deep Archive, which costs a small fraction of S3 Standard. It has a 180-day minimum storage charge and retrieval takes hours, so keep hashes and case metadata in Standard for quick lookups:

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "evidence_archive" {
  bucket = aws_s3_bucket.evidence.id

  rule {
    id     = "archive-old-evidence"
    status = "Enabled"

    filter {
      prefix = "cases/"
    }

    transition {
      days          = 30
      storage_class = "DEEP_ARCHIVE"
    }
  }
}
```

---

## Getting started

1. Set up the [month 1 basics](#month-1--the-bare-minimum) and pin the first responder checklist where on-call can find it.
2. Use the [AWS IR Toolkit](/posts/aws-ir-toolkit/) for playbook templates and the notification pipeline.
3. Create the IR role, quarantine group and evidence bucket, and test them on a throwaway instance: isolate it, capture memory, snapshot it, share the snapshot.
4. Run your first tabletop within a month of that.
5. Read [5 IR Scenarios](/posts/aws-incident-response-scenarios/) for containment steps per incident type, and [a real phishing case study](/posts/real-world-phishing-incident-response/) for what a full response looks like.

> **Want help getting this in place?** Routing GuardDuty findings properly, building the IR role and quarantine setup, and writing a playbook your team can follow is the detection and incident response work I offer. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### What should an AWS incident response plan include?

Who gets paged and who decides, how alerts reach them, the first responder steps, how to contain a compromised identity and a compromised instance, where evidence goes, who talks to legal and customers, and how you'll test the plan. One or two pages is enough to start.

### Does AWS respond to security incidents for me?

Not by default. Under the shared responsibility model, AWS secures the infrastructure and you respond to incidents in your accounts. AWS Security Incident Response is a paid service that adds triage and access to AWS's responders, but you still own the decisions.

### What's the first thing to do when AWS credentials are leaked?

Deactivate the access key (don't delete it yet), then check CloudTrail for everything it did, especially new keys, users and roles the attacker may have created as a backup way in. The [leaked credentials guide](/posts/leaked-aws-credentials/) covers the full process.

### How do I isolate a compromised EC2 instance?

Detach it from its Auto Scaling group and enable termination protection, then swap its security groups for a quarantine group. Remember that the swap doesn't cut connections that are already open; use a network ACL or the two-step swap for that. Keep the instance running so you can capture memory.

---

**Related guides:**
- [AWS Incident Response Toolkit](/posts/aws-ir-toolkit/) — free download: playbook templates, Terraform notification pipeline, forensic tool matrix
- [AWS Incident Response: 5 Scenarios & How to Contain Them](/posts/aws-incident-response-scenarios/) — step-by-step containment for compromised credentials, public S3, cryptomining, privilege escalation
- [Real-World Phishing Incident Response](/posts/real-world-phishing-incident-response/) — full IR walkthrough of a real incident
- [AWS CloudTrail Log Analysis for Security](/posts/aws-cloudtrail-log-analysis/) — the primary analysis data source
- [AWS GuardDuty Setup: Route Findings to Slack](/posts/aws-guardduty-setup/) — the detection layer that feeds this process
