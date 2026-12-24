# Platform GitOps Repository

This repository is the desired state for shared cluster platform services and their
tenants. Monitoring and SeaweedFS object storage are currently configured platform services.

## Repository model

```text
clusters/rke2-prod/root-application.yaml
  -> clusters/rke2-prod/appProjects/
  -> clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml
  -> clusters/rke2-prod/applicationsets/object-storage-applicationset.yaml
  -> clusters/rke2-prod/applications/loki-bucket-init.yaml
```

Platform applications are installed once per cluster. The tenant `AppProject` and
`ApplicationSet` are currently commented out, so tenant directories do not yet create
Argo CD Applications. Do not create tenant Applications manually in the Argo CD UI.

## First use

1. Confirm `origin` points to the intended GitHub repository:

   ```sh
   git remote -v
   ```

   The Argo CD manifests currently point to
   `https://github.com/SamirPanday/rke2_platform_gitops`. If you fork or move this
   repository, update the manifests' `repoURL` values as well as your local Git remote;
   changing one does not change the other.

2. Review the platform chart versions and values under `apps/platform/`.
3. Review the tenant chart and example values under `charts/tenant/` and `tenants/`.
4. Install the root Application:

   ```sh
   kubectl config current-context
   kubectl apply -f clusters/rke2-prod/root-application.yaml
   ```

   Confirm the displayed context is the intended cluster before applying.

5. Tenant onboarding is not active yet. Before enabling it or onboarding a real tenant,
   review the tenant AppProject permissions and test namespace ownership, NetworkPolicies,
   quotas, and service-account token behavior.

The tenant chart does not create Grafana organizations or users. Add SSO or a controlled
provisioning workflow before automating user lifecycle management.

## Local Git workflow

The local folder name and the GitHub repository name are separate. VS Code labels a
repository using its local folder/workspace name; changing `origin` does not rename that
folder. Rename the local folder and reopen it in VS Code if you want the Source Control
label to change.

To publish changes:

```sh
git status --short --branch
git add <files>
git commit -m "Describe the change"
git push origin main
```

In VS Code, **Staged Changes** are ready to commit but are not committed yet. Push
publishes commits only; it does not include staged or unstaged edits. If status says
`ahead N`, those are local commits that still need to be pushed. Check `git status`
before retrying a commit so you do not create an unnecessary duplicate commit.

## How the directories fit together

This repository contains three different kinds of files:

1. **Kubernetes manifests**: ordinary resources such as `Namespace`,
   `NetworkPolicy`, and Argo CD custom resources.
2. **Helm chart files**: reusable templates that generate Kubernetes manifests.
3. **Helm values**: input data supplied to those templates or to an upstream chart.

```text
repository-root/
├── apps/       Shared platform chart values
├── charts/    Helm charts owned by this repository
├── clusters/  Argo CD wiring for each Kubernetes cluster
├── tenants/   One directory and values file per tenant
├── policies/  Policies outside the tenant chart
└── README.md
```

### `apps/`

`apps/platform/` organizes values for shared applications by purpose. The monitoring
configuration currently lives under:

```text
apps/platform/
└── monitoring/
    ├── kube-prometheus-stack/values.yaml
    ├── loki/values.yaml
    └── alloy/values.yaml

apps/platform/object-storage/seaweedfs/values.yaml
```

These are not the charts themselves. The platform `ApplicationSets` install the
upstream charts and pass these files as their values. For example, the Loki
Application uses the upstream Loki chart and
`apps/platform/monitoring/loki/values.yaml`. Other platform purposes can be added
under their own directories without mixing their configuration with monitoring.

### `charts/tenant/`

This is one reusable Helm chart. It contains the implementation common to every
tenant: namespaces, quotas, limit ranges, service accounts, and NetworkPolicies.
Do not copy this chart for each tenant.

#### `Chart.yaml`

`charts/tenant/Chart.yaml` is Helm metadata, not a Kubernetes object:

```yaml
apiVersion: v2       # Helm chart format, not a Kubernetes API version
name: tenant         # Chart name
type: application    # The chart renders installable Kubernetes resources
version: 0.1.0       # Version of this chart's implementation
```

