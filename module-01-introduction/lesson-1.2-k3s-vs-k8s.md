# Lesson 1.2: K3s vs K8s - Detailed Comparison

## Overview

This lesson provides a detailed technical comparison between K3s and standard Kubernetes (K8s), helping you understand when to use each distribution.

## Architecture Comparison

### Standard Kubernetes Architecture

```
┌─────────────────────────────────────────┐
│         Control Plane Node              │
├─────────────────────────────────────────┤
│  • kube-apiserver                       │
│  • etcd                                 │
│  • kube-scheduler                       │
│  • kube-controller-manager              │
│  • cloud-controller-manager (optional)  │
└─────────────────────────────────────────┘
           │
           │
┌─────────────────────────────────────────┐
│         Worker Nodes                    │
├─────────────────────────────────────────┤
│  • kubelet                              │
│  • kube-proxy                           │
│  • Container runtime (Docker/containerd)│
└─────────────────────────────────────────┘
```

### K3s Architecture

```
┌─────────────────────────────────────────┐
│         K3s Server Node                 │
├─────────────────────────────────────────┤
│  • k3s (single binary containing):     │
│    - API server                         │
│    - Scheduler                          │
│    - Controller manager                 │
│    - SQLite/etcd                        │
│  • Traefik (ingress)                   │
│  • CoreDNS                             │
│  • Local-path-provisioner              │
│  • containerd                          │
└─────────────────────────────────────────┘
           │
           │
┌─────────────────────────────────────────┐
│         K3s Agent Nodes                 │
├─────────────────────────────────────────┤
│  • k3s agent (single binary)           │
│  • kubelet + kube-proxy                │
│  • containerd                          │
└─────────────────────────────────────────┘
```

## Technical Differences

### 1. Binary and Packaging

**Kubernetes (K8s):**
- Multiple separate binaries
- Each component runs as a separate process
- Typically deployed via kubeadm, kops, or managed services
- Size: > 1GB combined

**K3s:**
- Single binary for all components
- Packaged together for simplicity
- One-line installation script
- Size: < 100MB

### 2. Datastore Options

**Kubernetes (K8s):**
```yaml
# Only supports etcd
etcd:
  - High-availability by default
  - Requires 3+ nodes for HA
  - More complex to manage
```

**K3s:**
```yaml
# Multiple options:
1. SQLite (default, single-server)
   - Simplest option
   - No external dependencies
   - Single-server only

2. Embedded etcd (HA)
   - Built into K3s
   - Automatic management
   - Simpler than standalone etcd

3. External database (MySQL, PostgreSQL)
   - Use existing database infrastructure
   - Alternative to etcd for HA
```

### 3. Default Components

| Component | K8s | K3s |
|-----------|-----|-----|
| Ingress Controller | Not included | Traefik (built-in) |
| Storage Provisioner | Not included | Local-path-provisioner |
| DNS | CoreDNS (separate) | CoreDNS (packaged) |
| Load Balancer | Cloud provider | ServiceLB (built-in) |
| Container Runtime | Docker/containerd | containerd |
| Network Plugin | Separate installation | Flannel (default) |

### 4. Resource Requirements

#### Minimum Requirements

**Kubernetes:**
- Control Plane: 2 CPU, 2GB RAM
- Worker Nodes: 1 CPU, 1GB RAM
- Total for HA: 6 CPU, 8GB RAM

**K3s:**
- Server: 1 CPU, 512MB RAM
- Agent: 0.5 CPU, 256MB RAM
- Total for HA: 2 CPU, 2GB RAM

#### Production Recommendations

**Kubernetes:**
- Control Plane: 4 CPU, 8GB RAM
- Worker Nodes: 2 CPU, 4GB RAM

**K3s:**
- Server: 2 CPU, 2GB RAM
- Agent: 1 CPU, 1GB RAM

### 5. Installation Comparison

#### Standard Kubernetes (kubeadm)

```bash
# Multiple steps required
sudo apt-get update
sudo apt-get install -y docker.io kubelet kubeadm kubectl

# Initialize control plane
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Configure kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config

# Install CNI plugin
kubectl apply -f flannel.yaml

# Join worker nodes
kubeadm join <master-ip>:6443 --token <token>
```

