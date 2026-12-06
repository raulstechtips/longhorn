# Longhorn wrapper chart

## Purpose

This chart installs the unchanged Longhorn 1.13.0 dependency from
`https://charts.longhorn.io`. It also manages five StorageClasses, a CNPG
snapshot RecurringJob, a VolumeSnapshotClass, a BackupTarget, a Traefik
IngressRoute, and the MinIO credential sync.

Longhorn 1.13.0 requires Kubernetes 1.34 or later.

The release name is `longhorn`. The namespace is `longhorn-system`. Chart
version `1.0.0` is the source version. CI publishes this wrapper to GHCR.

## Before first install

1. Check that Traefik, the snapshot CRDs, and the Infisical operator with
   `InfisicalStaticSecret` support are available.
2. Check that `infisical-prod-universal-auth` in `default` can read
   `/minio/users/longhorn` recursively in project `k3s-ntpo`, environment `prod`.
   The two keys are `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
3. Check that the TLS Secret `prod-raulstechtips-tls` and the `default-headers`
   and `oauth-chain` middlewares exist for the route.
4. Build and publish the chart through CI. Set `PENDING_CI_VERSION` in
   `cluster-config/argo/dev/longhorn.yaml` to the first published version.
5. Complete the secret handover in Adoption notes before the first manual sync.
   The Application is not set to sync automatically.

## Values reference

| Value | Default | Use |
| --- | --- | --- |
| `activeProfile` | `prod` | `prod` renders the Longhorn UI NetworkPolicy; `dev` renders none. `global.activeProfile` wins |
| `networkPolicy.traefik` | Namespace `traefik`, label `app.kubernetes.io/name: traefik` | The Traefik pods that may reach the UI |
| `infisical.authRef` | Empty name and namespace | Shared InfisicalAuth reference |
| `infisical.projectSlug`, `environmentSlug` | Empty | Infisical project and environment |
| `minioSecret.enabled` | `false` | Enable credential sync |
| `minioSecret.secretName` | `minio-secret` | Existing target Secret and new static-secret name |
| `minioSecret.secretPath` | `/minio/users/longhorn` | Infisical source path |
| `minioSecret.recursive` | `true` | Include child paths |
| `minioSecret.refreshInterval` | `60s` | Sync interval |
| `minioSecret.endpoint` | Empty | Literal `AWS_ENDPOINTS` value; required when enabled |
| `ingressRoute.enabled` | `false` | Enable `longhorn-ingress` |
| `ingressRoute.entryPoints` | `[websecure]` | Traefik entry points |
| `ingressRoute.ingressClass` | `traefik-external` | Ingress class annotation |
| `ingressRoute.host`, `tlsSecretName` | Empty | Required when route is enabled |
| `ingressRoute.middlewares` | `[]` | Middleware name and namespace list |
| `storageClasses` | Five policies, see below | Name, optional `isDefault`, reclaim policy and exact parameter strings |
| `recurringJobs` | `cnpg-snapshot-delete` at 03:00 | Name, task, cron, optional `groups`, retain, concurrency, optional `retentionPolicy` and `retainAge` |
| `volumeSnapshotClasses` | One default Delete class | Name, default annotation and deletion policy |
| `backupTargets` | `[]` | Name, URL, credential Secret name and poll interval |
| `longhorn` | Live non-environment overrides | Values passed unchanged to the dependency |

Set a resource list to `[]` to disable it. Environment values are in
`cluster-config/apps/dev/longhorn.yaml`. No credential values are stored in
either file. All StorageClasses use `driver.longhorn.io`, volume expansion,
and `Immediate` binding. Do not change existing StorageClass parameters:
Kubernetes does not permit these changes.

### Default StorageClasses

| Name | Policy | Use |
| --- | --- | --- |
| `longhorn-default-storage-class` | 3 replicas, Retain, cluster default | General workloads |
| `longhorn-storage-class-local` | 1 strict-local replica, Retain | Workloads that replicate their own data, for example MinIO |
| `longhorn-storage-class-cnpg` | As `local`, plus recurring job group `cnpg` | CNPG clusters |
| `longhorn-storage-class-replicas-1` | 1 replica, Retain | Single-instance caches, for example Redis |
| `longhorn-storage-class-delete` | 1 replica, Delete | Tests; the volume is deleted with its PVC |

The upstream `longhorn` StorageClass is not created
(`persistence.createStorageClass: false`), because it duplicates the default
class with a Delete policy. `recurringJobSelector` applies only when Longhorn
creates a volume, so existing CNPG volumes do not join the `cnpg` group.

### Snapshot jobs

`cnpg-snapshot-delete` keeps the newest 2 snapshots on each volume in the
`cnpg` group. The newest snapshot is the base of the next incremental backup.
A restore reads the backup in S3, not the local snapshot.

The chart no longer creates `cleanup-snapshots`. It had no group, so it applied
only to volumes with the label `recurring-job.longhorn.io/cleanup-snapshots:
enabled`, and no volume had that label. Longhorn removes system snapshots by
itself (`auto-cleanup-system-generated-snapshot`, default `true`).

### Upstream overrides

* `orphanResourceAutoDeletion: replica-data;instance` removes orphaned
  replica data and orphaned instance runtime resources.
* `autoCleanupSnapshotWhenDeleteBackup: true` deletes the snapshot of a
  deleted backup. CNPG retention deletes old backups, so their snapshots go
  too. The newest backup keeps its snapshot.
* `longhornGlobalManager` runs 2 replicas (a leader and a standby) with a
  PodDisruptionBudget. Each replica caches every Pod in the cluster. The
  memory request is 50% of the average `longhorn-manager` use on DEV
  (351Mi on 2026-12-03). There are no CPU or memory limits.
* Log level `info`, one UI replica and JSON manager logs.

The inactive old `manifests/overlays/` patch is not included.

## Network policies

With the `prod` profile, the chart renders the NetworkPolicy `longhorn-ui`
([DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)).
The Longhorn UI has no login, so only Traefik (behind the `oauth-chain`
middleware) can reach it on port 8000. The UI can send traffic only to DNS
and to the Longhorn manager API on port 9500.

Upstream `networkPolicies.restrictInternalTraffic` (default `true`) renders
the policies for the other Longhorn pods. Two of their values are
environment-specific, so they are in the cluster-config values:

* `longhorn.networkPolicies.kubeAPIServerSourceCIDRs`: the sources of the
  API server calls to the webhook (9501, 9502). k3s sends these calls from
  the flannel address (`x.x.x.0` of the pod CIDR) of each master.
* `longhorn.networkPolicies.v1DataEngineInitiatorSourceCIDRs`: the sources
  of the iSCSI connections to the instance-manager (3260). The initiator is
  the node itself, so the source is the bridge gateway (`x.x.x.1` of the pod
  CIDR) of each node that runs Longhorn.

If a node is rebuilt with a new pod CIDR, update these lists. The chart
renders no egress policy for the Longhorn storage pods.

## Upgrades

Keep the dependency pinned. Change `charts/Chart.yaml`, then run
`/opt/homebrew/bin/helm dependency update charts` and retain `Chart.lock`.
Review upstream release instructions before any Longhorn upgrade.

Longhorn upgrades one minor version at a time. DEV runs 1.8.2 from an older
chart version, and `argo-deploy` is off so CI does not change DEV. To move DEV
to this chart, upgrade through 1.9, 1.10, 1.11 and 1.12 first. In the DEV
values, keep `longhorn-storage-class-replicas-1-delete` and the upstream
`longhorn` StorageClass, because DEV PVCs use them.

Run the local checks with a private temporary directory:

```sh
export TMPDIR=/tmp/ulw-wrappers/longhorn/tmp
mkdir -p "$TMPDIR"
/Users/raul/Desktop/Projects/HomeLab/.omo/wrapper-charts/tools/checks.sh \
  /Users/raul/Desktop/Projects/HomeLab/longhorn /tmp/ulw-wrappers/longhorn
