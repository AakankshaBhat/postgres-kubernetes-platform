# Barman Cloud Backup and Recovery with RustFS

## 1. Overview

This document describes the physical backup and recovery implementation done for the Kubernetes-based PostgreSQL platform.

The solution uses:

- CloudNativePG for PostgreSQL cluster management.
- Barman Cloud Plugin for physical backups and WAL archiving.
- RustFS as S3-compatible object storage.
- A separate CloudNativePG cluster for backup recovery.

The source PostgreSQL cluster has three instances. Recovery was performed into a separate single-instance cluster without modifying the original cluster.

## 2. Architecture

### Source PostgreSQL Cluster

- Cluster: `postgres-platform`
- PostgreSQL version: 18.7
- Instances: 3
- Primary: `postgres-platform-2` at the time of backup
- Backup method: Barman Cloud Plugin

### Object Storage

- Storage service: RustFS
- Deployment mode: Standalone
- Kubernetes namespace: `rustfs`
- S3 bucket: `postgres-backups`
- ObjectStore resource: `postgres-backup-store`
- Endpoint: `http://rustfs-svc.rustfs.svc.cluster.local:9000`

### Recovery Cluster

- Cluster: `postgres-recovery`
- PostgreSQL version: 18.7
- Instances: 1
- Recovery method: Barman Cloud Plugin
- Source server name: `postgres-platform`

## 3. Deploy RustFS

RustFS was deployed in standalone mode using its Helm chart.

The deployment used:
- One replica.
- Persistent storage.
- Kubernetes Secret-based credentials.
- Internal ClusterIP service.
- S3 API endpoint on port 9000.
- Console endpoint on port 9001.

The AWS CLI was used from a Kubernetes test Pod to validate S3 connectivity and bucket operations.

A bucket named `postgres-backups` was created.

Credentials were stored in Kubernetes Secrets and were not embedded in the application manifests.

## 4. Install the Barman Cloud Plugin

The CloudNativePG Barman Cloud Plugin version 0.16.0 was installed.

The plugin was configured to integrate with the existing PostgreSQL cluster.

The source cluster was configured with the following plugin parameters:

- Plugin name: `barman-cloud.cloudnative-pg.io`
- ObjectStore reference: `postgres-backup-store`
- Server name: `postgres-platform`
- WAL archiving enabled.

## 5. Configure the ObjectStore

The ObjectStore resource references the RustFS S3-compatible endpoint and a Kubernetes Secret containing the S3 credentials.

Configuration summary:

- Resource: `postgres-backup-store`
- Destination: `s3://postgres-backups/`
- Endpoint: RustFS internal service endpoint
- Access key reference: `barman-rustfs-credentials`
- Secret key reference: `barman-rustfs-credentials`

The actual credential values are intentionally excluded from this repository.

## 6. Create a Physical Backup

A CloudNativePG Backup resource was created using the plugin backup method.

Example:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: postgres-platform-first-backup
  namespace: default
spec:
  cluster:
    name: postgres-platform
  method: plugin
  target: primary
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

The backup completed successfully.

### Backup details

| Property | Result |
|---|---|
| Backup ID | `20261214T113921` |
| Backup method | Plugin |
| PostgreSQL major version | 18 |
| Backup status | Completed |
| Backup target | Primary |
| Source cluster | `postgres-platform` |

## 7. Verify Backup Objects

The RustFS bucket was inspected using the AWS CLI.

The following objects were verified:

- Base backup metadata: `backup.info`
- Base backup data: `data.tar`
- WAL archive files.
- Backup history metadata.

This confirmed that the physical backup and WAL archive objects were uploaded to RustFS.

## 8. Recover into a Separate PostgreSQL Cluster

A separate one-instance PostgreSQL cluster named `postgres-recovery` was created.

The recovery configuration referenced:

- Source alias: `source`
- Barman ObjectStore: `postgres-backup-store`
- Source server name: `postgres-platform`
- Backup ID: `20261214T113921`
- PostgreSQL image: `ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie`

The recovery cluster was successfully bootstrapped from the selected backup.

### Recovery validation

The following conditions were verified:

- Cluster bootstrap completed successfully.
- Cluster entered a healthy state.
- One PostgreSQL instance became ready.
- Recovery instance became the primary.
- Backup extraction completed successfully.
- Continuous archiving reported success.

## 9. Validate Recovered Data

The source and recovery clusters were queried independently.

The test table was:

`public.replication_test`

Query:

```sql
SELECT COUNT(*) AS recovered_rows,
       MIN(id) AS min_id,
       MAX(id) AS max_id
FROM public.replication_test;
```

Recovery result:

| Metric | Value |
|---|---:|
| Total rows | 10 |
| Minimum ID | 1 |
| Maximum ID | 10 |

The source and recovery clusters returned matching results.

The recovery instance also returned `false` for:

```sql
SELECT pg_is_in_recovery();
```

This confirmed that the recovered instance was operating as a primary.

## 10. Scope and Limitations

- The recovery was performed from a completed physical backup.
- WAL archiving to RustFS was verified.
- Recovery into a separate PostgreSQL cluster was successful.
- Application table data was validated using row counts.
- Point-in-time recovery to a selected timestamp has not yet been tested.
- RustFS was deployed in standalone mode for this local demonstration.
- The Kubernetes environment uses a single Kind node and does not provide node-level high availability.

## 11. Security Considerations

- S3 credentials are stored in Kubernetes Secrets.
- Manifests reference Secret names and keys rather than containing credential values.
- Actual credentials and generated backup files must not be committed to Git.
- Production deployments should additionally consider TLS, secret encryption, access control, and storage redundancy.

## 12. Further Improvements

- Test point-in-time recovery using a selected recovery target.
- Implement a separate pgBackRest backup and recovery exercise.
- Add Prometheus and Grafana monitoring.
- Test automatic PostgreSQL failover.
