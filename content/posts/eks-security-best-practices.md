---
title: "EKS Security Best Practices: 10 Fixes for RBAC, IRSA & Pods (2026)"
date: 2026-07-07
draft: false
description: "Most EKS clusters run with default RBAC, no network policies, and pods with root. Here's the 10-item hardening checklist — IRSA, pod security standards, network policies, secrets encryption, and node lockdown with YAML you can apply today."
summary: "10 actionable EKS security best practices covering IRSA, RBAC, network policies, pod security standards, image scanning, secrets encryption, and node hardening."
slug: "eks-security-best-practices"
lastmod: 2026-12-16
tags: ["AWS", "EKS", "Kubernetes", "Security", "RBAC", "IRSA", "Pod Security", "Network Policy"]
categories: ["Cloud Security", "Guides"]
keywords: ["eks security best practices", "eks security", "aws eks security", "eks hardening", "eks rbac", "eks irsa", "eks pod identity", "eks access entries", "eks pod security", "eks network policy", "kubernetes security aws"]
canonicalURL: "https://thehiddenport.dev/posts/eks-security-best-practices/"
enable_comments: true
---

Amazon EKS runs the Kubernetes control plane for you. AWS patches the API server and etcd, encrypts the data in etcd, and keeps the control plane available. Everything else is yours: who can reach the cluster, what each pod can do in AWS, what runs on the nodes, and what traffic is allowed between workloads.

Most of the EKS security problems that matter come from a short list of defaults nobody changed: every pod inheriting the node's IAM role, cluster access still managed through the old `aws-auth` ConfigMap, applications bound to `cluster-admin`, no network policies, and a public API endpoint open to the internet.

This guide covers the 10 controls that fix them, in priority order, with the commands and YAML to apply each one. **Updated December 2026** for EKS Pod Identity, access entries, default envelope encryption and the end of AWS App Mesh.

> For monitoring and threat detection (CloudWatch, GuardDuty, Falco, audit log queries), see [EKS Security: Monitoring, Audit Logs & Runtime Detection](/posts/eks-security-monitoring/).

---

## Check Your Cluster in 10 Minutes

Before changing anything, find out where you stand. These read-only commands answer the questions the rest of this guide is built around:

```bash
CLUSTER=my-cluster

# 1. Is the API endpoint public, and to whom?
aws eks describe-cluster --name $CLUSTER \
  --query 'cluster.resourcesVpcConfig.{public:endpointPublicAccess,private:endpointPrivateAccess,cidrs:publicAccessCidrs}'

# 2. Which control plane logs are on?
aws eks describe-cluster --name $CLUSTER \
  --query 'cluster.logging.clusterLogging[?enabled==`true`].types'

# 3. Access entries or aws-auth ConfigMap?
aws eks describe-cluster --name $CLUSTER \
  --query 'cluster.accessConfig.authenticationMode'

# 4. Who is bound to cluster-admin?
kubectl get clusterrolebindings -o json | \
  jq -r '.items[] | select(.roleRef.name=="cluster-admin") | .metadata.name + " -> " + ([.subjects[]? | .kind + ":" + .name] | join(", "))'

# 5. Which namespaces enforce Pod Security Standards?
kubectl get namespaces -L pod-security.kubernetes.io/enforce

# 6. Any network policies at all?
kubectl get networkpolicies -A
```

If the endpoint shows `0.0.0.0/0`, the logs list is empty, the mode is `CONFIG_MAP`, application service accounts appear next to `cluster-admin`, the enforce column is blank, or there are no network policies, the matching section below is where to start.

---

## 1. Give Each Pod Its Own IAM Role (Pod Identity or IRSA)

By default, every pod on a node can use the node's IAM role through the instance metadata service. If that role has broad permissions, any compromised pod has them too.

The fix is to give each workload its own IAM role, scoped to what it needs. EKS has two ways to do it:

