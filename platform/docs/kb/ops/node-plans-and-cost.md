---
title: One 8 GB node, one 4 GB node, and the sandbox node off unless sessions are wanted, to keep the bill near €45
kind: decision
area: ops
tags: [cost, capacity, node-group, upcloud, sandbox, plan]
learned: 2026-11-21
updated: 2026-12-27
where:
  - infra/cluster/nodes.tf
  - infra/cluster/variables.tf
  - infrastructure/controllers/monitoring/kube-prometheus-stack.yaml
  - infrastructure/controllers/monitoring/loki.yaml
  - infrastructure/configs/monitoring/rules.yaml
---

# One 8 GB node, one 4 GB node, and the sandbox node off unless sessions are wanted

**Decision (2026-12-26):** cut the bill from about €51 to about €45 a month:
`default` is 1× STARTER-2xCPU-8GB (~€18), and a second group, `small`, is
1× STARTER-2xCPU-4GB (~€12).

- **Accepted:** while the 8 GB node is drained or down, not everything fits
  on the 4 GB one. Pods stay Pending until it's back, apps first
  (PriorityClass `tenant`). The other way round fits.
- Measured 2026-12-26 on 2× 8 GB: the nodes used 7.7-8.4 GiB together over
  14 days (of about 11.4 GiB now); all pods on one node, each DaemonSet
  counted once, used 5.4 GiB and requested 5.4 GiB.
- **2× 4 GB doesn't fit** even with nothing drained: about 7.6 GiB in all.
- **Prometheus, Grafana and Loki stay off the 4 GB node** (node affinity,
  `pool` not `small`). Kubernetes doesn't move pods back once the 8 GB node
  returns, so the 4 GB one would stay nearly full. The price: monitoring is
  down while the 8 GB node is.
- **The chart's `KubeMemoryOvercommit` alert is off** (2026-12-27): it fires
  when the pods' requests don't fit without the largest node, so with these
  nodes it always would. `ClusterMemoryOvercommit` replaces it and fires when
  they no longer fit on the 8 GB node. With 2× 8 GB again, turn the chart's
  alert back on and drop ours.
- The two nodes are in different groups, so `anti_affinity` no longer keeps
  them on different hosts.

**Decision (2026-11-21), the 2× 8 GB part replaced by the one above:** cut the bill from about €75 to about €51 a month.

- `default` goes back to 2× STARTER-2xCPU-8GB (~€18 each), from 2×
  STARTER-2xCPU-16GB (~€24), which it had been on since 2026-11-01.
- The `sandbox` node group (STARTER-2xCPU-4GB, ~€12 a month if left on)
  exists only while `tofu apply -var sandbox_nodes=1` says so (`count` on
  the resource). How: [sandbox-sessions runbook](../../runbooks/sandbox-sessions.md).

**Why:**

- One person uses the platform, and agent sessions are rare. An idle
  sandbox node was 16% of the bill, and nodes are billed by the hour.
- On one node the limit is CPU requests (2 cores), not memory
  ([drain-cpu-budget](drain-cpu-budget.md)), so most of the 16 GB sat
  unused. On 2026-11-01 one node ran everything in about 5.5 GiB, against
  about 7.6 GiB allocatable on an 8 GB node. Measured again 2026-11-21
  before the move (`kubectl top pods`): the pods on both default nodes
  used about 5.7 GiB, so about 4.9 GiB on one node with each DaemonSet
  counted once; memory requests were about 5.3 GiB. It fits, with less
  headroom than CPU.
- The plan change replaces `default` under `create_before_destroy`: the
  new group comes up before the old one is deleted. The old group's last node
  hung on `run-demo`'s single-instance database
  ([cnpg-single-instance-pdb](../data/cnpg-single-instance-pdb.md)), and
  `MaxcloudReconcileErrors` fired while pods moved
  ([reconcile-errors-during-node-replacement](../monitoring/reconcile-errors-during-node-replacement.md)).

**Gotcha: a node group can't be scaled to 0.** The provider (v5.48.0)
accepts `node_count = 0`, but the PATCH it sends is `{}`: UpCloud's Go
client drops a zero `count`. The API answers 200 with `"count": 1`, and
tofu fails with `produced an unexpected new value: .node_count: was
cty.NumberIntVal(0), but now cty.NumberIntVal(1)`. `upctl kubernetes
nodegroup scale --count 0` sends the same `{}` (see `upctl --debug`). So
the group is created and deleted instead of scaled.

**Rejected:**

- **One default node (~€39 in all):** every kured reboot, UKS upgrade and
  host failure would take everything down.
- **Merging the two Object Storage instances (−€5):** the maxcloud
  controller's sub-account would no longer be scoped to the apps' instance.
- **Standard instead of MaxIOPS block storage (about −€2):** see
  [block-storage-tiers](../data/block-storage-tiers.md).

**Revisit when:**

- apps being down while the 8 GB node reboots gets annoying, or pods get
  evicted for memory: go back to 2× 8 GB (+€6), or to STARTER-4xCPU-16GB (about
  €28 a node) if CPU is short too
  ([node-autoscaling-burst-pool](node-autoscaling-burst-pool.md));
- agent sessions become a daily thing: leaving the node on costs about
  €12 a month.
