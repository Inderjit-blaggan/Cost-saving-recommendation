# Cost-Saving Recommendations

This document lists cost-saving recommendations for our cloud environment. Each numbered point gives the idea in one short paragraph, and a drop-down below it lists specific actions to take.

## 1. Use ARM64 (Graviton) for CPU compute

Moving CPU-bound compute from x86-64 to ARM64 can lower cost. The source thread (see Sources) reports savings of roughly 20–25% on price, and about 30% when prices are normalized by Geekbench score. This figure comes from a single price and benchmark comparison, not from measured results on our own workloads, so validate it before committing to a migration.

<details>
<summary>Recommendations for ARM64</summary>

1. **Inventory x86-only components.** List every AMI, container image, ECS task definition (`X86_64` CPU architecture), native dependency, and third-party binary that only ships for x86-64. Anything without an ARM64 build is a blocker or needs a replacement.
2. **Publish multi-architecture container images.** Build with `docker buildx` for `linux/amd64,linux/arm64` so one tag works on both architectures. Confirm the image manifest lists both platforms before switching any service.
3. **Build arm64 artifacts in CI.** Use native ARM runners where available. Emulated builds (QEMU) work but are much slower, so count that build time against the savings.
4. **Pilot on Graviton with stateless ECS services first.** Start with services that have no local state and a clear rollback path. Verify the current Graviton instance families and their availability in our regions before sizing, because these change over time.
5. **Check ARM support for each managed service before changing it.** Confirm ARM64 instance classes for RDS, OpenSearch, and other managed services in our account. For Db2, which is vendor software, check the IBM support matrix for ARM64 before any change; do not assume support.
6. **Benchmark real workloads, not only synthetic scores.** Measure latency, throughput, and cost per unit of work (for example, cost per 1,000 requests) on both architectures. A Geekbench-normalized estimate is not enough to decide.
7. **Keep x86 capacity as a fallback.** Use a mixed capacity setup, such as separate Auto Scaling groups or ECS capacity providers, so a shortage of ARM capacity in a region does not block scaling. The source thread reports a provider running out of ARM capacity, so this risk is real.
8. **Check for compatibility issues in native code.** Look for native extensions, prebuilt Python wheels, npm packages with native modules, and code that depends on x86-specific SIMD instructions. If a bug appears only on ARM64, reproduce it on x86-64 before assuming the cause.
9. **Make developer machines match production.** Developers on ARM laptops can run the same arm64 images locally, which avoids architecture-specific surprises.
10. **Plan the rollback.** Shift traffic back to the x86 target group or capacity provider if errors rise. Keep x86 images published until the ARM64 path has run in production long enough to trust.

</details>

## 2. Savings Plans and Reserved Instances

Steady, predictable usage (baseline ECS, EC2, RDS, and OpenSearch capacity) can be committed for a lower rate. This is usually the largest lever for stable workloads and needs little engineering work. Discount levels change, so check current rates in AWS Cost Explorer and the Savings Plans recommendations page before buying.

<details>
<summary>Recommendations for Savings Plans and Reserved Instances</summary>

1. **Measure the steady baseline first.** Use Cost Explorer to find the minimum hourly spend that runs all the time. Commit only to that floor, not to peak usage.
2. **Start with Compute Savings Plans** if instance families or regions may change, because they cover EC2, Fargate, and Lambda usage flexibly.
3. **Use EC2 Instance Savings Plans** only when the instance family and region are fixed for the term.
4. **Buy Reserved Instances for RDS and OpenSearch** where those instance classes are stable, and compare the term and payment options in the pricing pages.
5. **Review the Savings Plans recommendations** in Cost Explorer before buying, and check the estimated coverage and utilization.
6. **Keep coverage below 100%.** Leave room for scale-down and for workloads that may move, so commitments are not wasted.
7. **Track utilization monthly.** Unused commitment is wasted money. Set an alert for utilization falling below an agreed threshold.
8. **Coordinate with the ARM64 move (point 1).** Commit after the architecture decision, so commitments are not bought for x86 capacity that will be replaced.

</details>

## 3. Spot Capacity for Interruptible Workloads

