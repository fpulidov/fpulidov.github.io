---
title: "AWS GuardDuty Setup: Route Findings to Slack & Your SIEM in 10 Minutes"
aliases: ["/posts/aws-guardduty-setup-findings-siem-integration/"]
description: "Enable GuardDuty, filter noisy findings by severity, and wire EventBridge alerts to Slack or your SIEM — with Terraform and Console steps. Includes which finding types actually need your attention."
summary: "Enable GuardDuty, filter noisy findings by severity, and wire EventBridge alerts to Slack or your SIEM — with Terraform and Console steps."
date: 2025-06-24
lastmod: 2026-12-01
tags: ["AWS", "Security", "GuardDuty", "SIEM", "Threat Detection"]
keywords: ["aws guardduty setup", "guardduty eventbridge", "guardduty siem integration", "guardduty findings", "guardduty slack alerts", "amazon guardduty configuration", "aws threat detection", "guardduty terraform"]
canonicalURL: "https://thehiddenport.dev/posts/aws-guardduty-setup/"
enable_comments: true
---

Turning GuardDuty on takes one click. Getting it to tell the right person about the right finding takes a bit more. Most accounts I review have it enabled, with nobody watching the findings: they sit in the console until someone happens to look.

By the end of this guide you'll have:

- GuardDuty enabled in every region (and every account, if you use AWS Organizations)
- **High and Critical findings posted to Slack** within about five minutes of detection
- **Every finding sent to your SIEM** or an S3 bucket for retention and search
- A way to test the whole pipeline without waiting for a real attack

Each step has the Console path and the Terraform. *Updated December 2026.*

---

## Step 1: Enable GuardDuty

