# Run Liferay on Self-Managed Kubernetes

## Overview

This guide walks you through deploying Liferay DXP on self-managed Kubernetes clusters using the `liferay-default` Helm chart. Self-managed Kubernetes includes:

- **On-Premises Kubernetes**: Bare metal servers, VMware vSphere, OpenStack
- **Self-Managed Cloud Kubernetes**: EC2 instances with kubeadm, GCE VMs with RKE, Azure VMs with K3s
- **Managed Kubernetes (Generic)**: GKE, AKS, or EKS when not using cloud-specific integrations

This approach provides maximum flexibility and works across any Kubernetes distribution. For cloud-optimized deployments with managed services integrations (RDS, OpenSearch, S3, etc.), see the cloud-specific guides:
- [AWS Deployment with Managed Services](../aws-deployment/run-liferay-aws.md)
- Azure Deployment (coming soon)
- GCP Deployment (coming soon)

## When to Use This Guide

Use the `liferay-default` Helm chart when:

✅ Deploying on on-premises infrastructure
✅ Using self-managed Kubernetes in the cloud
✅ You want full control over all components
✅ Using your own database, search, and storage solutions
✅ Deploying across multiple cloud providers
✅ Testing and development (see [Quick Start with K3d](./quick-start-k3d.md))

Use cloud-specific charts when:

❌ You want to leverage cloud-managed services (RDS, S3, etc.)
❌ You need cloud-native features (IAM integration, cloud backups)
❌ Deploying exclusively on a single cloud provider

## Prerequisites

### Required Tools

The following tools are required for deploying and managing Liferay on Kubernetes:

- **kubectl** - Kubernetes client ([Installation Guide](https://kubernetes.io/docs/tasks/tools/))
- **helm** - Package manager for Kubernetes, version 3.x or later ([Installation Guide](https://helm.sh/docs/intro/install/))

### Optional Tools for Development/Testing

- **k3d** - Lightweight Kubernetes for testing ([Installation Guide](https://k3d.io/))
- **kind** - Kubernetes in Docker ([Installation Guide](https://kind.sigs.k8s.io/))
- **minikube** - Local Kubernetes ([Installation Guide](https://minikube.sigs.k8s.io/))
- **stern** - Multi-pod log tailing ([Installation Guide](https://github.com/stern/stern))

### Kubernetes Cluster Requirements

Your self-managed Kubernetes cluster should have:

- **Kubernetes version**: 1.24 or later
- **Node resources**: Minimum 4 CPU cores and 8GB RAM per node
- **Storage class**: Dynamic volume provisioning configured
- **Ingress controller**: NGINX, Traefik, HAProxy, or equivalent (optional but recommended)
- **Metrics server**: For auto-scaling capabilities (optional)

## Architecture Overview

```
┌─────────────────── Self-Managed Kubernetes Cluster ────────────────────┐
│                                                                         │
│  ┌──────────────────── Namespace: liferay-system ──────────────────┐  │
│  │                                                                   │  │
│  │  ┌─── StatefulSet: liferay-default ───┐                         │  │
│  │  │                                     │                         │  │
│  │  │  Pod: liferay-default-0            │                         │  │
│  │  │  Pod: liferay-default-1            │                         │  │
│  │  │  Pod: liferay-default-N            │                         │  │
│  │  │                                     │                         │  │
│  │  └─────────────────────────────────────┘                         │  │
│  │                                                                   │  │
│  │  ConfigMap | Secret | Service | Ingress                         │  │
│  │  PersistentVolumeClaims | HorizontalPodAutoscaler              │  │
│  │  ServiceAccount | RBAC                                          │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
           ┌─────▼─────┐      ┌────▼─────┐      ┌────▼─────┐
           │ Database  │      │  Search  │      │  Object  │
           │PostgreSQL │      │Elasticsearch│   │  Storage │
           │  or MySQL │      │   or      │      │   (S3    │
           │           │      │OpenSearch │      │compatible)│
           └───────────┘      └──────────┘      └──────────┘

           Your managed infrastructure or external services
```

## Quick Start for Testing

> **For Development/Testing Only**: If you want to quickly test Liferay on your workstation before setting up a production cluster, see [Quick Start with K3d](./quick-start-k3d.md).

This main guide focuses on production-ready self-managed deployments.

## Step 1: Verify Kubernetes Cluster Access

Ensure you have access to your Kubernetes cluster:

```bash
kubectl cluster-info
kubectl get nodes
```

Expected output should show your cluster endpoint and nodes in `Ready` state.

## Step 2: Prepare Your Namespace

Create a dedicated namespace for Liferay:

```bash
kubectl create namespace liferay-system
```

Set it as your default namespace (optional):

```bash
kubectl config set-context --current --namespace=liferay-system
```

## Step 3: Configure Storage

Ensure your cluster has a storage class configured for dynamic provisioning:

```bash
kubectl get storageclass
```

If you need to set a default storage class:

```bash
kubectl patch storageclass <your-storage-class> -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

## Step 4: Observing Your Deployment (Recommended)

Before deploying Liferay, set up observability in separate terminals.

### Terminal 1: Watch Kubernetes Resources

Monitor resource creation and status:

```bash
watch -n 2 kubectl get statefulset,pod,pvc,svc,ingress
```

This displays:
- **StatefulSets**: The Liferay workload controller
- **Pods**: Individual Liferay instances
- **PersistentVolumeClaims**: Storage requests
- **Services**: Network endpoints
- **Ingress**: External access configuration

### Terminal 2: Monitor Logs (Optional)

If you have `stern` installed, monitor logs across all Liferay pods:

```bash
stern "liferay-default-.*"
```

Or use kubectl for a single pod:

```bash
kubectl logs -f statefulset/liferay-default
```

## Step 5: Install the Liferay Helm Chart

### Install from Released Artifacts (Recommended)

Liferay publishes versioned chart artifacts to:
```
oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart
```

This is the recommended approach as it allows you to pin specific chart versions.

**Basic installation**:

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace
```

**With specific image version** (recommended):

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  --set "image.tag=2025.q1.12-lts"
```

### Install from Source (For Development)

If you have the Liferay repository checked out:

```bash
# Assuming you're at the root of liferay/liferay-portal
helm upgrade -i liferay \
  cloud/helm/default \
  --namespace liferay-system \
  --create-namespace
```

Chart sources: https://github.com/liferay/liferay-portal/tree/master/cloud/helm

## Step 6: Monitor Deployment Progress

### Check StatefulSet Readiness

Watch for the StatefulSet to become ready:

```bash
kubectl get statefulset liferay-default -w
```

Liferay is ready when you see `1/1` under the `READY` column:

```
NAME              READY   AGE
liferay-default   1/1     5m
```

### View Startup Logs

Monitor Liferay startup:

```bash
kubectl logs -f statefulset/liferay-default
```

Look for the startup completion message indicating Liferay is ready.

## Step 7: Access Liferay

The default configuration does not enable external access. Choose an access method based on your environment:

### Option 1: Port Forwarding (Testing/Development)

Quick access without ingress configuration:

```bash
kubectl port-forward svc/liferay-default 8080:8080
```

Access at: http://localhost:8080

**Note**: Port forwarding is for testing only. For production, use an Ingress.

### Option 2: Ingress (Production)

For production deployments, configure an Ingress resource.

**Prerequisites**: Ensure you have an Ingress controller installed (NGINX, Traefik, HAProxy, etc.).

#### Example: NGINX Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: liferay-ingress
  namespace: liferay-system
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
spec:
  ingressClassName: nginx
  rules:
    - host: liferay.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: liferay-default
                port:
                  number: 8080
```

Apply the ingress:

```bash
kubectl apply -f ingress.yaml
```

Access at: http://liferay.yourdomain.com

#### Example: Traefik Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: liferay-ingress
  namespace: liferay-system
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  ingressClassName: traefik
  rules:
    - host: liferay.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: liferay-default
                port:
                  number: 8080
```

### Option 3: NodePort (On-Premises)

For on-premises clusters without LoadBalancer support:

```bash
kubectl patch svc liferay-default -p '{"spec":{"type":"NodePort"}}'
```

Get the NodePort:

```bash
kubectl get svc liferay-default
```

Access at: http://\<any-node-ip\>:\<node-port\>

### Option 4: LoadBalancer (Cloud Environments)

If your cluster supports LoadBalancer services:

```bash
kubectl patch svc liferay-default -p '{"spec":{"type":"LoadBalancer"}}'
```

Get the LoadBalancer IP:

```bash
kubectl get svc liferay-default
```

## Step 8: Log In to Liferay

### With Embedded Storage (Default)

When using the embedded Hypersonic database (default, single-node only):

- **Username**: `test@liferay.com`
- **Password**: `test`

### With External Services

When external services are configured, the Helm chart generates a random admin password. Retrieve it:

```bash
kubectl get secret liferay-default -n liferay-system \
  -o jsonpath='{.data.LIFERAY_DEFAULT_PERIOD_ADMIN_PERIOD_PASSWORD}' | base64 -d
```

- **Username**: `test@liferay.com` (or as configured)
- **Password**: Output from the command above

**Important**: The chart triggers a password change on first login. After changing the password, the secret value is no longer valid.

## Production Deployment Considerations

### 1. Configure External Dependencies

**CRITICAL**: The default deployment uses embedded storage (Hypersonic database, embedded search, local file storage). This is **NOT suitable for production** or clustering.

For production deployments, configure external services:

```yaml
# values.yaml
image:
  tag: "2025.q1.12-lts"

# Configure external PostgreSQL
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.production.internal
    port: 5432
    database: liferay
    username: liferay
    password: ${DATABASE_PASSWORD}

  # Configure external Elasticsearch
  search:
    enabled: true
    type: elasticsearch
    urls:
      - "https://elasticsearch.production.internal:9200"
    username: elastic
    password: ${SEARCH_PASSWORD}

  # Configure S3-compatible object storage
  objectStore:
    enabled: true
    type: s3
    endpoint: s3.production.internal
    bucket: liferay-documents
    accessKey: ${S3_ACCESS_KEY}
    secretKey: ${S3_SECRET_KEY}
```

See [Configuring Dependent Services](./configuring-dependent-services.md) for detailed instructions.

### 2. Define Resource Requirements

Specify CPU and memory requirements:

```yaml
resources:
  requests:
    memory: "4Gi"
    cpu: "2000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"
```

### 3. Enable Clustering (if needed)

For high availability and horizontal scaling:

```yaml
# Static clustering
replicaCount: 3

# Or auto-scaling
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
```

**Required**: Valid cluster license. See [Adding a License](./adding-license.md) and [Clustering and Auto-Scaling](./clustering-autoscaling.md).

### 4. Configure TLS/SSL

For production, enable HTTPS via Ingress:

```yaml
# values.yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  rules:
    - host: liferay.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: liferay-default
                port:
                  number: 8080
  tls:
    - hosts:
        - liferay.yourdomain.com
      secretName: liferay-tls
```

Or bring your own certificate. See [Certificates and TLS](./certificates-tls.md).

### 5. Configure Persistent Storage

By default, each pod gets 1Gi of storage. For production, increase this:

```yaml
volumeClaimTemplates:
  - metadata:
      name: liferay-persistent-volume
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 50Gi
      storageClassName: fast-ssd  # Your storage class
```

## Example Production Values File

```yaml
# production-values.yaml
image:
  repository: liferay/dxp
  tag: "2025.q1.12-lts"
  pullPolicy: IfNotPresent

# High availability with 3 replicas
replicaCount: 3

# Resource allocation per pod
resources:
  requests:
    memory: "6Gi"
    cpu: "3000m"
  limits:
    memory: "12Gi"
    cpu: "6000m"

# External PostgreSQL database
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.production.internal
    port: 5432
    database: liferay
    username: liferay
    password: ${DATABASE_PASSWORD}

  # External Elasticsearch
  search:
    enabled: true
    type: elasticsearch
    urls:
      - "https://elasticsearch.production.internal:9200"
    username: elastic
    password: ${SEARCH_PASSWORD}

  # S3-compatible object storage
  objectStore:
    enabled: true
    type: s3
    endpoint: minio.production.internal
    bucket: liferay-documents
    accessKey: ${S3_ACCESS_KEY}
    secretKey: ${S3_SECRET_KEY}

# Ingress with TLS
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
  rules:
    - host: liferay.production.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: liferay-default
                port:
                  number: 8080
  tls:
    - hosts:
        - liferay.production.com
      secretName: liferay-tls

# Cluster license
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <!-- Your production cluster license -->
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

# Increased storage
volumeClaimTemplates:
  - metadata:
      name: liferay-persistent-volume
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 100Gi
```

Deploy with:

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  -f production-values.yaml
```

## Data Persistence

All Liferay data is stored on persistent volumes that survive pod restarts and updates:

- **Database data**: `/opt/liferay/data` (if using embedded database)
- **OSGi state**: `/opt/liferay/osgi/state`
- **OSGi modules**: `/opt/liferay/osgi/modules`
- **Logs**: `/opt/liferay/logs`
- **Deploy folder**: `/opt/liferay/deploy`

**Important**: Persistent volumes are NOT deleted when you uninstall the Helm release. You must manually delete PVCs if you want to remove all data.

## Troubleshooting

### Pods Not Starting

Check pod events and logs:

```bash
kubectl describe pod liferay-default-0
kubectl logs liferay-default-0
```

Common issues:
- Insufficient resources (CPU/memory)
- Storage class not available
- Image pull errors

### Cannot Access Liferay

Verify service and ingress:

```bash
kubectl get svc liferay-default
kubectl get ingress
kubectl describe ingress liferay-ingress
```

Test connectivity from within the cluster:

```bash
kubectl run -it --rm debug --image=busybox --restart=Never -- wget -O- http://liferay-default:8080/c/portal/robots
```

### Slow Startup

Liferay can take 2-5 minutes to start on first boot. Check progress:

```bash
kubectl logs -f liferay-default-0 | grep -i "startup\|started\|server"
```

Increase startup probe timeout if needed:

```yaml
startupProbe:
  failureThreshold: 120  # 20 minutes maximum
```

## Cleanup

To remove the Liferay deployment:

```bash
helm uninstall liferay -n liferay-system
```

**Note**: This does NOT delete persistent volumes. To also delete data:

```bash
kubectl delete pvc --all -n liferay-system
```

To delete the namespace:

```bash
kubectl delete namespace liferay-system
```

## Next Steps

### Essential Configuration

- [Configure External Dependencies](./configuring-dependent-services.md) - Database, search, and storage
- [Add a License](./adding-license.md) - Required for production and clustering
- [Configure Clustering](./clustering-autoscaling.md) - High availability and auto-scaling

### Advanced Topics

- [Composable Properties](./concepts/composable-properties.md) - Advanced configuration patterns
- [Portal Properties Configuration](./configuring-portal-properties.md) - System-wide settings
- [Certificates and TLS](./certificates-tls.md) - HTTPS configuration
- [Monitoring and Observability](./monitoring-setup.md) - Prometheus and Grafana

### Cloud-Specific Deployments

- [AWS Deployment with Managed Services](../aws-deployment/run-liferay-aws.md)
- [Backup and Restore](../backup-restore/README.md)

### Reference Documentation

- [Helm Chart Values Reference](../reference/helm-values-default.md) - Complete configuration options
- [Troubleshooting Guide](./troubleshooting.md) - Common issues and solutions

## Support and Resources

- **Helm Charts**: https://github.com/liferay/liferay-portal/tree/master/cloud/helm
- **Docker Images**: https://hub.docker.com/r/liferay/dxp
- **Kubernetes Documentation**: https://kubernetes.io/docs/
- **Helm Documentation**: https://helm.sh/docs/