**Time: 15-30 minutes**

#### K3s Installation

```bash
# Server (one command)
curl -sfL https://get.k3s.io | sh -

# Agent (one command)
curl -sfL https://get.k3s.io | K3S_URL=https://server:6443 K3S_TOKEN=<token> sh -
```

**Time: < 2 minutes**

## Feature Comparison Matrix

| Feature | Kubernetes | K3s | Notes |
|---------|-----------|-----|-------|
| CNCF Certified | ✅ | ✅ | Both fully compliant |
| API Compatibility | ✅ | ✅ | 100% compatible |
| Helm Charts | ✅ | ✅ | Both support Helm |
| Custom Resources | ✅ | ✅ | Full CRD support |
| RBAC | ✅ | ✅ | Same implementation |
| Network Policies | ✅ | ✅ | Both supported |
| Cluster Autoscaling | ✅ | ⚠️ | Limited support |
| Cloud Provider Integration | ✅ | ⚠️ | K3s more limited |
| Multi-tenancy | ✅ | ✅ | Both supported |
| Service Mesh | ✅ | ✅ | Both compatible |

✅ Full support | ⚠️ Partial/Limited support

## When to Use Each

### Use Standard Kubernetes When:

1. **Large Enterprise Deployments**
   - 100+ nodes
   - Complex multi-region requirements
   - Extensive cloud provider integration needed

2. **Specific Requirements**
   - Need specific cloud provider features
   - Custom storage drivers
   - Legacy Kubernetes features

3. **Existing Infrastructure**
   - Already running managed K8s (EKS, AKS, GKE)
   - Team expertise in standard K8s operations

4. **Compliance Requirements**
   - Specific certifications needed
   - Enterprise support contracts

### Use K3s When:

1. **Edge Computing**
   - Remote locations
   - Limited connectivity
   - Resource constraints

2. **Development**
   - Local development clusters
   - Fast iteration cycles
   - Testing Kubernetes manifests

3. **Small to Medium Production**
   - 5-50 nodes
   - Standard workloads
   - Cost optimization needed

4. **IoT and ARM Devices**
   - Raspberry Pi clusters
   - ARM-based servers
   - Embedded systems

5. **CI/CD Environments**
   - Ephemeral test clusters
   - Quick setup/teardown
   - Pipeline integration

## Migration Considerations

### Moving from K8s to K3s

**Advantages:**
- Reduced operational complexity
- Lower resource usage
- Simplified maintenance

**Challenges:**
- Cloud provider feature compatibility
- Custom storage drivers may need replacement
- Load balancer configuration changes

### Moving from K3s to K8s

**Advantages:**
- More cloud provider integrations
- Greater ecosystem support
- Better scaling for very large clusters

**Challenges:**
- More complex operations
- Higher resource requirements
- More components to manage

## Performance Comparison

### Startup Time
- **K8s**: 5-10 minutes (full cluster)
- **K3s**: 30-60 seconds (single server)

### Memory Footprint (Idle)
- **K8s Control Plane**: ~1.5GB
- **K3s Server**: ~500MB

### API Response Time
- **Both**: Nearly identical (< 5ms difference)

## Code Compatibility

Both K3s and K8s use the same API, so your manifests work identically:

```yaml
# This deployment works the same on both K3s and K8s
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

## Key Takeaways

- K3s is fully Kubernetes-compatible with reduced complexity
- Choose based on scale, resources, and operational requirements
- K3s excels in edge, development, and small production scenarios
- Standard K8s better for large enterprise deployments
- Both are production-ready and CNCF certified

## Next Steps

In the next lesson, we'll explore K3s architecture in detail to understand how all the components work together.

## Quiz

1. What is the main difference in how K3s and K8s are packaged?
2. Which datastore options does K3s support that standard K8s doesn't?
3. Name three scenarios where K3s is preferred over standard K8s
4. Are Kubernetes manifests compatible between K3s and K8s?

**Answers at the end of this module**
