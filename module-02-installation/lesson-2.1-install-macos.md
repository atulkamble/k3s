# Lesson 2.1: Installing K3s on macOS

## Overview

Learn how to install and run K3s on macOS using different methods. macOS doesn't support K3s natively, so we'll use containerized solutions.

## Prerequisites

- macOS 10.15 (Catalina) or later
- At least 4GB of RAM
- Command-line familiarity
- Administrative access

## Installation Methods

### Method 1: Using Rancher Desktop (Recommended for Beginners)

Rancher Desktop provides a complete Kubernetes environment with a GUI.

#### Step 1: Install Rancher Desktop

```bash
# Using Homebrew
brew install --cask rancher

# Or download from: https://rancherdesktop.io/
```

#### Step 2: Configure Rancher Desktop

1. Launch Rancher Desktop
2. In Preferences, select:
   - **Kubernetes Version**: Latest
   - **Container Runtime**: containerd
   - **Kubernetes Distribution**: K3s

3. Click "Apply" and wait for K3s to start

#### Step 3: Verify Installation

```bash
# Check kubectl is configured
kubectl version

# View cluster info
kubectl cluster-info

# Check nodes
kubectl get nodes
```

### Method 2: Using k3d (K3s in Docker)

k3d runs K3s clusters in Docker containers, perfect for development.

#### Step 1: Install Docker Desktop

```bash
# Using Homebrew
brew install --cask docker

# Or download from: https://www.docker.com/products/docker-desktop
```

Launch Docker Desktop and ensure it's running.

#### Step 2: Install k3d

```bash
# Using Homebrew
brew install k3d

# Or using curl
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

#### Step 3: Create a K3s Cluster

```bash
# Create a simple single-node cluster
k3d cluster create mycluster

# Create a multi-node cluster
k3d cluster create mycluster \
  --servers 1 \
  --agents 3 \
  --port 8080:80@loadbalancer

# Create cluster with specific K3s version
k3d cluster create mycluster --image rancher/k3s:v1.27.4-k3s1
```

#### Step 4: Verify Installation

```bash
# List clusters
k3d cluster list

# Check nodes
kubectl get nodes

# Check all pods
kubectl get pods -A
```

#### Step 5: Manage Clusters

```bash
# Stop cluster
k3d cluster stop mycluster

# Start cluster
k3d cluster start mycluster

# Delete cluster
k3d cluster delete mycluster

# Get kubeconfig
k3d kubeconfig get mycluster
```

### Method 3: Using Multipass with K3s

Multipass creates Ubuntu VMs where you can run native K3s.

#### Step 1: Install Multipass

```bash
# Using Homebrew
brew install multipass
```

#### Step 2: Create Ubuntu VM

```bash
# Create VM with 2 CPUs, 2GB RAM, 10GB disk
multipass launch --name k3s-node \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  focal
```

#### Step 3: Install K3s in VM

```bash
# Access the VM
multipass shell k3s-node

# Install K3s
curl -sfL https://get.k3s.io | sh -

# Check installation
sudo k3s kubectl get nodes

# Exit VM
exit
```

#### Step 4: Configure kubectl on macOS

```bash
# Get the kubeconfig from VM
multipass exec k3s-node -- sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/k3s-config

# Get VM IP
VM_IP=$(multipass info k3s-node | grep IPv4 | awk '{print $2}')

# Update kubeconfig with correct IP
sed -i '' "s/127.0.0.1/$VM_IP/g" ~/.kube/k3s-config

# Set KUBECONFIG
export KUBECONFIG=~/.kube/k3s-config

# Test connection
kubectl get nodes
```

#### Step 5: Manage Multipass VM

```bash
# Stop VM
multipass stop k3s-node

# Start VM
multipass start k3s-node

# Delete VM
multipass delete k3s-node
multipass purge
```

## Configuration Examples

### k3d Configuration File

Create `k3d-config.yaml`:

```yaml
apiVersion: k3d.io/v1alpha5
kind: Simple
metadata:
  name: mycluster
servers: 1
agents: 2
image: rancher/k3s:v1.27.4-k3s1
ports:
  - port: 8080:80
    nodeFilters:
      - loadbalancer
  - port: 8443:443
    nodeFilters:
      - loadbalancer
options:
  k3s:
    extraArgs:
      - arg: --disable=traefik
        nodeFilters:
          - server:*
  kubeconfig:
    updateDefaultKubeconfig: true
    switchCurrentContext: true