Increase `version` when the chart implementation changes. It is not a Kubernetes
version, tenant version, or Grafana version.

#### `values.yaml`

`charts/tenant/values.yaml` contains default input values. It is not directly
applied to Kubernetes. A tenant-specific values file overrides these defaults.

#### `templates/`

Files in `charts/tenant/templates/` are Helm templates. They become ordinary
Kubernetes YAML after Helm renders them. For example:

```gotemplate
{{- range .Values.namespaces }}
apiVersion: v1
kind: Namespace
metadata:
  name: {{ . }}
---
{{- end }}
```

If the input contains two namespaces, Helm emits two `Namespace` objects.

### `templates/_helpers.tpl`

`_helpers.tpl` defines reusable template functions; it does not create a
Kubernetes object. The tenant chart defines:

```gotemplate
{{- define "tenant.name" -}}
{{- required "tenant.id is required" .Values.id
    | lower | replace "_" "-" | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```

Another template calls it like this:

```gotemplate
name: {{ include "tenant.name" $ }}-quota
```

For `id: Acme_Prod`, the helper produces `acme-prod`, which is then used in
resource names and labels. `required` makes rendering fail instead of silently
creating resources with an empty tenant ID.

### `tenants/`

Create one directory per tenant, not per user, Grafana organization, or namespace:

```text
tenants/
├── _template/tenant.yaml
├── example/tenant.yaml
└── acme/tenant.yaml
```

The tenant file is input data for `charts/tenant`. It may list multiple namespaces:

```yaml
id: samir
displayName: Samir's tenant
namespaces:
  - samir-production
  - samir-staging
  - customer-workloads
resources:
  requests:
    cpu: "1"
    memory: 2Gi
  limits:
    cpu: "2"
    memory: 4Gi
serviceAccounts:
  create: true
  automountServiceAccountToken: false
networkPolicy:
  enabled: true
  allowDns: true
```

When deployed, the chart creates all three namespaces and applies the tenant's
quotas, limit ranges, service accounts, and network policies. Namespace names do not
need to follow a naming pattern, but each namespace should belong to only one tenant.

The chart uses `id`, `namespaces`, `resources`, `serviceAccounts`, and `networkPolicy`.
`displayName` is currently informational and is not rendered into Kubernetes resources.
NetworkPolicy defaults deny ingress and egress, with DNS egress allowed when
`networkPolicy.allowDns` is true. The chart does not create Grafana organizations or
users; configure those separately.

### `clusters/`

`clusters/rke2-prod/` is a repository label for one cluster's Argo CD configuration.
The name does not automatically identify a Kubernetes cluster. The actual target is
the `destination.server` field, currently:

```yaml
server: https://kubernetes.default.svc
```

That means the Argo CD instance applies the generated Applications to the cluster
where that Argo CD instance is running. A future cluster can have its own directory:

```text
clusters/
├── rke2-dev/
└── rke2-prod/
```

Each directory can use a different Argo CD destination server or cluster name.
Argo CD must first know/register those clusters. The directory name alone does not
register a cluster or choose a destination.

### `policies/`

Use `policies/` for policies that are not generated separately for every tenant,
such as cluster-wide admission rules or platform NetworkPolicies. Policies that
must exist in every tenant namespace belong in `charts/tenant/templates/`.

## What the Argo CD files do

### Root `Application`

`clusters/rke2-prod/root-application.yaml` is the entry point. It tells Argo CD:

```text
Watch this Git repository.
Read clusters/rke2-prod.
Apply the Argo CD resources found there.
```

You apply this one object once:

```sh
kubectl apply -f clusters/rke2-prod/root-application.yaml
```

After that, Argo CD watches Git. You push to the Git repository, not directly to
Argo CD.

### `AppProject`

`clusters/rke2-prod/appProjects/platform-project.yaml` and
`clusters/rke2-prod/appProjects/tenant-project.yaml` are Argo CD permission policies.
They are not workloads and do not create namespaces.