**Console:** open the [GuardDuty console](https://console.aws.amazon.com/guardduty/), choose **Get started**, then **Enable GuardDuty**. That turns on the foundational detection (CloudTrail management events, VPC Flow Logs, DNS logs) plus a 30-day free trial.

GuardDuty is **regional**. Enable it in every region, including the ones you don't use. An attacker with a stolen key will happily launch crypto-mining instances in a region nobody's watching.

**Terraform** (per region):

```hcl
resource "aws_guardduty_detector" "main" {
  enable                       = true
  finding_publishing_frequency = "FIFTEEN_MINUTES" # see Step 2
}

# Optional protection plans: enable the ones you need, one resource each.
resource "aws_guardduty_detector_feature" "s3" {
  detector_id = aws_guardduty_detector.main.id
  name        = "S3_DATA_EVENTS"
  status      = "ENABLED"
}
```

The other feature names are `EKS_AUDIT_LOGS`, `EBS_MALWARE_PROTECTION`, `RDS_LOGIN_EVENTS`, `LAMBDA_NETWORK_LOGS`, and `RUNTIME_MONITORING`. Each adds coverage and cost. [AWS GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/) shows what each one adds to the bill, so turn on what matches your workloads rather than everything.

### Multi-account: use a delegated administrator

If you have more than one account, don't enable GuardDuty account by account. Pick a security account as the **delegated administrator** and let it auto-enable every member:

```hcl
# Run in the Organizations management account (per region)
resource "aws_guardduty_organization_admin_account" "this" {
  admin_account_id = "111111111111" # your security account
}

# Run in the delegated admin account (per region)
resource "aws_guardduty_organization_configuration" "this" {
  detector_id                      = aws_guardduty_detector.main.id
  auto_enable_organization_members = "ALL"
}
```

With this in place, findings from every member account show up in the admin account. Build the alerting below **in the admin account only**: one pipeline for the whole organization.

## Step 2: Fix the notification frequency

This is the setting almost everyone misses. GuardDuty sends a **new** finding to EventBridge within about five minutes. But when the same activity keeps happening, the **updates** to that finding are batched, and the default batch interval is **six hours**.

So an attacker who keeps hammering your instance after the first alert generates no new events for up to six hours. Set it to 15 minutes:

- **Console:** GuardDuty → **Settings** → **Findings export options** → frequency for updated findings → **15 minutes**
- **Terraform:** `finding_publishing_frequency = "FIFTEEN_MINUTES"` on the detector (shown above)

In an organization, only the delegated administrator can change this, and the setting applies to all members.

## Step 3: Create an EventBridge rule for high-severity findings

GuardDuty publishes every finding to EventBridge in the region where it was found. You don't want all of them in Slack: Low findings like port probes against a public instance fire constantly and train your team to ignore the channel.

GuardDuty severity is a number:

| Severity | Range | What to do |
|---|---|---|
| Low | 1.0–3.9 | Review weekly; tune with suppression rules |
| Medium | 4.0–6.9 | Review same day |
| High | 7.0–8.9 | Alert now |
| Critical | 9.0–10.0 | Alert now (attack sequences) |

This event pattern matches High and Critical:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7] }]
  }
}
```

**Console:** EventBridge → **Rules** → **Create rule** → *Rule with an event pattern* → choose *Custom pattern (JSON editor)* and paste the pattern above. You'll pick the target in Step 4.

**Terraform:**

```hcl
resource "aws_cloudwatch_event_rule" "guardduty_high" {
  name        = "guardduty-high-severity"
  description = "GuardDuty findings with severity 7.0 or higher"

  event_pattern = jsonencode({
    source        = ["aws.guardduty"]
    "detail-type" = ["GuardDuty Finding"]
    detail = {
      severity = [{ numeric = [">=", 7] }]
    }
  })
}
```

Severity alone isn't the whole story: a few Low findings deserve a look the same day (root account usage, CloudTrail logging disabled). [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) covers which ones and what to do first for each.

Want Medium findings in a quieter channel? Add a second rule with `"severity": [{ "numeric": [">=", 4, "<", 7] }]` and point it at a different topic.

## Step 4: Send the alerts to Slack

The cleanest path is **Amazon Q Developer in chat applications** (the service formerly called AWS Chatbot). It subscribes to an SNS topic and posts GuardDuty findings to Slack as formatted messages, with no Lambda to maintain.

The flow is: **EventBridge rule → SNS topic → Amazon Q Developer → Slack channel**.

### 4a. Create the SNS topic

```hcl
resource "aws_sns_topic" "guardduty_alerts" {
  name = "guardduty-alerts"
}

# Let EventBridge publish to the topic
resource "aws_sns_topic_policy" "guardduty_alerts" {
  arn = aws_sns_topic.guardduty_alerts.arn
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "AllowEventBridgePublish"
      Effect    = "Allow"
      Principal = { Service = "events.amazonaws.com" }
      Action    = "sns:Publish"
      Resource  = aws_sns_topic.guardduty_alerts.arn
      Condition = {
        ArnEquals = { "aws:SourceArn" = aws_cloudwatch_event_rule.guardduty_high.arn }
      }
    }]
  })
}