- **EKS Pod Identity** is what AWS now recommends for new workloads. No OIDC provider to manage, and the same IAM role can be reused across clusters without editing its trust policy.
- **IAM Roles for Service Accounts (IRSA)** is the older method. You still need it for **pods on Fargate**, which Pod Identity doesn't support, and it's simpler for roles that live in another AWS account.

**Pod Identity setup:**

```bash
# Install the Pod Identity agent (once per cluster)
aws eks create-addon --cluster-name my-cluster \
  --addon-name eks-pod-identity-agent

# Link a Kubernetes service account to an IAM role
aws eks create-pod-identity-association \
  --cluster-name my-cluster \
  --namespace app \
  --service-account s3-reader \
  --role-arn arn:aws:iam::123456789012:role/app-s3-reader
```

The IAM role trusts the EKS Pod Identity service principal:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Then reference the service account in the pod spec:

```yaml
spec:
  serviceAccountName: s3-reader
```

The pod gets temporary credentials for `app-s3-reader` and nothing else.

**Then cut pods off from the node role.** Giving pods their own role doesn't stop them from also reaching the node's role through the metadata service. Require IMDSv2 with a hop limit of 1 on the nodes, so containers can't reach it:

```bash
aws ec2 modify-instance-metadata-options \
  --instance-id i-0123456789abcdef0 \
  --http-tokens required \
  --http-put-response-hop-limit 1
```

Set the same values in your node group's launch template so new nodes get them (see [section 9](#9-harden-worker-nodes)).

**What to look for in a review:** node roles with S3, Secrets Manager or broad `*` permissions "because a pod needed it once", and Pod Identity or IRSA roles with managed policies like `AmazonS3FullAccess` attached. The [IAM least privilege guide](/posts/iam-access-analyzer-least-privilege/) shows how to scope them from real usage.

---

## 2. Move Cluster Access to Access Entries

Who can authenticate to the cluster used to be controlled by the `aws-auth` ConfigMap: a YAML file inside the cluster that maps IAM roles to Kubernetes groups. It's deprecated, and it has real problems. A typo can lock everyone out, it's invisible from the AWS side, and anyone who can edit it can grant themselves `system:masters`.

**Access entries** replace it with an AWS API. Access is managed with IAM permissions, visible in CloudTrail, and works with Terraform without touching the cluster.

```bash
# Allow both methods while you migrate
aws eks update-cluster-config --name my-cluster \
  --access-config authenticationMode=API_AND_CONFIG_MAP

# Give the platform team admin access
aws eks create-access-entry --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/platform-admins

aws eks associate-access-policy --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/platform-admins \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster

# Give developers read-only access to one namespace
aws eks create-access-entry --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/developers

aws eks associate-access-policy --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/developers \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=production
```

Once every mapping from `aws-auth` exists as an access entry, switch the mode to `API`. **The switch is one-way**: you can't go back to the ConfigMap, so check the list first:

```bash
aws eks list-access-entries --cluster-name my-cluster
```

**Also remove the cluster creator's hidden admin.** Whoever created the cluster gets permanent admin access by default. For new clusters, turn that off at creation (`bootstrapClusterCreatorAdminPermissions=false` in the access config) and grant admin through an access entry instead. For existing clusters, the creator shows up as an access entry you can review and delete.

---

## 3. Lock Down RBAC

Access entries decide who gets into the cluster. Kubernetes RBAC decides what they, and every service account, can do once inside.

**Key rules:**

- Never bind `cluster-admin` to service accounts used by applications.
- Use `Role` and `RoleBinding` (namespace-scoped) instead of `ClusterRole` and `ClusterRoleBinding` wherever possible.
- Treat these verbs as admin-equivalent and audit who has them: `create` on `pods` (a pod can mount any service account in its namespace), `get`/`list` on `secrets`, `escalate`/`bind` on roles, `impersonate`, and anything on `nodes/proxy`.
- Set `automountServiceAccountToken: false` on pods that don't call the Kubernetes API. Most application pods don't.

A read-only role for a monitoring service:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
```

**Audit what a service account can actually do:**

```bash
# Everything a specific service account is allowed to do
kubectl auth can-i --list --as=system:serviceaccount:app:my-sa

