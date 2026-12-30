# Platform GitOps Repository

This repository is the desired state for shared cluster platform services and their
tenants. Monitoring, SeaweedFS, and tenant namespace foundations are configured in Argo CD.
Longhorn is installed manually in the current cluster; its Argo CD ApplicationSet remains
disabled until its preflight and migration are reviewed.

## Repository model

```text
clusters/rke2-prod/root-application.yaml
  -> clusters/rke2-prod/appProjects/
  -> clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml
  -> clusters/rke2-prod/applicationsets/object-storage-applicationset.yaml
  -> clusters/rke2-prod/applicationsets/tenant-applicationset.yaml
  -> clusters/rke2-prod/applications/loki-bucket-init.yaml
```

The tenant ApplicationSet creates platform-managed namespace foundations from `tenants/`.
Tenant workload Applications are a separate onboarding step and must use that tenant's
workload AppProject. Do not give tenant users access to the foundation project or edit
rights to this infrastructure repository.

## First use

1. Confirm `origin` points to the intended GitHub repository:

   ```sh
   git remote -v
   ```

   The Argo CD manifests currently point to
   `https://github.com/SamirPanday/rke2_platform_gitops`. If you fork or move this
   repository, update the manifests' `repoURL` values as well as your local Git remote;
   changing one does not change the other.

2. Review chart versions and values under `apps/platform/`. Confirm each chart source
   and destination is permitted by its AppProject.
