# Troubleshooting OOM Kills in Kubernetes, Step by Step

This guide walks through a real-style investigation of a container that was killed for running out of memory. It is based on a detailed write-up by rtfm.co.ua (see Sources). It starts with the basics, then gives the investigation in order. You do not need Linux expertise to follow it, but you will need `kubectl` access and, for the node-level steps, SSH access to the node.

<details>
<summary>Part 1: Basics you need first</summary>

**What is memory in a container?** A container is a normal Linux process (or group of processes) with boundaries around it. Memory used by those processes counts against the container.

**Requests and limits.** In a pod spec, you can set:
- **Request** (`resources.requests.memory`): the amount the scheduler uses to pick a node. It is a reservation for placement, not a hard cap.
- **Limit** (`resources.limits.memory`): the hard maximum the container may use.

```yaml
resources:
  requests:
    memory: "640Mi"
  limits:
    memory: "1Gi"
```

If a container tries to use more than its limit, the kernel stops it. Kubernetes does not stop it gracefully.

**cgroups.** Linux control groups (cgroups) group processes and enforce limits on them. Kubernetes puts each container into its own cgroup, and the memory limit is written into that cgroup. On systemd-based nodes, you find these under `/sys/fs/cgroup/kubepods.slice/`.

**The OOM killer.** When a cgroup hits its memory limit and the kernel cannot free memory, it runs the out-of-memory (OOM) killer. It picks a process and sends it SIGKILL, which cannot be caught or handled. If the cgroup is set to kill its whole group, every process in the container dies.

**Exit code 137.** A process killed by SIGKILL exits with code 128 + 9 = 137. Seeing `137` usually means something killed the process, and an OOM kill is the most common cause in Kubernetes.

**OOMKilled.** When the container's main process is killed by the OOM killer, Kubernetes shows the reason `OOMKilled` in the container's last state. Restarts often follow.

**Memory metrics (cAdvisor).** The kubelet's built-in cAdvisor exports container memory metrics. Three matter most:
- `container_memory_usage_bytes`: total memory the cgroup uses, including page cache.
- `container_memory_working_set_bytes`: usage minus inactive file cache. It is the number Kubernetes uses for eviction decisions, and it is usually the best dashboard signal.
- `container_memory_rss`: memory held in anonymous pages (roughly the heap and stacks). Shared pages are counted once per process here, so summing RSS over processes can exceed what the cgroup actually uses.

**Important:** scrape intervals can miss short spikes. A process can allocate hundreds of megabytes in a fraction of a second and be killed before the metric shows it. This is why a dashboard can look fine while the kernel logs an OOM.

</details>

<details>
<summary>Part 2: Step 1: Confirm the container was OOM-killed</summary>

Start from Kubernetes, not from the node.

```bash
kubectl -n <namespace> get pods
kubectl -n <namespace> describe pod <pod-name>
```

In the output, look at the **Last State** section of the container:

```text
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137
```

For a quick check across a namespace:

```bash
kubectl -n <namespace> get pod <pod-name> \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}{"\n"}'
```

- `OOMKilled` and exit code 137: the memory limit was hit.
- Other reason or exit code: look elsewhere first (for example, a failed probe or an application error).

</details>

<details>
<summary>Part 3: Step 2: Check the memory limit and usage trend</summary>

1. Confirm the limit the container really has:

```bash
kubectl -n <namespace> get pod <pod-name> \
  -o jsonpath='{.spec.containers[*].resources}{"\n"}'
```

2. Check usage in your monitoring system. A useful PromQL set:

```promql
container_memory_working_set_bytes{namespace="<ns>", pod="<pod>", container="<container>"}
container_memory_usage_bytes{namespace="<ns>", pod="<pod>", container="<container>"}
kube_pod_container_resource_limits{namespace="<ns>", pod="<pod>", resource="memory"}
```

3. Look for a slow climb toward the limit (a leak or growing cache) or a sudden jump (a burst of work or a large allocation). A sudden jump may not show at all if the scrape interval is longer than the spike. Treat the dashboard as a hint, not proof.

</details>

<details>
<summary>Part 4: Step 3: Read the node's kernel log</summary>

The kernel records every OOM kill. Find the node the pod ran on:

```bash
kubectl -n <namespace> get pod <pod-name> -o wide
```

Then on that node (SSH or a debug session):

