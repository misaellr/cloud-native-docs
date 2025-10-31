# Liferay Cloud Native Experience Documentation

Welcome to the Liferay Cloud Native Experience documentation. This comprehensive guide will help you deploy, configure, and manage Liferay DXP on Kubernetes infrastructure.

## Documentation Structure

### 📘 [Introduction](./introduction/README.md)
Get started with Liferay Cloud Native Experience, understand the architecture, key concepts, and deployment options.

- Overview of cloud-native technologies
- Architecture components (Containers, Kubernetes, Helm)
- Key concepts (Composable Properties, Helm customization)
- Deployment options overview

### 🚀 [Kubernetes Deployment](./kubernetes-deployment/)

Learn how to deploy Liferay on self-managed Kubernetes using the `liferay-default` Helm chart.

**Main Tutorials:**
- **[Run Liferay on Self-Managed Kubernetes](./kubernetes-deployment/run-liferay-kubernetes.md)**: Complete guide for production deployments
- **[Quick Start: Testing with K3d](./kubernetes-deployment/quick-start-k3d.md)**: Development and testing setup

**Additional Topics:**
- Composable Properties
- Customizing Helm Releases
- Configuring Portal Properties
- Setting Environment Variables
- Configuring Dependent Services (Database, Search, Object Store)
- Enabling Ingress
- Adding Licenses
- Clustering and Auto-Scaling
- Certificates and TLS

### ☁️ [AWS Deployment](./aws-deployment/)

Deploy Liferay on AWS with AWS-specific optimizations and managed services.

**Main Tutorials:**
- **[Run Liferay on AWS](./aws-deployment/run-liferay-aws.md)**: Deploy using the `liferay-aws` Helm chart
- **[Run Liferay via AWS Marketplace](./aws-deployment/run-liferay-aws-marketplace.md)**: Deploy using AWS Marketplace artifacts
- **[Run Liferay on AWS GovCloud](./aws-deployment/run-liferay-aws-govcloud.md)**: Deploy in GovCloud regions

**Features:**
- EKS cluster provisioning with Terraform
- Integration with RDS, OpenSearch, and S3
- AWS Load Balancer Controller
- AWS Certificate Manager integration
- AWS Backup integration

### 💾 [Backup and Restore](./backup-restore/)

Comprehensive backup and restore procedures for Liferay deployments.

**AWS Backup:**
- **[AWS Backup Creation](./backup-restore/aws-backup-creation.md)**: Create backups using AWS Backup
- **[AWS Backup Restore](./backup-restore/aws-backup-restore.md)**: Restore from AWS backups

**Generic Backup:**
- Volume snapshots
- Database backups
- Configuration backups

### 📚 [Reference](./reference/)

Detailed reference documentation for Helm chart values and configuration options.

- **[liferay-default Helm Chart Values](./reference/helm-values-default.md)**: Complete reference for the default Helm chart
- **[liferay-aws Helm Chart Values](./reference/helm-values-aws.md)**: AWS-specific configuration options
- **[liferay-aws-marketplace Helm Chart Values](./reference/helm-values-aws-marketplace.md)**: Marketplace-specific options

## Quick Start Guides

### Testing Environment (K3d)

For development and testing only. See [Quick Start: Testing with K3d](./kubernetes-deployment/quick-start-k3d.md) for complete guide.

```bash
# Create a K3d cluster for testing
k3d cluster create liferay-test --port 80:80@loadbalancer

# Install Liferay
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-default \
  --namespace liferay-system \
  --create-namespace \
  --set "image.tag=2025.q1.12-lts"

# Create ingress
kubectl create ingress liferay \
  --rule="*.dxp.localhost/*=liferay-default:8080" \
  --class=traefik \
  -n liferay-system

# Access at http://main.dxp.localhost
```

### AWS Deployment

```bash
# Deploy infrastructure with Terraform
cd terraform/aws/eks
terraform init
terraform apply

# Install Liferay
helm upgrade -i liferay \
  oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-aws \
  -f my-aws-values.yaml
```

## Helm Chart Versions

### liferay-default
The base Helm chart that works on any Kubernetes cluster. Includes:
- Core Liferay DXP deployment
- Support for external databases, search engines, and object stores
- Clustering and autoscaling
- Ingress configuration
- Security contexts and RBAC

### liferay-aws
Builds on `liferay-default` with AWS-specific features:
- AWS-managed services integration
- Backup-restore subchart
- Terraform modules for EKS, RDS, OpenSearch, S3
- AWS Load Balancer Controller support
- AWS Certificate Manager integration