3. Confirm the cluster meets the prerequisites for each platform service. Complete the
   [Longhorn preflight](#longhorn-preflight) before installing or migrating Longhorn.
4. Ensure the `root-infra-project` AppProject already exists in the cluster. If this is a
   first install, apply it once before creating the root Application:

   ```sh
   kubectl config current-context
   kubectl apply -f clusters/rke2-prod/appProjects/root-infra-project.yaml
   ```

   Only apply to the intended cluster. Review and restrict this root project before using
   it in production; it currently has broad resource and destination permissions.

5. Install the root Application:

   ```sh
   kubectl config current-context
   kubectl apply -f clusters/rke2-prod/root-application.yaml
   ```

   Confirm the displayed context is the intended cluster before applying.

6. Before onboarding a tenant, review its platform-controlled namespace values and
   workload AppProject. Test namespace ownership, NetworkPolicies, quotas, storage
   requests, and Argo CD access isolation.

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
    ├── loki/values-distributed.yaml
    └── alloy/values.yaml

apps/platform/object-storage/seaweedfs/values.yaml
apps/platform/block-storage/longhorn/values.yaml
```

These are not the charts themselves. The platform `ApplicationSets` install the
upstream charts and pass these files as their values. For example, the Loki
Application uses the upstream Loki chart and
`apps/platform/monitoring/loki/values-distributed.yaml`. Other platform purposes can be added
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

The files under `clusters/rke2-prod/appProjects/` are Argo CD permission policies. They
are not workloads and do not create namespaces.

An `AppProject` limits what an Argo CD Application may:

- read from Git;
- deploy to;
- create by resource kind.

The projects separate the root configuration, shared platform services, tenant
foundations, and tenant workloads:

- `root-infra-project` is used only by the root Application. It should be tightened to
  the `argocd` namespace and the Argo CD resource kinds it manages.
- `default` is configured as a deny-by-default project. Do not assign workloads to it.
- `monitoring-platform` is for monitoring applications.
- `storage-platform` is for SeaweedFS and Longhorn.
- `monitoring-tenants` is for platform-managed tenant namespace foundations. It can
  create namespaces, quotas, LimitRanges, service accounts, and NetworkPolicies; do not
  grant tenant users access to it.
- `tenant-<name>` is for that tenant's workloads, restricted to its namespaces and
  allowed namespaced resource kinds.

AppProject source allowlists apply to Applications assigned to that project. The
infrastructure repository belongs in the root and foundation projects. A tenant workload
project should allow the tenant's application repository, not the infrastructure repo,
unless that workload Application intentionally uses a second source from the
infrastructure repo (for example, shared Helm values).

### `ApplicationSet`

An `ApplicationSet` generates Argo CD `Application` objects.

The configured ApplicationSets currently include:

```text
monitoring ApplicationSet:    kube-prometheus-stack, loki, alloy
object-storage ApplicationSet: seaweedfs
tenant ApplicationSet:         tenant namespace foundations from tenants/*
block-storage ApplicationSet:  Longhorn (currently commented out)
```

Each item creates one Application, installs the pinned upstream chart, and passes its
matching values file from `apps/platform/`.

The SeaweedFS ApplicationSet targets `seaweedfs` under `storage-platform`. Monitoring
Applications use `monitoring-platform`. The tenant ApplicationSet creates namespaces
and baseline resources under `monitoring-tenants`; it does not deploy tenant workloads.

### Longhorn preflight

The cluster currently has Longhorn installed manually with chart version `1.13.0`.
The Argo CD block-storage ApplicationSet is disabled while migration is reviewed. Do not
enable a second manager or sync a different chart version without inspecting the diff.

Before installing or migrating Longhorn:

1. Verify the Kubernetes version is supported by the exact Longhorn release. Longhorn
   [1.13 installation requirements](https://longhorn.io/docs/1.13.0/deploy/install/)
   list Kubernetes `1.34` or later.
2. Confirm all intended storage nodes are `Ready`, have suitable disks and free capacity,
   and use a supported filesystem (such as ext4 or XFS) for Longhorn data.
3. On every node eligible to host a Longhorn replica, verify the V1 data-engine
   prerequisites: `open-iscsi` is installed, `iscsid` is running, and `iscsiadm` works.
   Also verify Longhorn's required host utilities and mount propagation.
4. Install an NFSv4 client on every node if you need RWX volumes. Longhorn's backup
   configuration has its own requirements; verify them for the selected backup target.
5. Run the `longhornctl check preflight` check using a CLI compatible with the Longhorn
   release. Use the V2-specific preflight only if intentionally enabling the V2 engine.
6. Choose volume replica defaults based on **eligible storage nodes**: two replicas when
   fewer than three nodes are available, and three when there are at least three. The
   values in `apps/platform/block-storage/longhorn/values.yaml` currently select two.
   Replica count is not a backup; configure and test backups to independent storage.
7. Before Argo CD takes over the existing Helm installation, compare the installed
   release's chart version and values with the proposed Application. Keep the same
   release name, use the official chart repository `https://charts.longhorn.io`, review
   the rendered diff, and do not run `helm uninstall` as a handoff step. Argo CD renders
   Helm charts and manages the resulting resources; it does not perform a Helm upgrade.

The Longhorn UI is not authenticated by default. Do not expose it externally without an
authenticated access path.

### Loki S3 bucket bootstrap

`clusters/rke2-prod/applications/loki-bucket-init.yaml` points to the Job in
`bootstrap/loki-bucket-init/`. The Job waits for SeaweedFS S3, then creates and verifies
the configured Loki buckets. Create the `loki-s3` Secret in the `monitoring` namespace
before the Job runs; keep credential values out of Git. The Job and Loki Application can
sync independently, so Loki may report unhealthy briefly while bucket initialization
finishes.

## Loki SingleBinary to Distributed migration

For the operator sequence, test-log checks, and downtime probes, see the
[Loki migration runbook](docs/loki-migration-runbook.md).

The current Loki Application is generated by
`clusters/rke2-prod/applicationsets/monitoring-applicationset.yaml`, which pins chart
`7.5.0`. Its `valuesFile` field selects the Helm values file for each Application. Keep
each Loki migration stage in a separate complete values file under
`apps/platform/monitoring/loki/`, for example:

```text
values-single-binary.yaml
values-single-binary-to-simple-scalable.yaml
values-simple-scalable.yaml
values-simple-scalable-to-distributed.yaml
values-distributed.yaml
```

The current ApplicationSet selects `values-single-binary.yaml`. The migration profiles
are complete values files; to deploy a stage, change only the Loki list element's
`valuesFile` in the ApplicationSet to the corresponding filename, commit and push, then
wait for Argo CD and Loki checks before selecting the next file. Keep each profile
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

The SingleBinary Service is not rendered in Distributed mode by chart `7.5.0`. Before
changing Loki's mode, configure Alloy in `apps/platform/monitoring/alloy/values.yaml`
to use the stable gateway Service:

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
`clusters/rke2-prod/applicationsets/tenant-applicationset.yaml` scans `tenants/*`.
For example, `tenants/samir/` generates an Application named `tenant-samir`, which runs:

```text
charts/tenant
```

with:

```text
tenants/samir/tenant.yaml
```

as its values file.

The generated tenant Application's `destination.namespace: argocd` is the
namespace where the Application object is associated with Argo CD. It does not
mean tenant resources are created in the `argocd` namespace. The tenant chart
explicitly creates and targets the namespaces listed in `tenant.yaml`.

## Tenant onboarding flow

The tenant ApplicationSet and foundation project are configured in
`clusters/rke2-prod/applicationsets/tenant-applicationset.yaml` and
`clusters/rke2-prod/appProjects/tenant-project.yaml`. The ApplicationSet automatically
creates a foundation Application for each tenant directory. Keep tenant values and
foundation-project access platform-controlled: these values choose namespaces and
baseline policy settings.

Before onboarding a tenant:

```text
1. Copy tenants/_template/tenant.yaml to tenants/<tenant>/tenant.yaml.
2. Set a unique tenant ID, namespace names, resource quotas, service-account settings,
   and NetworkPolicy settings. Review these as platform configuration.
3. Render and lint the chart using that tenant's values file.
4. Commit and push the platform-owned tenant configuration.
5. The tenant ApplicationSet creates the foundation Application and Argo CD applies
   namespaces and baseline resources.
6. Create a separate tenant workload AppProject with only that tenant's destinations
   and workload resource allowlist.
7. Obtain the tenant's application repository and configure a platform-owned
   Application/ApplicationSet to deploy from it under that workload project.
8. Configure Argo CD login and RBAC separately. Do not grant tenant users access to
   `monitoring-tenants`, `storage-platform`, `monitoring-platform`, or the root project.
```

So there are three distinct identities:

```text
Git tenant directory = desired Kubernetes tenant configuration
Foundation Application = deployment automation for platform-owned namespace policy
Workload Application = deployment automation for tenant-owned app manifests
Grafana organization  = user-facing observability access boundary
```

The tenant chart and foundation ApplicationSet handle namespace foundations, not tenant
application builds. Tenants provide a container image and Kubernetes manifests, Helm
chart, or Kustomize configuration in their app repository. Their CI builds/publishes the
image; Argo CD deploys the configured manifests. Grafana organization and user management
remain separate.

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

### Argo CD account and RBAC ConfigMaps

`clusters/rke2-prod/applications/argocd-config-maps.yaml` points to the raw ConfigMaps
in `config-maps/`, and `argocd-config` restricts that Application to ConfigMaps in the
`argocd` namespace. The child Application intentionally has no automated sync policy:
the live ConfigMaps are currently managed by the Argo CD Helm release.

Do not manually sync `argocd-config-maps` until the Helm release has been safely changed
to stop managing `argocd-cm` and `argocd-rbac-cm`. Otherwise Helm and Argo CD may both
manage the same objects, and a later Helm upgrade could overwrite or remove them. Keep
the account password out of `config-maps/`; set it separately through Argo CD.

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
        - $values/apps/platform/monitoring/loki/values-distributed.yaml
  - repoURL: https://github.com/SamirPanday/rke2_platform_gitops
    targetRevision: main
    ref: values
```

The second source is not another chart. It is the Git repository containing the
values file. `ref: values` names that source `values`, so:

```text
$values/apps/platform/monitoring/loki/values-distributed.yaml
```

means:

```text
From the source named "values", read apps/platform/monitoring/loki/values-distributed.yaml.
```

The complete platform flow is:

```text
upstream Loki chart
  + apps/platform/monitoring/loki/values-distributed.yaml
  → rendered Loki Kubernetes resources
```

The same mechanism is used for Prometheus and Alloy.

## Chart defaults versus tenant values

The tenant ApplicationSet uses the same two-source pattern:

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

The tenant generator uses:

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

There is no separate `helm install` trigger. The generated foundation Application has:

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

When a tenant values file is added, for example `tenants/samir/tenant.yaml`, the
foundation deployment follows this flow:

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
`apps/platform/monitoring/loki/values-distributed.yaml`:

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
  --values apps/platform/monitoring/loki/values-distributed.yaml \
  --namespace monitoring
```
