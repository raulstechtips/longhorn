# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add `activeProfile` (default `prod`) and the prod NetworkPolicy `longhorn-ui`: ingress only from Traefik on port 8000, egress only to DNS and the Longhorn manager API on port 9500. The dev profile renders no policy ([DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)).
- Add the StorageClass `longhorn-storage-class-cnpg` (1 strict-local replica, Retain) for CNPG clusters. Its volumes join the recurring job group `cnpg` ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Add the RecurringJob `cnpg-snapshot-delete`. It keeps the newest 2 snapshots on each volume in the `cnpg` group, every day at 03:00 ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Add the StorageClass `longhorn-storage-class-delete` (1 replica, Delete) for tests ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Add the optional values `isDefault` for StorageClasses, and `groups`, `retentionPolicy` and `retainAge` for RecurringJobs ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Turn on `autoCleanupSnapshotWhenDeleteBackup`: when a backup is deleted, Longhorn deletes its snapshot. The newest backup keeps its snapshot, so backups stay incremental ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Run the new `longhorn-global-manager` with 2 replicas, a PodDisruptionBudget and requests of `cpu: 50m` and `memory: 175Mi`, with no limits ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).

### Changed

- Set `argo-deploy-targets` and `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/longhorn.yaml` in `cluster-config`; a release opens a `cluster-config` pull request for `argo/prod/longhorn.yaml`. The library no longer uses `project-name` as a default target ([DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)).
- Upgrade Longhorn from 1.8.2 to 1.13.0. Longhorn 1.13.0 requires Kubernetes 1.34 or later ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Use `longhorn.io/v1beta2` for RecurringJobs, because Longhorn 1.10.0 removed `v1beta1` ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Replace the removed setting `orphanAutoDeletion` with `orphanResourceAutoDeletion: replica-data;instance` ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Make `longhorn-default-storage-class` the cluster default StorageClass ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Remove `longhorn-storage-class-replicas-1-delete` from the default StorageClasses. `longhorn-storage-class-delete` replaces it ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Stop creating the upstream `longhorn` StorageClass, because it duplicates the default class with a Delete policy ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Remove the RecurringJob `cleanup-snapshots` from the defaults. It had no group, so it ran on no volume. `cnpg-snapshot-delete` covers the CNPG volumes, and Longhorn removes system snapshots by itself ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).
- Turn off `argo-deploy`, so CI does not change the DEV Application, which stays on Longhorn 1.8.2 ([DEVSECOPS-225](https://raulstechtips.atlassian.net/browse/DEVSECOPS-225)).

### Fixed

[Unreleased]: https://github.com/raulstechtips/longhorn/commits/main
