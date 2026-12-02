# PodDisruptionBudgets That Block Drains

PodDisruptionBudgets (PDBs) protect availability during voluntary disruptions such as node drains and patching. A PDB that allows zero disruptions, or a single-replica PDB that can never be satisfied, blocks the drain until someone changes it. In multi-tenant clusters, tenants with full rights can create these PDBs without the platform team knowing, so patching days turn into manual chasing. The guidance below finds these PDBs before patching, warns owners early, and sets clear exceptions.

## How a PDB works 

Think of a Kubernetes node as a room where workers (pods) are doing a job. When the room needs cleaning or repairs (a node drain or a patch), the workers must be moved out first. A PDB is the rule that says how many workers must stay on the job while this happens.

* **What it protects:** a group of pods that belong to one service, picked by a label.
* **The rule:** either `minAvailable` (at least this many must keep running) or `maxUnavailable` (at most this many may be moved out at once).
* **Allowed disruptions:** the number of pods that can be moved out right now. This number changes as pods become ready or unready.
* **What it does not cover:** a pod that crashes or a machine that fails. A PDB only limits planned moves such as drains and cluster scaling.

<details>
<summary>How PDBs are used in practice</summary>

1. **Example:** a service runs 3 pods and the PDB says `minAvailable: 2`. Kubernetes can move out 1 pod at a time. When one pod is being moved, the other two keep serving traffic.
2. **The drain waits.** If moving a pod would break the rule, the drain pauses and retries until the pod is safe to move or until someone changes the setup.
3. **Blocking case:** the same PDB on a service with only 2 pods (or a PDB with `maxUnavailable: 0`) allows zero moves. The drain stops and the patching is blocked.
4. **Who creates them:** application owners add PDBs next to their Deployment or database, usually in the same manifest or Helm chart, and select pods with the same labels.
5. **How to check:** `kubectl get pdb -A` shows each PDB and its `ALLOWED DISRUPTIONS` value. A zero there means the next drain on that node will wait.
6. **Typical use:** protecting a database cluster or a customer-facing service during node upgrades, so only some pods move at a time.

</details>

<details>
<summary>Three PDB scenarios</summary>

**Scenario 1: stateless web API (3 replicas).** Users reach this service through a load balancer, and any one pod can answer any request. Keep at least two running during drains.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web-api
```

Result: one pod can be moved at a time, so drains proceed without an outage. If the Deployment is scaled to one replica, this rule blocks the drain, so scale-down needs a PDB review.

**Scenario 2: clustered database (CNPG PostgreSQL, 3 instances).** One instance is the primary and the others are replicas. When the primary's node is drained, the operator promotes a replica first, so the database stays up. A PDB here should allow one instance to move at a time.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders-db-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      cnpg.io/cluster: orders-db
```

Result: the operator handles the switchover. A single-instance database cannot fail over, so its PDB would block drains. For that case, check the CNPG maintenance setting for the window instead of adding a zero-disruption PDB (verify field names in the CNPG documentation).

**Scenario 3: background worker with one replica (queue consumer).** The worker reads jobs from a queue and can restart safely, but it runs as a single pod. A common mistake is `minAvailable: 1`, which can never be met with one pod, so the drain blocks forever.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: report-worker-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: report-worker
```

Result: the single pod may be moved during a drain, and the queue holds its jobs until it restarts. If the job cannot be interrupted, the right fix is to run it on a separate node pool or as a scheduled job, not to set a zero-disruption PDB.

</details>

<details>
<summary>Recommendations for PDBs that block drains</summary>

1. **Find blockers before patching.** List PDBs across all namespaces with `kubectl get pdb -A` and check the `ALLOWED DISRUPTIONS` column. Any PDB at `0` will block a drain. Read `status.disruptionsAllowed` for the same value in a script.
2. **Check for the single-replica trap.** A PDB with `minAvailable: 1` on a workload with one replica can never be satisfied during a drain, so it blocks forever. Flag these in the pre-patch report.
3. **Check unready pods.** A PDB counts only Ready pods. With three replicas and `minAvailable: 2`, one unready pod is enough to leave zero allowed disruptions. Include the pod's readiness failure or scheduling event in the owner notice, and fix the pod before relaxing the PDB.
4. **Warn at creation before blocking.** Use a `ValidatingAdmissionPolicy` (GA since Kubernetes 1.30, no webhook to run) bound with `validationActions: [Warn, Audit]` to flag PDBs with `maxUnavailable: 0` or `minAvailable: 100%`. Users see the warning in `kubectl` output, and the audit log records the event. Kyverno can do the same. Verify the exact policy fields against your cluster version.
5. **Use selectors for exceptions.** Scope the policy binding with a `namespaceSelector` or `objectSelector` so approved workloads are excluded. Keep the exception list short and reviewed.
6. **Enforce only after an audit period.** Review the policy reports, notify owners, and only then move from warn and audit to deny. Track which owners ignore warnings, because muted messages mean no one notices a block.
7. **Run a scheduled pre-maintenance report.** A job that lists PDBs with zero allowed disruptions across all clusters, sent to owners a few days before each window, turns the manual trouble list into an automatic heads-up.
8. **Treat CNPG clusters explicitly.** Multi-instance CNPG clusters normally switch over before a drain, so only single-instance clusters block it. Check the CNPG maintenance or `enablePDB` setting for the window (verify the field names and behavior in the CNPG documentation) instead of adding a blanket exception for every primary.
9. **Use `--disable-eviction` only as a last resort.** `kubectl drain --disable-eviction` deletes pods and skips PDBs, which causes the downtime the PDB was meant to prevent. Notify the customer first and record the decision.
10. **Notify, follow up, and escalate.** Tell the owner which PDB blocks the drain, why, and what to change. Recheck the budget before retrying. If the issue is not fixed before the maintenance date, escalate, and agree a written timeout policy for stuck pods before patching.

</details>

## CNPG note

Use the CNPG maintenance setting or `enablePDB` only for the duration of a maintenance window, and restore the setting afterwards. Confirm the exact field names and default behavior in the CNPG documentation for your operator version before writing automation around them.

## Sources

- Community discussion on PDBs that block patching in hosted clusters: https://www.reddit.com/r/kubernetes/comments/1y5247b/
- Kubernetes documentation on PodDisruptionBudgets: https://kubernetes.io/docs/tasks/run-application/configure-pdb/