resource "aws_cloudwatch_event_target" "guardduty_to_sns" {
  rule = aws_cloudwatch_event_rule.guardduty_high.name
  arn  = aws_sns_topic.guardduty_alerts.arn
}
```

If you encrypt the topic with KMS, use a **customer-managed key** whose key policy lets `events.amazonaws.com` call `kms:GenerateDataKey` and `kms:Decrypt`. The AWS-managed `aws/sns` key won't work, and the failure is silent: the rule matches, and nothing arrives.

### 4b. Connect Slack (one-time, in the Console)

1. Open **Amazon Q Developer in chat applications** in the AWS Console.
2. Under *Configure a chat client*, choose **Slack** and approve the access request in Slack. This authorizes your workspace once; it can't be done from Terraform.
3. Note the **workspace ID** shown after authorization, and get the **channel ID** from Slack (open the channel details, it's at the bottom).
4. For a private channel, invite the AWS app into the channel first.

### 4c. Create the channel configuration

You can do this in the Console (*Configure new channel* → pick the channel → add the SNS topic under *Notifications*) or in Terraform:

```hcl
resource "aws_iam_role" "chatbot" {
  name = "guardduty-slack-notifications"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "chatbot.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_chatbot_slack_channel_configuration" "security" {
  configuration_name    = "guardduty-alerts"
  iam_role_arn          = aws_iam_role.chatbot.arn
  slack_team_id         = "T0123ABCDEF" # workspace ID from step 4b
  slack_channel_id      = "C0123ABCDEF" # your #security-alerts channel
  sns_topic_arns        = [aws_sns_topic.guardduty_alerts.arn]
  guardrail_policy_arns = ["arn:aws:iam::aws:policy/ReadOnlyAccess"]
  logging_level         = "ERROR"
}
```

The role has no permissions attached and the guardrail is read-only, so the channel gets notifications and nobody can run AWS commands from Slack through it.

**No Slack?** Subscribe an email address or a PagerDuty/Opsgenie endpoint to the same SNS topic. For email, raw event JSON is hard to read: add a separate rule target with an [input transformer](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-transform-target-input.html) that pulls out `$.detail.type`, `$.detail.severity`, `$.detail.accountId`, and `$.detail.region` into one line. Don't put a transformer on the Slack topic: Amazon Q Developer needs the original event to format it.

## Step 5: Test it with a sample finding

Don't wait for a real incident to find out the pipeline is broken. GuardDuty can generate sample findings, and they flow through EventBridge like real ones.

Generate **one** high-severity sample, not the full set. Running `create-sample-findings` without `--finding-types` creates one sample of every finding type and will flood your Slack channel.

```bash
DETECTOR_ID=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)

aws guardduty create-sample-findings \
  --detector-id "$DETECTOR_ID" \
  --finding-types 'CryptoCurrency:EC2/BitcoinTool.B!DNS'
```

Use single quotes around the finding type: in an interactive bash shell, the `!` inside double quotes triggers history expansion and the command fails.

Within about five minutes, the finding should appear in Slack (its details flag it as a sample). If it doesn't, check in this order:

1. **EventBridge → Rules → your rule → Monitoring**: did `MatchedEvents` go up? If not, check the region and the pattern.
2. **`FailedInvocations`** on the same rule: if it went up, it's the SNS topic policy or KMS key policy.
3. **SNS topic → Monitoring**: messages published but nothing in Slack means the channel configuration (wrong topic, or the app isn't in a private channel).

Archive the sample finding afterwards so it doesn't skew your counts.

## Step 6: Send every finding to your SIEM

Slack is for the findings that need a human now. Your SIEM (or at least S3) should get **everything**, including Low findings, for retention, correlation, and investigations. Pick one of three routes:

**Option A: native export to S3.** GuardDuty → **Settings** → **Findings export options** → choose an S3 bucket and a KMS key (both required). New findings are exported within about five minutes, and updates follow the frequency from Step 2. Splunk, Microsoft Sentinel, Datadog, and Elastic can all read findings from S3, and the bucket doubles as long-term storage, which matters because GuardDuty itself keeps findings for only 90 days. This is configured per region; in an organization, set it up in the delegated admin account.

**Option B: EventBridge → Amazon Data Firehose.** Create a second rule with no severity filter:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"]
}
```

Point it at a Firehose stream that delivers to Splunk HEC, an HTTP endpoint, OpenSearch, or S3. Use this when your SIEM wants a push feed rather than reading a bucket.

**Option C: through Security Hub.** If you already run Security Hub and your SIEM ingests from it, GuardDuty findings flow there automatically once both are enabled. One integration covers GuardDuty, Inspector, and your posture findings. [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) explains how the two fit together.

For most small teams, Option A plus the Slack rule is enough.

## Multi-region: one rule per region

