---
title: "GuardDuty Suppression Rules: Cut Noise Without Going Blind"
date: 2026-12-23
lastmod: 2026-12-23
draft: false
description: "Copy-paste GuardDuty suppression rules for port probes, bastions, scanners, VPN egress and CI/CD, what each rule hides from you, and the findings you should never suppress."
summary: "A practical guide to Amazon GuardDuty suppression rules: what a suppressed finding stops doing, when to suppress versus route or use a trusted list, ready-to-use rules with the CLI and Terraform for the common noisy findings, the findings never to suppress, and how to review your rules so they don't rot."
slug: "guardduty-suppression-rules"
tags: ["AWS", "GuardDuty", "Threat Detection", "Security Monitoring", "Detection Engineering"]
keywords: ["guardduty suppression rules", "guardduty suppression rule examples", "guardduty suppress findings", "guardduty filter create-filter", "guardduty archive findings", "guardduty trusted ip list", "reduce guardduty noise", "guardduty false positives", "aws_guardduty_filter terraform", "guardduty PortProbeUnprotectedPort suppress"]
categories: ["AWS Security"]
author: "Javier Pulido"
canonicalURL: "https://thehiddenport.dev/posts/guardduty-suppression-rules/"
enable_comments: true
---

**Short answer:** a GuardDuty suppression rule is a saved filter with the action `ARCHIVE`. Any new finding that matches it is archived the moment it's created, so it never reaches Security Hub, EventBridge, your S3 export or Detective, and GuardDuty stops using it as a signal for attack sequences. That makes suppression the right tool for findings you fully expect and can pin to a specific resource or IP, and the wrong tool for anything you'd merely rather not see. For everything else, route by severity instead of suppressing.

Most GuardDuty noise comes from the same few places: internet scanners probing public instances, password guessing against SSH, your own scanners and pentesters, staff working through a VPN, and pipelines whose behaviour looks unusual to the IAM anomaly models. This guide gives you a narrow rule for each, shows what each rule hides, and lists the findings you should leave alone.

If you're still decoding what a finding name means, start with [GuardDuty finding types explained](/posts/aws-guardduty-finding-types/) and come back here to tune.

---

## What a suppression rule actually does

A suppression rule is a GuardDuty filter saved with `action = ARCHIVE`. Findings that match it:

- **Are archived on arrival**, and kept for 90 days. You can still see them under the *Archived* view, or with `list-findings` and `service.archived = true`.
- **Aren't sent to Security Hub, Amazon S3, Amazon Detective or EventBridge.** In practice, your Slack alerts, your SIEM and your ticketing never see them.
- **Aren't used as signals for attack sequences.** GuardDuty's Extended Threat Detection correlates individual findings into Critical attack-sequence findings. A finding archived by a rule is left out of that correlation, so an over-broad rule can stop an attack sequence from ever forming. Findings you archive by hand still count.
- **Don't start a Malware Protection for EC2 scan**, if you rely on GuardDuty-initiated scans.

Four practical limits:

- **Admin only.** In a multi-account setup, only the GuardDuty administrator account can create suppression rules, and they apply to every member account. A careless rule there is careless everywhere.
- **Per Region.** Rules belong to a detector, and detectors are regional. A rule in `eu-west-1` does nothing in `us-east-1`.
- **100 filters per account per Region**, and the quota can't be raised. Saved filters count, so don't spend them on one-off investigations.
- **Ordered by rank.** Each filter has a rank from 1 to 100, which sets its position in the list and the order in which filters are applied.

Suppression also doesn't make GuardDuty cheaper. You pay for the data GuardDuty analyses, not for the findings it raises, so archiving findings leaves the bill unchanged. If cost is the problem, see [GuardDuty pricing explained](/posts/aws-guardduty-pricing/).

---

## Suppress, trust or route?

GuardDuty gives you three ways to deal with a noisy finding. They hide very different amounts:

| | Suppression rule | Trusted IP / entity list | EventBridge routing |
|---|---|---|---|
| **What it does** | Archives matching findings on arrival | GuardDuty doesn't generate findings for those public IPs or domains at all | Sends findings to different places by severity or type |
| **Granularity** | Finding type plus up to 50 attributes (instance, tag, port, IP, principal…) | One list of IPs or domains, for all CloudTrail and VPC Flow Logs findings (entity lists: DNS findings too) | Any field in the event |
| **Finding still exists?** | Yes, archived for 90 days | No | Yes, active |
| **Feeds attack sequences?** | No | There's no finding to feed them | Yes |
| **Limit** | 100 filters per Region | One trusted IP list and one trusted entity list per Region | EventBridge rule quotas |
| **Use it for** | Expected activity you can pin to a resource, tag or IP | Public addresses you fully own, such as your office egress | Everything else: page on High, review Low |