```bash
sudo dmesg -T | grep -iE "oom|killed process" | tail -50
# or, on systemd nodes:
sudo journalctl -k --since "2 hours ago" | grep -iE "oom|killed process" | tail -50
```

A typical OOM record includes:
- `memory: usage X kB, limit Y kB`: the cgroup's usage and limit at the time of the kill. If usage equals the limit, the container really hit its ceiling.
- `oom_memcg=...` and `task_memcg=...`: which cgroup ran out of memory and which task was chosen.
- `Killed process <PID> (<name>)` with `total-vm`, `anon-rss`, and `file-rss`: the process the killer picked, and its memory.

If you see several `Killed process` lines, the container had more than one process. Each one is listed separately.

</details>

<details>
<summary>Part 5: Step 4: Map the pod to its cgroup and see what is inside</summary>

Use the pod's UID and container ID to find its cgroup directory on the node.

```bash
kubectl -n <namespace> get pod <pod-name> -o jsonpath='{.metadata.uid}{"\n"}'
kubectl -n <namespace> get pod <pod-name> \
  -o jsonpath='{.status.containerStatuses[?(@.name=="<container>")].containerID}{"\n"}'
```

On the node, the path looks like this (dashes in the pod UID become underscores):

```text
/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/
  kubepods-burstable-pod<uid_with_underscores>.slice/
    cri-containerd-<container-id>.scope/
```

Inside that directory:

```bash
cat cgroup.procs        # process IDs in the container
cat cgroup.threads      # thread IDs, which can differ from processes
cat memory.max          # the limit in bytes
cat memory.current      # current usage in bytes
cat memory.events       # counters such as oom and oom_kill
grep -E "^(anon|file|shmem|kernel) " memory.stat
```

`memory.events` shows how many times the limit was hit and how many kills happened. `memory.stat` breaks usage into anonymous memory (heap, Python objects, stacks), file cache, shared memory, and kernel memory.

Check each process in the list with `ps -o pid,rss,cmd -p <pid list>` to see which one uses the most memory.

</details>

<details>
<summary>Part 6: Step 5: Count processes and threads before blaming the code</summary>

A container can run several processes. Web servers such as Gunicorn start a master and several workers, and each worker has its own memory. Two rules help:

1. **Count the processes in a healthy pod** and compare with the number in the cgroup. If the healthy pod has three processes and the killed one had six, look at the worker count and any extra processes.
2. **Remember that RSS is per process.** Shared pages (for example, loaded libraries) are counted by each process that uses them, so the sum of RSS can be larger than the cgroup's usage. Use `memory.current` for the cgroup total.

In the article, a suspicious killed PID did not appear in the cgroup's process list. It was probably a thread sharing memory with a killed process. Threads and shared memory are a common source of confusion, so check `cgroup.threads` as well as `cgroup.procs`.

</details>

<details>
<summary>Part 7: Step 6: Decide what to change</summary>

Choose the fix based on what you found:

| What you found | Likely action |
| --- | --- |
| Usage is steadily rising | Look for a leak in the app; profile memory; check cache growth |
| Usage jumps in a short burst | Limit the work per request or batch; reduce worker count; add headroom |
| Several worker processes each use a lot | Reduce worker count, or raise the limit so they fit |
| Limit is far above normal usage | Check the limit is not too low for the peak |
| Limit is well below the peak | Raise the limit and recheck scheduling (the request sets placement) |
| Only one OOM ever, usage normal otherwise | Keep watching; record the event; a single spike may need no change |

Change one thing at a time, and watch the metrics and `OOMKilled` events after each change.

</details>

<details>
<summary>Common pitfalls</summary>

1. **Trusting the dashboard alone.** A scrape interval can miss a short spike. Check kernel logs on the node.
2. **Setting the limit equal to the request by habit.** It can be right, but check the peak, not the average.
3. **Ignoring child processes.** A web server with many workers multiplies memory use.
4. **Confusing RSS with cgroup usage.** Summed RSS can exceed the real cgroup total because shared pages are counted several times.
5. **Assuming the app is at fault.** Sometimes the limit is simply too low for normal peaks. The article's author found no single root cause and treated the first OOM as an event to watch.

</details>

## Sources

- rtfm.co.ua, "Kubernetes: a detective work with the OOM killer, Linux cgroups and cAdvisor container_memory": https://rtfm.co.ua/en/kubernetes-a-detective-work-with-the-oom-killer-linux-cgroups-and-cadvisor-container_memory/
- Kubernetes documentation on resource management for pods and containers: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