Spot capacity is spare AWS capacity sold at a large discount, but AWS can reclaim it with a short warning. It suits batch jobs, queue workers, and CI runners that can restart safely.

<details>
<summary>Recommendations for Spot capacity</summary>

1. **Pick suitable workloads.** Use Spot for stateless workers, batch jobs, and CI runners that checkpoint or retry. Do not use it for single-instance databases or anything with no retry path.
2. **Use ECS capacity providers with Fargate Spot** for interruptible ECS tasks, and keep on-demand capacity for the minimum needed to serve traffic.
3. **Diversify instance types and Availability Zones** in EC2 Auto Scaling groups, so one Spot pool shortage does not stop the fleet.
4. **Handle the two-minute interruption notice.** Listen for the Spot interruption signal (through instance metadata or EventBridge) and drain work cleanly.
5. **Make jobs idempotent and checkpointed.** Interrupted work should resume or retry without duplicating side effects.
6. **Set a mixed on-demand floor.** Keep enough on-demand capacity to meet the service level when Spot is unavailable.
7. **Monitor interruption rates and fallback.** Alert when Spot capacity falls back to on-demand too often, and review the cost saving with the data.

</details>

## 4. Rightsizing EC2, RDS, OpenSearch, and EBS

Many resources are larger than they need to be. AWS Compute Optimizer gives recommendations based on observed utilization, which makes rightsizing a low-risk first step when it is checked against real peak load.

<details>
<summary>Recommendations for rightsizing</summary>

1. **Enable AWS Compute Optimizer** for the accounts in scope, and let it collect enough data (it needs time to observe real usage).
2. **Review EC2 and Auto Scaling recommendations** and resize over-provisioned instances one at a time, starting with non-production.
3. **Check RDS instance classes** using CloudWatch CPU, memory, and IOPS metrics over a full business cycle before downsizing.
4. **Right-size OpenSearch domains** by reviewing CPU, JVM memory pressure, and storage use, and remove unneeded data nodes only after confirming shard and replica headroom.
5. **Review EBS volume types and sizes.** Move from older volume types to gp3 where performance allows, and shrink volumes that are mostly empty (note that EBS volumes cannot be shrunk in place; you must create a smaller volume and copy the data).
6. **Set a utilization threshold** (for example, sustained low CPU and memory) so rightsizing candidates are reviewed on a schedule, not ad hoc.
7. **Test performance after each change.** Watch latency and error rates for a full business cycle, and roll back the size if they worsen.

</details>

## 5. Non-Production Scheduling

Development, test, and staging resources often run all day and all weekend, even when nobody uses them. Stopping or scaling them down outside working hours is a simple saving.

<details>
<summary>Recommendations for non-production scheduling</summary>

1. **Tag every non-production resource** (for example, `environment=dev`) so scheduling rules can select them reliably.
2. **Stop EC2 instances on a schedule** with AWS Instance Scheduler or EventBridge Scheduler, and start them before the working day.
3. **Scale ECS services to zero desired count** outside working hours, and restore the desired count before the day starts.
4. **Stop RDS non-production instances** where the stop option fits, and remember that RDS restarts automatically after seven days, so schedule a re-stop or use a recurring action.
5. **Scale down OpenSearch non-production domains** where the service and version allow, after testing the change in a lower environment.
6. **Include Db2 instances on EC2** in the schedule, but confirm with the team that no batch jobs run outside working hours and that the startup procedure is tested.
7. **Keep an override path.** Give developers a documented way to extend or start a resource when they need it outside the schedule.

</details>

## 6. S3 Storage Lifecycle and Intelligent-Tiering

Data that is rarely read is often stored in the most expensive S3 class. Lifecycle rules and Intelligent-Tiering move objects to cheaper classes automatically, based on age or access pattern.

<details>
<summary>Recommendations for S3 storage</summary>