**Routing should be your default.** Most "noise" is a Low-severity finding that nobody should be woken up for but somebody should glance at weekly. Send it to a review channel or your SIEM, not to the bin. Suppress only when you can say exactly why the activity is expected and exactly where it comes from.

**Trusted lists are the bluntest tool.** An address on the trusted IP list is ignored for CloudTrail and VPC Flow Logs findings of every type, and an address on the trusted entity list also for DNS findings. If that address is ever compromised, GuardDuty won't tell you. Only list public addresses you control end to end, such as your own office or VPN egress, never a vendor's range. In a multi-account setup only the administrator can manage lists, and they apply to member accounts automatically.

---

## Before you write a rule: three questions

1. **Is this activity expected, and can I name what causes it?** "Port scans against the public web servers" passes. "We get a lot of these" doesn't.
2. **Can I pin it to something narrow?** A finding type plus an instance tag, an image ID, a port or a source IP. A rule on finding type alone suppresses that finding everywhere, including on the instance an attacker just landed on.
3. **What would a real attack with these same attributes look like?** If the answer is "identical", don't suppress. Route it to review instead.

Then check what the rule would have matched before you save it. `list-findings` takes the same criteria format as a suppression rule, so you can test it against your existing findings first:

```bash
DETECTOR=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)

aws guardduty list-findings \
  --detector-id "$DETECTOR" \
  --finding-criteria file://criteria.json
```

If it returns findings you didn't expect, narrow the criteria before you go on. One catch: some fields, including the probed port used in rule 1, only work in suppression rules created through the API or CLI. `list-findings` doesn't support them, so test without that condition and read the ports in the results.

---

## The rules

Each rule below is a criteria file plus one `create-filter` command, run in the GuardDuty administrator account, in each Region you use. The pattern is always the same:

```bash
aws guardduty create-filter \
  --detector-id "$DETECTOR" \
  --name <rule-name> \
  --description "<why this is expected, owner, review date>" \
  --action ARCHIVE \
  --rank 1 \
  --finding-criteria file://criteria.json
```

Put the reason, the owner and a review date in `--description` (up to 512 characters). Six months from now that's the only record of why the rule exists.

### 1. Port probes against instances that are meant to be public

**Finding:** `Recon:EC2/PortProbeUnprotectedPort` (Low).
**Why it's noise:** anything with a public IP is probed constantly. On a web server or load-balanced instance that's meant to be reachable, the finding tells you nothing new.

GuardDuty never raises this finding for ports 80 and 443, so on a web server it always means some *other* port is open. That's worth knowing, so don't suppress by tag alone. Tag the instances that are deliberately internet-facing, and name the port you meant to expose:

```json
{
  "Criterion": {
    "type": { "Equals": ["Recon:EC2/PortProbeUnprotectedPort"] },
    "resource.instanceDetails.tags.value": { "Equals": ["public-web"] },
    "service.action.portProbeAction.portProbeDetails.localPortDetails.port": { "Equals": ["8443"] }
  }
}
```

**What it hides:** probes against port 8443 on those instances. If someone opens SSH or a database port on the same instance, a finding for that port alone still reaches you. One finding can list several probed ports, and AWS doesn't document how the filter treats a mix, so read what the rule archives in its first few weeks.

**Never add ports 9200 or 9300.** They're used by Elasticsearch, and GuardDuty raises the severity to High for them, because an open search cluster is a data breach waiting to happen. If the open port wasn't deliberate, close it instead of writing a rule.

### 2. SSH brute force against a bastion

**Finding:** `UnauthorizedAccess:EC2/SSHBruteForce` (Low when your instance is the target).
**Why it's noise:** a bastion with port 22 open will be guessed at all day.

```json
{
  "Criterion": {
    "type": { "Equals": ["UnauthorizedAccess:EC2/SSHBruteForce"] },
    "service.resourceRole": { "Equals": ["TARGET"] },
    "resource.instanceDetails.tags.value": { "Equals": ["bastion"] }
  }
}
```

**The line that matters is `service.resourceRole = TARGET`.** The same finding type with the role `ACTOR` means *your* instance is brute-forcing someone else, which is a compromise. A rule without the role suppresses both.

**Better fix:** close port 22 and connect with [SSM Session Manager](/posts/aws-securing-ec2-access-with-ssm/). There's nothing left to brute-force, the findings stop by themselves, and you don't spend a filter on them.

### 3. Your own vulnerability scanner

**Finding:** `Recon:EC2/Portscan` (Medium), raised when one of *your* instances port-scans other hosts.
**Why it's noise:** that's exactly what a scanner instance does.

Pin it to the scanner's image or a dedicated tag:

