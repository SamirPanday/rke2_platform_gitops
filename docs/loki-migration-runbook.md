# Loki SingleBinary-to-Distributed Migration Runbook

This runbook migrates the existing Loki Argo CD Application through the chart's
supported deployment modes. It includes checks for ingestion gaps and query
availability.

## Important scope and availability notes

- The migration uses the existing `loki` Application in the `monitoring` namespace.
  Do not create a second Loki Application or namespace for these stages.
- The current selection in
  `clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml` is
  `values-single-binary.yaml`. That ApplicationSet currently targets Prod only; a
  profile change there changes Prod.
- The profiles in this repository currently use one replica and replication factor
  1. They are suitable for a controlled test, not a production high-availability
  migration. Size the profiles for the target cluster before using them in Prod.
- Overlap modes keep adjacent layouts present during a transition, but do not
  guarantee zero downtime. A single replica, RF 1, storage issues, or scheduling
  delays can still interrupt queries or ingestion.
- Keep the Loki chart pinned at `7.5.0` throughout this topology migration.

The stages are:

```text
SingleBinary
  -> SingleBinary<->SimpleScalable
  -> SimpleScalable
  -> SimpleScalable<->Distributed
  -> Distributed
```

## 1. Preflight

Confirm the current application is healthy, the Loki S3 Secret exists, and the
storage services and claims are present:

```sh
kubectl -n argocd get application loki
kubectl -n monitoring get pods,svc,pvc -o wide
kubectl -n seaweedfs get pods,svc,pvc -o wide
kubectl get storageclass
kubectl -n monitoring get secret loki-s3
```

The last command shows the Secret's metadata, not its credential values. Do not
print or commit Secret data.

In Longhorn, back up every PVC in `seaweedfs` (masters, volume servers, and filer)
and the current Loki SingleBinary PVC. Confirm that all backups completed and are
available in the NFS backup target. A snapshot or a backup still in progress is not
a verified recovery point. Do not delete the old Loki PVC during the migration.

Confirm Alloy is configured to push to the stable gateway endpoint:

```text
http://loki-gateway.monitoring.svc/loki/api/v1/push
```

The endpoint is in `apps/platform/monitoring/alloy/values.yaml`. If it was just
changed, commit and push that change, wait for the Alloy Application to sync, and
verify ingestion before changing Loki's mode.

### Verify Grafana's Loki data source

Alloy's URL is the **write/push** endpoint. Grafana has a separate **read/query**
data source; changing Alloy does not update it. In Grafana, open
**Connections → Data sources → Loki** and check its URL:

- If it points to the SingleBinary service, such as
  `http://loki.monitoring.svc.cluster.local:3100`, change it to
  `http://loki-gateway.monitoring.svc`.
- If it already points to `http://loki-gateway.monitoring.svc`, leave it as is.

Use the gateway base URL (port 80), not Alloy's full
`/loki/api/v1/push` endpoint. Select **Save & test** and verify the data source
connects before starting the topology migration. Grafana is deployed inside the
cluster here, so the in-cluster Service URL is appropriate. This repository's
Grafana values do not configure a Loki data source, so check or update it in the
Grafana UI.

## 2. Start an end-to-end test log

Alloy discovers Kubernetes pod logs. Create a test pod that continuously emits a
distinctive line:

```sh
kubectl run loki-migration-check \
  -n default \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sh -c 'while true; do echo loki-migration-check; sleep 5; done'
```

Check that the pod itself is still producing logs:

```sh
kubectl get pod loki-migration-check -n default
kubectl logs loki-migration-check -n default --timestamps=true --tail=20
```

In Grafana, open **Explore**, select the Loki data source, and run:

```logql
{pod="loki-migration-check"} |= "loki-migration-check"
```

Set the time range to the last 15 minutes and confirm recent entries appear. Leave
the test pod running through all migration stages. Also note a query and time range
for logs that existed before the migration; use them to check historical reads
after each stage.

### Grafana check for gaps

In Grafana Explore, switch to a time-series/metrics query and run:

```logql
sum(count_over_time({pod="loki-migration-check"} |= "loki-migration-check" [1m]))
```

At one line every five seconds, expect roughly 12 lines per minute. The exact count
can vary with collection and query-window alignment. Look for repeated empty or
zero intervals, not a single low point. A gap in this query while the test pod's
`kubectl logs` output continues suggests an ingestion-path problem. Recheck after
a few minutes: buffering or retries can delay arrival without permanently losing
the lines.

The profiles currently disable Loki chart self-monitoring. Do not assume a Loki
dashboard or Loki-specific Prometheus metrics are available unless you have
separately configured scraping and dashboards.

## 3. Check query API availability during the change

The log graph checks end-to-end ingestion; separately probe the gateway query API
to detect query failures during the rollout.

In one terminal, start a port-forward and leave it running:

```sh
kubectl -n monitoring port-forward svc/loki-gateway 3100:80
```

In a second Linux terminal, poll the query API every five seconds. The command
records HTTP failures to `/tmp/loki-query-probe.log`; stop it with `Ctrl+C` after
the migration:

