# Clustering and Auto-Scaling

## Overview

One of the primary goals of the Liferay Helm chart is to simplify complex configurations like clustering and auto-scaling. This guide covers both static clustering (fixed number of replicas) and dynamic clustering (auto-scaling based on metrics).

## Prerequisites

### 1. Valid Cluster License (CRITICAL)

**A valid Liferay DXP cluster license is REQUIRED for running Liferay in cluster mode with multiple replicas or auto-scaling enabled.**

- **License Format**: XML file
- **License Source**: Developer cluster licenses can be obtained from the [Developer Cluster portal](https://customer.liferay.com/en_US/downloads?p_p_id=com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet&_com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet_productAssetCategoryId=118191019&_com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet_fileTypeAssetCategoryId=118191066)
- **Without a cluster license**: Liferay will not function properly in multi-node deployments

### 2. External Dependencies Required

**IMPORTANT**: Do NOT use embedded storage implementations when clustering. Each node will have its own data, leading to inconsistencies.

You MUST configure external services for:
- **Database**: PostgreSQL, MySQL, MariaDB (NOT embedded Hypersonic)
- **Search Engine**: Elasticsearch or OpenSearch (NOT embedded engine)
- **File Store**: S3, Azure Blob Storage, or shared filesystem (NOT embedded file store)

See [Configuring Dependent Services](./configuring-dependent-services.md) for setup instructions.

### 3. Container Resources Defined

For auto-scaling, you must define resource requests and limits:

```yaml
resources:
  requests:
    memory: "4Gi"
    cpu: "2000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"
```

## Adding a License

There are three methods to add a Liferay cluster license to your deployment:

### Method 1: Using ConfigMap (Recommended)

Add the license content directly in your `values.yaml`:

```yaml
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <product-name>Liferay DXP</product-name>
        <license-type>cluster</license-type>
        <!-- Rest of your license content -->
      </license>

customEnv:
  x-license:
    - name: LIFERAY_DISABLE_TRIAL_LICENSE
      value: "true"

customVolumeMounts:
  x-license:
    - mountPath: /etc/liferay/mount/files/deploy/license.xml
      name: liferay-configmap
      subPath: license.xml
```

**Advantages**:
- License is version-controlled with your deployment configuration
- Easy to update and manage
- Works well with GitOps workflows

### Method 2: Using Kubernetes Secret

For enhanced security, store the license in a Kubernetes Secret:

1. Create the secret:

```bash
kubectl create secret generic liferay-license \
  --from-file=license.xml=/path/to/your/license.xml \
  -n liferay-system
```

2. Reference it in your values file:

```yaml
customEnv:
  x-license:
    - name: LIFERAY_DISABLE_TRIAL_LICENSE
      value: "true"

customVolumeMounts:
  x-license:
    - mountPath: /etc/liferay/mount/files/deploy/license.xml
      name: liferay-license
      subPath: license.xml

customVolumes:
  x-license:
    - name: liferay-license
      secret:
        secretName: liferay-license
```

**Advantages**:
- License not stored in plain text in values files
- Can be managed separately from deployment configuration
- Better for security-sensitive environments

### Method 3: Command Line (Quick Testing)

For quick deployments or testing, pass the license via command line:

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --set-file "configmap.data.license\.xml=license.xml" \
  --set "customEnv.x-license[0].name=LIFERAY_DISABLE_TRIAL_LICENSE" \
  --set "customEnv.x-license[0].value=true" \
  --set "customVolumeMounts.x-license[0].mountPath=/etc/liferay/mount/files/deploy/license.xml" \
  --set "customVolumeMounts.x-license[0].name=liferay-configmap" \
  --set "customVolumeMounts.x-license[0].subPath=license.xml"
```

**Note**: Not recommended for production as it's harder to maintain and track.

## Static Clustering

Static clustering involves manually setting a fixed number of replicas. This is simpler to manage and predict.

### Basic Configuration

Set the number of replicas in your values file:

```yaml
replicaCount: 3
```

Where `3` is the number of Liferay nodes you want in the cluster.

### Complete Example

```yaml
image:
  repository: liferay/dxp
  tag: "2025.q1.12-lts"

# Enable static clustering with 3 nodes
replicaCount: 3

# Configure resources for each node
resources:
  requests:
    memory: "4Gi"
    cpu: "2000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"

# Add cluster license
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <!-- Your license content -->
      </license>

customEnv:
  x-license:
    - name: LIFERAY_DISABLE_TRIAL_LICENSE
      value: "true"

customVolumeMounts:
  x-license:
    - mountPath: /etc/liferay/mount/files/deploy/license.xml
      name: liferay-configmap
      subPath: license.xml

# Configure external database
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.example.com
    port: 5432
    database: liferay
    username: liferay
    password: secretpassword
```

### Manual Scaling

Once clustering is enabled (either `replicaCount > 1` or `autoscaling.enabled=true`), you can manually scale using kubectl:

```bash
kubectl scale statefulset/liferay-default --replicas=5
```

This is useful if an external monitoring system determines scaling is needed.

## Auto-Scaling (Dynamic Clustering)

Auto-scaling uses the Kubernetes Horizontal Pod Autoscaler (HPA) to automatically adjust the number of Liferay pods based on observed metrics.

### Prerequisites for Auto-Scaling

1. **Kubernetes Metrics Server** must be installed (usually pre-installed in managed Kubernetes)
2. **Container resources must be defined** (see above)
3. **Valid cluster license** (see above)
4. **External dependencies configured** (database, search, object store)

### Basic Auto-Scaling Configuration

Enable auto-scaling in your values file:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          averageUtilization: 80
          type: Utilization
    - type: Resource
      resource:
        name: memory
        target:
          averageUtilization: 80
          type: Utilization
```

This configuration:
- Maintains between 2 and 10 pods
- Scales up when average CPU utilization exceeds 80%
- Scales up when average memory utilization exceeds 80%
- Scales down when utilization drops below target

### Advanced Auto-Scaling with Behavior Control

Control how quickly your cluster scales up and down:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10

  # Control scaling behavior
  behavior:
    scaleDown:
      policies:
        # Scale down at most 10% of current replicas every minute
        - periodSeconds: 60
          type: Percent
          value: 10
        # Scale down at most 2 pods every 30 seconds
        - periodSeconds: 30
          type: Pods
          value: 2
      # Wait 60 seconds before scaling down
      stabilizationWindowSeconds: 60

    scaleUp:
      # Wait 5 minutes before scaling up again
      stabilizationWindowSeconds: 300

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          averageUtilization: 80
          type: Utilization
    - type: Resource
      resource:
        name: memory
        target:
          averageUtilization: 80
          type: Utilization
```

**Behavior Parameters**:

- `stabilizationWindowSeconds`: Time to wait before making another scaling decision
- `policies`: Rules governing scaling rate
  - `type: Percent`: Scale by percentage of current pods
  - `type: Pods`: Scale by absolute number of pods
  - `periodSeconds`: Time window for the policy

### Complete Production Example

```yaml
image:
  tag: "2025.q1.12-lts"

# Disable static replica count when using autoscaling
# replicaCount: 1  # Not needed when autoscaling.enabled=true

# Define resource requirements (REQUIRED for autoscaling)
resources:
  requests:
    memory: "6Gi"
    cpu: "3000m"
  limits:
    memory: "12Gi"
    cpu: "6000m"

# Enable auto-scaling
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10

  behavior:
    scaleDown:
      policies:
        - periodSeconds: 60
          type: Percent
          value: 10
      stabilizationWindowSeconds: 300
    scaleUp:
      policies:
        - periodSeconds: 60
          type: Percent
          value: 50
      stabilizationWindowSeconds: 60

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
    - type: Resource
      resource:
        name: memory
        target:
          averageUtilization: 70
          type: Utilization

# Add cluster license
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <!-- Your license content -->
      </license>

customEnv:
  x-license:
    - name: LIFERAY_DISABLE_TRIAL_LICENSE
      value: "true"

customVolumeMounts:
  x-license:
    - mountPath: /etc/liferay/mount/files/deploy/license.xml
      name: liferay-configmap
      subPath: license.xml
```

## How Clustering is Configured

When you set `replicaCount > 1` or enable `autoscaling`, the Helm chart automatically configures Liferay for clustering by:

1. **Enabling cluster link**:
   ```properties
   cluster.link.enabled=true
   cluster.link.autodetect.address=
   cluster.link.channel.properties.control=/opt/liferay/unicast.xml
   cluster.link.channel.properties.transport.0=/opt/liferay/unicast.xml
   ```

2. **Configuring DNS-based membership discovery**:
   - Uses the headless service for cluster member discovery
   - Each pod can discover other pods via DNS

3. **Enabling session replication**:
   ```properties
   portlet.session.replicate.enabled=true
   ```

4. **Disabling product notifications**:
   ```properties
   enterprise.product.notification.enabled=false
   ```

## Monitoring Your Cluster

### Check HPA Status

View the current state of the HorizontalPodAutoscaler:

```bash
kubectl get hpa -n liferay-system
```

Expected output:
```
NAME              REFERENCE                    TARGETS           MINPODS   MAXPODS   REPLICAS   AGE
liferay-default   StatefulSet/liferay-default  45%/80%, 60%/80%  2         10        3          5m
```

### Describe HPA for Details

```bash
kubectl describe hpa liferay-default -n liferay-system
```

### View Current Replicas

```bash
kubectl get statefulset liferay-default -n liferay-system
```

### Monitor Resource Usage

```bash
kubectl top pods -n liferay-system
```

## Testing Auto-Scaling

### Generate Load

Use a load testing tool to generate traffic:

```bash
# Using Apache Bench
ab -n 10000 -c 100 http://liferay.example.com/

# Using hey
hey -z 5m -c 50 http://liferay.example.com/
```

### Watch Scaling Events

In a separate terminal, watch the HPA and pods:

```bash
watch -n 2 "kubectl get hpa,pods -n liferay-system"
```

You should see:
1. CPU/memory metrics increase
2. HPA target exceeded
3. New pods being created
4. New pods joining the cluster

## Best Practices

### 1. Start Conservative

Begin with conservative scaling parameters:
- Higher stabilization windows (5-10 minutes)
- Lower max replicas
- Higher utilization targets (70-80%)

### 2. Monitor Before Aggressive Scaling

Observe your application's behavior before enabling aggressive scaling:
- How quickly does CPU spike?
- How long does it stay elevated?
- What's the startup time for new pods?

### 3. Account for Startup Time

Liferay can take 1-3 minutes to start. Configure:
- Higher `stabilizationWindowSeconds` for scaleUp
- Appropriate `startupProbe` settings

```yaml
startupProbe:
  httpGet:
    path: /c/portal/robots
    port: http
  initialDelaySeconds: 60
  periodSeconds: 10
  failureThreshold: 120  # Allow up to 20 minutes for startup
  timeoutSeconds: 5
```

### 4. Size Your Database and Dependencies

Ensure your external services can handle the maximum number of replicas:
- Database connection pool size
- Search engine capacity
- Object storage throughput

### 5. Use Pod Disruption Budgets

Protect your cluster from too many pods being unavailable:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: liferay-pdb
  namespace: liferay-system
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: liferay
```

## Troubleshooting

### HPA Shows "Unknown" for Metrics

**Problem**: HPA displays `<unknown>` for CPU/memory metrics

**Solution**:
1. Verify metrics-server is installed:
   ```bash
   kubectl get deployment metrics-server -n kube-system
   ```

2. Check that resources are defined:
   ```bash
   kubectl get pods -n liferay-system -o json | jq '.items[0].spec.containers[0].resources'
   ```

### Pods Not Scaling Down

**Problem**: Pods don't scale down even when load decreases

**Causes**:
- `stabilizationWindowSeconds` is too high
- Metrics haven't dropped below threshold
- Pod Disruption Budget preventing termination

**Solution**: Review HPA events:
```bash
kubectl describe hpa liferay-default -n liferay-system
```

### Cluster Members Not Discovering Each Other

**Problem**: Pods don't see each other in the cluster

**Solution**:
1. Verify headless service exists:
   ```bash
   kubectl get svc liferay-default-headless -n liferay-system
   ```

2. Check DNS resolution from within a pod:
   ```bash
   kubectl exec -it liferay-default-0 -n liferay-system -- nslookup liferay-default-headless
   ```

3. Review cluster link configuration in logs:
   ```bash
   kubectl logs liferay-default-0 -n liferay-system | grep -i cluster
   ```

## Why Can't I Just Use kubectl scale?

You might wonder: "Why can't I just use `kubectl scale statefulset/liferay --replicas=N` without setting Helm values?"

**Answer**: Without passing either `replicaCount > 1` or `autoscaling.enabled=true`, Liferay won't be properly configured for clustering. The Helm chart needs to generate the correct cluster configuration files.

However, once either setting is enabled, you CAN use `kubectl scale` to manually adjust the number of replicas. This is useful when an external monitoring system determines scaling is needed.

## Related Documentation

- [Configuring Dependent Services](./configuring-dependent-services.md)
- [Adding a License](./adding-license.md)
- [Container Resources Configuration](./configuring-container-resources.md)
- [Helm Values Reference](../reference/helm-values-default.md)
- [AWS Deployment with Auto-Scaling](../aws-deployment/run-liferay-aws.md)

## Next Steps

- Set up [monitoring and observability](./monitoring-setup.md)
- Configure [backup and restore](../backup-restore/README.md)
- Learn about [pod affinity and anti-affinity](./pod-affinity.md)
- Implement [custom metrics with KEDA](./custom-metrics-keda.md)
