---
title: "AWS GuardDuty Setup: Route Findings to Slack & Your SIEM in 10 Minutes"
aliases: ["/posts/aws-guardduty-setup-findings-siem-integration/"]
description: "Enable GuardDuty, filter noisy findings by severity, and wire EventBridge alerts to Slack or your SIEM — with Terraform and Console steps. Includes which finding types actually need your attention."
summary: "Enable GuardDuty, filter noisy findings by severity, and wire EventBridge alerts to Slack or your SIEM — with Terraform and Console steps."
date: 2025-06-24
tags: ["AWS", "Security", "GuardDuty", "SIEM", "Threat Detection"]
keywords: ["aws guardduty setup", "guardduty eventbridge", "guardduty siem integration", "guardduty findings", "guardduty slack alerts", "amazon guardduty configuration", "aws threat detection", "guardduty terraform"]
canonicalURL: "https://thehiddenport.dev/posts/aws-guardduty-setup/"
enable_comments: true
---

Amazon GuardDuty is a threat detection service that continuously monitors your AWS accounts and workloads for malicious activity and delivers detailed security findings for visibility and remediation. In this guide, we'll walk through setting up GuardDuty, understanding its findings, and integrating it with SIEM solutions to enhance your security posture.

## Enabling GuardDuty

To start using GuardDuty:

1. **Access the GuardDuty Console**: Navigate to the [Amazon GuardDuty console](https://console.aws.amazon.com/guardduty/).
2. **Enable GuardDuty**: Click on "Get started" and then "Enable GuardDuty" for your desired region. GuardDuty is a regional service, so you'll need to enable it in each region you want to monitor.
3. **Multi-Account Setup**: If you're using AWS Organizations, you can designate a GuardDuty administrator account to manage GuardDuty across multiple accounts. This setup allows centralized management of findings and configurations. 

## Understanding GuardDuty Findings

Once enabled, GuardDuty analyzes various data sources, including VPC Flow Logs, AWS CloudTrail event logs, and DNS logs, to identify unexpected and potentially unauthorized or malicious activity within your AWS environment.

### Types of Findings

GuardDuty findings are categorized into several types, such as:

- **Reconnaissance**: Activities like port scanning or probing.
- **Unauthorized Access**: Attempts to access AWS resources without proper permissions.
- **Malware**: Detection of known malware signatures or behaviors.
- **Data Exfiltration**: Unusual data transfers that may indicate data theft.

Each finding includes details like the affected resource, the nature of the threat, and its severity level (Low, Medium, High, or Critical for attack sequences). [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) decodes the finding names and covers what to do first for the ones you'll actually see.

### Viewing Findings

You can view and manage your GuardDuty findings:

- **Console**: Navigate to the "Findings" section in the GuardDuty console.
- **AWS CLI**: Use commands like `aws guardduty list-findings` and `aws guardduty get-findings`.
- **API**: Integrate with your applications using the GuardDuty API.

## Generating Sample Findings

To familiarize yourself with GuardDuty findings and test your alerting mechanisms, you can generate sample findings:

- **Console**: In the GuardDuty console, go to "Settings" and select "Generate sample findings."
- **AWS CLI**: Use the command:
```bash
  aws guardduty create-sample-findings --detector-id <detector-id>
```

These sample findings simulate various threat scenarios and are clearly marked as samples.

## Integrating GuardDuty with SIEM Solutions

Integrating GuardDuty with a Security Information and Event Management (SIEM) system allows for centralized monitoring and analysis of security events.

### Integration via Amazon EventBridge and Kinesis Data Firehose

1. **Create a Kinesis Data Firehose Delivery Stream**: Set up a delivery stream to your SIEM destination, such as Amazon S3, Amazon OpenSearch Service, or a third-party endpoint.
2. **Set Up EventBridge Rule**: Configure an EventBridge rule to capture GuardDuty findings and route them to the Kinesis Data Firehose delivery stream.
3. **Configure SIEM to Ingest Data**: Ensure your SIEM solution is set up to ingest data from the specified destination.

### Integration via AWS Security Hub

1. **Enable AWS Security Hub**: Turn on Security Hub in your AWS account.
2. **Integrate GuardDuty with Security Hub**: GuardDuty findings will automatically be sent to Security Hub.
3. **Set Up Custom Actions**: Create custom actions in Security Hub to send findings to EventBridge, which can then route them to your SIEM.

## Best Practices

* **Enable GuardDuty in All Regions**: Threats can originate from any region; enabling GuardDuty across all regions ensures comprehensive coverage.
* **Regularly Review Findings**: Set up automated alerts for high-severity findings and review them promptly.
* **Integrate with Other AWS Services**: Use AWS Lambda for automated remediation and AWS Config for compliance checks.
* **Export Findings for Long-Term Analysis**: Store findings in Amazon S3 for historical analysis and compliance purposes.

## Conclusion

Amazon GuardDuty provides a robust solution for continuous threat detection in your AWS environment. By understanding its findings and integrating them with SIEM solutions, you can enhance your security monitoring and response capabilities. Regularly reviewing and acting upon GuardDuty findings is essential for maintaining a strong security posture in the cloud.

**Related guides:**
- [I Investigated a Real Phishing Attack — Here's the Full Kill Chain](/posts/real-world-phishing-incident-response/) — what happens when email compromise reaches the endpoint and you need forensics
- [AWS Security Monitoring Without the Enterprise Price Tag](/posts/affordable-aws-security-monitoring/) — build a full monitoring stack around GuardDuty on any budget
- [CloudTrail Log Analysis: How to Find Who Did What](/posts/aws-cloudtrail-log-analysis/) — dig deeper into the events behind GuardDuty findings
- [AWS SCPs That Actually Work](/posts/aws-scp-best-practices/) — prevent the actions GuardDuty would otherwise detect
- [Detect AWS IAM Privilege Escalation with CloudTrail](/posts/aws-detecting-privilege-escalation/) — targeted detection for IAM escalation patterns
- [AWS Incident Response Scenarios](/posts/aws-incident-response-scenarios/) — what to do when a high-severity GuardDuty finding lands: containment for the 5 most common AWS incidents
- [AWS GuardDuty vs Security Hub: What Each Does and When You Need Both](/posts/aws-guardduty-vs-security-hub/) — how GuardDuty fits alongside Security Hub in your stack
- [Secrets Manager Now Sends Events to EventBridge](/posts/aws-secrets-manager-eventbridge-notifications/) — same EventBridge pattern for secret rotation alerts
- [Credential Exposure Monitoring](/monitoring/) — the early-warning layer: spot leaked credentials and sessions before GuardDuty ever sees them used