### liferay-aws-marketplace
Builds on `liferay-aws` for AWS Marketplace deployments:
- Marketplace billing integration
- Pre-configured for Marketplace artifacts
- Uses `liferay-aws` as a dependency

## Chart Repository

All Helm charts are published to:
```
oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart
```

Available charts:
- `liferay-default`
- `liferay-aws`
- `liferay-aws-marketplace`

## Key Concepts

### Composable Properties

The Helm charts support composable properties for flexible configuration across multiple value sources. Properties prefixed with `custom*` can be merged from different files:

```yaml
# file1.yaml
customEnv:
  x-source-one:
    - name: VAR_ONE
      value: "value1"

# file2.yaml
customEnv:
  x-source-two:
    - name: VAR_TWO
      value: "value2"

# Result: Both VAR_ONE and VAR_TWO are set
```

### Dependencies Configuration

External services (database, search, object store) are configured through the `dependencies` object, enabling flexible topologies:

```yaml
dependencies:
  database:
    enabled: true
    type: postgresql
    host: postgres.example.com
  search:
    enabled: true
    type: elasticsearch
    urls: ["https://elasticsearch.example.com:9200"]
```

## Prerequisites

### Required Tools

- **kubectl**: Kubernetes command-line tool
- **helm**: Version 3.x or later
- **docker**: For local development (if using k3d/kind)
- **terraform**: Version 1.5.0+ (for AWS deployments)
- **aws-cli**: For AWS deployments

### Optional Tools

- **k3d** or **kind**: For development/testing Kubernetes clusters (not for production)
- **stern**: For log aggregation
- **eksctl**: For simplified EKS management

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  Kubernetes Cluster                 │
│  ┌───────────────────────────────────────────────┐  │
│  │         Liferay Helm Release                  │  │
│  │  ┌─────────────┐  ┌─────────────┐            │  │
│  │  │  Pod 0      │  │  Pod 1      │  ...       │  │
│  │  │  Liferay    │  │  Liferay    │            │  │
│  │  └─────────────┘  └─────────────┘            │  │
│  │                                               │  │
│  │  ConfigMap | Secret | Service | Ingress      │  │
│  │  PVCs | HPA | ServiceAccount | RBAC          │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
    ┌───▼────┐    ┌────▼─────┐   ┌────▼─────┐
    │Database│    │  Search  │   │  Object  │
    │  (RDS) │    │(OpenSearch)│  │ Store(S3)│
    └────────┘    └──────────┘   └──────────┘
```

## Common Use Cases

### Development and Testing
- K3d or kind cluster for local testing
- Embedded database and search for quick setup
- Minimal resource requirements
- See [Quick Start: Testing with K3d](./kubernetes-deployment/quick-start-k3d.md)

### Staging/QA Environment
- Self-managed Kubernetes cluster (on-premises or cloud VMs)
- External managed services
- Production-like configuration
- See [Run Liferay on Self-Managed Kubernetes](./kubernetes-deployment/run-liferay-kubernetes.md)

### Production Environment
- Self-managed or managed Kubernetes cluster
- Managed services (RDS, OpenSearch, S3) or enterprise-grade external services
- Auto-scaling enabled
- Comprehensive monitoring and backups
- High availability configuration
- See [Run Liferay on AWS](./aws-deployment/run-liferay-aws.md) or [Run Liferay on Self-Managed Kubernetes](./kubernetes-deployment/run-liferay-kubernetes.md)

## Support and Resources

### Official Resources
- [Liferay Portal Repository](https://github.com/liferay/liferay-portal/tree/master/cloud)
- [Helm Documentation](https://helm.sh/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

### Docker Images
- [Liferay DXP on Docker Hub](https://hub.docker.com/r/liferay/dxp)

### Cloud Provider Documentation
- [AWS EKS](https://docs.aws.amazon.com/eks/)
- [AWS RDS](https://docs.aws.amazon.com/rds/)
- [AWS OpenSearch](https://docs.aws.amazon.com/opensearch-service/)

## Contribution and Feedback

For issues, questions, or contributions related to the Liferay Cloud Native Experience, please refer to the [Liferay Portal repository](https://github.com/liferay/liferay-portal).

## License

The Liferay Helm charts and related tools are part of the Liferay Portal project. Please refer to the repository for licensing information.

---

**Get Started:**
1. [Introduction to Liferay Cloud Native Experience](./introduction/README.md)
2. [Quick Start: Testing with K3d](./kubernetes-deployment/quick-start-k3d.md) (for development/testing)
3. [Run Liferay on Self-Managed Kubernetes](./kubernetes-deployment/run-liferay-kubernetes.md) (for production)
4. [Deploy on AWS](./aws-deployment/README.md) (for AWS deployments)