An `AppProject` limits what an Argo CD Application may:

- read from Git;
- deploy to;
- create by resource kind.

`monitoring-platform` protects the shared platform Applications. The
`monitoring-tenants` project is currently commented out in
`clusters/rke2-prod/appProjects/tenant-project.yaml`; enable and review it before enabling
tenant Applications. Keeping separate projects prevents a tenant Application from
automatically gaining the same permissions as the platform.

### `ApplicationSet`

An `ApplicationSet` generates Argo CD `Application` objects.

The active platform ApplicationSets have fixed lists:

```text
monitoring ApplicationSet:    kube-prometheus-stack, loki, alloy
object-storage ApplicationSet: seaweedfs
```

Each item creates one Application, installs the pinned upstream chart, and passes its
matching values file from `apps/platform/`.

The SeaweedFS ApplicationSet targets the `seaweedfs` namespace. Its Helm repository and
destination namespace are allowlisted by the `monitoring-platform` AppProject.

### Loki S3 bucket bootstrap

`clusters/rke2-prod/applications/loki-bucket-init.yaml` points to the Job in
`bootstrap/loki-bucket-init/`. The Job waits for SeaweedFS S3, then creates and verifies
the configured Loki buckets. Create the `loki-s3` Secret in the `monitoring` namespace
before the Job runs; keep credential values out of Git. The Job and Loki Application can
sync independently, so Loki may report unhealthy briefly while bucket initialization
finishes.

## Loki SingleBinary to Distributed migration

The current Loki Application is generated by
`clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml`, which pins chart
`7.5.0`. Its `valuesFile` field selects the Helm values file for each Application. Keep
each Loki migration stage in a separate complete values file under
`apps/platform/monitoring/loki/`, for example:

```text
values-single-binary.yaml
values-singlebinary-to-simplescalable.yaml
values-simple-scalable.yaml
values-simplescalable-to-distributed.yaml
values-distributed.yaml
```

Start by copying the current `values.yaml` to `values-single-binary.yaml`. Make each
migration-stage file by copying the preceding stage's full values and changing only the
settings needed for that stage. To deploy a stage, change only the Loki list element's
`valuesFile` in the ApplicationSet to the corresponding filename, commit and push, then
wait for Argo CD and Loki checks before selecting the next file. Keep the existing
`values.yaml` selected until the first profile is ready. This way, each stage remains
available for review or rollback.

Argo CD keeps reconciling the same Application named `loki`; do not create a second Loki
Application. Keep the chart version fixed during the migration.

The chart's migration modes let adjacent deployment modes run together temporarily.
Move through the supported sequence:

```text
SingleBinary
  -> SingleBinary<->SimpleScalable
  -> SimpleScalable
  -> SimpleScalable<->Distributed
  -> Distributed
```

Do not upgrade the chart version during this topology migration. Before starting, make
sure the cluster has enough capacity to run both sides of each transition at once and
back up the SeaweedFS data if possible. Preserve the existing S3 endpoint, bucket names,
schema configuration, retention settings, and Secret references throughout. The 45-day
retention period is not a migration wait period: Loki's historical log data remains in
object storage and can be read by the new topology.

### Production and UAT availability baseline

The one-replica settings in `values-distributed.yaml` are a minimal test profile, not
the recommended starting point for the production or UAT clusters. Given 5 production
workers and 3 UAT workers, and assuming enough CPU, memory, and storage capacity, use
this initial availability baseline for the final Distributed profiles:

| Loki component | Production | UAT |
| --- | ---: | ---: |
| Gateway | 3 | 2 |
| Distributor | 3 | 2 |
| Ingester | 3 | 3 |
| Querier | 3 | 2 |
| Query frontend | 2 | 2 |
| Query scheduler | 2 | 2 |
| Index gateway | 2 | 2 |
| Compactor | 1 | 1 |
| Ruler | Disabled until Loki rules are used | Disabled until Loki rules are used |

