# Lesson 1.1: What is K3s and Why Use It?

## Overview

In this lesson, you'll learn about K3s, its purpose, and why it's becoming increasingly popular for edge computing and lightweight Kubernetes deployments.

## What is K3s?

K3s is a fully compliant Kubernetes distribution designed to be lightweight and easy to install. Created by Rancher Labs (now part of SUSE), K3s is certified by the Cloud Native Computing Foundation (CNCF) as a conformant Kubernetes distribution.

### Key Features

1. **Lightweight**: Single binary < 100MB
2. **Low Resource Requirements**: Runs with as little as 512MB RAM
3. **Simple Installation**: Single command installation
4. **Production Ready**: Fully certified Kubernetes
5. **Secure by Default**: Comes with security best practices built-in

## Why Use K3s?

### 1. Edge Computing
- Perfect for IoT devices and edge locations
- Minimal resource footprint
- Reliable in resource-constrained environments

### 2. Development Environments
- Quick setup for local Kubernetes development
- Matches production Kubernetes API
- Easy to reset and recreate

### 3. CI/CD Pipelines
- Fast cluster creation for testing
- Minimal overhead in CI environments
- Easy integration with automation tools

### 4. ARM Architecture Support
- Native support for ARM devices (Raspberry Pi, etc.)
- Consistent experience across architectures

### 5. Simplified Operations
- Single binary deployment
- Automatic certificate management
- Built-in local storage provisioner

## K3s vs Traditional Kubernetes

| Feature | K3s | Standard K8s |
|---------|-----|--------------|
| Binary Size | < 100MB | > 1GB |
| RAM Requirements | 512MB+ | 2GB+ |
| Installation Time | < 1 minute | 15-30 minutes |
| Components | Packaged together | Separate binaries |
| Default Storage | Local-path provisioner | Requires setup |
| Database | SQLite (default) or etcd | etcd only |

## What's Different in K3s?

### Removed Components
- Legacy features (removed in K8s 1.16+)
- Alpha features
- Cloud provider specific code
- In-tree storage drivers
- Docker (uses containerd by default)

### Added Components
- Traefik ingress controller
- CoreDNS
- Local-path-provisioner
- Host utilities (iptables, socat)
- Embedded service loadbalancer

## Use Cases

### ✅ Great For:
- Edge computing deployments
- IoT and ARM devices
- Local development
- CI/CD environments
- Small to medium production workloads
- Resource-constrained environments

### ⚠️ Consider Alternatives For:
- Large-scale enterprise deployments (consider RKE2)
- Highly specialized networking requirements
- Custom storage drivers
- Legacy Kubernetes features

## Real-World Examples

### Example 1: Retail Edge Computing
A retail chain deploys K3s to each store location to run point-of-sale systems and inventory management, with centralized management from headquarters.

### Example 2: IoT Data Processing
Manufacturing facilities use K3s on edge devices to process sensor data locally before sending aggregated results to the cloud.

### Example 3: Development Teams
Development teams run K3s on their laptops to test Kubernetes manifests before deploying to production clusters.

## Key Takeaways

- K3s is a lightweight, production-ready Kubernetes distribution
- Perfect for edge, IoT, and development environments
- Fully Kubernetes compatible with reduced resource requirements
- Single binary simplifies installation and operation
- Active community and commercial support available

## Next Steps

In the next lesson, we'll dive deeper into the comparison between K3s and full Kubernetes, understanding the technical differences and when to choose each option.

## Additional Resources

- [Official K3s Documentation](https://docs.k3s.io/)
- [K3s GitHub Repository](https://github.com/k3s-io/k3s)
- [CNCF K3s Landscape](https://landscape.cncf.io/)

## Quiz

1. What is the minimum RAM requirement for K3s?
2. Name three components that are included by default in K3s
3. What database does K3s use by default?
4. List two ideal use cases for K3s

**Answers at the end of this module**
