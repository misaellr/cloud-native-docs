# Introduction to Liferay Cloud Native Experience

## Overview

The Liferay Cloud Native Experience provides a flexible, scalable, and enterprise-grade solution for deploying Liferay DXP on Kubernetes infrastructure. This solution leverages cloud-native technologies including Helm charts, Terraform, and Kubernetes to enable deployment across various cloud providers and on-premises environments.

## Key Components

### Containers

Containers are the smallest compute unit in the cloud-native application. The primary Liferay product deliverable is a container provided by the Liferay DXP Docker image, which is publicly hosted on [Docker Hub](https://hub.docker.com/r/liferay/dxp).

Official Documentation: [Kubernetes Containers](https://kubernetes.io/docs/concepts/containers/)

### Kubernetes

The target runtime for Liferay Cloud Native is Kubernetes due to its flexibility, modularity, and stability. Kubernetes provides a framework for creating reusable infrastructure components. As Liferay Cloud Native tools and features evolve, they may manifest as Kubernetes native components such as controllers, operators, custom resource definitions (CRDs), web hooks, and more.

Official Documentation: [Kubernetes Documentation](https://kubernetes.io/docs/home/)

### Helm Charts

Helm is a packaging tool for Kubernetes. A Helm chart is a template for deploying collections of resources that make up a reusable Kubernetes "application". This deployed collection of resources is managed as an atomic unit, which makes management significantly simpler than doing so manually.

A chart also defines a set of configuration keys that make it possible to adjust the output to suit specific deployment requirements. These keys are especially useful for turning complex configuration procedures into simple patterns that are easily documented.

Official Documentation: [Helm](https://helm.sh/)

## Architecture Flexibility

Liferay Cloud Native tools provide a high degree of architectural flexibility while maintaining best practices for:

- **Scalability**: Support for horizontal pod autoscaling and static clustering
- **High Availability**: Multi-replica deployments with load balancing
- **Security**: Integration with secrets management, TLS/SSL, and RBAC
- **Observability**: Built-in support for monitoring and logging
- **Storage**: Flexible storage options including embedded and external databases, search engines, and file stores

## Deployment Options

The Liferay Cloud Native Experience supports multiple deployment scenarios:

1. **Self-Managed Kubernetes**: Deploy on self-managed Kubernetes (on-premises, private cloud, or cloud VMs) using the `liferay-default` Helm chart
2. **AWS Infrastructure**: Deploy on AWS with AWS-specific optimizations using the `liferay-aws` Helm chart
3. **AWS Marketplace**: Deploy using AWS Marketplace artifacts with the `liferay-aws-marketplace` Helm chart
4. **AWS GovCloud**: Deploy in AWS GovCloud regions with specialized configurations
5. **Development/Testing**: Use K3d or kind for local development and testing environments

## Getting Started

To begin your journey with Liferay Cloud Native:

1. **For Development/Testing**: Start with [Quick Start: Testing with K3d](../kubernetes-deployment/quick-start-k3d.md)
2. **For Self-Managed Kubernetes Deployments**: See [Run Liferay on Self-Managed Kubernetes](../kubernetes-deployment/run-liferay-kubernetes.md)
3. **For AWS Deployments**: See [Run Liferay on AWS](../aws-deployment/run-liferay-aws.md)
4. **For Configuration Reference**: Review the [Helm Chart Values Guide](../reference/helm-values-default.md)

## Key Concepts

### Composable Properties

The Liferay Helm chart supports composable properties for keys prefixed with `custom*`. This allows for highly flexible values files that isolate different concerns. Properties that support composition include:

- `customEnv`
- `customEnvFrom`
- `customInitContainers`
- `customPorts`
- `customPullSecrets`
- `customVolumeClaimTemplates`
- `customVolumeMounts`
- `customVolumes`

Learn more in the [detailed guides](../kubernetes-deployment/concepts/composable-properties.md).

### Customizing Helm Releases

There are two primary ways to customize a Liferay Helm release:

1. **Command-line values**: Using `--set <key=value>`
2. **Values files**: Using `-f|--values <path_and_file>` (recommended)

Since Liferay is a complex application, it is highly recommended to use the YAML file approach and maintain these files in source control.

## Support and Resources

- **Helm Chart Repository**: Liferay publishes versioned chart artifacts to `us-central1-docker.pkg.dev/liferay-artifact-registry/liferay-helm-chart`
- **Source Code**: Chart sources are located at [liferay-portal/cloud/helm](https://github.com/liferay/liferay-portal/tree/master/cloud/helm)
- **Docker Images**: Official images available at [Docker Hub](https://hub.docker.com/r/liferay/dxp)

## Next Steps

- [Quick Start: Testing with K3d](../kubernetes-deployment/quick-start-k3d.md) (for development/testing)
- [Run Liferay on Self-Managed Kubernetes](../kubernetes-deployment/run-liferay-kubernetes.md) (for production)
- [AWS Deployment Guide](../aws-deployment/README.md) (for AWS deployments)
- [Backup and Restore](../backup-restore/README.md)