# Can it read secrets cluster-wide?
kubectl auth can-i list secrets -A --as=system:serviceaccount:app:my-sa
```

The usual finding is a Helm chart or operator installed with a `ClusterRole` far broader than it needs. Check third-party charts before installing them, not after.

---

## 4. Enforce Pod Security Standards

Pod Security Admission is built into Kubernetes and enabled on every EKS cluster. It enforces the three Pod Security Standards per namespace:

- **`privileged`**: no restrictions. Only for system namespaces that truly need it.
- **`baseline`**: blocks the known privilege escalations: privileged containers, host namespaces (`hostNetwork`, `hostPID`, `hostIPC`), `hostPath` volumes, host ports and added capabilities like `SYS_ADMIN` or `NET_RAW`.
- **`restricted`**: everything in baseline, plus pods must run as non-root, drop all capabilities, disallow privilege escalation and use the `RuntimeDefault` seccomp profile.

Enforce `baseline` now and warn on `restricted`:

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

The `warn` and `audit` labels report pods that would fail `restricted` without blocking them, so you can fix workloads before tightening enforcement.

A container spec that passes `restricted`:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true   # not required by restricted, but worth adding
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

Pod Security Standards are deliberately simple. For rules they don't cover, such as approved registries, required labels or banning `:latest`, use a policy engine like Kyverno or OPA Gatekeeper (example in section 6).

---

## 5. Restrict Network Traffic with Network Policies

By default, every pod can talk to every other pod in the cluster. Network policies let you enforce least privilege for traffic.

The Amazon VPC CNI can enforce network policies itself. Turn it on in the add-on configuration:

```bash
aws eks update-addon \
  --cluster-name my-cluster \
  --addon-name vpc-cni \
  --configuration-values '{"enableNetworkPolicy": "true"}'
```

Start with a default deny per namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

Then allow specific traffic. Example: the `api` pods can reach only the `database` pods on port 5432, plus DNS:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-db-only
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

Without the DNS rule, pods can't resolve service names, and the default deny looks like a broken cluster.

**Also limit egress to the internet.** A compromised pod that can reach anywhere can download tooling and send data out. Allow outbound traffic only to what workloads need. For AWS APIs, VPC endpoints keep that traffic off the internet entirely.

**Encrypting pod-to-pod traffic.** Network policies decide *who* can talk; they don't encrypt anything. For sensitive workloads, add mutual TLS with a service mesh: **Istio** (its ambient mode avoids per-pod sidecars), **Linkerd** (lightweight, mTLS on by default) or **Cilium**. **AWS App Mesh reached end of support on September 30, 2026**; if you still run it, plan the migration now.

---

## 6. Scan and Restrict Container Images

Running unscanned images, or images from anywhere, is one of the fastest ways to get compromised.

**Turn on enhanced scanning in ECR.** It uses Amazon Inspector to scan continuously, so images are rescanned when new CVEs are published, not only when they're pushed:

```bash
aws ecr put-registry-scanning-configuration \
  --scan-type ENHANCED \
  --rules '[{"scanFrequency":"CONTINUOUS_SCAN","repositoryFilters":[{"filter":"*","filterType":"WILDCARD"}]}]'
```

**Make tags immutable**, so `my-app:1.4.2` can't be silently replaced with different contents:

```bash
aws ecr put-image-tag-mutability \
  --repository-name my-app \
  --image-tag-mutability IMMUTABLE
```

**Only allow images from your registry.** A Kyverno policy that blocks pods using images from anywhere else:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-image-registries
spec:
  rules:
  - name: allowed-registries
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      failureAction: Enforce
      message: "Images must come from the approved ECR registry."
      pattern:
        spec:
          containers:
          - image: "123456789012.dkr.ecr.*.amazonaws.com/*"
```

Never deploy `:latest` in production. Pin to immutable tags or digests so you know exactly what's running. To decide which of the resulting CVEs to fix first, see [vulnerability prioritization beyond CVSS](/posts/vulnerability-prioritization-beyond-cvss/).

