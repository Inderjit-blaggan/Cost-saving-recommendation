# Kubernetes Best Practices

This document lists practical Kubernetes practices for running reliable, secure, and cost-aware clusters. Each numbered section gives the idea in one short paragraph, and a drop-down below it lists specific actions to take.

## 1. Set resource requests and limits

The scheduler places pods based on their requests, and the kubelet enforces limits. Without requests, pods are packed unpredictably and nodes can run out of memory. Requests set the baseline for cost, so getting them right also controls spend.

<details>
<summary>Recommendations for resource requests and limits</summary>

1. **Set requests on every container.** Base CPU and memory requests on observed usage, not guesses. Use metrics from the monitoring stack over a full business cycle.
2. **Set memory limits equal to requests** for most workloads, so pods are not evicted unpredictably under node pressure.
3. **Be careful with CPU limits.** CPU limits can throttle pods even when the node has spare CPU. Many teams set CPU requests but omit CPU limits; test the choice against latency.
4. **Use LimitRange and ResourceQuota** in each namespace, so pods without requests get sensible defaults and a team cannot exhaust the cluster.
5. **Review rightsizing monthly** with tools such as the Vertical Pod Autoscaler in recommendation mode, and apply changes through code, not by editing live objects.

</details>

## 2. Configure probes correctly

Liveness, readiness, and startup probes tell Kubernetes when a container is alive, ready for traffic, or still starting. Wrong probes cause restart loops or traffic sent to pods that cannot serve it.

<details>
<summary>Recommendations for probes</summary>

1. **Add a readiness probe to every service** so traffic is only sent to pods that can serve it.
2. **Use a startup probe for slow-starting apps** instead of a long initial delay on the liveness probe.
3. **Keep liveness checks simple.** Check that the process is running, not that its dependencies are healthy. A failing dependency should not restart every pod.
4. **Set timeouts and thresholds deliberately.** A probe that times out under normal load causes restart storms.
5. **Test probe behavior** during load and during a dependency outage, before relying on it in production.

</details>

## 3. Protect availability during disruptions

Node upgrades, drains, and cluster autoscaling evict pods. PodDisruptionBudgets and spreading replicas across failure domains keep enough pods running while this happens.

<details>
<summary>Recommendations for availability during disruptions</summary>

1. **Run at least two replicas** for any service that must stay available, and check that they are spread across nodes.
2. **Use topology spread constraints** to spread replicas across zones and nodes.
3. **Define a PodDisruptionBudget** for each important workload, for example `minAvailable` or `maxUnavailable`, and check that it does not block node drains forever.
4. **Set `terminationGracePeriodSeconds`** to match how long the app needs to finish requests, and handle SIGTERM in the app.
5. **Use rolling update settings** (`maxSurge` and `maxUnavailable`) that keep capacity during deploys.

</details>

## 4. Apply least-privilege RBAC

Role-based access control decides who can change what in the cluster. Broad permissions, especially cluster-admin for daily work, are a common cause of accidental or malicious damage.

<details>
<summary>Recommendations for RBAC</summary>

1. **Give people namespace-scoped roles** rather than cluster-wide roles where possible.
2. **Avoid cluster-admin for daily use.** Reserve it for a small break-glass group with logged access.
3. **Do not bind roles to the default service account.** Create a dedicated service account per workload, and set `automountServiceAccountToken: false` where the pod does not call the API.
4. **Audit RBAC regularly** with tools such as `kubectl auth can-i --list` and an RBAC analysis tool, and remove unused bindings.
5. **Limit `kubectl exec` and `secrets` read access** to the people and automation that need them, because both expose sensitive data.

</details>

## 5. Enforce Pod Security Standards

Pod Security Standards define baseline and restricted profiles for what a pod may do. Running privileged or root containers gives an attacker a short path to the node.

<details>
<summary>Recommendations for pod security</summary>

1. **Apply the `restricted` Pod Security Standard** to application namespaces, and `baseline` where a workload needs more.
2. **Run containers as non-root** with `runAsNonRoot: true` and a fixed user ID.
3. **Drop Linux capabilities** (`drop: ["ALL"]`) and turn off privilege escalation (`allowPrivilegeEscalation: false`).
4. **Use a read-only root filesystem** where the app allows it, with explicit writable volumes for temporary data.
5. **Do not use `hostNetwork`, `hostPID`, or `hostPath` mounts** unless the workload truly needs them, and document the exception.

</details>

## 6. Control network traffic with NetworkPolicies

By default, pods can reach each other across namespaces. NetworkPolicies limit traffic to what each workload needs, which limits the damage from a compromised pod.

<details>
<summary>Recommendations for NetworkPolicies</summary>

1. **Confirm your CNI supports NetworkPolicy** before relying on it, because some network plugins ignore these objects.
2. **Start with a default-deny policy** in each application namespace, then allow the traffic each service needs.
3. **Allow DNS egress explicitly**, or pods will fail to resolve names after the default deny is applied.
4. **Label namespaces and pods consistently** so policies can select them without long lists of IPs.
5. **Test policies in a non-production cluster first**, and check traffic with a flow-logging tool before enforcing in production.

</details>

## 7. Manage secrets safely

Kubernetes Secrets are base64-encoded, not encrypted, by default. Anyone who can read a Secret can read its value. Keeping secrets out of Git and rotating them reduces exposure.

<details>
<summary>Recommendations for secrets</summary>

