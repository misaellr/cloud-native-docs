# Run Liferay on AWS via the Liferay Cloud Native Experience

## Overview

This guide provides step-by-step instructions for deploying Liferay DXP on Amazon Web Services (AWS) using the `liferay-aws` Helm chart. This chart extends the `liferay-default` chart with AWS-specific features and integrations.

## AWS-Specific Features

The `liferay-aws` Helm chart provides:

- **Terraform Infrastructure**: Automated provisioning of AWS EKS, RDS, OpenSearch, and S3
- **Managed Services Integration**: Pre-configured connections to AWS managed services
- **AWS Backup Support**: Integrated backup and restore workflows
- **IRSA Support**: IAM Roles for Service Accounts for secure AWS API access
- **AWS Load Balancer Controller**: Support for Application and Network Load Balancers
- **CloudWatch Integration**: Logging and monitoring with AWS CloudWatch

## Prerequisites

### Required Tools

Install the following tools before proceeding:

1. **AWS CLI** - [Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
2. **Terraform CLI** (>= 1.5.0) - [Installation Guide](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
3. **Git CLI** - [Installation Guide](https://git-scm.com/downloads)
4. **Helm CLI** (>= 3.x) - [Installation Guide](https://helm.sh/docs/intro/install/)
5. **kubectl CLI** - [Installation Guide](https://kubernetes.io/docs/tasks/tools/)

### AWS Account Requirements

- AWS account with appropriate IAM permissions
- Configured AWS CLI with credentials
- Sufficient service quotas for:
  - EKS clusters
  - RDS instances
  - OpenSearch domains
  - S3 buckets
  - VPC resources

## Step 1: Log Into AWS

1. Export your AWS profile for SDK and tools:

   ```bash
   export AWS_PROFILE=[your-profile-name]
   ```

2. Log into AWS CLI:

   ```bash
   aws sso login
   ```

   Or if using access keys:

   ```bash
   aws configure
   ```

## Step 2: Clone the Terraform Files

Clone the Liferay repository with sparse checkout to get only the Terraform files:

```bash
git clone -n --depth=1 --filter=tree:0 https://github.com/liferay/liferay-portal.git liferay-aws-terraform
cd liferay-aws-terraform
git sparse-checkout set --no-cone /cloud/terraform/aws
git checkout
cd cloud/terraform/aws
```

This creates a lightweight clone containing only the AWS Terraform scripts.

## Step 3: Create AWS Infrastructure

You have two options:

- **Option A**: [Create a new EKS cluster](#option-a-create-a-new-eks-cluster) (recommended for new deployments)
- **Option B**: [Use an existing EKS cluster](#option-b-use-an-existing-eks-cluster)

### Option A: Create a New EKS Cluster

The EKS Terraform module provisions a complete Kubernetes cluster with:

- VPC with public and private subnets across multiple availability zones
- NAT Gateway for private subnet internet access
- EKS cluster with managed node groups
- EBS CSI driver for persistent volumes
- CloudWatch logging
- Metrics server

#### 1. Navigate to the EKS directory:

```bash
cd eks
```

#### 2. Configure variables:

Edit `terraform.tfvars` or create a new file with your configuration:

```hcl
deployment_name = "my-liferay-deployment"
region = "us-west-2"

# VPC Configuration
vpc_cidr = "10.0.0.0/16"
private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
public_subnets = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

# Node Group Configuration
node_instance_type = "t3.xlarge"
node_group_desired_size = 2
node_group_min_size = 2
node_group_max_size = 5
root_volume_size = 50
root_volume_type = "gp3"
```

**Key Variables**:

| Variable | Description | Default |
|----------|-------------|---------|
| `deployment_name` | Unique name for this deployment | `liferay-self-hosted` |
| `deployment_namespace` | Kubernetes namespace | `liferay-system` |
| `region` | AWS region | `us-west-2` |
| `node_instance_type` | EC2 instance type for nodes | `t3.xlarge` |
| `node_group_desired_size` | Initial number of nodes | `2` |
| `node_group_min_size` | Minimum nodes | `2` |
| `node_group_max_size` | Maximum nodes | `5` |

#### 3. Initialize and apply Terraform:

```bash
terraform init
terraform plan
terraform apply
```

Review the plan and type `yes` to apply.

#### 4. Export outputs for dependent services:

```bash
terraform output > ../dependencies/terraform.tfvars
```

This creates a configuration file for the next step.

### Option B: Use an Existing EKS Cluster

If you have an existing EKS cluster, skip to [Step 4: Create Dependent Services](#step-4-create-dependent-services) and manually configure the required variables in `dependencies/terraform.tfvars`.

## Step 4: Create Dependent Services

The dependencies module provisions:

- **RDS PostgreSQL**: Multi-AZ database for Liferay
- **OpenSearch**: Search engine service
- **S3 Bucket**: Document library storage
- **Security Groups**: Network access controls
- **Secrets**: Kubernetes secret with connection details

#### 1. Navigate to the dependencies directory:

```bash
cd ../dependencies
```

#### 2. Review configuration:

If you created a new EKS cluster, `terraform.tfvars` is already populated. Otherwise, configure manually:

```hcl
cluster_name = "your-eks-cluster-name"
deployment_name = "my-liferay-deployment"
deployment_namespace = "liferay-system"
region = "us-west-2"
private_subnet_ids = ["subnet-xxx", "subnet-yyy"]
liferay_sa_role_arn = "arn:aws:iam::ACCOUNT:role/role-name"
```

#### 3. Initialize and apply:

```bash
terraform init
terraform plan
terraform apply
```

This provisions:
- PostgreSQL RDS instance (db.t3.medium by default)
- OpenSearch domain
- S3 bucket with versioning and encryption
- Kubernetes secret `managed-service-details` with connection information

## Step 5: Configure kubectl

Configure kubectl to connect to your EKS cluster:

```bash
aws eks update-kubeconfig \
  --name $(terraform output -raw cluster_name) \
  --region $(terraform output -raw region)
```

Verify the connection:

```bash
kubectl cluster-info
kubectl get nodes
```

## Step 6: Deploy the Liferay Helm Chart

### Understanding the managed-service-details Secret

The Terraform automation creates a Kubernetes secret named `managed-service-details` containing:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: managed-service-details
  namespace: liferay-system
data:
  DATABASE_ENDPOINT: <base64-encoded-rds-endpoint>
  DATABASE_PASSWORD: <base64-encoded-password>
  DATABASE_PORT: <base64-encoded-port>
  DATABASE_USERNAME: <base64-encoded-username>
  OPENSEARCH_ENDPOINT: <base64-encoded-opensearch-endpoint>
  OPENSEARCH_PASSWORD: <base64-encoded-password>
  OPENSEARCH_USERNAME: <base64-encoded-username>
  S3_BUCKET_ID: <base64-encoded-bucket-name>
  S3_BUCKET_REGION: <base64-encoded-region>
```

The `liferay-aws` chart automatically uses these values to configure Liferay.

### Deploy the Chart

1. Create a values file `values.yaml`:

```yaml
liferay-default:
  # Use specific Liferay version
  image:
    tag: "2025.q1.12-lts"

  # Configure resources
  resources:
    requests:
      memory: "4Gi"
      cpu: "2000m"
    limits:
      memory: "8Gi"
      cpu: "4000m"

  # Enable clustering (requires valid cluster license)
  replicaCount: 2

  # Configure autoscaling (optional)
  autoscaling:
    enabled: false

  # Add license (REQUIRED for clustering)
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

2. Deploy with Helm:

```bash
helm upgrade liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-aws \
  --create-namespace \
  --install \
  --namespace $(terraform output -raw deployment_namespace) \
  --set "liferay-default.serviceAccount.annotations.eks\.amazonaws\.com/role-arn=$(terraform output -raw liferay_sa_role)" \
  --values values.yaml
```

### Important Parameters

- `--namespace`: Uses the namespace from Terraform output
- `--set "liferay-default.serviceAccount.annotations.eks\.amazonaws\.com/role-arn=..."`: Configures IRSA for AWS API access
- `--values values.yaml`: Your custom configuration

## Step 7: Verify Deployment

### Monitor Pod Status

Watch the deployment progress:

```bash
kubectl get pods -n liferay-system -w
```

Wait for pods to reach `Running` status with `1/1` or `2/2` ready.

### Check Logs

View Liferay startup logs:

```bash
kubectl logs -f statefulset/liferay-default -n liferay-system
```

### Verify Services

```bash
kubectl get svc -n liferay-system
kubectl get statefulset -n liferay-system
kubectl get pvc -n liferay-system
```

## Step 8: Access Liferay

### Option 1: Port Forwarding (Testing)

For quick testing:

```bash
kubectl port-forward svc/liferay-default 8080:8080 -n liferay-system
```

Access at: http://localhost:8080

### Option 2: AWS Load Balancer (Production)

1. Install AWS Load Balancer Controller:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm upgrade -i aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=$(terraform output -raw cluster_name) \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

2. Create an Ingress resource:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: liferay-ingress
  namespace: liferay-system
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
spec:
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
                  number: 8080
```

Apply the ingress:

```bash
kubectl apply -f ingress.yaml
```

### Get Admin Password

Retrieve the automatically generated admin password:

```bash
kubectl get secret liferay-default -n liferay-system \
  -o jsonpath='{.data.LIFERAY_DEFAULT_PERIOD_ADMIN_PERIOD_PASSWORD}' | base64 -d
```

Default username: `test@liferay.com`

## Architecture Overview

```
┌─────────────────────── AWS Account ────────────────────────┐
│                                                             │
│  ┌──────────────────── VPC ───────────────────────┐       │
│  │                                                  │       │
│  │  ┌─── Public Subnets ───┐  ┌─ Private Subnets ┐│       │
│  │  │  ALB                  │  │  EKS Nodes       ││       │
│  │  │  NAT Gateway          │  │  Liferay Pods    ││       │
│  │  └───────────────────────┘  └──────────────────┘│       │
│  │                                                  │       │
│  └──────────────────────────────────────────────────┘       │
│                                                             │
│  ┌─────────── Managed Services ─────────────┐              │
│  │  RDS PostgreSQL  (Multi-AZ)              │              │
│  │  OpenSearch Service                       │              │
│  │  S3 Bucket (Versioned + Encrypted)       │              │
│  │  AWS Backup Vault                        │              │
│  │  CloudWatch Logs & Metrics               │              │
│  └───────────────────────────────────────────┘              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Configuration Examples

### Production Configuration

```yaml
liferay-default:
  image:
    tag: "2025.q1.12-lts"

  replicaCount: 3

  resources:
    requests:
      memory: "6Gi"
      cpu: "3000m"
    limits:
      memory: "12Gi"
      cpu: "6000m"

  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    metrics:
      - type: Resource
        resource:
          name: cpu
          target:
            averageUtilization: 70
            type: Utilization

  # Add license via ConfigMap
  configmap:
    data:
      license.xml: |
        <?xml version="1.0"?>
        <license>
          <!-- License content -->
        </license>
```

### Development Configuration

```yaml
liferay-default:
  image:
    tag: "2025.q1.12-lts"

  replicaCount: 1

  resources:
    requests:
      memory: "2Gi"
      cpu: "1000m"
    limits:
      memory: "4Gi"
      cpu: "2000m"
```

## Best Practices

1. **Use Multi-AZ Deployments**: Enable Multi-AZ for RDS and distribute EKS nodes across AZs
2. **Enable Auto-Scaling**: Configure HPA for dynamic scaling
3. **Implement Backups**: Use AWS Backup for automated backup management
4. **Monitor with CloudWatch**: Set up CloudWatch dashboards and alarms
5. **Use IRSA**: Leverage IAM Roles for Service Accounts instead of access keys
6. **Enable Encryption**: Encrypt RDS, S3, and EBS volumes
7. **Regular Updates**: Keep Kubernetes, Helm charts, and Liferay updated

## Troubleshooting

### Pods Not Starting

Check pod events:
```bash
kubectl describe pod <pod-name> -n liferay-system
```

### Database Connection Issues

Verify the managed-service-details secret:
```bash
kubectl get secret managed-service-details -n liferay-system -o yaml
```

Check security groups allow connectivity from EKS nodes to RDS.

### Performance Issues

Check resource utilization:
```bash
kubectl top pods -n liferay-system
kubectl top nodes
```

## Cleanup

To remove all resources:

1. Delete the Helm release:
   ```bash
   helm uninstall liferay -n liferay-system
   ```

2. Destroy dependent services:
   ```bash
   cd dependencies
   terraform destroy
   ```

3. Destroy EKS cluster:
   ```bash
   cd ../eks
   terraform destroy
   ```

## Next Steps

- [Configure AWS Backup and Restore](../backup-restore/aws-backup-creation.md)
- [Review AWS Helm Values Reference](../reference/helm-values-aws.md)
- [Set up monitoring and observability](./monitoring-setup.md)
- [Configure certificate management](./certificate-management.md)

## Support and Resources

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Liferay Cloud Native GitHub](https://github.com/liferay/liferay-portal/tree/master/cloud)
