---
title: "GuardDuty Finding Types Explained: What Each Alert Means & What to Do First (2026)"
date: 2026-12-01
draft: false
description: "Got a GuardDuty finding with a name like UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS? How to read finding names, which findings mean a real compromise, which are mostly noise, and what to do in the first ten minutes."
summary: "A practitioner's guide to Amazon GuardDuty finding types: how to decode a finding name, the severity scale, the findings that signal stolen credentials or a compromised instance, the low-severity findings you should treat as urgent anyway, the attack-sequence findings, and how to tune noise with suppression rules and trusted lists without blinding yourself."
slug: "aws-guardduty-finding-types"
lastmod: 2026-12-01
tags: ["AWS", "GuardDuty", "Threat Detection", "Incident Response", "Security Monitoring"]
keywords: ["guardduty finding types", "guardduty findings explained", "guardduty findings list", "InstanceCredentialExfiltration.OutsideAWS", "Recon:EC2/PortProbeUnprotectedPort", "CryptoCurrency:EC2/BitcoinTool.B", "guardduty severity levels", "guardduty suppression rules"]
categories: ["AWS Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/aws-guardduty-finding-types/"
enable_comments: true
---

GuardDuty findings have names like `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. When one lands in your inbox, the question isn't "what does this string mean" — it's "is this a real incident, and what do I do right now?"

This guide answers that for the findings you'll actually see. It covers how to read any finding name, which findings almost always mean a real compromise, which are mostly internet background noise, the low-severity findings you should treat as urgent anyway, and how to tune the noise without blinding yourself.

*Finding names and severities are from the [GuardDuty finding types documentation](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html) as of December 2026.*

---

## How to read a finding name

Every finding follows the same pattern:

```
ThreatPurpose:ResourceTypeAffected/ThreatFamilyName.DetectionMechanism!Artifact
```

Take `CryptoCurrency:EC2/BitcoinTool.B!DNS`:

| Part | Value | Meaning |
|---|---|---|
| **ThreatPurpose** | `CryptoCurrency` | What the activity is trying to do (or which stage of an attack it is) |
| **ResourceTypeAffected** | `EC2` | The resource involved — EC2, IAMUser, S3, EKS, ECS, Lambda, RDS… |
| **ThreatFamilyName** | `BitcoinTool` | The specific behavior or threat detected |
| **DetectionMechanism** | `.B` | A variant marker. `.Custom` means it matched *your* threat list; `.Reputation` means a domain-reputation model |
| **Artifact** | `!DNS` | Optional. What gave it away — here, a DNS query to a known crypto-mining domain |

The ThreatPurpose is the most useful part for triage. The common ones: **Backdoor**, **Trojan**, **CryptoCurrency** (the resource is probably already compromised), **UnauthorizedAccess** and **CredentialAccess** (someone is using or stealing access), **Exfiltration** and **Impact** (data leaving or being destroyed), **Discovery** and **Recon** (someone looking around), **Persistence** and **PrivilegeEscalation** (an attacker digging in), **Stealth** and **DefenseEvasion** (covering tracks), **Policy** (a risky configuration change), and **PenTest** (offensive tooling).

**Severity** runs from 1.0 to 10.0: **Low** 1.0–3.9, **Medium** 4.0–6.9, **High** 7.0–8.9, **Critical** 9.0–10.0. Critical is reserved for the attack-sequence findings covered at the end.

---

## Triage in one minute: three questions

Before looking anything up, ask:

1. **Is my resource the *target* or the *actor*?** Something probing your instance from the internet is background noise. Your instance doing the probing, brute-forcing, or mining is a compromise. Several findings change severity on exactly this point.
2. **Does it involve credentials?** Anything with `IAMUser`, `CredentialExfiltration`, or `AnomalousBehavior` on an identity means someone may be operating as you. Those move first.
3. **Is there an innocent explanation I can verify in five minutes?** A scheduled pentest, a new VPN egress IP, an admin working from a hotel. Verify it — don't assume it.

---

## Findings that usually mean stolen credentials

These are the most urgent group, because an attacker with valid credentials can do anything those credentials allow, and nothing about the activity looks like an exploit.

**`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`** (High)
Temporary credentials that were issued to an EC2 instance's role are being used from an IP address *outside AWS*. Instance credentials should only ever be used from that instance. The classic cause is an SSRF bug or exposed metadata endpoint that let someone read the credentials, which they're now using from their own machine.
*First move:* revoke the role's active sessions (IAM console → the role → **Revoke active sessions**, which denies every token issued before now), then find how the credentials leaked — and make sure IMDSv2 is enforced on that instance. If your traffic legitimately leaves through an on-premises gateway or VPN, this can fire on your own egress IP; suppress it for that IP only.

**`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.InsideAWS`** (High; Medium if the other account is one of yours)
Same idea, but the credentials are being used from a *different AWS account*. An attacker running their own EC2 instance is a common reason. Check whether the calling account is yours before anything else.

**The `AnomalousBehavior` family on IAM** — `InitialAccess`, `Discovery` (Low), `Persistence`, `PrivilegeEscalation`, `CredentialAccess` (Medium), `Exfiltration`, `Impact` (High)
GuardDuty's machine-learning model saw an identity make API calls that don't fit its normal pattern: listing everything it can see (Discovery), creating new access keys (Persistence), attaching policies or adding itself to groups (PrivilegeEscalation), reading secrets or Windows passwords (CredentialAccess), setting up bucket replication or sharing snapshots (Exfiltration), deleting security groups or resources (Impact).
One of these alone is often a new script or a new engineer. **Several on the same identity in a short window is an attacker working through their checklist** — that's exactly what the attack-sequence findings below are built to catch.

**`UnauthorizedAccess:IAMUser/TorIPCaller`** and **`UnauthorizedAccess:IAMUser/MaliciousIPCaller.Custom`** (Medium)
API calls from a Tor exit node, or from an IP on a threat list you uploaded. Legitimate users of your AWS account rarely route through Tor.

**`PenTest:IAMUser/KaliLinux`** (Medium)
Your account's credentials are being used from a Kali Linux machine. If you didn't commission a pentest, assume they're stolen.

For any of these, the response order is the same: **revoke sessions and disable the keys first, investigate second.** Resetting a password doesn't end an active session ([Session Hijacking](/posts/session-hijacking-mfa-bypass/) explains why), and [Leaked AWS Credentials](/posts/leaked-aws-credentials/) walks through the first hour of a key compromise.

---

## Findings that usually mean a compromised instance

Here the resource is the *actor*. Something running on it is behaving like malware.

**`CryptoCurrency:EC2/BitcoinTool.B!DNS`** and **`CryptoCurrency:EC2/BitcoinTool.B`** (High)
The instance is querying a domain (`!DNS`) or talking to an IP associated with cryptocurrency mining. Unless you run blockchain workloads, this is a miner — the single most common outcome of a compromised instance, because it turns stolen compute into money immediately.

**`Backdoor:EC2/C&CActivity.B!DNS`** (High)
The instance is resolving a domain tied to a known command-and-control server. Something on it is calling home for instructions.

**`Trojan:EC2/DNSDataExfiltration`** (High)
Data is being smuggled out encoded in DNS queries — a technique malware uses because DNS is rarely blocked.

**`UnauthorizedAccess:EC2/TorClient`** (High)
The instance is connecting to the Tor network. Servers don't do this on their own.

**`UnauthorizedAccess:EC2/MetadataDNSRebind`** (High)
DNS lookups from the instance resolve to the metadata service address (`169.254.169.254`) — a DNS-rebinding trick to get an application to fetch instance credentials. Enforcing IMDSv2 blocks the technique.

**`Recon:EC2/Portscan`** (Medium)
*Your* instance is making outbound connections to many ports on a remote host. Either it's your vulnerability scanner — check — or something on the instance is scanning for its next target.

**`UnauthorizedAccess:EC2/SSHBruteForce`**, **`RDPBruteForce`**, and **`Impact:EC2/WinRMBruteForce`** — **when your instance is the attacker** (High)
These are Low when your instance is being brute-forced (see the next section) and **High when your instance is doing the brute-forcing**. Read the finding's resource role before you decide.

*First move for this whole group:* isolate the instance — swap its security groups for one that allows no traffic, rather than stopping it, so memory and running processes survive — snapshot its EBS volumes for forensics, revoke the instance role's sessions (anything on the box could read its credentials), then find the entry point before you rebuild. [AWS Incident Response Scenarios](/posts/aws-incident-response-scenarios/) covers the containment steps in order.

---

## Findings that are mostly internet noise

Anything with a public IP gets scanned and brute-forced constantly. These findings tell you that's happening; they don't tell you it worked.

**`Recon:EC2/PortProbeUnprotectedPort`** (Low — **High for ports 9200 and 9300**)
Known scanners are probing an open port on your instance. Usually noise, but read the port: 9200/9300 are Elasticsearch, and an Elasticsearch cluster open to the internet is a data breach waiting to happen. GuardDuty doesn't raise this for 80 and 443.

**`UnauthorizedAccess:EC2/SSHBruteForce`** / **`RDPBruteForce`** — **when your instance is the target** (Low)
Someone is guessing passwords against your SSH or RDP port. The real finding here is that SSH or RDP is open to the internet at all. Close it and use Session Manager instead ([SSM Session Manager setup](/posts/aws-securing-ec2-access-with-ssm/)); the findings stop because there's nothing to brute-force.

Don't build alerting that pages someone for these. Do review them weekly — they're a free map of what you've exposed.

---

## Low severity, high priority: findings to treat as urgent anyway

GuardDuty's severity describes the activity in isolation, not what it means for you. These are scored Low but deserve an immediate look:

**`Policy:IAMUser/RootCredentialUsage`** (Low)
Someone used the root user. In a well-run account that almost never happens, so every occurrence should be explainable by a named person doing a root-only task. If it isn't, treat it as a compromise. ([Detecting root account usage](/posts/detect-root-account-usage/) covers alerting on it directly.)

**`Stealth:IAMUser/CloudTrailLoggingDisabled`** (Low)
A trail was stopped, deleted, or modified, or its log bucket was deleted. Attackers do this to cover their tracks. Re-enable logging, find out who did it, and if it wasn't a planned change, assume someone is in the account. An SCP that denies `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail` prevents this outright ([SCP best practices](/posts/aws-scp-best-practices/)).

**`Stealth:IAMUser/PasswordPolicyChange`** (Low to High, depending on the change)
The account password policy was weakened or removed — a way to make later credential attacks easier.

**`Policy:S3/BucketBlockPublicAccessDisabled`** (Low)
Block Public Access was turned off on a bucket. On its own it's a configuration change; it's the step that comes right before a bucket is made public. Compare it with **`Policy:S3/BucketAnonymousAccessGranted`** (High), which fires when a policy or ACL change actually makes a bucket readable by the internet.

---

## S3 data findings (S3 Protection)

These need S3 Protection enabled, because they come from S3 data events — reads, writes, and deletes on objects.

- **`Exfiltration:S3/AnomalousBehavior`** (High) — an identity is reading objects in a way that doesn't fit its normal pattern. The signature of bulk data theft.
- **`Exfiltration:S3/MaliciousIPCaller`** (High) — objects are being read from a known malicious IP.
- **`Discovery:S3/AnomalousBehavior`** (Low) — unusual listing of buckets or objects; often the step before exfiltration.
- **`Impact:S3/AnomalousBehavior.Delete`** (High) — unusual deletion of objects. With ransomware-style attacks on S3, deletion follows a copy-out.

*First move:* identify the identity in the finding and revoke it, then check what it read or deleted in CloudTrail data events. Versioning and Object Lock decide how much you can recover.

---

## Attack sequences: the Critical findings

Extended Threat Detection correlates individual signals across services into one **Critical** finding that describes a whole attack, rather than leaving you to connect a dozen Medium findings yourself. It's included at no extra cost.

- **`AttackSequence:IAM/CompromisedCredentials`** — a chain of suspicious API calls made with the same credentials.
- **`AttackSequence:S3/CompromisedData`** — a sequence of S3 activity that looks like exfiltration or destruction.
- **`AttackSequence:EKS/CompromisedCluster`** — suspicious activity across an EKS cluster.
- **`AttackSequence:EC2/CompromisedInstanceGroup`** — suspicious activity across a group of EC2 instances that share a configuration.
- **`AttackSequence:ECS/CompromisedCluster`** — suspicious signals across an ECS cluster.

If you see one of these, it's an incident. The finding lists the individual signals and resources involved — use it as your timeline.

---

## Quick reference

| Finding | Severity | First move |
|---|---|---|
| `InstanceCredentialExfiltration.OutsideAWS` | High | Revoke the role's sessions; find the SSRF/metadata leak; enforce IMDSv2 |
| IAM `AnomalousBehavior` (several on one identity) | Low–High | Revoke sessions, disable keys, review what the identity did |
| `CryptoCurrency:EC2/BitcoinTool.B` | High | Isolate the instance, snapshot, revoke role sessions |
| `Backdoor:EC2/C&CActivity.B!DNS` | High | Same as above — something on the box is calling home |
| `Recon:EC2/PortProbeUnprotectedPort` | Low (High on 9200/9300) | Close the port if it shouldn't be open |
| `SSHBruteForce` / `RDPBruteForce` (target) | Low | Close the port; use Session Manager |
| `Policy:IAMUser/RootCredentialUsage` | Low | Confirm who and why — unexplained means compromise |
| `Stealth:IAMUser/CloudTrailLoggingDisabled` | Low | Re-enable logging, find the actor, add an SCP |
| `Exfiltration:S3/AnomalousBehavior` | High | Revoke the identity, check what was read |
| Any `AttackSequence:*` | Critical | Treat as an active incident |

---

## Tuning the noise without going blind

Two tools, both with sharp edges:

**Suppression rules** automatically archive new findings that match criteria you set (finding type plus, for example, an IP, an instance tag, or a port). Archived findings are still kept for 90 days, but they are **not sent to EventBridge, Security Hub, or your SIEM** — and GuardDuty doesn't use them as signals for attack sequences. So keep every rule narrow: "`InstanceCredentialExfiltration.OutsideAWS` from our VPN egress IP," never "all `InstanceCredentialExfiltration` findings."

**Trusted IP and entity lists** go further: GuardDuty doesn't generate findings for activity involving those public IPs or domains at all. Use them only for addresses you fully control, like your office egress or your own scanner — never for a vendor range you don't manage.

For ready-to-use rules for the common noisy findings, with the CLI and Terraform, see [GuardDuty suppression rules: cut noise without going blind](/posts/guardduty-suppression-rules/).

Generating sample findings (`aws guardduty create-sample-findings`) is the safe way to test your routing and alerting before a real one arrives; the [GuardDuty setup guide](/posts/aws-guardduty-setup/) covers wiring findings to Slack and a SIEM.

---

## The finding that never fires

Every credential finding above has one thing in common: it fires *after* someone is already using your credentials. GuardDuty can't see a password or session cookie that's for sale in an infostealer log but hasn't been used yet.

That earlier window is what [**The Hidden Port Monitoring**](/monitoring/) covers — it watches for your company's credentials and sessions turning up in breach data and infostealer logs, before they show up in your CloudTrail. You can start with a [free exposure check](/monitoring/free-exposure-check/).

And if you're looking at a finding right now and aren't sure what you're dealing with, I can help you work through it: see [The Hidden Port consulting](/consulting/).

---

**Related guides:**
- [AWS GuardDuty Setup: Route Findings to Slack & Your SIEM](/posts/aws-guardduty-setup/) — getting findings in front of the right people
- [GuardDuty Suppression Rules: Cut Noise Without Going Blind](/posts/guardduty-suppression-rules/) — narrow rules for the noisy findings, and the ones never to suppress
- [AWS Incident Response Scenarios](/posts/aws-incident-response-scenarios/) — what to do once a finding turns out to be real
- [Leaked AWS Credentials: How Access Keys End Up for Sale](/posts/leaked-aws-credentials/) — the story behind most credential findings
- [Session Hijacking: How Stolen Cookies Bypass MFA](/posts/session-hijacking-mfa-bypass/) — why revoking sessions comes before resetting passwords
- [AWS GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/) — what the detection behind these findings costs
- [Amazon Inspector vs GuardDuty](/posts/amazon-inspector-vs-guardduty/) — the vulnerabilities that lead to these findings, and who finds them
