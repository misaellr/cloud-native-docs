# Backup and Restore

## Overview

This section provides comprehensive guides for backing up and restoring Liferay DXP deployments in cloud-native environments. Proper backup and restore procedures are critical for disaster recovery, data protection, and maintaining business continuity.

## Backup Strategies

### What to Back Up

A complete Liferay backup should include:

1. **Database**: All Liferay DXP data (users, content, configurations)
2. **Document Library**: Files stored in the document library (on persistent volume or object store)
3. **Configuration**: Helm values, custom configurations, and secrets
4. **OSGi State**: Module states and configurations (on persistent volume)

### Backup Types

- **Full Backup**: Complete snapshot of all data
- **Incremental Backup**: Only changes since last backup
- **Differential Backup**: Changes since last full backup

## AWS Backup Solutions

The `liferay-aws` Helm chart includes integrated backup and restore capabilities using AWS Backup and Argo Workflows.

### AWS Backup Features

- **Automated Backups**: Scheduled backups using AWS Backup Plans
- **Cross-Region Replication**: Copy backups to different AWS regions
- **Backup Vault**: Secure storage for backups with encryption
- **Workflow-Based Restore**: Automated restore process using Argo Workflows

### AWS Backup Tutorials

- **[AWS Backup Creation](./aws-backup-creation.md)**: Create backups using AWS Backup service
- **[AWS Backup Restore](./aws-backup-restore.md)**: Restore from AWS Backup snapshots

### AWS Backup Components

The `liferay-aws` chart includes a `backup-restore` subchart that provides:

- **Backup Plans**: Define backup frequency and retention
- **Backup Vaults**: Secure backup storage
- **Argo Workflows**: Automated backup and restore workflows
- **IAM Roles**: Required permissions for backup operations

## Generic Backup Procedures

### Database Backup

For external databases (not using AWS Backup):

**PostgreSQL:**
```bash
# Backup
pg_dump -h <db-host> -U <username> -d <database> > liferay-backup.sql

# Restore
psql -h <db-host> -U <username> -d <database> < liferay-backup.sql
```

**MySQL:**
```bash
# Backup
mysqldump -h <db-host> -u <username> -p <database> > liferay-backup.sql

# Restore
mysql -h <db-host> -u <username> -p <database> < liferay-backup.sql
```

### Persistent Volume Backup

For Kubernetes persistent volumes:

**Using Volume Snapshots:**
```bash
# Create VolumeSnapshot
kubectl create -f - <<EOF
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: liferay-snapshot-$(date +%Y%m%d)
  namespace: liferay-system
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: liferay-persistent-volume-liferay-default-0
EOF
```

**Manual Backup:**
```bash
# Create a backup pod
kubectl run backup-pod --image=busybox --rm -it \
  --overrides='
  {
    "spec": {
      "containers": [{
        "name": "backup",
        "image": "busybox",
        "command": ["sh"],
        "volumeMounts": [{
          "name": "data",
          "mountPath": "/data"
        }]
      }],
      "volumes": [{
        "name": "data",
        "persistentVolumeClaim": {
          "claimName": "liferay-persistent-volume-liferay-default-0"
        }
      }]
    }
  }' -- sh

# Inside the pod:
tar czf /tmp/backup.tar.gz /data
# Copy out using kubectl cp
```

### Configuration Backup

**Export Helm Values:**
```bash
helm get values liferay -n liferay-system > liferay-values-backup.yaml
```

**Backup Secrets:**
```bash
kubectl get secret -n liferay-system -o yaml > secrets-backup.yaml
```

**Backup ConfigMaps:**
```bash
kubectl get configmap -n liferay-system -o yaml > configmaps-backup.yaml
```

## Restore Procedures

### Database Restore

1. **Stop Liferay pods** (scale to 0):
   ```bash
   kubectl scale statefulset liferay-default --replicas=0 -n liferay-system
   ```

2. **Restore database** (see database-specific commands above)

3. **Restart Liferay pods**:
   ```bash
   kubectl scale statefulset liferay-default --replicas=<original-count> -n liferay-system
   ```

### Persistent Volume Restore

**From Volume Snapshot:**
```bash
# Create PVC from snapshot
kubectl create -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: liferay-restored-pvc
  namespace: liferay-system
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  dataSource:
    name: liferay-snapshot-20250131
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
EOF
```

### Full System Restore

1. **Restore infrastructure** (if using Terraform):
   ```bash
   terraform apply
   ```

2. **Restore database** from backup

3. **Restore Kubernetes resources**:
   ```bash
   kubectl apply -f secrets-backup.yaml
   kubectl apply -f configmaps-backup.yaml
   ```

4. **Deploy Liferay Helm chart** with backed-up values:
   ```bash
   helm upgrade -i liferay \
     oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
     -f liferay-values-backup.yaml
   ```

5. **Restore persistent volumes** if needed

## Backup Best Practices

1. **Regular Automated Backups**: Schedule daily backups during low-traffic periods
2. **Test Restores**: Regularly test backup restoration procedures
3. **Multiple Locations**: Store backups in multiple geographic locations
4. **Encryption**: Encrypt backups both in transit and at rest
5. **Retention Policy**: Define and enforce backup retention policies
6. **Documentation**: Maintain up-to-date restore procedures
7. **Monitoring**: Monitor backup job success/failure
8. **Version Control**: Store configuration files in version control

## Backup Retention Recommendations

| Backup Type | Retention Period |
|-------------|-----------------|
| Daily backups | 7-30 days |
| Weekly backups | 4-12 weeks |
| Monthly backups | 6-12 months |
| Yearly backups | 3-7 years |

## Disaster Recovery Planning

### Recovery Time Objective (RTO)

Define acceptable downtime for different scenarios:
- **Minor issue**: < 1 hour
- **Major issue**: < 4 hours
- **Complete disaster**: < 24 hours

### Recovery Point Objective (RPO)

Define acceptable data loss:
- **Critical data**: < 15 minutes
- **Standard data**: < 1 hour
- **Non-critical data**: < 24 hours

### DR Runbook

1. **Incident Detection**: Identify the issue
2. **Impact Assessment**: Determine scope of data loss
3. **Decision Point**: Restore vs. repair
4. **Backup Selection**: Choose appropriate backup
5. **Restore Execution**: Follow restore procedures
6. **Validation**: Verify system functionality
7. **Post-Incident Review**: Document lessons learned

## Monitoring Backup Health

### Key Metrics to Monitor

- Backup completion time
- Backup size trends
- Backup success/failure rate
- Time since last successful backup
- Restore test results

### Alerts to Configure

- Backup job failure
- Backup size anomalies
- Missing scheduled backups
- Backup storage capacity warnings

## Related Documentation

- [AWS Backup Creation](./aws-backup-creation.md)
- [AWS Backup Restore](./aws-backup-restore.md)
- [Helm Chart Values Reference](../reference/helm-values-default.md)
- [AWS Deployment Guide](../aws-deployment/README.md)

## Support and Resources

- [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/)
- [Kubernetes Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [Argo Workflows](https://argoproj.github.io/workflows/)
