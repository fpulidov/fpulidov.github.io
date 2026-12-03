---
title: "EKS Audit Logs & Security Monitoring: Setup, Queries & Runtime Detection (2026)"
date: 2025-09-17
draft: false
description: "Turn on EKS audit logs, query them in CloudWatch Logs Insights, and add GuardDuty and Falco for runtime detection. Commands, Terraform and the gaps teams miss."
slug: "eks-security-monitoring"
tags: ["AWS", "EKS", "Kubernetes", "Security", "Monitoring", "Falco", "CloudWatch", "GuardDuty"]
categories: ["Cloud Security", "Guides"]
keywords: ["eks audit logs", "eks security monitoring", "aws eks audit logs", "eks audit logs cloudwatch", "eks control plane logs", "aws eks logs", "falco eks", "eks runtime monitoring", "eks threat detection", "aws eks security monitoring best practices"]
enable_comments: true
summary: "How to monitor EKS for security: enable control plane audit logs (CLI and Terraform), the CloudWatch Logs Insights queries worth saving, GuardDuty EKS Protection and Runtime Monitoring, Falco for custom rules, alert routing, cost control, and the gaps most teams miss."
canonicalURL: "https://thehiddenport.dev/posts/eks-security-monitoring/"
lastmod: 2026-12-03
---

Monitoring Kubernetes on AWS adds layers that EC2 monitoring doesn't cover. Pods are ephemeral, containers restart constantly, and the control plane is managed by AWS, but the security visibility is still your problem. Most EKS clusters I see in audits have control plane logging disabled and no runtime detection, which means an attacker who gets into a pod can move laterally without generating a single alert.

This guide is the setup I use, in order:

1. **EKS audit logs** turned on and retained, with the CloudWatch Logs Insights queries worth saving.
2. **GuardDuty** for managed threat detection on both the Kubernetes API and inside the nodes.
3. **Falco** for runtime rules specific to your workloads.
4. **Container Insights** for metrics and pod logs.
5. **Alert routing**, cost control, and the gaps that keep showing up.

> For hardening the cluster before you monitor it (RBAC, network policies, pod security, image scanning), see [EKS Security Best Practices](/posts/eks-security-best-practices/).

---

## What makes EKS monitoring different

- **Ephemeral infrastructure.** Pods start and die constantly. If you weren't collecting when something happened, the evidence is gone with the pod.
- **Several separate streams.** Control plane, worker nodes, container runtime, pod networking and application logs are collected in different ways.
- **Shared responsibility gaps.** AWS runs the control plane, but logging it, securing the nodes, and detecting attacks inside pods are all on you.
- **Volume.** Kubelet, CNI, kube-proxy, application pods and audit events all generate logs. Without filtering, you pay for noise.

| Layer | What it covers | Main source |
|---|---|---|
| **Control plane** | Every Kubernetes API call: who, what, allowed or denied | EKS audit logs, GuardDuty EKS Protection |
| **Runtime** | Processes, shells, file access and network activity inside containers | GuardDuty Runtime Monitoring, Falco |
| **Application / pod** | Container stdout/stderr, restarts, resource usage | Container Insights |
| **Network** | Pod-to-pod traffic, egress, DNS | VPC Flow Logs, GuardDuty |

---

## Step 1: Turn on EKS audit logs

This is the single most important step and the one most often skipped. EKS sends **nothing** to CloudWatch until you enable control plane logging. Every new cluster starts blind.

There are five log types: `api`, `audit`, `authenticator`, `controllerManager` and `scheduler`. For security, **`audit` is essential, and `authenticator` and `api` are worth having**. The audit log records every request to the Kubernetes API: who made it, what they touched, and whether it was allowed. It's the CloudTrail of your cluster.

```bash
aws eks update-cluster-config \
  --name my-cluster \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator"],"enabled":true}]}'
```

In Terraform, set the log types on the cluster and **create the log group yourself first**, so you control retention (EKS otherwise creates it with logs kept forever):

```hcl
resource "aws_cloudwatch_log_group" "eks" {
  name              = "/aws/eks/${var.cluster_name}/cluster"
  retention_in_days = 90
}

resource "aws_eks_cluster" "this" {
  name                      = var.cluster_name
  role_arn                  = aws_iam_role.cluster.arn
  enabled_cluster_log_types = ["api", "audit", "authenticator"]

  vpc_config {
    subnet_ids = var.private_subnet_ids
  }

  depends_on = [aws_cloudwatch_log_group.eks]
}
```