1. **Find the biggest buckets first** using S3 Storage Lens or Storage Class Analysis, and focus on buckets with the most data in the Standard class.
2. **Add lifecycle rules** that transition objects to cheaper classes after a set age, based on how often the data is read in practice.
3. **Use S3 Intelligent-Tiering** for data with unknown or changing access patterns. Note its monitoring charge per object, so it suits larger objects better than millions of tiny ones.
4. **Expire what is no longer needed** with lifecycle expiration rules, including incomplete multipart uploads and old noncurrent versions in versioned buckets.
5. **Check minimum storage duration and retrieval charges** before moving data to infrequent-access or archive classes, since early deletion and retrieval fees can erase the saving.
6. **Confirm compliance retention** with the owners before expiring data, and document the retention period in the bucket tag or the README for that bucket.
7. **Review monthly** with Storage Lens dashboards to catch growth early.

</details>

## 7. NAT Gateway Data-Processing Cost

NAT Gateways charge for every gigabyte they process, on top of the hourly fee. Traffic to AWS services such as S3 and DynamoDB often goes through the NAT Gateway by default, which adds cost that is avoidable.

<details>
<summary>Recommendations for NAT Gateway cost</summary>

1. **Measure NAT Gateway data processing** in Cost Explorer and CloudWatch (the `BytesOutToDestination` and related metrics), and find the largest sources of traffic.
2. **Add gateway VPC endpoints for S3 and DynamoDB.** These are free to use and keep that traffic off the NAT Gateway.
3. **Add interface VPC endpoints** for frequently used AWS services (for example, ECR, CloudWatch Logs, STS, and Secrets Manager) where traffic volume justifies the hourly endpoint cost. Compare the two costs first.
4. **Check cross-AZ traffic.** Keep ECS tasks and their dependencies in the same Availability Zone where the design allows, and review cross-AZ data transfer charges.
5. **Review VPC flow logs** (sampled or time-limited to control their own cost) to find unexpected destinations.
6. **Remove unneeded NAT Gateways** in non-production VPCs, or share one gateway across AZs only if the availability trade-off has been accepted.
7. **Retest after each change** to confirm that the endpoints' security policies still allow the traffic.

</details>

## 8. CloudWatch Logs Retention and Volume

CloudWatch Logs charges for ingestion and for storage. Log groups with no retention setting keep data forever, and verbose logging adds cost on every request.

<details>
<summary>Recommendations for CloudWatch Logs</summary>

1. **Set a retention period on every log group.** Log groups default to keeping logs indefinitely, so set retention based on the team's needs and any compliance rules.
2. **Find log groups with no retention** using the CLI or a Config rule, and set retention in a single, reviewed change.
3. **Reduce log volume at the source.** Lower verbose levels (such as DEBUG) in production, and remove logs on hot paths that add no value.
4. **Filter before ingestion** where possible, for example with subscription filters or by sending only needed fields.
5. **Export cold logs to S3** for long-term retention at lower cost, using an export task or Firehose, and then shorten the CloudWatch retention.
6. **Consider the Infrequent Access log class** for log groups that are rarely queried, after confirming the query and alerting needs.
7. **Check ECS and Lambda logging drivers** for duplicate or unused log streams.

</details>

## 9. Unused EBS Volumes and Old Snapshots

Detached EBS volumes and old snapshots keep billing after the instance that used them is gone. Cleanup is valuable but can delete data people still need, so it must be reviewed before anything is removed.

<details>
<summary>Recommendations for unused EBS volumes and snapshots</summary>

1. **Find unattached volumes** with the EC2 console filter (state `available`) or with the CLI, and list them with their tags and creation dates.
2. **Find old snapshots** and compare each one with the retention policy. Check whether an AMI or a backup plan still depends on it before deleting.
3. **Tag candidates instead of deleting them.** Mark them for review first, and give owners a fixed window to claim them.
4. **Use AWS Backup or Data Lifecycle Manager** to enforce snapshot retention automatically, so old snapshots do not build up again.
5. **Require approval before deletion.** Record the volume or snapshot ID, the owner, and the reason, and get sign-off in the change record.
6. **Take a final snapshot** of any volume that might be needed later, if the team's policy allows, before deleting the volume.
7. **Review monthly** with a scheduled report, so unattached volumes do not accumulate unnoticed.

</details>

## Sources

- r/devops discussion on ARM64 vs x86-64 cloud pricing: https://www.reddit.com/r/devops/comments/1y9rzgk/