```

Use it:

```bash
k3d cluster create --config k3d-config.yaml
```

### Rancher Desktop Configuration

Create `~/.rd/k3s-config.yaml`:

```yaml
# K3s server configuration
write-kubeconfig-mode: "0644"
tls-san:
  - "localhost"
  - "127.0.0.1"
disable:
  - traefik  # Disable if using custom ingress
node-taint:
  - "node-role.kubernetes.io/control-plane:NoSchedule"
```

## Accessing Services

### Port Forwarding

```bash
# Forward a pod's port
kubectl port-forward pod/myapp-pod 8080:80

# Forward a service's port
kubectl port-forward service/myapp-service 8080:80

# Access in browser
open http://localhost:8080
```

### Using k3d with LoadBalancer

```bash
# Create cluster with port mapping
k3d cluster create dev \
  --port 8080:80@loadbalancer \
  --port 8443:443@loadbalancer

# Deploy nginx
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Access at http://localhost:8080
```

## Troubleshooting

### Common Issues

#### 1. kubectl not found

```bash
# Install kubectl
brew install kubectl

# Or use k3s kubectl (in Multipass)
alias kubectl='multipass exec k3s-node -- sudo k3s kubectl'
```

#### 2. Cannot connect to cluster

```bash
# Check Docker is running (for k3d)
docker info

# Check kubeconfig
kubectl config view

# Check current context
kubectl config current-context

# Switch context
kubectl config use-context k3d-mycluster
```

#### 3. k3d cluster won't start

```bash
# Check Docker resources
# Docker Desktop > Preferences > Resources
# Increase CPU and Memory

# Check logs
k3d cluster list
docker logs k3d-mycluster-server-0
```

#### 4. Multipass VM issues

```bash
# Check VM status
multipass list

# View VM logs
multipass exec k3s-node -- sudo journalctl -u k3s

# Restart VM
multipass restart k3s-node
```

## Performance Optimization

### k3d Optimizations

```bash
# Use host network for better performance
k3d cluster create dev --network host

# Disable unnecessary features
k3d cluster create dev \
  --k3s-arg "--disable=traefik@server:*" \
  --k3s-arg "--disable=metrics-server@server:*"

# Use volume mounts for faster I/O
k3d cluster create dev \
  --volume /tmp/k3d:/tmp/k3d@all
```

### Multipass Optimizations

```bash
# Allocate more resources
multipass launch --name k3s-node \
  --cpus 4 \
  --memory 4G \
  --disk 20G

# Use faster disk
multipass set local.driver=qemu
```

## Uninstallation

### Remove k3d

```bash
# Delete all clusters
k3d cluster delete --all

# Uninstall k3d
brew uninstall k3d
```

### Remove Rancher Desktop

```bash
# Uninstall via Homebrew
brew uninstall --cask rancher

# Or use Application folder
# Drag Rancher Desktop to Trash
```

### Remove Multipass

```bash
# Delete all VMs
multipass delete --all --purge

# Uninstall Multipass
brew uninstall multipass
```

## Best Practices for macOS

1. **Use k3d for development**: Fast, lightweight, easy to manage
2. **Use Rancher Desktop for GUI**: Great for beginners
3. **Use Multipass for production-like testing**: Native K3s experience
4. **Manage resources**: Don't run all solutions simultaneously
5. **Use contexts**: Switch between multiple clusters easily
6. **Backup configs**: Keep your k3d and k3s configurations in version control

## Quick Reference Commands

```bash
# k3d
k3d cluster create <name>
k3d cluster list
k3d cluster start/stop <name>
k3d cluster delete <name>

# Multipass
multipass launch --name <name>
multipass list
multipass shell <name>
multipass stop/start <name>
multipass delete <name>

# kubectl
kubectl config get-contexts
kubectl config use-context <context>
kubectl get all -A
```

## Next Steps

- Deploy your first application
- Set up ingress for web services
- Configure persistent storage
- Explore advanced k3d features

## Additional Resources

- [k3d Documentation](https://k3d.io/)
- [Rancher Desktop Docs](https://docs.rancherdesktop.io/)
- [Multipass Documentation](https://multipass.run/docs)
- [K3s macOS GitHub Issues](https://github.com/k3s-io/k3s/issues)

## Lab Exercise

**Task**: Create a k3d cluster with 3 agent nodes and deploy a simple web application.

```bash
# Create cluster
k3d cluster create lab --agents 3

# Deploy application
kubectl create deployment hello --image=nginxdemos/hello
kubectl expose deployment hello --port=80 --type=LoadBalancer

# Access application
kubectl port-forward service/hello 8080:80
# Open http://localhost:8080

# Cleanup
k3d cluster delete lab
```
