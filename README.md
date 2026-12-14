# Kubernetes-Based PostgreSQL Database Platform

## Project Overview

This project demonstrates deploying and managing a PostgreSQL platform on a local Kubernetes environment using CloudNativePG.

It includes a three-instance PostgreSQL 18 cluster, persistent storage, streaming replication, planned primary promotion, logical backup and restore, and physical backup and recovery using the Barman Cloud Plugin with RustFS S3-compatible object storage.

The project focuses on practical PostgreSQL database platform engineering concepts, Kubernetes operations, high availability, and backup and recovery.

## Technology Stack

- macOS (Apple Silicon)
- Colima
- Docker
- Kubernetes (Kind)
- CloudNativePG Operator
- Helm
- kubectl and CloudNativePG kubectl plugin
- PostgreSQL 18.7
- RustFS (S3-compatible object storage)
- Barman Cloud Plugin

## Architecture

- Local Kubernetes environment using Colima and Kind.
- Three-instance CloudNativePG PostgreSQL cluster: one primary and two replicas.
- Persistent storage using Kubernetes Persistent Volume Claims.
- RustFS deployed as standalone S3-compatible object storage.
- Barman Cloud Plugin configured for PostgreSQL backup and WAL archiving.
- Separate single-instance PostgreSQL recovery cluster for backup restoration.

## Implementation

### 1. Kubernetes Environment

- Set up Colima as the local container runtime.
- Created a Kubernetes cluster using Kind.
- Installed kubectl and Helm.

### 2. CloudNativePG Installation

- Installed the CloudNativePG operator using Helm.
- Deployed PostgreSQL clusters using CloudNativePG Cluster resources.

### 3. PostgreSQL Cluster

- Deployed three PostgreSQL instances.
- Configured CPU and memory requests and limits.
- Configured PostgreSQL parameters:
  - max_connections: 150
  - shared_buffers: 128MB

### 4. Persistent Storage

- Configured persistent storage for each PostgreSQL instance.
- Verified that all three Persistent Volume Claims were bound.

### 5. Replication Verification

- Verified primary and replica roles.
- Checked streaming replication using pg_stat_replication.
- Created test data on the primary and verified its availability on a replica.

### 6. Planned Primary Promotion

- Used the CloudNativePG kubectl plugin to promote a replica.
- Verified the new primary role.
- Verified that the read-write service routed to the new primary.

### 7. Logical Backup and Restore

- Created a logical backup using pg_dump.
- Inspected the backup using pg_restore.
- Restored the backup into a separate database.
- Verified the restored table data.

### 8. RustFS Object Storage

- Deployed RustFS in standalone mode on Kubernetes.
- Configured persistent storage.
- Created an S3-compatible bucket named postgres-backups.
- Verified S3 API connectivity and bucket access using AWS CLI.

### 9. Physical Backup and WAL Archiving

- Installed the CloudNativePG Barman Cloud Plugin.
- Created a Barman ObjectStore resource referencing RustFS.
- Configured the PostgreSQL cluster to use the Barman Cloud Plugin.
- Created a physical backup using the CloudNativePG Backup resource.
- Verified successful backup completion.
- Verified that base backup and WAL archive objects were uploaded to RustFS.

### 10. Backup Recovery Validation

- Created a separate PostgreSQL recovery cluster.
- Restored from the completed Barman backup using its backup ID.
- Verified successful bootstrap and cluster health.
- Confirmed that the recovered instance was operating as primary.
- Verified the restored `public.replication_test` table.

## Scope and Limitations

- The project runs on a single-node Kind Kubernetes cluster. Three PostgreSQL instances do not provide Kubernetes node-level high availability or protection against node failure.
- Planned primary promotion was tested manually. Automatic failover testing has not yet been completed.
- Backup-based recovery was tested using the Barman Cloud Plugin. Point-in-time recovery to a selected timestamp has not yet been tested.
- RustFS is deployed in standalone mode for this local demonstration; it is not a production-grade distributed object storage deployment.

## Future Enhancements

- Implement and validate point-in-time recovery (PITR).
- Explore pgBackRest backup and recovery workflows separately.
- Integrate Prometheus and Grafana for monitoring.
- Test automatic PostgreSQL failover behaviour.