1. **Do not commit Secret manifests with real values to Git.** Use a secrets manager (for example AWS Secrets Manager or HashiCorp Vault) and sync values into the cluster.
2. **Use the External Secrets Operator or the Secrets Store CSI Driver** to pull secrets from the manager, with short refresh intervals where rotation matters.
3. **Enable encryption at rest** for Secrets in etcd, using a KMS provider where the platform supports it.
4. **Restrict who can read Secrets** using RBAC (see section 4).
5. **Rotate secrets on a schedule** and after any suspected exposure, and make sure apps reload the new value.

</details>

## 8. Pin and scan container images

An image tag such as `latest` can change without notice, and an unscanned image can carry known vulnerabilities. Pinning and scanning make deployments repeatable and reduce risk.

<details>
<summary>Recommendations for container images</summary>

1. **Pin images by digest** (`image@sha256:...`) in production manifests, or at least by immutable version tags.
2. **Never use `latest` in production.** Use an image policy that rejects mutable tags where the cluster supports it.
3. **Scan images in CI** with a scanner such as Trivy or the registry's built-in scanning, and block releases with critical findings.
4. **Use minimal base images** (for example distroless or slim variants) to reduce the attack surface.
5. **Verify image signatures** with Sigstore/cosign or the admission controller your platform supports, where the team has the process to maintain them.

</details>

## 9. Scale with HPA and the cluster autoscaler

Autoscaling matches capacity to demand. Pod autoscaling and node autoscaling must work together, or pods wait for nodes that never arrive, or nodes stay up with no pods on them.

<details>
<summary>Recommendations for autoscaling</summary>

1. **Use the Horizontal Pod Autoscaler** for stateless workloads, with CPU or custom metrics that reflect real load.
2. **Set minimum and maximum replica counts** in code, so scaling has clear limits.
3. **Let autoscaling own the replica count.** Do not set `replicas` in the manifest and HPA at once, or each deploy will fight the autoscaler.
4. **Use the cluster autoscaler or Karpenter** with node pools spread across zones, and set pod disruption budgets so scale-down does not cause outages.
5. **Check scale-up time** under load, because slow node provisioning is often the real bottleneck.

</details>

## 10. Manage changes through Git, not live edits

Changes made directly with `kubectl edit` or in a console are not recorded in code, and a later deploy or sync can silently revert them, or the cluster can drift from what the team believes it runs. A GitOps workflow keeps the cluster matched to a reviewed repository.

<details>
<summary>Recommendations for GitOps and change control</summary>

1. **Store all manifests in Git** and deploy them with a GitOps controller such as Argo CD or Flux.
2. **Turn on drift detection** in the GitOps tool, and alert when the live state differs from Git.
3. **Restrict live edits.** Limit `kubectl` write access in production to a break-glass role, with logged sessions.
4. **Reconcile emergency changes.** If a manual change is made under pressure, record it and move it into Git within a fixed window, or revert it.
5. **Use reviewed pull requests** for every production change, with the cluster as the only place the change lands.

</details>

## 11. Back up and restore

Clusters can be rebuilt, but application data and some cluster state cannot. Backups are only useful if restores have been tested.

<details>
<summary>Recommendations for backups</summary>

1. **Back up cluster resources and persistent volumes** with a tool such as Velero, on a schedule, with retention set.
2. **Back up the data stores separately** (for example managed database snapshots), and do not rely only on volume snapshots for databases.
3. **Test restores regularly** in a separate cluster, and time how long a full restore takes.
4. **Store backups outside the cluster's account or region**, with encryption and restricted delete access.

</details>

## 12. Upgrade the cluster and add-ons on a schedule

Kubernetes releases on a fixed cadence and old versions lose support. Falling behind makes security patches harder to apply and upgrades riskier.

<details>
<summary>Recommendations for upgrades</summary>

1. **Track the supported version window** and plan upgrades before a version goes out of support.
2. **Upgrade in non-production first**, then production, one minor version at a time.
3. **Check deprecated APIs** before each upgrade, using a tool such as `pluto` or the API deprecation guide.
4. **Upgrade add-ons together** with the cluster (CNI, CoreDNS, ingress controller, autoscaler), and check their version compatibility.
5. **Keep a rollback plan**, such as a parallel node group, before upgrading the control plane.

</details>

## 13. PodDisruptionBudgets that block drains

A PodDisruptionBudget set to zero allowed disruptions, or a single-replica budget that can never be met, blocks node drains during patching. Tenants with full cluster rights can create these without the platform team knowing. Find them before each maintenance window, warn owners at creation, and enforce only after an audit period.

See [PodDisruptionBudgets that block drains](pdb-blocking-drains.md) for the full guidance.

## 14. CI/CD and image tagging for microservices

Build each image once, tag it with its commit SHA and, for releases, a semantic version, then promote the same image through each environment by a reviewed change. Let a GitOps controller such as Argo CD sync the cluster from Git, rather than having CI run `kubectl` directly.

See [CI/CD and image tagging for microservices](cicd-image-tagging.md) for the full guidance.

## 15. Troubleshooting OOM kills, step by step

When a container is killed with `OOMKilled` (exit code 137), it has hit its memory limit. Start with `kubectl describe pod`, check the limit and usage trend, then read the node's kernel log and the pod's cgroup to see which process was killed and why.

See [Troubleshooting OOM kills in Kubernetes, step by step](oom-killer-troubleshooting.md) for the basics and the full investigation.

## 16. Managing vulnerabilities across many apps

Put every image on one minimal base and rebuild weekly, so OS patches arrive automatically. Scan each build, inventory every SBOM, and record every "we can ignore this" decision in Git as a VEX-style statement with evidence and an expiry date. Let automation do the routine investigation, and keep a human on the final decisions.

See [Managing vulnerabilities across many apps](vulnerability-management.md) for the full guidance.

## Sources

- Kubernetes documentation: https://kubernetes.io/docs/
