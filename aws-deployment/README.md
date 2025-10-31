# AWS Deployment Guide

## Overview

This section provides comprehensive guides for deploying Liferay DXP on AWS infrastructure using the Liferay Cloud Native Experience. The AWS-specific Helm charts (`liferay-aws` and `liferay-aws-marketplace`) build upon the generic `liferay-default` Helm chart with AWS-optimized configurations.

## Deployment Options

### 1. Run Liferay on AWS via the AWS Chart

The `liferay-aws` Helm chart provides AWS-specific optimizations and integrations:
- AWS-managed services integration (RDS, OpenSearch, S3)
- AWS EKS optimization
- AWS Load Balancer Controller support
- AWS Backup integration
- Terraform scripts for infrastructure provisioning

[Read the full guide →](./run-liferay-aws.md)

### 2. Run Liferay on AWS via AWS Marketplace

The `liferay-aws-marketplace` Helm chart is designed for users who have purchased Liferay DXP through the AWS Marketplace:
- Uses `liferay-aws` as a dependency chart
- Marketplace-specific billing integration
- Pre-configured for AWS Marketplace artifacts

[Read the full guide →](./run-liferay-aws-marketplace.md)

### 3. Run Liferay on AWS GovCloud

Special considerations and configurations for deploying Liferay on AWS GovCloud regions:
- GovCloud-specific AMI
- Compliance requirements
- Region-specific configurations

[Read the full guide →](./run-liferay-aws-govcloud.md)

## AWS-Specific Features

### Infrastructure as Code

All AWS deployments leverage Terraform for infrastructure provisioning:
- EKS cluster setup
- VPC configuration
- RDS database provisioning
- S3 bucket creation
- OpenSearch domain setup
- AWS Backup configuration

### Backup and Restore

AWS-specific backup and restore capabilities:
- [Backup Creation](../backup-restore/aws-backup-creation.md)
- [Backup Restore](../backup-restore/aws-backup-restore.md)

### Certificate Management

AWS Certificate Manager integration for automated TLS certificate management:
- Automatic certificate generation
- DNS-01 validation via Route 53
- Automatic renewal

## Prerequisites

### Required Tools

- **AWS CLI**: Authenticated and configured
- **kubectl**: Kubernetes command-line tool
- **helm**: Version 3.x or later
- **terraform**: Version 1.5.0 or later (for infrastructure provisioning)
- **eksctl** (optional): For easier EKS cluster management

### AWS Account Requirements

- AWS account with appropriate IAM permissions
- Route 53 hosted zone (for DNS management)
- Sufficient service quotas for EKS, RDS, and other services

## Helm Chart Relationship

```
liferay-aws-marketplace
    ├── depends on: liferay-aws (as subchart)
    │       ├── depends on: liferay-default (as subchart)
    │       ├── adds: AWS-specific configurations
    │       ├── adds: backup-restore subchart
    │       └── adds: Terraform modules
    └── adds: Marketplace-specific configurations
```

## Quick Start

1. **For standard AWS deployment**:
   ```bash
   helm upgrade -i liferay \
     oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-aws \
     -f my-aws-values.yaml
   ```

2. **For AWS Marketplace deployment**:
   ```bash
   helm upgrade -i liferay \
     oci://us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart/liferay-aws-marketplace \
     -f my-marketplace-values.yaml
   ```

## Documentation Structure

- **[Run Liferay on AWS](./run-liferay-aws.md)**: Complete guide for standard AWS deployment
- **[AWS Helm Values Reference](../reference/helm-values-aws.md)**: AWS-specific configuration options
- **[Run Liferay via AWS Marketplace](./run-liferay-aws-marketplace.md)**: Marketplace-specific deployment
- **[Marketplace Helm Values](../reference/helm-values-aws-marketplace.md)**: Marketplace configuration options
- **[Run Liferay on AWS GovCloud](./run-liferay-aws-govcloud.md)**: GovCloud deployment guide
- **[AWS Backup Creation](../backup-restore/aws-backup-creation.md)**: Creating backups on AWS
- **[AWS Backup Restore](../backup-restore/aws-backup-restore.md)**: Restoring from AWS backups

## Architecture

### Recommended AWS Infrastructure

```
AWS Account
├── VPC
│   ├── Public Subnets (Multi-AZ)
│   ├── Private Subnets (Multi-AZ)
│   └── NAT Gateways
├── EKS Cluster
│   ├── Managed Node Groups
│   ├── AWS Load Balancer Controller
│   └── External DNS
├── Managed Services
│   ├── RDS PostgreSQL (Multi-AZ)
│   ├── OpenSearch Service
│   ├── S3 Bucket
│   └── AWS Backup Vault
└── Security & Networking
    ├── Application Load Balancer
    ├── AWS Certificate Manager
    ├── Route 53
    ├── CloudWatch
    └── WAF (optional)
```

## Best Practices

1. **Use Managed Services**: Leverage RDS, OpenSearch, and S3 for production deployments
2. **Enable Multi-AZ**: Deploy across multiple availability zones for high availability
3. **Implement Backups**: Configure AWS Backup for automated backup management
4. **Monitor with CloudWatch**: Set up comprehensive monitoring and alerting
5. **Use IAM Roles**: Leverage IAM Roles for Service Accounts (IRSA) for secure AWS API access
6. **Enable Auto-scaling**: Configure both cluster autoscaling and pod autoscaling

## Cost Optimization

- Use Reserved Instances or Savings Plans for predictable workloads
- Implement autoscaling to match resource usage with demand
- Use S3 lifecycle policies for object storage
- Monitor costs with AWS Cost Explorer
- Right-size RDS and OpenSearch instances

## Support and Resources

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS Marketplace](https://aws.amazon.com/marketplace)
- [Liferay Cloud Native GitHub](https://github.com/liferay/liferay-portal/tree/master/cloud)

## Next Steps

- [Set up AWS infrastructure with Terraform](./run-liferay-aws.md#infrastructure-setup)
- [Deploy Liferay on your EKS cluster](./run-liferay-aws.md#deploying-liferay)
- [Configure backup and restore](../backup-restore/README.md)
- [Review AWS-specific Helm values](../reference/helm-values-aws.md)
