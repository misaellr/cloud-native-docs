# Adding a License

## Overview

A valid Liferay DXP license is required for production deployments and for running Liferay in cluster mode. This guide explains how to add licenses to your Helm-based Liferay deployment.

## License Requirements

### When is a License Required?

- **Cluster Mode**: REQUIRED when running multiple replicas (`replicaCount > 1`) or with auto-scaling enabled
- **Production**: REQUIRED for production environments
- **Development**: Developer licenses available from Liferay customer portal

### License Types

- **Cluster License**: Required for multi-node deployments
- **Server License**: For single-node deployments
- **Developer License**: For development and testing environments

### Obtaining a License

**Developer Cluster Licenses**: Available from the [Liferay Customer Portal](https://customer.liferay.com/en_US/downloads?p_p_id=com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet&_com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet_productAssetCategoryId=118191019&_com_liferay_osb_customer_downloads_display_web_DownloadsDisplayPortlet_fileTypeAssetCategoryId=118191066)

**Production Licenses**: Contact your Liferay sales representative or account manager

## Methods to Add a License

There are three methods to add a Liferay license to your Helm deployment. Choose the method that best fits your workflow and security requirements.

## Method 1: Using ConfigMap (Recommended for GitOps)

Add the license content directly in your `values.yaml` file. This method is ideal for GitOps workflows where all configuration is version-controlled.

### Configuration

```yaml
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <product-name>Liferay DXP</product-name>
        <license-type>cluster</license-type>
        <max-servers>10</max-servers>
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

### Deployment

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  -f values.yaml
```

### Advantages

- License is version-controlled with your deployment configuration
- Easy to update and manage
- Works well with GitOps workflows (ArgoCD, Flux)
- No separate secret management needed

### Disadvantages

- License file is stored in plain text in values files
- May not meet security requirements for some organizations

## Method 2: Using Kubernetes Secret (Recommended for Security)

For enhanced security, store the license in a Kubernetes Secret separate from your deployment configuration.

### Step 1: Create the Secret

Create a Kubernetes Secret containing your license file:

```bash
kubectl create secret generic liferay-license \
  --from-file=license.xml=/path/to/your/license.xml \
  --namespace liferay-system
```

Alternatively, create from a base64-encoded string:

```bash
cat license.xml | base64 | kubectl create secret generic liferay-license \
  --from-file=license.xml=/dev/stdin \
  --namespace liferay-system \
  --dry-run=client -o yaml | kubectl apply -f -
```

### Step 2: Configure Helm Values

Reference the secret in your `values.yaml`:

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

### Step 3: Deploy

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  -f values.yaml
```

### Advantages

- License not stored in plain text in values files
- Can be managed separately from deployment configuration
- Better for security-sensitive environments
- Can use secret management tools (Sealed Secrets, External Secrets Operator)

### Disadvantages

- Requires separate secret creation step
- Secret must exist before deployment

## Method 3: Command Line (Quick Testing)

For quick deployments or testing, pass the license via command-line flags.

### Command

```bash
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  --set-file "configmap.data.license\.xml=/path/to/license.xml" \
  --set "customEnv.x-license[0].name=LIFERAY_DISABLE_TRIAL_LICENSE" \
  --set "customEnv.x-license[0].value=true" \
  --set "customVolumeMounts.x-license[0].mountPath=/etc/liferay/mount/files/deploy/license.xml" \
  --set "customVolumeMounts.x-license[0].name=liferay-configmap" \
  --set "customVolumeMounts.x-license[0].subPath=license.xml"
```

### Advantages

- Quick and simple for testing
- No need to create separate files
- Good for one-off deployments

### Disadvantages

- Not reproducible (harder to track what was deployed)
- Command becomes very long with many flags
- Not recommended for production
- Difficult to maintain and version control

## Complete Examples

### Example 1: Production Cluster with Secret-Based License

```yaml
# values.yaml
image:
  repository: liferay/dxp
  tag: "2025.q1.12-lts"

# Enable clustering
replicaCount: 3

resources:
  requests:
    memory: "6Gi"
    cpu: "3000m"
  limits:
    memory: "12Gi"
    cpu: "6000m"

# License from Kubernetes Secret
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

# External database configuration
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.production.internal
    port: 5432
```

Deployment steps:

```bash
# 1. Create the license secret
kubectl create secret generic liferay-license \
  --from-file=license.xml=./production-license.xml \
  --namespace liferay-system

# 2. Deploy Liferay
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  -f values.yaml
```

### Example 2: Development Environment with ConfigMap License

```yaml
# values-dev.yaml
image:
  repository: liferay/dxp
  tag: "2025.q1.12-lts"

replicaCount: 1

resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"

# License embedded in ConfigMap
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <product-name>Liferay DXP</product-name>
        <license-type>developer</license-type>
        <!-- Developer license content -->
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

## Verifying License Installation

### Check ConfigMap or Secret

**For ConfigMap method**:
```bash
kubectl get configmap liferay-default -n liferay-system -o yaml | grep -A 5 license.xml
```

**For Secret method**:
```bash
kubectl get secret liferay-license -n liferay-system -o yaml
```

### Check Volume Mounts

Verify the license is mounted correctly:

```bash
kubectl describe pod liferay-default-0 -n liferay-system | grep -A 5 "Mounts:"
```

Expected output should include:
```
/etc/liferay/mount/files/deploy/license.xml from liferay-configmap (or liferay-license)
```

### Verify License in Liferay

1. Access the Liferay pod:
```bash
kubectl exec -it liferay-default-0 -n liferay-system -- bash
```

2. Check if license file exists:
```bash
ls -la /etc/liferay/mount/files/deploy/license.xml
```

3. Check Liferay logs for license messages:
```bash
kubectl logs liferay-default-0 -n liferay-system | grep -i license
```

Expected log message:
```
License registered for [hostname]
```

## Updating a License

### For ConfigMap Method

1. Update `values.yaml` with new license content
2. Apply the changes:
```bash
helm upgrade liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  -f values.yaml
```

3. Restart pods to pick up new license:
```bash
kubectl rollout restart statefulset/liferay-default -n liferay-system
```

### For Secret Method

1. Delete the old secret:
```bash
kubectl delete secret liferay-license -n liferay-system
```

2. Create new secret with updated license:
```bash
kubectl create secret generic liferay-license \
  --from-file=license.xml=/path/to/new-license.xml \
  --namespace liferay-system
```

3. Restart pods:
```bash
kubectl rollout restart statefulset/liferay-default -n liferay-system
```

## Troubleshooting

### License Not Found

**Symptom**: Liferay starts but license warnings appear in logs

**Solution**:
1. Verify the license file is in the ConfigMap or Secret
2. Check volume mounts are configured correctly
3. Verify the file path is `/etc/liferay/mount/files/deploy/license.xml`

### Invalid License Format

**Symptom**: Liferay rejects the license

**Solution**:
1. Ensure the license.xml file is valid XML
2. Check for extra whitespace or formatting issues
3. Verify the license hasn't expired
4. Confirm the license type matches your deployment (cluster vs. server)

### Trial License Still Active

**Symptom**: Trial license is still active despite adding a production license

**Solution**:
Ensure the environment variable is set:
```yaml
customEnv:
  x-license:
    - name: LIFERAY_DISABLE_TRIAL_LICENSE
      value: "true"
```

### License Not Applied to All Cluster Nodes

**Symptom**: Some nodes show license errors in a cluster

**Solution**:
1. Verify all pods have access to the same license (ConfigMap or Secret)
2. Check that the license is a cluster license, not a server license
3. Restart all pods to ensure they pick up the license

## Best Practices

### 1. Use Secrets for Production

Always use Kubernetes Secrets for production licenses to keep them out of version control.

### 2. Separate License Management

Consider using a dedicated secret management solution:
- **Sealed Secrets**: Encrypt secrets for GitOps
- **External Secrets Operator**: Sync from external secret stores (AWS Secrets Manager, HashiCorp Vault)
- **SOPS**: Encrypt files in git

### 3. License Rotation

Set up a process for license renewal:
1. Monitor license expiration dates
2. Update licenses before expiration
3. Test new licenses in non-production environments first

### 4. Backup Your License

Keep secure backups of your license files:
- Store in a secure location
- Maintain copies in multiple locations
- Document the license details and expiration dates

### 5. Environment-Specific Licenses

Use different licenses for different environments:
- Development: Developer licenses
- Staging: Testing licenses
- Production: Production licenses

## Security Considerations

### Never Commit Licenses to Git

Add license files to `.gitignore`:
```
# .gitignore
*.xml
license*.xml
```

### Use RBAC to Protect Secrets

Limit access to license secrets:

```yaml
apiVersion: v1
kind: Role
metadata:
  name: license-reader
  namespace: liferay-system
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["liferay-license"]
    verbs: ["get"]
```

### Audit License Access

Monitor who accesses license secrets:
```bash
kubectl get events --field-selector involvedObject.name=liferay-license -n liferay-system
```

## Related Documentation

- [Clustering and Auto-Scaling](./clustering-autoscaling.md)
- [Configuring Dependent Services](./configuring-dependent-services.md)
- [Helm Values Reference](../reference/helm-values-default.md)
- [AWS Deployment Guide](../aws-deployment/run-liferay-aws.md)