---

## 7. Use a Customer-Managed KMS Key for Secrets

EKS now encrypts all Kubernetes API data, including secrets, before it's written to etcd. It does this by default on clusters running Kubernetes 1.28 or later, using an AWS-owned key. You don't need to do anything to get that.

What the default doesn't give you is **control**. With an AWS-owned key, you can't see who used it in CloudTrail, restrict it with a key policy, or revoke it. If your compliance framework or your customers expect encryption under your own key, associate a customer-managed KMS key:

```bash
aws eks associate-encryption-config \
  --cluster-name my-cluster \
  --encryption-config '[{
    "resources": ["secrets"],
    "provider": {
      "keyArn": "arn:aws:kms:eu-west-1:123456789012:key/your-key-id"
    }
  }]'
```

That key then becomes the key for all Kubernetes API data in the cluster. It can't be removed once added, so use a key dedicated to the cluster and protect its key policy.

**Better still, keep real credentials out of Kubernetes secrets.** Database passwords and API keys are safer in AWS Secrets Manager, mounted into pods with the [Secrets Store CSI Driver](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_csi_driver.html). They never land in etcd, access is controlled by the pod's IAM role from section 1, and rotation happens in one place.

Encryption at rest doesn't help if too many people can read secrets through the API. That's an RBAC problem (section 3).

---

## 8. Restrict the Cluster Endpoint

The Kubernetes API endpoint can be public, private or both. A public endpoint open to `0.0.0.0/0` means the only thing between the internet and your API server is authentication.

**Option A: private only** (most secure, requires VPN, Direct Connect or a bastion inside the VPC):

```bash
aws eks update-cluster-config \
  --name my-cluster \
  --resources-vpc-config endpointPublicAccess=false,endpointPrivateAccess=true
```

**Option B: public, limited to known IP ranges** (pragmatic for smaller teams and CI runners with fixed IPs):

```bash
aws eks update-cluster-config \
  --name my-cluster \
  --resources-vpc-config \
    endpointPublicAccess=true,endpointPrivateAccess=true,publicAccessCidrs='["203.0.113.0/24"]'
```

Keep private access enabled in both cases, so nodes talk to the control plane inside the VPC.

---

## 9. Harden Worker Nodes

Worker nodes run your pods. A compromised node exposes every pod on it.

- **Let AWS manage the nodes where you can.** With **EKS Auto Mode**, AWS provisions, patches and replaces nodes, running a locked-down, container-focused OS. **Fargate** removes nodes entirely. With **managed node groups**, you still choose when to roll out new AMIs, so schedule it.
- **Use a minimal OS.** Bottlerocket or Amazon Linux 2023: fewer packages, less to patch, smaller attack surface.
- **No SSH.** Use SSM Session Manager when you need a shell: no open ports, and every session is logged. See [Replace SSH with Session Manager](/posts/aws-securing-ec2-access-with-ssm/).
- **Require IMDSv2 with a hop limit of 1** in the launch template, which blocks pods from reaching the node role (section 1):

```yaml
# In your launch template
MetadataOptions:
  HttpTokens: required
  HttpPutResponseHopLimit: 1
  HttpEndpoint: enabled
```

- **Keep node roles minimal.** Nodes need the worker node, CNI and ECR read-only policies. Anything more is a privilege every pod might inherit.

The [EC2 hardening checklist](/posts/aws-ec2-hardening/) covers the instance-level controls in more depth.

---

## 10. Turn On Audit Logging and Threat Detection

EKS control plane logs are off by default. Without the audit log, you can't answer "who deleted that deployment" or "which service account read those secrets" after an incident.

```bash
aws eks update-cluster-config \
  --name my-cluster \
  --logging '{"clusterLogging":[{
    "types":["api","audit","authenticator"],
    "enabled":true
  }]}'
```