```json
{
  "Criterion": {
    "type": { "Equals": ["Recon:EC2/Portscan"] },
    "resource.instanceDetails.imageId": { "Equals": ["ami-0123456789abcdef0"] }
  }
}
```

**What it hides:** port scans from instances launched from that image. If the scanner image is rebuilt, update the rule, or tag-match instead. Don't use the instance ID alone, because scanners are often replaced.

### 4. Instance credentials used through your VPN or on-prem egress

**Finding:** `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` (High).
**Why it can be noise:** this finding means credentials issued to an EC2 instance were used from an IP outside AWS. If your traffic leaves through an on-prem gateway, Outposts or a VPN, the "outside" IP can be your own. This is the example AWS itself gives.

```json
{
  "Criterion": {
    "type": { "Equals": ["UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS"] },
    "service.action.awsApiCallAction.remoteIpDetails.ipAddressV4": { "Equals": ["198.51.100.6"] }
  }
}
```

**What it hides:** only calls from that exact egress IP. Never suppress this finding type without the IP condition: everywhere else, it's one of the clearest signs of stolen credentials GuardDuty has. Before you write this rule, confirm the IP in the finding really is yours. You may not need it for long, either: GuardDuty learns a remote host it keeps seeing and stops raising this finding for it.

### 5. CI/CD pipelines and automation

**Findings:** the IAM anomaly family, such as `Discovery:IAMUser/AnomalousBehavior`, `Persistence:IAMUser/AnomalousBehavior` or `PrivilegeEscalation:IAMUser/AnomalousBehavior`.
**Why they fire:** GuardDuty learns what's normal for each principal. A new pipeline, a big Terraform change or a migration script making calls that principal has never made looks exactly like an attacker exploring.

This is the one to be most careful with. A stolen CI credential behaves just like your pipeline, so **never suppress on the principal alone**. Only write a rule when you can add a second condition an attacker can't easily reproduce, such as the fixed egress IP of a self-hosted runner:

```json
{
  "Criterion": {
    "type": { "Equals": ["Discovery:IAMUser/AnomalousBehavior"] },
    "resource.accessKeyDetails.userName": { "Equals": ["ci-deploy"] },
    "service.action.awsApiCallAction.remoteIpDetails.ipAddressV4": { "Equals": ["203.0.113.25"] }
  }
}
```

If your runners have no fixed IP, for example GitHub-hosted runners, don't suppress at all. Route these findings to a review channel instead. Anomaly findings tend to quieten down as GuardDuty learns the new baseline, and a short-lived spike after a big change is easier to read than to suppress. Moving the pipeline from long-lived keys to [OIDC and temporary credentials](/posts/aws-temporary-credentials-security/) makes a stolen CI credential much less useful too.

### 6. Penetration tests: archive by hand, or use a rule with an end date

**Findings:** `PenTest:IAMUser/KaliLinux` and the other `PenTest:` findings, plus whatever the testers trigger.

Don't create a permanent rule for a pentest. Either archive the findings by hand after the test (they still count toward attack sequences), or create a rule scoped to the testers' source IP with the end date in the description, and delete it the day the test ends. A pentest is also a free check that your alerting works, so consider leaving the findings live.

### The same rule in Terraform

If the rest of your GuardDuty setup is in Terraform, keep the rules there too, so each one gets a pull request and a reviewer:

```hcl
resource "aws_guardduty_filter" "bastion_ssh_bruteforce" {
  name        = "bastion-ssh-bruteforce"
  description = "Bastion SSH is internet-facing by design. Owner: platform. Review: 2027-06."
  detector_id = aws_guardduty_detector.this.id
  action      = "ARCHIVE"
  rank        = 1

  finding_criteria {
    criterion {
      field  = "type"
      equals = ["UnauthorizedAccess:EC2/SSHBruteForce"]
    }
    criterion {
      field  = "service.resourceRole"
      equals = ["TARGET"]
    }
    criterion {
      field  = "resource.instanceDetails.tags.value"
      equals = ["bastion"]
    }
  }
}
```

Run it against the administrator account's detector, with one provider per Region you use.

---

## Findings you should never suppress

Route these somewhere a person will see them quickly. None of them is ever "expected" in a way you can safely pin down:

- **`Policy:IAMUser/RootCredentialUsage`**: the root user is being used. If that's legitimate, it should be rare enough to read every time.
- **`Stealth:IAMUser/CloudTrailLoggingDisabled`** and anything else that turns off logging or detection.
- **`CryptoCurrency:`**, **`Backdoor:`** and **`Trojan:`** findings: the resource is probably already compromised.
- **`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.*`** without an IP condition (rule 4 above).
- **Any brute-force or scan finding where your resource is the `ACTOR`**: your instance is attacking someone else.
- **Attack sequence findings** (`AttackSequence:`): these are GuardDuty's highest-confidence, Critical-severity signals.
- **Anything selected by severity alone.** A rule like "archive everything Low" hides several of the findings in [this list of Low-severity findings to treat as urgent](/posts/aws-guardduty-finding-types/#low-severity-high-priority-findings-to-treat-as-urgent-anyway).

---

## Route the rest by severity

For everything you don't suppress, split the flow with EventBridge. One rule sends High and Critical findings (severity 7 and above) to whatever pages a person:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7] }]
  }
}
```

A second rule, with `"numeric": [">=", 4, "<", 7]`, sends Medium findings to a channel someone reads daily. Low findings go to your SIEM or Security Hub for a weekly review. The [GuardDuty setup guide](/posts/aws-guardduty-setup/) covers wiring these targets to Slack and a SIEM.

This is what makes suppression rare. Once Low findings don't interrupt anyone, most of the pressure to suppress them disappears.

---

## Keep the rules from rotting

Suppression rules are easy to add and easy to forget. Every quarter, or whenever someone leaves the team:

1. **List every rule in every Region:**

```bash
for region in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  det=$(aws guardduty list-detectors --region "$region" --query 'DetectorIds[0]' --output text)
  [ "$det" = "None" ] && continue
  for f in $(aws guardduty list-filters --region "$region" --detector-id "$det" --query 'FilterNames[]' --output text); do
    aws guardduty get-filter --region "$region" --detector-id "$det" --filter-name "$f" \
      --query '{Name:Name,Action:Action,Rank:Rank,Description:Description}' --output json
  done
done
```

2. **Check each rule still matches something that exists.** Is the bastion still there? Is that still your VPN's egress IP? A rule pointing at an IP you no longer own now hides someone else's traffic.
3. **Look at what each rule archived.** Run `list-findings` with the rule's criteria plus `"service.archived": { "Equals": ["true"] }`, and read a sample. If anything in there surprises you, the rule is too broad.
4. **Delete rules nobody can explain.** If the description doesn't say why the rule exists and nobody remembers, it goes.

Deleting a rule only changes what happens to new findings. Findings it already archived stay archived until you unarchive them.

> **Is GuardDuty drowning your team in alerts, or so quiet you've stopped trusting it?** Reviewing your suppression rules, trusted lists and finding routing across all your accounts and Regions is a focused, fixed-scope piece of work, agreed up front. [See the details and book a free 30-minute call](/consulting/).

---

## FAQ

### What's the difference between archiving a finding and suppressing it?

Archiving is something you do to an existing finding, by hand. A suppression rule archives every *new* matching finding automatically, before it's sent anywhere. Both end up in the Archived view, but findings archived by hand still count as signals for attack sequences, and findings archived by a rule don't.

### Do suppressed findings still count toward attack sequences?

No. Findings archived by a suppression rule aren't used as signals for GuardDuty's attack sequences, although findings you archive by hand are. That's the main reason to keep suppression rules narrow.

### Can member accounts create their own suppression rules?

No. In a multi-account setup, only the GuardDuty administrator account can create suppression rules and manage trusted and threat lists. Both apply to all member accounts.

### Do suppression rules reduce the GuardDuty bill?

No. GuardDuty charges for the data it analyses (events, logs and runtime activity), not for findings. Suppression changes what you see, not what you pay.

### How many suppression rules can I have?

Up to 100 saved filters per account per Region, and the quota can't be raised. Suppression rules are saved filters, so plan on fewer, narrower rules rather than one per incident.

### Should I use a trusted IP list instead of a suppression rule?

Only for public addresses you control end to end, such as your office or VPN egress. A trusted IP stops GuardDuty from generating CloudTrail and VPC Flow Logs findings for that address entirely, for every finding type, so it hides far more than a suppression rule scoped to one finding.

---

**Related guides:**
- [GuardDuty Finding Types Explained: What Each Alert Means & What to Do First](/posts/aws-guardduty-finding-types/)
- [AWS GuardDuty Setup: Route Findings to Slack & Your SIEM in 10 Minutes](/posts/aws-guardduty-setup/)
- [AWS GuardDuty Pricing Explained: What Drives the Bill & How to Cut It](/posts/aws-guardduty-pricing/)
- [AWS GuardDuty Runtime Monitoring: Setup, Cost & When to Use It](/posts/aws-guardduty-runtime-monitoring/)
- [GuardDuty vs Security Hub: Key Differences & When to Use Both](/posts/aws-guardduty-vs-security-hub/)
- [AWS SSM Session Manager Setup: Access EC2 Without SSH](/posts/aws-securing-ec2-access-with-ssm/)
