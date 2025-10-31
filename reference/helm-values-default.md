# Guide to liferay-default Helm Chart Values

## Overview

This reference document details the configurable values for the `liferay-default` Helm chart. These values allow you to customize your Liferay DXP deployment to meet specific requirements.

## How to Use This Guide

Values can be set in three ways:

1. **Values file** (recommended): Create a `values.yaml` file and use `helm upgrade -i liferay ... -f values.yaml`
2. **Command-line**: Use `--set` flags: `helm upgrade -i liferay ... --set key=value`
3. **Multiple files**: Combine multiple values files: `helm upgrade -i liferay ... -f base-values.yaml -f env-specific.yaml`

## Core Configuration Values

### Image Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `image.repository` | string | `liferay/dxp` | Docker image repository |
| `image.tag` | string | `latest` | Image tag. Use specific versions like `2025.q1.12-lts` for production |
| `image.pullPolicy` | string | `IfNotPresent` | Image pull policy (`Always`, `IfNotPresent`, `Never`) |
| `image.pullSecrets` | array | `[]` | Image pull secrets for private registries |

**Example:**
```yaml
image:
  repository: liferay/dxp
  tag: "2025.q1.12-lts"
  pullPolicy: IfNotPresent
```

### Replica and Scaling Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `replicaCount` | number | `1` | Number of Liferay pods. Set > 1 for clustering |
| `autoscaling.enabled` | boolean | `false` | Enable horizontal pod autoscaling |
| `autoscaling.minReplicas` | number | `1` | Minimum number of replicas |
| `autoscaling.maxReplicas` | number | `100` | Maximum number of replicas |
| `autoscaling.metrics` | array | CPU-based | Metrics for autoscaling decisions |
| `autoscaling.behavior` | object | `{}` | Autoscaling behavior configuration |

**Example - Static Clustering:**
```yaml
replicaCount: 3
```

**Example - Autoscaling:**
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
          type: Utilization
          averageUtilization: 80
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
```

### Resource Requests and Limits

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `resources.requests.memory` | string | `undefined` | Memory request |
| `resources.requests.cpu` | string | `undefined` | CPU request |
| `resources.limits.memory` | string | `undefined` | Memory limit |
| `resources.limits.cpu` | string | `undefined` | CPU limit |

**Example:**
```yaml
resources:
  requests:
    memory: "4Gi"
    cpu: "2000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"
```

### Environment Variables

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `env` | array | Cluster config | Default environment variables (see values.yaml) |
| `envFrom` | array | Secret ref | Environment from secrets/configmaps |
| `customEnv` | object | `{}` | Additional environment variables (composable) |
| `customEnvFrom` | object | `{}` | Additional envFrom entries (composable) |

**Example:**
```yaml
customEnv:
  x-java-opts:
    - name: JVM_ARGS
      value: "-Xmx4g -Xms4g"
    - name: CUSTOM_VARIABLE
      value: "custom-value"
```

### Portal Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `portalProperties` | string | `""` | Portal properties configuration |
| `portalBundleDenyList` | array | `[]` | OSGi bundles to blacklist |
| `portalComponentDenyList` | array | `[]` | OSGi components to blacklist |

**Example:**
```yaml
portalProperties: |
  company.default.web.id=liferay.com
  company.default.name=Liferay
  default.landing.page.path=/web/guest/home
  terms.of.use.required=false
```

### Storage Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `volumeClaimTemplates` | array | 1Gi PVC | Persistent volume claim templates |
| `customVolumeClaimTemplates` | object | `{}` | Additional PVCs (composable) |
| `volumeMounts` | array | Default mounts | Volume mounts for Liferay container |
| `customVolumeMounts` | object | `{}` | Additional volume mounts (composable) |
| `volumes` | array | ConfigMap | Volume definitions |
| `customVolumes` | object | `{}` | Additional volumes (composable) |

**Example - Custom PVC:**
```yaml
customVolumeClaimTemplates:
  x-additional-storage:
    - metadata:
        name: additional-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 10Gi

customVolumeMounts:
  x-additional-storage:
    - name: additional-data
      mountPath: /opt/liferay/custom-data
```

### Service Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `service.type` | string | `ClusterIP` | Service type (`ClusterIP`, `NodePort`, `LoadBalancer`) |
| `service.ports` | array | HTTP/Cluster | Service ports |
| `service.annotations` | object | `{}` | Service annotations |
| `customServicePorts` | object | `{}` | Additional service ports (composable) |

**Example:**
```yaml
service:
  type: LoadBalancer
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
```

### Ingress Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `ingress.enabled` | boolean | `false` | Enable ingress |
| `ingress.className` | string | `""` | Ingress class name |
| `ingress.annotations` | object | `{}` | Ingress annotations |
| `ingress.rules` | array | `[]` | Ingress rules |
| `ingress.tls` | array | `[]` | TLS configuration |

**Example:**
```yaml
ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  rules:
    - host: liferay.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: liferay-default
                port:
                  name: http
  tls:
    - hosts:
        - liferay.example.com
      secretName: liferay-tls
```

**Example - BYOC (Bring Your Own Certificate):**
```yaml
ingress:
  enabled: true
  tls:
    - certFilePath: resources/tls.crt
      keyFilePath: resources/tls.key
      secretName: custom-tls-secret
      hosts:
        - liferay.example.com
