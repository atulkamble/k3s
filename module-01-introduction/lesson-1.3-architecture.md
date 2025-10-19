# Lesson 1.3: K3s Architecture Deep Dive

## Overview

This lesson explores the internal architecture of K3s, understanding how components work together and what makes K3s different from standard Kubernetes.

## K3s Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        K3s Server Node                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              K3s Server Binary                          │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  • API Server                                           │  │
│  │  • Controller Manager                                   │  │
│  │  • Scheduler                                            │  │
│  │  • Cloud Controller (optional)                          │  │
│  │  • Embedded Database (SQLite/etcd)                      │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │           Built-in Components                           │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  • Traefik (Ingress Controller)                        │  │
│  │  • CoreDNS (DNS Server)                                │  │
│  │  • Flannel (CNI Plugin)                                │  │
│  │  • Local-path-provisioner (Storage)                    │  │
│  │  • ServiceLB (Load Balancer)                           │  │
│  │  • Network Policy Controller                           │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │           Container Runtime                             │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  • containerd                                           │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │ K3s Protocol
                             │
┌─────────────────────────────────────────────────────────────────┐
│                       K3s Agent Nodes                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              K3s Agent Binary                           │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  • Kubelet                                              │  │
│  │  • Kube-proxy (or eBPF alternative)                     │  │
│  │  • Flannel CNI                                          │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │           Container Runtime                             │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  • containerd                                           │  │
│  │  • runc                                                 │  │
│  └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. K3s Server

The K3s server is the control plane that includes all Kubernetes master components in a single binary.

#### API Server
- RESTful API for cluster operations
- Authentication and authorization
- Admission control
- API versioning

#### Controller Manager
- Manages controller loops
- Node controller
- Replication controller
- Endpoints controller
- Service account & token controllers

#### Scheduler
- Watches for unscheduled pods
- Assigns pods to nodes
- Resource-aware scheduling
- Affinity/anti-affinity rules

#### Database Options

**SQLite (Default):**
```
Advantages:
- Zero configuration
- No external dependencies
- Perfect for single-server setups
- Automatic backups with K3s

Limitations:
- Single-server only
- No high availability
```

**Embedded etcd:**
```
Advantages:
- High availability
- No external database needed
- Managed by K3s

Usage:
- Multi-server clusters
- Production deployments
```

**External Database:**
```
Supported:
- MySQL
- PostgreSQL
- MariaDB

Advantages:
- Use existing database infrastructure
- Familiar backup/restore procedures
- High availability without etcd
```

### 2. Built-in Components

#### Traefik Ingress Controller

```yaml
# Automatically installed
# Configuration via Helm chart values
apiVersion: v1
kind: ConfigMap
metadata:
  name: traefik-config
  namespace: kube-system
data:
  # Custom Traefik configuration
```