```sh
while true; do
  now=$(date -Is)
  start=$(date -u -d '2 minutes ago' +%s%N)
  end=$(date -u +%s%N)
  if curl --silent --show-error --fail --max-time 5 --get \
    'http://127.0.0.1:3100/loki/api/v1/query_range' \
    --data-urlencode 'query={pod="loki-migration-check"}' \
    --data-urlencode "start=${start}" \
    --data-urlencode "end=${end}" \
    --data-urlencode 'limit=1' \
    >/dev/null; then
    echo "$now query-ok"
  else
    echo "$now query-failed"
  fi
  sleep 5
done | tee /tmp/loki-query-probe.log
```

This probes the in-cluster Loki gateway service through `kubectl port-forward`; it
does not test an external ingress or a client outside the cluster. A failed request
is evidence of a query-path interruption from this probe's perspective. If the
port-forward itself disconnects, record that as a probe interruption and verify
from Grafana or restart the forward before drawing conclusions.

## 4. Render and select each stage

For each stage:

1. Change only the Loki list element's `valuesFile` in
   `clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml`.
2. Render the selected profile locally. Rendering does not deploy anything:

   ```sh
   helm template loki \
     --repo https://grafana.github.io/helm-charts loki \
     --version 7.5.0 \
     --namespace monitoring \
     --values apps/platform/monitoring/loki/values-single-binary-to-simple-scalable.yaml \
     > /tmp/loki-rendered.yaml
   ```

   Use the filename for the stage you are about to select.
3. If rendering succeeds, inspect the diff, then commit and push the ApplicationSet
   change. Argo CD deploys the new selection; do not also run `helm upgrade`.
4. Watch the Application and the workloads:

   ```sh
   kubectl -n argocd get application loki -w
   kubectl -n monitoring get deploy,statefulset,pods,svc,pvc -o wide
   ```

5. Confirm the expected workloads are Ready, the test log query is receiving new
   entries, the historical query still works, and the query probe has no failures.
   Inspect events and the Alloy/Loki pod logs if any check fails:

   ```sh
   kubectl -n monitoring get events --sort-by=.lastTimestamp
   kubectl -n monitoring get pods -o wide
   ```

   Use `kubectl logs -n monitoring <pod-name> --since=15m` for the relevant Alloy,
   gateway, or Loki pod. Do not advance until the stage is stable and checks pass.

Use these profile files in this order:

| Stage | `valuesFile` | Expected topology |
| --- | --- | --- |
| 1 | `values-single-binary-to-simple-scalable.yaml` | SingleBinary and SimpleScalable overlap |
| 2 | `values-simple-scalable.yaml` | SimpleScalable only |
| 3 | `values-simple-scalable-to-distributed.yaml` | SimpleScalable and Distributed overlap |
| 4 | `values-distributed.yaml` | Distributed only |

The full paths are under `apps/platform/monitoring/loki/`.

### What to look for at each stage

- **Stage 1:** Both SingleBinary and the SimpleScalable read/write/backend targets
  are configured. Wait for the new targets to be Ready before moving on.
- **Stage 2:** SingleBinary is scaled to zero; SimpleScalable remains active.
- **Stage 3:** SimpleScalable and Distributed targets coexist. Confirm the
  Distributed components, including ingesters, are Ready before proceeding.
- **Stage 4:** Distributed remains active and SimpleScalable read/write/backend
  targets are scaled to zero. Confirm old workloads are gone and Distributed
  ingestion and queries still work.

## 5. Decide whether downtime occurred

Evaluate query availability and ingestion separately:

- **Query-path interruption:** one or more `query-failed` entries in the probe log
  indicate failed query requests during those timestamps. A successful Argo CD
  sync alone cannot rule this out.
- **Ingestion interruption or delay:** the test pod continues to emit lines, but
  Grafana shows a sustained gap in the test-log stream or its one-minute count.
  Check Alloy logs for push, timeout, or retry errors. Re-query after a few minutes
  to distinguish delayed delivery from lines that never arrived.
- **Test generator interruption:** if `kubectl logs` also has a gap, check the
  test pod's status and restart count; that gap does not by itself prove Loki was
  down.
- **Historical-read problem:** if the pre-migration query no longer returns known
  logs, investigate object-store connectivity, bucket/schema settings, and Loki
  query errors before continuing.

Keep the Grafana time range and probe log covering the whole migration. If there
are no query failures and no sustained test-log gaps after allowing for delivery
latency, the checks found no observable interruption. They cannot prove that every
client experienced zero downtime; use probes representative of your real client
path for that level of assurance.

## 6. Rollback and cleanup

If a stage fails, stop advancing. Re-select the last known-good profile in the
ApplicationSet, commit and push that change, then verify Argo CD, ingestion, and
queries again. Rollback is not a substitute for restoring corrupted or deleted
object-store data; that is why the Longhorn backups are a preflight requirement.

Keep prior profiles and the old SingleBinary PVC for the rollback period you
choose. After the final stage is stable and checks are complete, stop the query
probe and delete the test pod:

```sh
kubectl delete pod loki-migration-check -n default
```