| Type | What it captures | When to enable |
|---|---|---|
| `audit` | Who did what, when, on which resource | Always |
| `authenticator` | Which IAM identity authenticated as which Kubernetes user | Always |
| `api` | API server activity and errors | Always |
| `controllerManager` | Controller reconciliation loops | Debugging |
| `scheduler` | Pod scheduling decisions | Debugging |

Logs are only useful if something reads them. **GuardDuty EKS Protection** analyzes the audit log for you (anonymous access, secrets enumeration, privileged pod creation, known attacker tooling) without you having to ship or store anything. **GuardDuty Runtime Monitoring** adds an agent on the nodes that detects what happens inside containers: reverse shells, crypto miners, unexpected binaries. See [GuardDuty Runtime Monitoring](/posts/aws-guardduty-runtime-monitoring/) and, for what it costs, [GuardDuty pricing](/posts/aws-guardduty-pricing/).

> For detection queries on these logs, see [EKS Security: Monitoring, Audit Logs & Runtime Detection](/posts/eks-security-monitoring/).

---

## Quick Reference Checklist

| Control | Priority |
|---|---|
| Pod Identity or IRSA for every workload that calls AWS | Critical |
| IMDSv2 with hop limit 1 on nodes | Critical |
| Access entries instead of `aws-auth`, creator admin removed | Critical |
| No application service accounts bound to `cluster-admin` | Critical |
| Control plane audit logging enabled | Critical |
| Pod Security Standards enforced per namespace | High |
| Default-deny network policies, internet egress limited | High |
| ECR enhanced scanning, immutable tags, registry restriction | High |
| Public endpoint private or limited to known CIDRs | High |
| GuardDuty EKS Protection and Runtime Monitoring | High |
| Customer-managed KMS key; app secrets in Secrets Manager | Medium |
| Managed or Auto Mode nodes, minimal OS, no SSH | Medium |
| mTLS between sensitive services | Medium |

---

## FAQ

**Should I use EKS Pod Identity or IRSA?**
Pod Identity for new workloads on EC2 nodes: it's what AWS recommends and it's simpler to run across many clusters. Keep IRSA for pods on Fargate, which Pod Identity doesn't support. Both are far better than letting pods use the node role.

**Is the aws-auth ConfigMap still supported?**
It still works, but it's deprecated in favor of access entries. New clusters should use access entries only; existing clusters should migrate using the `API_AND_CONFIG_MAP` mode, then switch to `API`.

**Are EKS secrets encrypted by default?**
Yes, on Kubernetes 1.28 and later. EKS envelope-encrypts all Kubernetes API data, secrets included, with an AWS-owned key. Use a customer-managed KMS key if you need control and an audit trail over that key.

**What's the single most important EKS security control?**
Separating pod permissions from the node role (section 1). Most real EKS breaches turn into AWS breaches because a compromised pod could use the node's IAM credentials.

---

## Conclusion

EKS security comes in layers: IAM per workload, controlled access to the cluster, RBAC inside it, Pod Security Standards on what runs, network policies between workloads, and logging so you can see all of it.

Start with the critical items: pod-level IAM with the node role blocked, access entries, the `cluster-admin` audit, and audit logging. They close the paths attackers actually use. Then work down the list.

> **Want the AWS side of your clusters checked?** An AWS security audit covers what surrounds EKS — IRSA and node roles, public endpoint exposure, control plane audit logging and detection — with a ranked report and the fix for every finding. If you also need in-cluster RBAC and pod security reviewed, we can scope that on the call. Fixed price, agreed up front. [See the details and book a free 30-minute call](/consulting/).

**Related guides:**
- [EKS Security: Monitoring, Audit Logs & Runtime Detection](/posts/eks-security-monitoring/)
- [IAM Least Privilege in AWS: Access Analyzer Guide](/posts/iam-access-analyzer-least-privilege/)
- [Replace SSH with Session Manager: Secure EC2 Access Guide](/posts/aws-securing-ec2-access-with-ssm/)
- [AWS Security Checklist 2026](/posts/aws-security-checklist-2026/)
