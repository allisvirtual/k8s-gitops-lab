# Quality criteria

How each metric is measured: what starts the clock, what stops it, how often it
runs and where the result goes. Fixed before the first real measurement run, so
that a number produced later cannot be reinterpreted to suit the result. A
change to this file after measuring has started invalidates the runs before it.

Points that still depend on work in progress are listed under
[Open points](#open-points) and are closed before the first real run.

## Principles

- **Same instrument for both setups.** Every metric is measured by the same
  script for push and pull, with only configuration changed (namespace, host).
- **One clock.** Start and stop are both taken on the machine that runs the
  script, so clock skew between machines does not enter the result.
- **Observe from outside.** Where possible the stop point is what a user of the
  service would see (`/version`, `/health` through the ingress), not what a tool
  reports about itself.
- **Defaults stay defaults.** Neither path is tuned for speed. ArgoCD keeps its
  default polling interval; Helm keeps its default rollout behaviour.
- **Spread, not a single number.** Results are reported as median plus minimum
  and maximum. One run of any metric is not evidence.

## Metrics

| Metric | Starts at | Stops at | Runs (k3d / AKS) | Maps to |
| --- | --- | --- | --- | --- |
| Lead time | `git push` of a code change under `demo-api/` | `/version` returns the new tag | 10 / 3 | DORA lead time for changes |
| Drift | manual `kubectl` change against the cluster | live state equals Git again, or the window ends | 5 / 3 per scenario | environment consistency |
| Recovery | recovery action issued | all pods Ready on the last good release | 5 / 3 | DORA failed deployment recovery time, ISO 25010 recoverability |
| Rebuild | no cluster exists | both releases answer on `/version` | 3 / 3 | ISO 25010 installability |

Runs are per setup. Each metric is detailed below.

### Lead time

- **Start:** the timestamp taken immediately before the script runs `git push`
  of a commit that changes `demo-api/`.
- **Stop:** the first response from `/version` that returns the tag CI built
  from that commit (`0.0.0-g` plus the short SHA). Polled every second on
  `localhost` (push) and `gitops.localhost` (pull).
- **What it includes:** the full delivery path. Push: CI build, then
  `helm upgrade`. Pull: CI build, then the commit of the new tag to `config/`
  made by CI, then ArgoCD noticing the change and syncing (see
  [ADR-006](adr/0006-image-tag-update-strategy.md)).
- One push starts one run for both setups at the same time, so both are timed
  against the same commit and the same CI build.

### Drift

Three scenarios, each a change made directly against the cluster, bypassing
Git:

| Scenario | Change | Back to normal when |
| --- | --- | --- |
| Scale | `kubectl scale` to 5 replicas | 2 replicas, all Ready |
| Config | `kubectl set env` of `DEMO_API_VERSION=drift` | `/version` returns the tag from Git again |
| Delete | `kubectl delete` of the Service | Service exists and `/version` answers |

- **Start:** the timestamp immediately after the `kubectl` command returns.
- **Stop:** the "back to normal" condition above holds, or the observation
  window of 10 minutes ends.
- A run that hits the window is recorded as **not reverted**, not as 600
  seconds. For the push path this is the expected outcome, since nothing
  watches the cluster between deployments, and it is part of the result.

### Recovery

- **Broken release:** the current release deployed with `breakHealth=true`,
  which makes `/health` fail and the readiness probe with it.
- **Start:** the timestamp immediately before the recovery action. Push:
  `helm rollback`. Pull: `git push` of a `git revert` of the breaking commit.
- **Stop:** the deployment has finished rolling out on the last good release:
  every pod Ready, no pod left from the broken ReplicaSet, and `/health` returns
  `Healthy`.
- **Why the clock does not start when the service fails:** the readiness probe
  keeps broken pods out of the Service and the rolling update never removes a
  working pod first, so users keep being served by the old pods. The visible
  failure is a stalled rollout, not an outage. Recovery therefore measures how
  long it takes each path to get from "decided to recover" to a clean state.

### Rebuild

- **Start:** the timestamp before `cluster-up.ps1` on a machine with no cluster
  (k3d), or before `terraform apply` on an empty subscription (AKS).
- **Stop:** `/version` returns the tag from `config/values/local.yaml` on both
  hosts.
- **Also recorded:** the number of manual steps, counted as commands typed or
  buttons clicked by a person between start and stop.
- The Docker image cache on the machine is kept between runs and stated as
  such; the GHCR image is pulled fresh by the cluster each time.

## Protocol

- Same machine, no heavy background load, nothing else running in the cluster.
- The local cluster is recreated from
  [`infra/local/k3d-cluster.yaml`](../infra/local/k3d-cluster.yaml) before each
  measurement session, not before each run.
- Push and pull run in separate namespaces (`default` and `gitops`) on separate
  hosts, so ArgoCD self-heal never touches the push release.
- Every run is scripted. A run that fails for a reason outside the experiment
  (network down, CI outage) is discarded and logged, not repaired by hand.

## Results format

One CSV per metric (and per drift scenario) in `docs/results/`, one row
per run:

```
setup, environment, run, seconds, timestamp
```

- `setup`: `push` or `pull`
- `environment`: `k3d` or `aks`
- `run`: run number within the session
- `seconds`: measured duration, empty when a drift run was not reverted
- `timestamp`: start of the run, ISO 8601 in UTC

Raw CSVs stay in the repository next to the analysis, so every reported number
can be traced to the runs that produced it.

## Known biases

- **ArgoCD polling.** ArgoCD checks Git every 120 seconds plus up to 60 seconds
  of jitter. This dominates pull-side lead time and recovery time. It is kept at
  the default on purpose and stated with every result, rather than tuned away.
- **Shared hardware.** The local cluster runs on the development machine, so
  local timings include noise from that machine.
- **Hosted CI runners.** Build jobs run on GitHub-hosted runners and can queue.
  Both setups share the same build, so the queue time affects both equally, but
  it widens the spread.
- **Learning effect.** Repeated runs can get faster as caches warm up. Run order
  is recorded so this stays visible.
- **k3s is not upstream Kubernetes.** The AKS runs exist partly to check that
  local results carry over.

## Open points

To be closed before the first real run:

- **How a broken release is deployed on each path.** Push uses
  `--set breakHealth=true`. The pull path needs a commit that affects only the
  `gitops` release, since `config/values/local.yaml` is shared by both.

Closed:

- **How the pull path receives a new tag:** CI commits it to `config/`, decided
  in [ADR-006](adr/0006-image-tag-update-strategy.md).