```

### Probes Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `startupProbe` | object | 90 failures | Startup probe configuration |
| `livenessProbe` | object | 3 failures | Liveness probe configuration |
| `readinessProbe` | object | 2 failures | Readiness probe configuration |

**Example:**
```yaml
startupProbe:
  httpGet:
    path: /c/portal/robots
    port: http
  initialDelaySeconds: 60
  periodSeconds: 10
  failureThreshold: 90
  timeoutSeconds: 5

livenessProbe:
  httpGet:
    path: /c/portal/robots
    port: http
  initialDelaySeconds: 60
  periodSeconds: 30
  failureThreshold: 3
  timeoutSeconds: 5

readinessProbe:
  httpGet:
    path: /c/portal/robots
    port: http
  initialDelaySeconds: 0
  periodSeconds: 10
  failureThreshold: 2
  timeoutSeconds: 5
```

### Security Context

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `podSecurityContext.runAsUser` | number | `1000` | User ID to run containers |
| `podSecurityContext.runAsNonRoot` | boolean | `true` | Enforce non-root user |
| `podSecurityContext.fsGroup` | number | `1000` | Filesystem group ID |
| `securityContext.readOnlyRootFilesystem` | boolean | `true` | Read-only root filesystem |
| `securityContext.capabilities.drop` | array | `["ALL"]` | Dropped capabilities |

### Service Account

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `serviceAccount.create` | boolean | `true` | Create service account |
| `serviceAccount.automount` | boolean | `true` | Automount service account token |
| `serviceAccount.name` | string | `""` | Service account name (auto-generated if empty) |
| `serviceAccount.annotations` | object | `{}` | Service account annotations |
| `serviceAccount.role.rules` | array | ConfigMap rules | RBAC rules |

### ConfigMap Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `configmap.data` | object | `{}` | Additional ConfigMap data |
| `configmap.annotations` | object | `{}` | ConfigMap annotations |
| `configmap.overrideDefaults` | boolean | `false` | Override default ConfigMap data |

**Example - Adding a License:**
```yaml
configmap:
  data:
    license.xml: |
      <?xml version="1.0"?>
      <license>
        <!-- License content -->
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

### Init Containers

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `initContainers` | array | Prepopulate/wait | Default init containers |
| `customInitContainers` | object | `{}` | Additional init containers (composable) |

### Scheduling

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `nodeSelector` | object | `{}` | Node selector labels |
| `affinity` | object | `{}` | Pod affinity/anti-affinity rules |
| `tolerations` | array | `[]` | Pod tolerations |
| `schedulingGates` | array | `[]` | Scheduling gates |

**Example:**
```yaml
nodeSelector:
  disktype: ssd

affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values:
                  - liferay
          topologyKey: kubernetes.io/hostname

tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "liferay"
    effect: "NoSchedule"
```

### Labels and Annotations

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `customLabels` | object | `{origin: liferay-cloud}` | Custom labels for all resources |
| `podLabels` | object | `{}` | Additional labels for pods |
| `podAnnotations` | object | `{}` | Annotations for pods |
| `annotations` | object | `{}` | Annotations for deployment |

### Update Strategy

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `updateStrategy.type` | string | `RollingUpdate` | Update strategy type |

## Composable Properties

The following properties support composition (see [Composable Properties Concept](../kubernetes-deployment/concepts/composable-properties.md)):

- `customEnv`
- `customEnvFrom`
- `customInitContainers`
- `customPorts`
- `customPullSecrets`
- `customServicePorts`
- `customVolumeClaimTemplates`
- `customVolumeMounts`
- `customVolumes`

**Example:**
```yaml
customEnv:
  x-source-one:
    - name: VAR_ONE
      value: "value1"
  x-source-two:
    - name: VAR_TWO
      value: "value2"
```

## Dependencies Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `dependencies` | object | `{}` | External service dependencies configuration |

The `dependencies` object allows you to configure external databases, search engines, and file stores. See [Configuring Dependent Services](../kubernetes-deployment/configuring-dependent-services.md) for details.

## Common Configuration Examples

### Production Deployment with External Services

```yaml
image:
  tag: "2025.q1.12-lts"

replicaCount: 3

resources:
  requests:
    memory: "4Gi"
    cpu: "2000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"

dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.example.com
    port: 5432
    database: liferay
    username: liferay
    password: secretpassword

ingress:
  enabled: true
  className: "nginx"
  rules:
    - host: liferay.example.com
      http:
        paths:
          - path: /
            pathType: Prefix

configmap:
  data:
    license.xml: |
      <!-- Your license content -->
```

### Development Environment

```yaml
image:
  tag: "2025.q1.12-lts"

resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"

ingress:
  enabled: true
  className: "nginx"
  rules:
    - host: liferay.local
```

## Next Steps

- [Run Liferay on Kubernetes](../kubernetes-deployment/run-liferay-kubernetes.md)
- [Composable Properties Concept](../kubernetes-deployment/concepts/composable-properties.md)
- [Configuring Dependent Services](../kubernetes-deployment/configuring-dependent-services.md)
- [AWS-Specific Helm Values](./helm-values-aws.md)