Set `loki.commonConfig.replication_factor: 3` in both profiles to match the three
ingesters. This provides a baseline for tolerating one ingester or worker failure, not a
guarantee of uninterrupted service. UAT has no spare worker, so it may remain degraded
until a failed worker recovers. Ensure replicas are spread across worker nodes. Keep
`ingester.zoneAwareReplication.enabled: false` unless the cluster's workers are
configured across actual failure zones and zone-aware placement has been verified.

These counts are availability starting points, not workload capacity sizing. Log
ingestion and query rates are not yet known, so monitor resource usage and tune
replicas and resource requests after observing real workloads. The current
`clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml` configures the
production cluster only; UAT needs its own cluster configuration selecting its UAT
Distributed values profile.

Loki replica counts do not make the storage backend highly available by themselves.
The current SeaweedFS values set `global.seaweedfs.enableReplication: false` and
`replicationPlacement: "000"`, and configure one filer replica. Review SeaweedFS and
Longhorn failure handling and data durability before treating the complete logging
stack as production-resilient.

### Prepare and verify the client endpoint

Alloy currently pushes directly to `loki.monitoring.svc.cluster.local:3100`. That
SingleBinary Service is not rendered in Distributed mode by chart `7.5.0`. Before
changing Loki's mode, update the endpoint in
`apps/platform/monitoring/alloy/values.yaml` to the stable gateway Service:

```text
http://loki-gateway.monitoring.svc/loki/api/v1/push
```

The gateway Service uses port 80. Commit this endpoint change separately, wait for the
Alloy Application to sync, and confirm logs still arrive in Loki before continuing.

### Transition stages

For every stage below, prepare the corresponding standalone values file and select it
through the Loki list element's `valuesFile` field:

1. Copy the complete previous-stage values file and edit the copy. Do not edit the
   currently selected profile in place.
2. Select the new file in the Loki ApplicationSet list element. Leave the other
   Applications' `valuesFile: values.yaml` unchanged.
3. Render the pinned chart with the new file and inspect the output before pushing:

   ```sh
   helm template loki \
     --repo https://grafana.github.io/helm-charts loki \
     --version 7.5.0 \
     --namespace monitoring \
     --values apps/platform/monitoring/loki/values-some-stage.yaml \
     > /tmp/loki-rendered.yaml
   ```

4. Commit and push that stage.
5. Wait for the `loki` Argo CD Application to finish syncing, then verify the
   workloads and test both ingestion and queries before starting the next stage.

**Stage 1: run SingleBinary and SimpleScalable together.** Change the deployment mode
and set non-zero replicas for both layouts. For a small test deployment, `1` is an
example starting point for the SimpleScalable targets; choose counts appropriate for
the cluster:

```yaml
deploymentMode: "SingleBinary<->SimpleScalable"

singleBinary:
  replicas: 1
read:
  replicas: 1
write:
  replicas: 1
backend:
  replicas: 1
```

Keep the existing SingleBinary persistence and other common settings during this
overlap. Confirm the new read, write, and backend workloads are ready, and verify that
new logs can be written and queried.

**Stage 2: finish the move to SimpleScalable.** Set
`deploymentMode: SimpleScalable` and `singleBinary.replicas: 0`. Keep the `read`,
`write`, and `backend` replicas non-zero. Sync, then verify ingestion and queries again.

**Stage 3: run SimpleScalable and Distributed together.** Change to
`deploymentMode: "SimpleScalable<->Distributed"`. Keep the `read`, `write`, and
`backend` replicas non-zero while configuring the Distributed components. These are
top-level Helm values; choose their replica counts based on available capacity and the
Loki deployment guide:

```yaml
ingester:
  replicas: 1
  zoneAwareReplication:
    enabled: false
distributor:
  replicas: 1
querier:
  replicas: 1
queryFrontend:
  replicas: 1
queryScheduler:
  replicas: 1
compactor:
  replicas: 1
indexGateway:
  replicas: 1
ruler:
  replicas: 1
```

The counts above are illustrative, not production sizing or high availability
recommendations. Before this stage, add
`loki.ingester.wal.flush_on_shutdown: true` under the existing `loki:` values. If
enabling optional Loki features such as pattern ingesters, make sure their Distributed
components are also configured before removing the old layout. Wait until the
Distributed pods are ready and verify new ingestion plus recent and historical queries.