```

Render the environment with:

```sh
/opt/homebrew/bin/helm template longhorn charts -n longhorn-system \
  -f ../cluster-config/apps/dev/longhorn.yaml
```

## Adoption notes

The live Application `longhorn-system` tracks 47 resources, including 22
Longhorn CRDs from upstream `templates/crds.yaml`. Keep those CRDs rendered;
do not set `skipCrds`. Keep the CRD ignore rule for
`/spec/preserveUnknownFields`, with `RespectIgnoreDifferences=true`.

The existing `longhorn-storage-class-replicas-1` is OutOfSync. Its storage
fields match the source, but its Argo tracking annotation is absent. Its
managed fields show `kubectl-client-side-apply` on August 22, 2026, and its
last-applied configuration has an empty annotations map. This supports a
tracking-metadata cause, not a need to replace immutable parameters. The
parity tool ignores tracking annotations, so it cannot expose that drift.
The new Application keeps the live name and will set tracking metadata on sync.

`longhorn-storage-class-replicas-1-delete` and BackupTarget `default` already
exist live without Argo tracking. Both have manifests in the operator's
working copy. This chart adopts them and keeps their policy fields.
The BackupTarget comments are retained. Its old manifest path in the comment
is historical; `templates/minio-secret.yaml` now manages that sync.
The controller-owned `syncRequestedAt` timestamp is not managed by this chart.

The RecurringJobs use `longhorn.io/v1beta2`. Longhorn 1.10.0 removed
`v1beta1`. Longhorn 1.8.2 serves and stores `v1beta2`.

Before the first sync, the operator must orphan-delete the old credential
sync object so that the existing Secret stays:

```sh
kubectl delete infisicalsecret infisical-secret-longhorn-minio-secret \
  -n longhorn-system --cascade=orphan