For an existing cluster, set retention directly:

```bash
aws logs put-retention-policy \
  --log-group-name /aws/eks/my-cluster/cluster \
  --retention-in-days 90
```

**Where the logs land:** all types go to the log group `/aws/eks/<cluster>/cluster`. Audit events are in log streams named `kube-apiserver-audit-*`, and authenticator events in `authenticator-*`.

**Who's behind a request:** the Kubernetes username is often a generic mapped name, so look at `user.extra.arn` in the audit event. That holds the IAM role or user that authenticated, which is what you'll pivot on in [CloudTrail](/posts/aws-cloudtrail-log-analysis/) during an investigation.

**Cost:** you pay standard CloudWatch Logs ingestion (around $0.50/GB in us-east-1) and storage. `audit` is by far the largest stream on a busy cluster, so start with these three types, check the log group's size after a week, and leave `controllerManager` and `scheduler` off unless you're debugging.

---

## Step 2: Query the audit logs

With audit logs in CloudWatch, open **Logs Insights**, select `/aws/eks/<cluster>/cluster`, and save these queries. Each one first filters to the audit stream.

**`kubectl exec` into pods (interactive access, lateral movement):**

```sql
fields @timestamp, user.username, user.extra.arn.0, objectRef.namespace, objectRef.name
| filter @logStream like /kube-apiserver-audit/
| filter objectRef.subresource = "exec"
| sort @timestamp desc
| limit 50
```

Don't filter on `verb = "create"` here. Since Kubernetes 1.30, `kubectl exec` uses WebSockets by default and the request can be recorded as `get`, so a verb filter quietly misses exec sessions.

**RBAC changes (who granted what to whom):**

```sql
fields @timestamp, verb, user.username, objectRef.resource, objectRef.namespace, objectRef.name
| filter @logStream like /kube-apiserver-audit/
| filter objectRef.resource in ["clusterrolebindings", "rolebindings", "clusterroles", "roles"]
| filter verb in ["create", "update", "patch", "delete"]
| sort @timestamp desc
```

Any new binding to `cluster-admin` outside your deployment pipeline deserves a look.

**Secrets read by humans, not controllers:**

```sql
fields @timestamp, verb, user.username, objectRef.namespace, objectRef.name, sourceIPs.0
| filter @logStream like /kube-apiserver-audit/
| filter objectRef.resource = "secrets" and verb in ["get", "list"]
| filter user.username not like /^system:/
| stats count(*) by user.username, objectRef.namespace
```

**Anonymous and denied requests (probing, broken or stolen credentials):**

```sql
fields @timestamp, user.username, verb, requestURI, responseStatus.code, sourceIPs.0, userAgent
| filter @logStream like /kube-apiserver-audit/
| filter user.username = "system:anonymous" or responseStatus.code in [401, 403]
| stats count(*) by user.username, sourceIPs.0, responseStatus.code
```

A burst of 403s from one identity usually means someone is testing what a credential can do.

**Privileged pods created:**

```sql
fields @timestamp, user.username, objectRef.namespace, objectRef.name
| filter @logStream like /kube-apiserver-audit/
| filter objectRef.resource = "pods" and verb = "create"
| filter @message like /"privileged":true/
| sort @timestamp desc
```

Most pods are created by controllers (the `replicaset-controller` service account, for example), so look at the owning Deployment or DaemonSet to find who actually shipped the privileged spec.

**Deletions (cover-up or destructive activity):**

```sql
fields @timestamp, user.username, objectRef.resource, objectRef.namespace, objectRef.name
| filter @logStream like /kube-apiserver-audit/
| filter verb = "delete" and user.username not like /^system:/
| sort @timestamp desc
```

Saved queries are for hunting. For continuous alerting, turn the important ones into metric filters with alarms, or let GuardDuty do the heavy lifting (Step 3).

---

## Step 3: Turn on GuardDuty for EKS

GuardDuty covers EKS in two separate features:

- **EKS Protection (EKS audit log monitoring)** analyzes Kubernetes API activity: anonymous access, known attack tools, privileged or sensitive-mount pods, exec into `kube-system` pods, admin access granted to default service accounts. It reads its own copy of the audit stream, so **it works even if you never enabled control plane logging**, and it doesn't add to your CloudWatch bill.
- **Runtime Monitoring** runs a GuardDuty agent on the nodes (managed as an EKS add-on) and sees processes, file access and network activity inside containers: reverse shells, crypto miners, container escapes, privilege escalation. Details and cost in [GuardDuty Runtime Monitoring](/posts/aws-guardduty-runtime-monitoring/).

Check what's on:

```bash
DETECTOR=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws guardduty get-detector --detector-id "$DETECTOR" \
  --query 'Features[?Name==`EKS_AUDIT_LOGS` || Name==`RUNTIME_MONITORING`].[Name,Status]' \
  --output table
```

Turn both on, with GuardDuty managing the agent add-on for you:

```bash
aws guardduty update-detector --detector-id "$DETECTOR" --features '[
  {"Name":"EKS_AUDIT_LOGS","Status":"ENABLED"},
  {"Name":"RUNTIME_MONITORING","Status":"ENABLED",
   "AdditionalConfiguration":[{"Name":"EKS_ADDON_MANAGEMENT","Status":"ENABLED"}]}
]'
```

In an organization, do this from the GuardDuty delegated admin with auto-enable for members, as covered in the [GuardDuty setup guide](/posts/aws-guardduty-setup/).

Findings to expect include `PrivilegeEscalation:Kubernetes/PrivilegedContainer`, `Discovery:Kubernetes/SuccessfulAnonymousAccess`, `Execution:Kubernetes/ExecInKubeSystemPod`, `Persistence:Kubernetes/ContainerWithSensitiveMount` and, from Runtime Monitoring, `Execution:Runtime/ReverseShell`. [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/) covers what they mean and what to do first. For the bill, see [GuardDuty pricing](/posts/aws-guardduty-pricing/).

**Fargate caveat:** Runtime Monitoring supports EKS on EC2 nodes, not EKS on Fargate. Fargate pods still get EKS Protection's audit-log detection, but no runtime visibility from GuardDuty, and Falco can't run there either.

---

## Step 4: Add Falco for workload-specific rules

GuardDuty is managed and broad; **Falco** is the place for rules that only make sense for *your* workloads: a shell in a container that should never have one, a read of a specific secret file, outbound traffic from a pod that should only talk internally.

Install with Helm, using the modern eBPF driver and sending alerts to CloudWatch through Falcosidekick:

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update
helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set driver.kind=modern_ebpf \
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.aws.cloudwatchlogs.loggroup="/eks/falco-alerts"
```

Falcosidekick needs IAM permission to write to CloudWatch Logs. Give it through **EKS Pod Identity** (or IRSA on older setups), not the node role. Falcosidekick can also post straight to Slack, Teams or PagerDuty.

The default ruleset already flags a terminal shell in a container. A custom rule for a stricter case, such as any shell in a production namespace except an approved debug image:

```yaml
- rule: Shell Spawned in Production Container
  desc: A shell started in a production pod that is not the approved debug image
  condition: >
    spawned_process and container and
    proc.name in (bash, sh, zsh, dash) and
    k8s.ns.name startswith "prod" and
    not container.image.repository endswith "/debug-tools"
  output: >
    Shell in production container
    (user=%user.name cmd=%proc.cmdline pod=%k8s.pod.name
    ns=%k8s.ns.name image=%container.image.repository)
  priority: WARNING
  tags: [container, shell, mitre_execution]
```

Start from the [default rules](https://github.com/falcosecurity/rules), run them for a week, tune out what's normal for your cluster, and only then add custom rules.

---

## Step 5: Metrics and pod logs with Container Insights

For cluster, node and pod metrics plus container logs, install the **Amazon CloudWatch Observability** add-on. It deploys both the CloudWatch agent (metrics) and Fluent Bit (container logs), so you don't need a separate Fluent Bit DaemonSet:

```bash
aws eks create-addon \
  --cluster-name my-cluster \
  --addon-name amazon-cloudwatch-observability