EventBridge rules are regional, and GuardDuty findings land in the region where the activity happened. A rule in `eu-west-1` won't see a finding from `ap-southeast-1`.

Two ways to handle it:

- **Deploy the rule, topic, and target in every region**: in Terraform, a module with one provider alias per region. Simple, but you'll have one SNS topic per region feeding the Slack channel configuration.
- **Forward to a home region**: in each region, a rule matching all GuardDuty findings that targets your home region's default event bus. Then the severity rule, Slack, and SIEM routes live in one place.

Either way, run the sample-finding test in a second region to confirm it arrives.

## Keep the channel quiet without going blind

Once alerts are flowing, you'll find findings that are expected in your environment: a vulnerability scanner that trips port-probe findings, a known partner IP. Handle them with **suppression rules** (GuardDuty → *Findings* → filter → *Save as suppression rule*), not by editing the EventBridge pattern.

Suppressed findings are archived automatically and **not sent to EventBridge**, so they stay out of Slack *and* out of your SIEM export. Keep suppression rules narrow (specific finding type plus a specific resource or IP), never a whole finding type across the account. [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) covers which findings are usually noise and how to tune them safely.

## Setup checklist

- [ ] GuardDuty enabled in every region (delegated admin with auto-enable, if you use Organizations)
- [ ] Updated-findings frequency set to 15 minutes
- [ ] EventBridge rule for severity ≥ 7 → SNS → Slack
- [ ] All findings exported to S3 or your SIEM
- [ ] Sample finding tested end to end, in more than one region
- [ ] Usage page checked after the first week, before the free trial ends

That last one matters. GuardDuty's cost scales with your log volume, and the first bill surprises people. The **Usage** page in the GuardDuty console shows the estimated monthly cost per data source during the trial. [GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/) covers what drives each line and how to cut it.

> **Want this deployed across your organization without the trial and error?** Setting up GuardDuty and Security Hub with severity routing, Slack and SIEM delivery, and tuned suppression rules is one of the things I do for small teams. [Book a free 30-minute call](/consulting/) and we'll look at your setup.

---

**Related guides:**
- [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) — what each alert means and what to do first when one lands in Slack
- [GuardDuty Suppression Rules: Cut Noise Without Going Blind](/posts/guardduty-suppression-rules/) — narrow rules for the noisy findings before they flood the channel
- [AWS GuardDuty Pricing Explained](/posts/aws-guardduty-pricing/) — every billing line, a worked example, and the levers that cut the bill
- [AWS Incident Response Scenarios](/posts/aws-incident-response-scenarios/) — what to do when a high-severity GuardDuty finding lands: containment for the 5 most common AWS incidents
- [GuardDuty vs Security Hub: What Each Does and When You Need Both](/posts/aws-guardduty-vs-security-hub/) — how GuardDuty fits alongside Security Hub in your stack
- [CloudTrail Log Analysis: How to Find Who Did What](/posts/aws-cloudtrail-log-analysis/) — dig deeper into the events behind GuardDuty findings
- [AWS Security Monitoring Without the Enterprise Price Tag](/posts/affordable-aws-security-monitoring/) — build a full monitoring stack around GuardDuty on any budget
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/) — prevent the actions GuardDuty would otherwise detect
- [Detect AWS IAM Privilege Escalation with CloudTrail](/posts/aws-detecting-privilege-escalation/) — targeted detection for IAM escalation patterns
- [Secrets Manager Now Sends Events to EventBridge](/posts/aws-secrets-manager-eventbridge-notifications/) — same EventBridge pattern for secret rotation alerts
- [I Investigated a Real Phishing Attack — Here's the Full Kill Chain](/posts/real-world-phishing-incident-response/) — what happens when email compromise reaches the endpoint
- [Credential Exposure Monitoring](/monitoring/) — the early-warning layer: spot leaked credentials and sessions before GuardDuty ever sees them used
