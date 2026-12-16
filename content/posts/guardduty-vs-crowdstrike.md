---
title: "GuardDuty vs CrowdStrike Falcon on AWS: What Each Detects (2026)"
date: 2026-12-16
lastmod: 2026-12-16
draft: false
description: "GuardDuty watches your AWS accounts; CrowdStrike Falcon watches your hosts. What each detects, where lateral movement inside a VPC falls between them, Windows coverage, pricing, and when you need both."
summary: "GuardDuty and CrowdStrike Falcon look at different layers: AWS API activity and network metadata versus what runs on each host. What each one detects, the lateral-movement gap inside a VPC, Windows and Linux coverage, pricing, and how to run them together without paying twice."
slug: "guardduty-vs-crowdstrike"
tags: ["aws", "guardduty", "crowdstrike", "edr", "threat-detection", "lateral-movement"]
keywords: ["guardduty vs crowdstrike", "crowdstrike falcon vs guardduty", "aws guardduty vs crowdstrike falcon", "guardduty lateral movement", "guardduty vs crowdstrike lateral movement detection", "guardduty edr", "falcon cloud security vs guardduty", "crowdstrike guardduty integration", "east-west traffic detection aws"]
categories: ["Cloud Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/guardduty-vs-crowdstrike/"
enable_comments: true
---

GuardDuty and CrowdStrike Falcon get compared as if they were two products doing the same job. Mostly they aren't. They look at different layers of an AWS environment, and the useful question is which layer you're missing.

**The short answer:**

- **GuardDuty** watches your **AWS accounts**: API calls in CloudTrail, VPC flow logs, DNS queries, and optionally process activity on Linux hosts and containers through its Runtime Monitoring agent. It's strongest at stolen credentials and AWS-level attacks.
- **CrowdStrike Falcon** watches your **hosts**: a sensor on each Windows or Linux machine records processes, logons and network connections. Falcon Cloud Security adds posture checks and cloud detection on top of that.
- **Most AWS teams that run Falcon keep GuardDuty.** Falcon even has a data connector to pull GuardDuty findings into its platform. What you avoid paying twice for is host runtime detection, not the AWS-level part.

*Checked against AWS and CrowdStrike documentation in December 2026.*

---

## Side by side

| | GuardDuty | CrowdStrike Falcon |
|---|---|---|
| Main view | AWS control plane and network metadata | Each host's processes, files, logons and connections |
| Data sources | CloudTrail, VPC flow logs, DNS logs, EKS audit logs, S3 data events, plus optional runtime agent | Falcon sensor on hosts; CloudTrail and other AWS sources for Falcon Cloud Security |
| Agent | Optional (Runtime Monitoring) | Required for host detection; agentless posture checks available |
| Host OS coverage | Runtime Monitoring: Linux distributions and Bottlerocket only | Windows, Linux, containers on ECS, EKS and Fargate |
| Stolen AWS credentials | Core strength | Through Falcon Cloud Security's CloudTrail analysis |
| Host-to-host movement in a VPC | Weak (see below) | Strong where both hosts run the sensor |
| Other clouds and on-premises | AWS only | Yes |
| Pricing | Usage-based, public, on the AWS bill | Endpoint bundles public per device; Falcon Cloud Security by quote |
| Setup | Turn it on per account and region, or org-wide | Deploy sensors everywhere, register accounts |

---

## What GuardDuty sees

GuardDuty's foundational data sources are CloudTrail management events, VPC flow logs and DNS logs. You don't deploy anything to get them. It flags things like:

- EC2 instance credentials used from outside AWS (`UnauthorizedAccess:IAM/InstanceCredentialExfiltration.OutsideAWS`) or from another AWS account (`...InsideAWS`)
- An instance talking to a known command-and-control server or mining pool
- API calls that don't match an identity's normal pattern, from Tor or from unusual locations

Protection plans add S3 data events, EKS audit logs, RDS logins, Lambda network activity and malware scanning of EBS volumes. **Runtime Monitoring** adds an agent on EKS, ECS (including Fargate) and EC2 that sees processes: reverse shells (`Execution:Runtime/ReverseShell`), privilege escalation, container escapes, and suspicious discovery commands (`Discovery:Runtime/SuspiciousCommand`).

**Extended Threat Detection** links related signals into a single Critical attack sequence finding. There are currently five: `AttackSequence:IAM/CompromisedCredentials`, `S3/CompromisedData`, `EKS/CompromisedCluster`, `ECS/CompromisedCluster` and `EC2/CompromisedInstanceGroup`.

Two limits matter for this comparison:

- **Runtime Monitoring is Linux-only.** AWS's verified list is Amazon Linux 2 and 2023, Ubuntu, Debian, Red Hat, Fedora, CentOS Stream, Oracle Linux, Rocky, Alma, SUSE and Bottlerocket. No Windows. On a Windows EC2 instance GuardDuty still sees the instance's network traffic and the AWS API calls made with its credentials, but nothing happening inside it.
- **Its network findings face outward.** More on this in the lateral movement section.

[GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) covers what each finding means and how to respond.

---

## What CrowdStrike Falcon sees

Falcon started as endpoint detection and response (EDR). The **Falcon sensor** runs on each host and records what happens there: which process started which, what it wrote to disk, which accounts logged on, what it connected to. CrowdStrike supports it on Windows Server 2016 to 2025, the major Linux distributions, and on AWS across EC2, ECS, EKS and Fargate. Check its current list against the exact distributions and kernels you run.

**Falcon Cloud Security** is the cloud product on top. CrowdStrike lists its parts as CSPM (posture), CWPP (workload protection), CIEM (cloud identity permissions), CDR (cloud detection and response) and ASPM (application security posture), with both agent and agentless options. Its cloud detection compares CloudTrail activity against a baseline for each customer, which overlaps with what GuardDuty does for API activity.

It also connects to the AWS services around it. CrowdStrike's marketplace lists connectors to bring **GuardDuty findings**, Security Hub findings, CloudTrail and VPC flow logs into the Falcon platform, and one to send Falcon detections out to Security Hub. So "Falcon or GuardDuty" is often really "where do both sets of findings end up."

---

## Lateral movement inside a VPC

This is the comparison people actually search for, so it's worth being precise. Lateral movement in AWS comes in two forms, and the two tools are good at opposite ones.

### Through the AWS control plane

An attacker on one instance takes its role credentials and uses them to reach other resources: reading S3 buckets, assuming roles in other accounts, launching instances. Nothing crosses the network between your hosts. It all happens through AWS APIs.

**GuardDuty is the better tool here.** It sees every one of those calls in CloudTrail, knows when instance credentials are used from somewhere other than that instance, and links a chain of them into `AttackSequence:IAM/CompromisedCredentials`. Falcon Cloud Security covers this through its own CloudTrail analysis. The Falcon sensor on the host alone doesn't, because the API calls happen in AWS, not on the host.

### Host to host

An attacker on one instance scans the private subnet, then connects to another instance over SSH, RDP or SMB, or exploits an internal service.

**GuardDuty is weak here.** Its network findings are written for outward traffic:

- `Recon:EC2/Portscan`: "An EC2 instance is performing outbound port scans to a remote host."
- `Behavior:EC2/NetworkPortUnusual`: "An EC2 instance is communicating with a remote host on an unusual server port."
- Port sweeps and denial-of-service findings refer to publicly routable addresses.

AWS's features page lists intra-VPC port scanning as an example of reconnaissance it can find, but no finding description says anything about traffic between private addresses. Runtime Monitoring helps on Linux hosts: it can catch the reverse shell, the discovery commands and the privilege escalation on the machine an attacker is moving from or to. No GuardDuty finding type is named for lateral movement itself.

**Falcon is stronger here, where it's installed.** With the sensor on both hosts, you see the connection leave one machine and the logon or process it creates on the other, with the full process tree on each side. Remote execution tools, credential dumping and pass-the-hash are the bread and butter of EDR. If you run Active Directory on EC2, CrowdStrike's identity protection runs on the domain controllers and is aimed at exactly the credential-based movement AD environments suffer from. The catch is coverage: a host without the sensor is a blind spot.

### Test it rather than trusting either vendor

Don't rely on a comparison page, this one included. In a sandbox account:

1. Run AWS's [amazon-guardduty-tester](https://github.com/awslabs/amazon-guardduty-tester), which generates real activity for GuardDuty to detect.
2. From one test instance, scan and then SSH to another in the same private subnet, and see which tool alerts and how quickly.
3. Use that instance's role credentials from your laptop, and do the same.

If neither tool alerts on step 2, you can still look for it yourself in VPC flow logs. Assuming a flow log table in Athena with the default fields, this finds private-to-private connections on admin ports:

```sql
SELECT srcaddr, dstaddr, dstport, count(*) AS flows
FROM vpc_flow_logs
WHERE action = 'ACCEPT'
  AND dstport IN (22, 3389, 445, 5985, 5986)
  AND srcaddr LIKE '10.%' AND dstaddr LIKE '10.%'
  AND from_unixtime("start") > now() - interval '1' day
GROUP BY srcaddr, dstaddr, dstport
ORDER BY flows DESC;
```

Adjust the address ranges to your VPCs. In most environments a handful of known pairs (bastion to app servers, CI runners to targets) explains almost everything, and a new pair is worth a look. Better still, make most of those connections impossible: security groups that only allow admin ports from a named source, and Session Manager instead of SSH. [SSM Session Manager setup](/posts/aws-securing-ec2-access-with-ssm/) shows how.

---

## Pricing

**GuardDuty** is usage-based and published. The foundational sources are priced by CloudTrail events and log volume. Runtime Monitoring is $1.50 per vCPU a month for the first 500 vCPUs and $0.75 for the next 4,500. A small environment costs tens of dollars a month. [GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/) has worked examples by size.

**CrowdStrike** publishes its endpoint bundles: Falcon Go at $59.99 per device per year (up to 100 devices), Falcon Pro at $99.99 and Falcon Enterprise at $184.99, with monthly options and a 15-day trial. **Falcon Cloud Security has no public price.** Its bundles (cloud detection and response, CNAPP, with or without containers) are by custom quote.

You don't need both runtime agents on the same host. If the Falcon sensor already runs on every instance, GuardDuty Runtime Monitoring on those instances mostly duplicates it. Keep GuardDuty's foundational detection, which costs little and covers the AWS layer Falcon's sensor can't see, and turn Runtime Monitoring off where Falcon runs. The reverse also holds: on Linux and container workloads with GuardDuty Runtime Monitoring, you may not need a second EDR unless a contract or policy requires one.

---

## Which do you need?

- **AWS only, mostly Linux and containers, no EDR today:** GuardDuty with Runtime Monitoring. It covers the AWS layer and the host layer for a usage-based price, with no new vendor. Add the flow log check above for east-west traffic.
- **Windows instances, or Active Directory on EC2:** GuardDuty can't see inside those hosts. You need an EDR there, and Falcon is one of the strongest. Keep GuardDuty for the AWS layer.
- **You already pay for Falcon on laptops:** extending the sensor to servers is usually the cheapest way to get host detection. Keep GuardDuty on, send its findings into Falcon or your SIEM, and skip GuardDuty Runtime Monitoring on hosts the sensor covers.
- **Several clouds or on-premises too:** a platform like Falcon Cloud Security gives you one view across them. GuardDuty is still a cheap, AWS-native layer underneath.
- **A customer questionnaire asks for "EDR on all servers":** check what the wording requires. GuardDuty Runtime Monitoring detects threats on Linux hosts but doesn't block them or isolate the host, and some reviewers will expect a named EDR product. [How to Answer a Customer Security Questionnaire When You Run on AWS](/posts/aws-security-questionnaire/) covers how to answer honestly.

---

## FAQ

**Is GuardDuty an EDR?**
Not in the usual sense. Runtime Monitoring gives it host-level detection on Linux, EKS and ECS, but it doesn't run on Windows, doesn't block anything, and has no built-in host isolation. It's a detection service; response is up to you, usually through EventBridge.

**Does GuardDuty detect lateral movement?**
Through AWS APIs, yes, and well: stolen instance credentials and chains of suspicious calls are its strength. Between hosts inside a VPC, its network findings are written for traffic to remote or public addresses. Runtime Monitoring catches some of the steps on Linux hosts. Test it in a sandbox before you rely on it.

**Can CrowdStrike Falcon replace GuardDuty?**
Falcon Cloud Security's CloudTrail-based detection overlaps with GuardDuty's foundational detection, so with the full cloud product it's possible. Most AWS teams keep GuardDuty anyway, because it's cheap and AWS-native, and Falcon can ingest its findings.

**Does CrowdStrike integrate with GuardDuty?**
Yes. CrowdStrike's marketplace lists an Amazon GuardDuty data connector that brings GuardDuty findings into the Falcon platform, plus connectors for Security Hub, CloudTrail and VPC flow logs.

---

> **Not sure which layer you're missing?** Working out what to run where, wiring GuardDuty and your EDR into one alert workflow, and testing that lateral movement actually raises an alert is what detection and incident response engineering covers. [See the details and book a free 30-minute call](/consulting/).

---

**Related guides:**
- [AWS GuardDuty Runtime Monitoring: Setup, Cost & When to Use It](/posts/aws-guardduty-runtime-monitoring/)
- [GuardDuty Finding Types Explained: What Each Alert Means & What to Do First](/posts/aws-guardduty-finding-types/)
- [GuardDuty Alternatives: AWS Threat Detection Tools Compared](/posts/aws-guardduty-alternatives/)
- [AWS GuardDuty Pricing Explained: What Drives the Bill & How to Cut It](/posts/aws-guardduty-pricing/)
- [GuardDuty vs Security Hub: Key Differences & When to Use Both](/posts/aws-guardduty-vs-security-hub/)
- [AWS Incident Response: 5 Scenarios & How to Contain Them](/posts/aws-incident-response-scenarios/)