Features:
- Automatic SSL/TLS certificates (Let's Encrypt)
- HTTP/HTTPS routing
- WebSocket support
- TCP/UDP routing

#### CoreDNS

Provides cluster DNS services:
```
Service Discovery:
  <service-name>.<namespace>.svc.cluster.local
  
Features:
  - Service name resolution
  - Pod DNS records
  - External name resolution
  - DNS-based service discovery
```

#### Flannel CNI

Default networking plugin:
```
Backend Options:
  - VXLAN (default)
  - host-gw (faster, requires L2 adjacency)
  - WireGuard (encrypted)
  
Configuration:
  - Automatic pod network CIDR
  - Cross-node pod communication
  - Network policies (via kube-router)
```

#### Local Path Provisioner

Automatic persistent volume provisioning:
```yaml
# Storage class automatically created
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-path
provisioner: rancher.io/local-path
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
```

Storage location: `/var/lib/rancher/k3s/storage/`

#### ServiceLB (Klipper-lb)

Built-in load balancer for LoadBalancer services:
```
How it works:
1. Creates a DaemonSet on selected nodes
2. Forwards traffic using iptables
3. Provides external IP from node IPs

Best for:
- On-premises deployments
- Development environments
- Small clusters without cloud load balancers
```

### 3. Container Runtime

K3s uses **containerd** by default:

```
Advantages:
- Lightweight
- Industry standard
- OCI compliant
- Better performance than Docker

Alternative:
- Docker can be used with --docker flag
- Not recommended (deprecated in K8s)
```

## Network Architecture

### Pod Networking

```
┌────────────────────────────────────────────────┐
│              Node 1 (10.0.0.10)                │
├────────────────────────────────────────────────┤
│  Pod Network: 10.42.0.0/24                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Pod A    │  │ Pod B    │  │ Pod C    │    │
│  │10.42.0.2 │  │10.42.0.3 │  │10.42.0.4 │    │
│  └──────────┘  └──────────┘  └──────────┘    │
└────────────────────────────────────────────────┘
                    │
                    │ Flannel VXLAN
                    │
┌────────────────────────────────────────────────┐
│              Node 2 (10.0.0.11)                │
├────────────────────────────────────────────────┤
│  Pod Network: 10.42.1.0/24                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Pod D    │  │ Pod E    │  │ Pod F    │    │
│  │10.42.1.2 │  │10.42.1.3 │  │10.42.1.4 │    │
│  └──────────┘  └──────────┘  └──────────┘    │
└────────────────────────────────────────────────┘
```

### Service Networking

```
Service Types:

1. ClusterIP (default)
   - Internal cluster communication
   - Virtual IP from service CIDR (10.43.0.0/16)
   
2. NodePort
   - Exposes service on each node's IP
   - Port range: 30000-32767
   
3. LoadBalancer
   - Uses ServiceLB or cloud provider
   - External access with load balancing
   
4. ExternalName
   - Maps to external DNS name
```

## Storage Architecture

```
┌─────────────────────────────────────────────┐
│         Storage Architecture                │
├─────────────────────────────────────────────┤
│                                             │
│  PersistentVolumeClaim (PVC)               │
│         │                                   │
│         ├─> StorageClass: local-path       │
│         │                                   │
│         ▼                                   │
│  PersistentVolume (PV)                     │
│         │                                   │
│         ▼                                   │
│  Host Path: /var/lib/rancher/k3s/storage/  │
│         │                                   │
│         ▼                                   │
│  Physical Storage on Node                  │
│                                             │
└─────────────────────────────────────────────┘
```

## High Availability Architecture

### Embedded etcd HA Setup

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  K3s Server  │◄────┤  K3s Server  │────►│  K3s Server  │
│   (etcd-1)   │     │   (etcd-2)   │     │   (etcd-3)   │
│  10.0.0.10   │     │  10.0.0.11   │     │  10.0.0.12   │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       │          etcd cluster quorum            │
       │                    │                    │
       └────────────────────┴────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
       ┌──────▼───────┐           ┌──────▼───────┐
       │  K3s Agent   │           │  K3s Agent   │
       │  10.0.0.20   │           │  10.0.0.21   │
       └──────────────┘           └──────────────┘
```

### External Database HA Setup

```
                ┌──────────────────┐
                │  Load Balancer   │
                │   (Optional)     │
                └────────┬─────────┘
                         │
       ┌─────────────────┼─────────────────┐
       │                 │                 │
┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐
│  K3s Server  │  │  K3s Server  │  │  K3s Server  │
│  10.0.0.10   │  │  10.0.0.11   │  │  10.0.0.12   │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │
                ┌────────▼────────┐
                │  MySQL/Postgres │
                │   HA Cluster    │
                └─────────────────┘
```

## File System Layout

```
/var/lib/rancher/k3s/
├── agent/
│   ├── containerd/          # Container runtime data
│   ├── images/              # Cached container images
│   └── pod-manifests/       # Static pod definitions
├── server/
│   ├── db/                  # SQLite database (if used)
│   ├── manifests/           # Auto-deploying manifests
│   ├── tls/                 # TLS certificates
│   └── token                # Cluster token
└── storage/                 # Local-path-provisioner volumes

/etc/rancher/k3s/
├── k3s.yaml                 # Kubeconfig file
└── config.yaml              # K3s configuration (optional)
```

## Process Architecture

### Server Node

```bash
# Main processes on server
k3s server
  ├─ containerd
  │   └─ containerd-shim (per container)
  ├─ traefik (in containerd)
  ├─ coredns (in containerd)
  ├─ local-path-provisioner (in containerd)
  └─ metrics-server (in containerd)
```

### Agent Node

```bash
# Main processes on agent
k3s agent
  └─ containerd
      └─ containerd-shim (per container)
```

## Security Architecture

### Authentication & Authorization

```
┌──────────────────────────────────────────┐
│     Authentication Methods               │
├──────────────────────────────────────────┤
│  • X.509 Client Certificates            │
│  • Service Account Tokens                │
│  • Bootstrap Tokens                      │
│  • Static Token File (optional)          │
└──────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│     Authorization (RBAC)                 │
├──────────────────────────────────────────┤
│  • Role-Based Access Control            │
│  • Node Authorization                    │
│  • Webhook Mode (optional)               │
└──────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│     Admission Control                    │
├──────────────────────────────────────────┤
│  • PodSecurity                           │
│  • ResourceQuota                         │
│  • LimitRanger                           │
│  • ServiceAccount                        │
└──────────────────────────────────────────┘
```

### Network Security

```
Security Features:
1. TLS encryption between components
2. Automatic certificate management
3. Network policies support
4. Private registry authentication
5. Secrets encryption at rest (optional)
```

## Key Takeaways

- K3s packages all control plane components in a single binary
- Built-in components reduce setup complexity
- Multiple database options for different deployment scenarios
- Containerd provides efficient container runtime
- HA is achievable with embedded etcd or external database
- Security features are enabled by default

## Next Steps

Now that you understand K3s architecture, you're ready to start installing K3s on different platforms. The next module covers installation procedures for macOS, Windows, Linux, EC2, and Azure VMs.

## Quiz

1. What container runtime does K3s use by default?
2. Name three built-in components that come with K3s
3. What are the three database options available for K3s?
4. Where does the local-path-provisioner store volumes by default?
5. What is the default CNI plugin in K3s?

**Answers at the end of this module**
