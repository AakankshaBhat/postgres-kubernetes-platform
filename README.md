# Kubernetes-Based PostgreSQL Database Platform

## Project Overview

This project demonstrates deploying and managing a three-instance PostgreSQL cluster on a local Kubernetes environment using CloudNativePG.

The cluster consists of one primary and two replicas. The project covers PostgreSQL deployment, persistent storage, streaming replication, planned primary promotion, and logical backup and restore.

## Technology Stack

- macOS (Apple Silicon)
- Colima
- Docker
- Kubernetes (Kind)
- CloudNativePG Operator
- Helm
- kubectl
- PostgreSQL 18.7

## Implementation

### 1. Kubernetes Environment
- Set up Colima as the local container runtime.
- Created a Kubernetes cluster using Kind.
- Installed kubectl and Helm.

### 2. CloudNativePG Installation
- Installed the CloudNativePG operator using Helm.
- Deployed a PostgreSQL cluster using a CloudNativePG Cluster resource.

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

## Scope and Limitations

This project runs on a single-node Kind Kubernetes cluster. Although PostgreSQL has three instances, this does not provide Kubernetes node-level high availability or multi-node failure protection.

A planned primary promotion was tested manually. Automatic failover testing has not yet been completed.

## Future Enhancements

- Integrate physical backups and WAL archiving.
- Implement point-in-time recovery (PITR).
- Explore pgBackRest and the CloudNativePG Barman Cloud Plugin.
- Integrate Prometheus and Grafana for monitoring.
- Test automatic failover behaviour.