**Stage 4: finish in Distributed mode.** Set `deploymentMode: Distributed` and scale
the SimpleScalable targets down by setting `read.replicas`, `write.replicas`, and
`backend.replicas` to `0`. Keep the Distributed components configured. After Argo CD
syncs, confirm the old target workloads are gone and repeat the ingestion and query
checks.

### Completion and cleanup

Argo CD `Synced` and `Healthy` status is necessary but does not prove that logs are
flowing correctly. Before considering a stage complete:

- Check `kubectl get deploy,statefulset,pods,svc -n monitoring` and confirm the new
  workloads are Ready and stable.
- Confirm Alloy has no push errors and Loki has no ongoing ingester, ring, or storage
  errors.
- Send a uniquely identifiable test log through Alloy and find it with a Loki query.
- Query older logs from before the migration to confirm existing object-store data is
  readable.

Only complete a stage after these checks pass. In the final Distributed stage, Argo CD
prunes resources no longer rendered by the chart. Keep the prior values in Git history
for rollback, and do not manually delete the old SingleBinary PVC until the new mode has
been stable for your chosen rollback period. There is no need to wait 45 days for
retention to expire.

For details and migration caveats, see Grafana's
[Simple Scalable to Distributed migration guide](https://grafana.com/docs/loki/latest/setup/migrate/ssd-to-distributed/).

The tenant ApplicationSet in
`clusters/rke2-prod/applicationsets/tenant-applicationset.yaml` is currently commented
out. Once enabled, it will scan `tenants/*`. For example, `tenants/samir/` would generate
an Application named `tenant-samir`, which runs:

```text
charts/tenant
```

with:

```text
tenants/samir/tenant.yaml
```

as its values file.

When enabled, the generated tenant Application's `destination.namespace: argocd` is the
namespace where the Application object is associated with Argo CD. It does not
mean tenant resources are created in the `argocd` namespace. The tenant chart
explicitly creates and targets the namespaces listed in `tenant.yaml`.

## Tenant onboarding flow

Tenant onboarding is scaffolded but **disabled** until both the tenant AppProject and
tenant ApplicationSet are enabled. The chart and sample values do not create anything
while those Argo CD resources remain commented out.

Before enabling tenant deployments:

1. Review and enable `clusters/rke2-prod/appProjects/tenant-project.yaml`.
2. Review and enable `clusters/rke2-prod/applicationsets/tenant-applicationset.yaml`.
3. Confirm the project's source repositories, destinations, and resource allowlists
   cover the tenant chart's resources.
4. Render and lint the tenant chart with the example values.

After that, onboarding a tenant called Samir looks like this:

```text
1. Copy tenants/_template/tenant.yaml to tenants/samir/tenant.yaml.
2. Set a unique tenant ID and list the tenant's Kubernetes namespaces.
3. Review resource quotas, service-account settings, and NetworkPolicy settings.
4. Run the local Helm render and lint checks.
5. Commit and push the change to main.
6. Tenant ApplicationSet generates tenant-samir.
7. Argo CD renders and applies the tenant chart resources.
8. Configure Grafana access separately; the chart does not create Grafana organizations
   or users.
```

So there are three distinct identities:

```text
Git tenant directory = desired Kubernetes tenant configuration
Argo CD Application   = deployment automation for that configuration
Grafana organization  = user-facing observability access boundary
```

The chart defines Kubernetes resources for the first identity; the enabled ApplicationSet
would deploy them. Grafana organization and user management remain separate.

## Useful local commands

Render the tenant chart without changing the cluster:

```sh
helm template tenant charts/tenant \
  --values tenants/example/tenant.yaml
```

Validate the chart:

```sh
helm lint charts/tenant \
  --values tenants/example/tenant.yaml
```

The rendered output is ordinary Kubernetes YAML. Helm-specific expressions such as
`.Values`, `range`, `if`, and `include` are gone after rendering.

## Argo CD itself

Argo CD is installed into a Kubernetes cluster, normally in an `argocd` namespace.
It is not one single pod. Its main components are separate workloads:

```text
argocd-server       API and web UI
argocd-repo-server  Clones Git repositories and renders Helm/Kustomize sources
argocd-application-controller
                    Compares desired state with the cluster and syncs resources
argocd-applicationset-controller
                    Generates Applications from ApplicationSets
argocd-redis        Internal cache
```

The exact workloads depend on the Argo CD version and installation method. The
important flow is:

```text
Git → repo-server → rendered manifests
                         ↓
              application-controller → Kubernetes API
ApplicationSet controller → generated Application objects
argocd-server → UI/API
```

The root Application is not discovered automatically. Bootstrap it once:

```sh
kubectl apply -f clusters/rke2-prod/root-application.yaml
```

That creates the root `Application` custom resource. The controllers then read
its `repoURL`, `targetRevision`, and `path`.

### `repoURL`, `targetRevision`, and `path`

```yaml
source:
  repoURL: https://github.com/SamirPanday/rke2_platform_gitops
  targetRevision: main
  path: clusters/rke2-prod
```

These mean:

```text
repoURL        Git repository to clone
targetRevision Git branch, tag, or commit to use
path           directory inside that Git revision
```

`targetRevision: main` means Argo CD watches the `main` branch. It selects a Git
revision; it does not select a Helm chart version.

## Multiple Kubernetes clusters

With one Argo CD installation per cluster, the simple model is:

```text
dev cluster  → its Argo CD → clusters/rke2-dev/
prod cluster → its Argo CD → clusters/rke2-prod/
```

Both installations may watch the same Git repository but different paths.

One central Argo CD can also manage multiple registered clusters. An Application
then selects a registered cluster explicitly:

```yaml
destination:
  name: rke2-prod
  namespace: monitoring
```

or by API server URL:

```yaml
destination:
  server: https://the-prod-api-server.example
  namespace: monitoring
```

The cluster must first be registered with Argo CD. A directory name such as
`rke2-prod` does not register or select a cluster by itself.

## Argo CD project whitelists

An `AppProject` is a permission boundary for Applications. It is not a search
path and does not create resources by itself.

### `sourceRepos`

```yaml
sourceRepos:
  - https://github.com/SamirPanday/rke2_platform_gitops
  - https://grafana.github.io/helm-charts
```

This is an allowlist of repositories that Applications in the project may use.
It is not a list of directories for Argo CD to scan.

### `destinations`

```yaml
destinations:
  - namespace: monitoring
    server: https://kubernetes.default.svc
```

This is an allowlist of cluster and namespace destinations.

### Resource allowlists

```yaml
clusterResourceWhitelist:
  - group: ""
    kind: Namespace

namespaceResourceWhitelist:
  - group: ""
    kind: ResourceQuota
```

These control which Kubernetes resource kinds an Application may create:

```text
clusterResourceWhitelist
  cluster-scoped resources, such as Namespace, ClusterRole, and CRD

namespaceResourceWhitelist
  namespaced resources, such as Deployment, Service, ConfigMap,
  NetworkPolicy, ResourceQuota, and ServiceAccount
```

The empty group (`group: ""`) means the Kubernetes core API group. For example:

```text
group: ""                → Namespace, Service, ConfigMap
group: networking.k8s.io → NetworkPolicy
group: apps              → Deployment
```

If a generated tenant Application tries to create a kind not permitted by its
AppProject, Argo CD rejects or marks that resource as forbidden.

## How `$values` works

The platform ApplicationSet uses two sources:

```yaml
sources:
  - repoURL: https://grafana.github.io/helm-charts
    chart: loki
    targetRevision: 7.5.0
    helm:
      valueFiles:
        - $values/apps/platform/monitoring/loki/values.yaml
  - repoURL: https://github.com/SamirPanday/rke2_platform_gitops
    targetRevision: main
    ref: values
```

The second source is not another chart. It is the Git repository containing the
values file. `ref: values` names that source `values`, so:

```text
$values/apps/platform/monitoring/loki/values.yaml
```

means:

```text
From the source named "values", read apps/platform/monitoring/loki/values.yaml.
```

The complete platform flow is:

```text
upstream Loki chart
  + apps/platform/monitoring/loki/values.yaml
  → rendered Loki Kubernetes resources
```

The same mechanism is used for Prometheus and Alloy.

## Chart defaults versus tenant values

When enabled, the tenant ApplicationSet uses the same two-source pattern:

```yaml
sources:
  - repoURL: https://github.com/SamirPanday/rke2_platform_gitops
    targetRevision: main
    path: charts/tenant
    helm:
      valueFiles:
        - $values/{{path}}/tenant.yaml
  - repoURL: https://github.com/SamirPanday/rke2_platform_gitops
    targetRevision: main
    ref: values
```

For `tenants/samir/`, the generated values path is:

```text
$values/tenants/samir/tenant.yaml
```

The chart's own [values.yaml](./charts/tenant/values.yaml) is the default-values
file packaged with the chart. The tenant file overrides those defaults:

```text
charts/tenant/values.yaml
  defaults for every tenant

tenants/samir/tenant.yaml
  Samir-specific values
```

The default values file is still used. Helm merges the tenant values on top of
the defaults; when a key exists in both, the tenant-specific value wins.

## Why `_template` is excluded

When enabled, the tenant generator uses:

```yaml
directories:
  - path: tenants/*
  - path: tenants/_template
    exclude: true
```

The first pattern matches every immediate directory below `tenants/`, including
`tenants/_template/`. The second entry excludes the example scaffolding so Argo
CD does not generate an unwanted `tenant-_template` Application.

You may remove the exclusion only if you move the template outside the scanned
directory. Keeping it under `tenants/` is convenient, so retaining the exclusion
is clearer and safer.

## What triggers Helm

There is no separate `helm install` trigger. When tenant onboarding is enabled and a
generated Application has:

```yaml
path: charts/tenant
```

and that path contains `Chart.yaml`, Argo CD recognizes it as a Helm chart. The
repo-server effectively performs the rendering step:

```text
helm template charts/tenant -f tenants/samir/tenant.yaml
```

The application-controller compares the rendered output to the live cluster and
applies the required changes. You do not need to run `helm install` yourself.

## What happens after a tenant push

Once the tenant AppProject and ApplicationSet are enabled, a new
`tenants/samir/tenant.yaml` follows this flow:

```text
Git push to main
  ↓
Tenant ApplicationSet scans tenants/*
  ↓
It generates tenant-samir (an Argo CD Application)
  ↓
tenant-samir reads charts/tenant and tenants/samir/tenant.yaml
  ↓
Argo CD renders the Helm chart
  ↓
Argo CD applies Namespace, ResourceQuota, LimitRange,
ServiceAccount, and NetworkPolicy objects to Kubernetes
```

The current tenant chart creates Kubernetes namespaces, quotas, limit ranges, service
accounts, and NetworkPolicies. It does not create Grafana organizations or users; those
remain a separate workflow.

## Loki IPv4-only cluster note

The Loki gateway uses Nginx. In Loki chart `7.5.0`, the gateway's IPv6 listener
is enabled by default. On an IPv4-only cluster, the gateway can crash with:

```text
socket() [::]:8080 failed (97: Address family not supported by protocol)
```

`[::]:8080` is the IPv6 wildcard listener. If IPv6 is disabled on the nodes,
disable the gateway's IPv6 listener in
`apps/platform/monitoring/loki/values.yaml`:

```yaml
gateway:
  nginxConfig:
    enableIPv6: false
```

This is a network-listener compatibility issue, not a Longhorn capacity,
SingleBinary-mode, or replica-count issue. Validate the rendered chart after
changing Loki values:

```sh
helm template loki \
  https://github.com/grafana/helm-charts/releases/download/helm-loki-7.5.0/loki-7.5.0.tgz \
  --values apps/platform/monitoring/loki/values.yaml \
  --namespace monitoring
```