```

This command is a handover step, not part of the local checks. The new
`InfisicalStaticSecret/minio-secret` uses `creationPolicy: Orphan`, the same
recursive source, the same two credential templates, and the same literal
endpoint `https://s3-api.prod.raulstechtips.dev`. Do not let both sync
controllers write the same Secret at the same time.

The old, untracked
`InfisicalSecret/infisical-secret-s3-backup-longhorn-backup-target` is not
adopted or removed. It targets a different Secret and reports a missing old
Infisical project. Its cleanup is outside this chart's scope.

The project changes from `default` to `platform`, the chart source changes
to GHCR, and the environment values use the existing dev directory shape.
The release name, namespace and Application name stay the same.

### Render-versus-live result

Local evidence is in `../.omo/evidence/wrappers/longhorn/`.

```text
SUMMARY SAME=32 CHANGED=16 NEW=1 PRUNE=1 HOOK=3 UNKNOWN-KIND=0
```

Every difference is listed below. No upstream workload or configuration
value differs. Eight upstream objects have explicit `false` fields that the
API omits. These fields are hard-coded by upstream, not controlled by values.
The dependency templates are not changed to hide these differences.

| Result | Object | Explanation |
| --- | --- | --- |
| CHANGED | PriorityClass `longhorn-critical` | Upstream emits `globalDefault: false`; live omits this optional false field. The class does not become the global default. |
| CHANGED | CRD `engineimages.longhorn.io` | Upstream emits `spec.preserveUnknownFields: false`; live omits it. The retained Argo ignore rule covers this field. |
| CHANGED | CRD `engines.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | CRD `instancemanagers.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | CRD `nodes.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | CRD `replicas.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | CRD `settings.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | CRD `volumes.longhorn.io` | Same omitted false field; covered by the retained CRD ignore rule. |
| CHANGED | StorageClass `longhorn-default-storage-class` | Added wrapper labels only; all policy fields and the complete parameter map match live exactly. |
| CHANGED | StorageClass `longhorn-storage-class-local` | Added wrapper labels only; all policy fields and the complete parameter map match live exactly. |
| CHANGED | StorageClass `longhorn-storage-class-replicas-1` | Added wrapper labels only; all policy fields and the complete parameter map match live exactly. |
| CHANGED | StorageClass `longhorn-storage-class-replicas-1-delete` | Added wrapper labels only; adopts the hand-applied class with its Delete policy. Complete parameters match live exactly. |
| CHANGED | BackupTarget `default` | Added wrapper labels only; adopts the hand-applied target without managing its runtime timestamp. |
| CHANGED | IngressRoute `longhorn-ingress` | Added wrapper labels only; route, middleware order, service and TLS reference match live. |
| CHANGED | RecurringJob `cleanup-snapshots` | Added wrapper labels only; schedule, retention, task and concurrency match live. |
| CHANGED | VolumeSnapshotClass `longhorn-volume-snapshot-class` | Added wrapper labels only; default annotation, driver and Delete policy match live. |
| NEW | InfisicalStaticSecret `minio-secret` | Intended migration to the new operator API. The target Secret already exists. |
| PRUNE | InfisicalSecret `infisical-secret-longhorn-minio-secret` | Replaced by the new static-secret object after the orphan-delete handover step. |

The three upstream hooks are unchanged: `longhorn-pre-upgrade` and
`longhorn-post-upgrade` run during Argo sync; the upstream `longhorn-uninstall`
pre-delete hook is not supported by the installed Argo CD v3.0.0 and is ignored.
The parity tool groups all three under `HOOK`; it does not compare their
live bodies. No unknown resource kind was found.

Local checks passed: 8 suites, 31 tests. Kubeconform checked the default
render (49 resources: 27 valid, 22 CRDs skipped) and all-on render
(52 resources: 29 valid, 23 CRDs/Infisical objects skipped). Both had
0 invalid resources and 0 errors. The catalog supplied schemas for
RecurringJob, BackupTarget, IngressRoute and VolumeSnapshotClass.
All authored YAML, the schema JSON, the lock file and the complete dev render
parsed with `yq`. Raw Helm templates are checked through their rendered YAML.
The YAML language server is not installed; Helm and kubeconform checks were
used instead. No package was installed to change the shared workspace.
