# CI/CD and Image Tagging for Microservices

This page summarizes common patterns for building, tagging, promoting, and deploying microservice container images. It is based on a community discussion of how different organizations run their pipelines. There is no single right answer. The goal is traceability, repeatable promotion, and a clear record of what runs in each environment.

<details>
<summary>1. Image tagging strategy</summary>

1. **Build once, promote the same image.** Build the container image one time, push it to the registry, and promote that same artifact through QA, staging, and production. Do not rebuild for each environment, because a rebuild can produce a different image.
2. **Tag with the commit SHA for every build.** A short Git SHA on each merge gives an exact link from a running image back to its source. Store the full SHA as an image label as well.
3. **Use semantic versions for releases.** Releases get a version such as `1.2.3`. A matching Git tag lets anyone find the commit for a release directly.
4. **Track the image digest in the deployment.** Tags can be moved, but a digest (`image@sha256:...`) cannot. Record the digest in the manifest or values file once the image is published.
5. **Avoid `latest` and mutable tags in production.** Use them only for development convenience, and never as the only reference for a deployed version.
6. **Name the tag with the build number when a registry needs it.** Some teams combine a version and a CI build number, such as `1.0-9`. Pick one scheme per registry and document it.

</details>

<details>
<summary>2. Promoting an image across environments</summary>

1. **Promote by reference, not by rebuild.** Moving to staging or production means pointing that environment at the same version or digest that passed the previous stage.
2. **Gate each promotion on tests.** Run acceptance tests in each environment, and promote only after they pass. Environments do not all need to run the same version at the same time.
3. **Make promotion an explicit change.** A pull request that updates the environment's version, or a deliberate retag by a pipeline step, gives a clear audit record.
4. **Keep rollback simple.** Keep the previous version reference in the environment's history, so a rollback is another reviewed change, not a rebuild.
5. **Use separate registries or repositories for release artifacts** if you need stricter access control for production images.

</details>

<details>
<summary>3. Deployment model: GitOps or pipeline push</summary>

1. **GitOps (Argo CD or Flux) is the common pattern for Kubernetes.** The cluster pulls its desired state from Git and syncs it, so Git becomes the record of what runs.
2. **Let CI build, test, scan, and push, then open a pull request.** The pipeline updates the image version in the environment repository. Merging the pull request is the deployment.
3. **Avoid direct `kubectl` from CI.** Pipelines with cluster credentials are a larger security target than a pull-based controller that only reads Git.
4. **Pipeline push is simpler for small setups.** Some teams deploy with Jenkins, Azure DevOps, or Ansible jobs that run `helm upgrade`. This works, but the audit trail and drift detection are weaker than GitOps.
5. **Separate the environments.** Many teams give each environment its own cluster, or at least its own namespace and repository path, so a promotion cannot accidentally reach production.

</details>

<details>
<summary>4. Helm charts and manifests</summary>

1. **Keep the image version in values, not in templates.** A values file per environment holds the image tag or digest, and the chart stays the same across environments.
2. **Separate chart versions from image versions.** The image changes on every release. The chart changes only when its templates change. Some teams bump the chart's `appVersion` when the image changes, and bump the chart version separately.
3. **Use plain manifests or Kustomize for internal services.** Helm is most useful for charts shared with other teams or published outside the organization. Kustomize overlays work well for environment differences without templating.
4. **Store the environment repository separately from the source code** if the platform team owns deployments. Teams that keep Helm values in the source repository get simpler reviews for their own services.
5. **Pin chart and image versions** in the environment repository, so a deployment is reproducible from Git alone.

</details>

<details>
<summary>5. Progressive delivery (canary and blue-green)</summary>

1. **Start with native Kubernetes rolling updates.** Most services need only a `RollingUpdate` strategy, correct readiness probes, and a `PodDisruptionBudget` (see [PodDisruptionBudgets that block drains](pdb-blocking-drains.md)).
2. **Use Argo Rollouts or Flagger for critical services.** They add canary and blue-green strategies, with analysis steps that can stop a rollout when error rates rise.
3. **Define success metrics before the rollout.** A canary is only as good as the checks that decide whether to continue or roll back.
4. **Keep rollout strategy in Git** alongside the rest of the deployment, so changes are reviewed like any other.
5. **Do not mix two rollout managers** on the same workload. Pick either the Deployment controller or Argo Rollouts for each service.

</details>

<details>
<summary>6. End-to-end flow example</summary>

1. **Commit:** a change is merged to the main branch.
2. **Build and test:** CI runs unit and integration tests and builds the image.
3. **Scan and publish:** the image is scanned for vulnerabilities, then pushed to the registry with its SHA tag. Release builds also get a semantic version tag.
4. **Update the environment repository:** the pipeline opens a pull request that sets the new image version in the development or staging values.
5. **Sync staging:** after the pull request is merged, the GitOps controller deploys to staging.
6. **Acceptance:** tests run in staging. If they pass, a pull request promotes the same version to production.
7. **Sync production:** after a reviewed merge, the GitOps controller rolls out to production, with progressive delivery where the service needs it.
8. **Rollback:** revert the pull request that changed the version.

</details>

<details>
<summary>7. Common pitfalls</summary>

1. **Rebuilding for each environment**, so production runs an image nobody tested.
2. **Using mutable tags** such as `latest`, which change what is running without any change in Git.
3. **Storing secrets in Git** or in pipeline logs. Use a secrets manager and a sync operator instead.
4. **Giving CI cluster-admin credentials** that can change anything in production.
5. **Making manual changes in the cluster** that never reach Git, which causes drift and surprises at the next sync.
6. **Letting each team invent its own scheme.** A small set of shared conventions for tags, labels, and promotion saves time at scale.

</details>

## Sources

- Community discussion on CI/CD and image tagging for microservices: https://www.reddit.com/r/kubernetes/comments/1x8d5hj/