```

The agent needs the `CloudWatchAgentServerPolicy` permissions; attach them through Pod Identity for the add-on's service account rather than the node role. Drop health-check noise and debug output in the Fluent Bit config before it reaches CloudWatch, or pod logs will become your biggest monitoring cost.

---

## Step 6: Route the alerts

Detection that nobody sees is just storage. Send high-severity signals somewhere a human looks:

- **GuardDuty findings:** EventBridge rule on severity ≥ 7 → SNS → Slack or email. The [GuardDuty setup guide](/posts/aws-guardduty-setup/) has the rule and Terraform.
- **Falco alerts:** Falcosidekick straight to Slack or PagerDuty for `Critical`/`Error` priorities; CloudWatch for the rest.
- **Audit log queries:** the two I'd alarm on first are new `cluster-admin` bindings and `exec` into `kube-system`, as CloudWatch metric filters with alarms to the same SNS topic.
- **Everything in one place:** Security Hub collects GuardDuty findings across accounts; see [GuardDuty vs Security Hub](/posts/aws-guardduty-vs-security-hub/) for how they fit.

---

## Cost control

- **Log types:** `api`, `audit` and `authenticator` only, unless you're debugging.
- **Retention:** 90 days in CloudWatch is a reasonable default; export to S3 for longer-term retention if compliance needs it.
- **Filter early:** drop noisy container logs in Fluent Bit, not after ingestion.
- **Scope Falco rules:** broad rules mean alert fatigue and more log volume.
- **Node resources:** Falco, the GuardDuty agent and the CloudWatch agent all run on every node. Budget CPU and memory for them in your node groups.

---

## Common pitfalls

**Control plane logging off.** Still the most common gap. GuardDuty EKS Protection covers detection without it, but you'll have nothing to investigate with.

**Logs kept forever, or for a day.** EKS creates the log group with no expiry if you don't create it first; others set 1 day to save money and lose the evidence. Pick a retention on purpose.

**Filtering exec on `create`.** Since kubectl switched to WebSockets, exec can show up as `get`. Filter on the `exec` subresource instead.

**Monitoring the monitors.** Fluent Bit crashes or Falco stops, and nobody notices because the thing that would alert is the thing that's broken. Add an alarm on *missing* data from each agent's log group.

**Node-role permissions for agents.** Give Falcosidekick and the CloudWatch agent their own identity with Pod Identity or IRSA. Broad permissions on the node role are available to every pod that can reach the instance metadata service; [EC2 hardening](/posts/aws-ec2-hardening/) covers IMDSv2 and hop limits for nodes.

**Assuming Fargate is covered.** No Runtime Monitoring, no Falco. Rely on audit logs and EKS Protection there.

---

## Checklist

- [ ] `api`, `audit`, `authenticator` logs enabled on every cluster
- [ ] Log group created with explicit retention
- [ ] Audit log queries saved in Logs Insights
- [ ] GuardDuty EKS Protection and Runtime Monitoring enabled org-wide
- [ ] Falco running with tuned rules (EC2 node groups)
- [ ] CloudWatch Observability add-on with filtered pod logs
- [ ] High-severity findings routed to Slack/PagerDuty
- [ ] Alarms on `cluster-admin` bindings and `kube-system` exec
- [ ] Heartbeat alarms on every monitoring agent

> **Want EKS detection set up properly without the trial and error?** Wiring audit logs, GuardDuty, Falco and alert routing across clusters, and tuning out the noise, is part of the detection engineering I do for small teams. [Book a free 30-minute call](/consulting/) and we'll look at your clusters.

---

## Related reading

- [EKS Security Best Practices](/posts/eks-security-best-practices/): RBAC, IRSA, network policies and pod security
- [GuardDuty Runtime Monitoring](/posts/aws-guardduty-runtime-monitoring/): process-level detection inside containers and EC2
- [GuardDuty Finding Types Explained](/posts/aws-guardduty-finding-types/): what each Kubernetes and runtime finding means
- [GuardDuty Setup: Route Findings to Slack & Your SIEM](/posts/aws-guardduty-setup/): the alert routing from Step 6
- [CloudTrail Log Analysis](/posts/aws-cloudtrail-log-analysis/): the AWS API side of the same investigation
- [Detect AWS IAM Privilege Escalation](/posts/aws-detecting-privilege-escalation/): IAM-level detection that complements EKS monitoring
- [EC2 Hardening Guide](/posts/aws-ec2-hardening/): hardening the worker nodes themselves
