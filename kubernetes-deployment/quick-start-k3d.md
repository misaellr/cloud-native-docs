# Quick Start: Testing Liferay with K3d

## Overview

This quick start guide helps you deploy Liferay DXP on your local workstation for **development and testing purposes** using K3d (Kubernetes in Docker). K3d is a lightweight Kubernetes distribution perfect for testing before deploying to production self-managed clusters.

> **⚠️ Important**: This guide is for development and testing only. For production deployments on self-managed Kubernetes, see [Run Liferay on Self-Managed Kubernetes](./run-liferay-kubernetes.md).

## What is K3d?

K3d is a lightweight wrapper to run K3s (Rancher Lab's minimal Kubernetes distribution) in Docker. It's perfect for:

- Testing Helm charts and configurations
- Local development
- CI/CD pipelines
- Learning Kubernetes

**Not suitable for**:
- Production deployments
- Performance testing at scale
- High-availability scenarios

## Prerequisites

### Required Tools

1. **Docker Desktop** or **Docker Engine**
   - [Mac/Windows](https://www.docker.com/products/docker-desktop/)
   - [Linux](https://docs.docker.com/engine/install/)

2. **K3d** - Kubernetes in Docker
   ```bash
   # macOS
   brew install k3d

   # Linux
   wget -q -O - https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

   # Windows (PowerShell)
   choco install k3d
   ```

3. **kubectl** - Kubernetes CLI
   ```bash
   # macOS
   brew install kubernetes-cli

   # Linux
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

   # Windows (PowerShell)
   choco install kubernetes-cli
   ```

4. **Helm** - Kubernetes package manager
   ```bash
   # macOS
   brew install helm

   # Linux
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

   # Windows (PowerShell)
   choco install kubernetes-helm
   ```

### Optional Tools

- **stern** - Multi-pod log tailing
  ```bash
  brew install stern  # macOS
  ```

## Step 1: Create a K3d Cluster

Create a local Kubernetes cluster with K3d:

```bash
k3d cluster create liferay-test \
  --port 80:80@loadbalancer \
  --port 443:443@loadbalancer \
  --registry-create registry:5000
```

**What this does**:
- Creates a cluster named `liferay-test`
- Exposes ports 80 and 443 for ingress
- Creates a local container registry for custom images (optional)

### Verify the Cluster

```bash
kubectl cluster-info
kubectl get nodes
```

Expected output:
```
NAME                        STATUS   ROLES                  AGE   VERSION
k3d-liferay-test-server-0   Ready    control-plane,master   1m    v1.27.4+k3s1
```

## Step 2: Set Up Observability (Optional but Recommended)

### Terminal 1: Watch Resources

Open a terminal and run:

```bash
watch -n 2 kubectl get all,pvc,ingress
```

This lets you see resources being created in real-time.

### Terminal 2: Watch Logs

In another terminal:

```bash
# If you have stern installed
stern "liferay-default-.*"

# Or use kubectl
kubectl logs -f statefulset/liferay-default
```

## Step 3: Deploy Liferay

Deploy Liferay with the default embedded storage (suitable for testing):

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --create-namespace \
  --namespace liferay-system \
  --set "image.tag=2025.q1.12-lts"
```

### What Gets Deployed

- **1 Liferay pod** with embedded database (Hypersonic)
- **Embedded search engine** (Elasticsearch sidecar)
- **Local file storage** on persistent volume
- **ClusterIP service** (not externally accessible yet)

## Step 4: Wait for Liferay to Start

Monitor the deployment:

```bash
kubectl get pods -n liferay-system -w
```

Liferay is ready when the pod shows `READY 1/1` and `STATUS Running`:

```
NAME                READY   STATUS    RESTARTS   AGE
liferay-default-0   1/1     Running   0          3m
```

**Startup time**: First boot typically takes 2-5 minutes.

## Step 5: Access Liferay

K3d includes Traefik as the default ingress controller. Create an ingress to access Liferay:

```bash
kubectl create ingress liferay \
  --rule="*.dxp.localhost/*=liferay-default:8080" \
  --class=traefik \
  -n liferay-system
```

### Access Liferay

Open your browser to:

**http://main.dxp.localhost**

### Alternative: Port Forwarding

If you prefer port forwarding:

```bash
kubectl port-forward svc/liferay-default 8080:8080 -n liferay-system
```

Then access: http://localhost:8080

## Step 6: Log In

### Default Credentials

Since we're using embedded storage (no external database), use the default credentials:

- **Username**: `test@liferay.com`
- **Password**: `test`

## Testing Different Configurations

### Test with External PostgreSQL

Deploy PostgreSQL in the cluster:

```bash
helm install postgres oci://registry-1.docker.io/bitnamicharts/postgresql \
  --namespace liferay-system \
  --set auth.database=liferay \
  --set auth.username=liferay \
  --set auth.password=liferay123
```

Update Liferay to use it:

```yaml
# test-values.yaml
image:
  tag: "2025.q1.12-lts"

dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres-postgresql
    port: 5432
    database: liferay
    username: liferay
    password: liferay123
```

Upgrade the deployment:

```bash
helm upgrade liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  -n liferay-system \
  -f test-values.yaml
```

### Test Clustering (Requires License)

```yaml
# cluster-test-values.yaml
image:
  tag: "2025.q1.12-lts"

replicaCount: 2

# Add your test cluster license
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <!-- Your developer cluster license -->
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

# Use external database for clustering
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres-postgresql
    port: 5432
    database: liferay
    username: liferay
    password: liferay123
```

Deploy:

```bash
helm upgrade liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  -n liferay-system \
  -f cluster-test-values.yaml
```

## Useful Commands

### View Logs

```bash
# All pods
stern "liferay-.*" -n liferay-system

# Specific pod
kubectl logs liferay-default-0 -n liferay-system -f
```

### Check Resources

```bash
kubectl get all,pvc,ingress -n liferay-system
```

### Describe Resources

```bash
kubectl describe pod liferay-default-0 -n liferay-system
kubectl describe svc liferay-default -n liferay-system
```

### Execute Commands in Pod

```bash
kubectl exec -it liferay-default-0 -n liferay-system -- bash
```

### Restart Liferay

```bash
kubectl rollout restart statefulset/liferay-default -n liferay-system
```

## Cleanup

### Remove Liferay

```bash
helm uninstall liferay -n liferay-system
```

### Delete Data (PVCs)

```bash
kubectl delete pvc --all -n liferay-system
```

### Delete the Cluster

```bash
k3d cluster delete liferay-test
```

This removes everything, including all data.

## Troubleshooting

### Cluster Won't Start

Check Docker is running:

```bash
docker ps
```

Delete and recreate:

```bash
k3d cluster delete liferay-test
k3d cluster create liferay-test --port 80:80@loadbalancer
```

### Can't Access at dxp.localhost

Some systems don't resolve `.localhost` domains. Try:

1. **Use 127.0.0.1**:
   ```bash
   kubectl create ingress liferay \
     --rule="127.0.0.1/*=liferay-default:8080" \
     --class=traefik \
     -n liferay-system
   ```
   Access at: http://127.0.0.1

2. **Use port forwarding**:
   ```bash
   kubectl port-forward svc/liferay-default 8080:8080 -n liferay-system
   ```
   Access at: http://localhost:8080

### Pod Stuck in Pending

Check if you have enough resources:

```bash
kubectl describe pod liferay-default-0 -n liferay-system
```

K3d runs in Docker, so ensure Docker has enough resources:
- Minimum: 4 CPU cores, 8GB RAM
- Recommended: 6 CPU cores, 12GB RAM

### Logs Show Out of Memory

Increase Docker memory limits in Docker Desktop settings.

## Tips for Testing

### 1. Use Resource Limits

Test with production-like resource constraints:

```yaml
resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"
  limits:
    memory: "4Gi"
    cpu: "2000m"
```

### 2. Test Upgrades

Practice Helm upgrades:

```bash
# Initial deployment
helm upgrade -i liferay ... -f values-v1.yaml

# Upgrade
helm upgrade liferay ... -f values-v2.yaml
```

### 3. Test Rollbacks

```bash
# View history
helm history liferay -n liferay-system

# Rollback
helm rollback liferay 1 -n liferay-system
```

### 4. Test with Custom Images

Use the built-in registry:

```bash
# Tag your image
docker tag my-liferay:latest localhost:5000/my-liferay:latest

# Push to K3d registry
docker push localhost:5000/my-liferay:latest

# Use in Helm
helm upgrade liferay ... \
  --set image.repository=registry:5000/my-liferay \
  --set image.tag=latest
```

## Limitations of K3d Testing

While K3d is great for testing, be aware of these limitations:

❌ **Not suitable for**:
- Production workloads
- Performance testing
- Real high-availability testing
- Testing cloud-specific features (AWS IAM, Azure AD, etc.)

✅ **Good for**:
- Helm chart validation
- Configuration testing
- Feature testing
- CI/CD pipeline testing
- Learning Kubernetes

## Next Steps

Once you've tested your configuration:

1. **Production Deployment**: Follow [Run Liferay on Self-Managed Kubernetes](./run-liferay-kubernetes.md)
2. **Cloud Deployment**: See [AWS Deployment Guide](../aws-deployment/run-liferay-aws.md)
3. **Learn Clustering**: Read [Clustering and Auto-Scaling](./clustering-autoscaling.md)
4. **Configure External Services**: See [Configuring Dependent Services](./configuring-dependent-services.md)

## Additional Resources

- [K3d Documentation](https://k3d.io/)
- [K3s Documentation](https://docs.k3s.io/)
- [Liferay Helm Chart Values](../reference/helm-values-default.md)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
