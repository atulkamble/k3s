# Lesson 2.3: Installing K3s on Linux

## Overview

Linux is the native platform for K3s. This lesson covers installation on various Linux distributions including Ubuntu, Debian, CentOS, RHEL, and others.

## Prerequisites

- Linux system (64-bit)
- At least 512MB RAM (2GB+ recommended)
- Root or sudo access
- Internet connection

## Supported Distributions

- Ubuntu 18.04+
- Debian 10+
- CentOS 7/8
- RHEL 7/8
- Fedora 33+
- openSUSE Leap 15+
- Arch Linux
- Raspberry Pi OS

## Quick Installation

### Single-Server Setup

The fastest way to get started:

```bash
# Install K3s server
curl -sfL https://get.k3s.io | sh -

# Check status
sudo systemctl status k3s

# Verify installation
sudo kubectl get nodes
```

That's it! K3s is now running.

## Detailed Installation Steps

### Step 1: System Preparation

#### Update System

```bash
# Ubuntu/Debian
sudo apt update && sudo apt upgrade -y

# CentOS/RHEL
sudo yum update -y

# Fedora
sudo dnf update -y
```

#### Check System Requirements

```bash
# Check kernel version (3.10+)
uname -r

# Check available memory
free -h

# Check disk space
df -h
```

### Step 2: Install K3s Server

#### Basic Installation

```bash
# Install with default settings
curl -sfL https://get.k3s.io | sh -
```

#### Installation with Options

```bash
# Install specific version
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.27.4+k3s1 sh -

# Install without traefik
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik" sh -

# Install with custom node name
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--node-name myserver" sh -

# Install with external database
curl -sfL https://get.k3s.io | sh -s - server \
  --datastore-endpoint="mysql://username:password@tcp(hostname:3306)/database"
```

### Step 3: Configure kubectl Access

#### For Root User

```bash
# kubectl is automatically configured
sudo kubectl get nodes
```

#### For Non-Root User

```bash
# Create .kube directory
mkdir -p ~/.kube

# Copy kubeconfig
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Set proper permissions
chmod 600 ~/.kube/config

# Test
kubectl get nodes
```

#### Install kubectl (if not using k3s kubectl)

```bash
# Ubuntu/Debian
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

### Step 4: Get Node Token (for adding agents)

```bash
# Get the node token
sudo cat /var/lib/rancher/k3s/server/node-token

# Or save it to a variable
K3S_TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)
K3S_URL="https://$(hostname -I | awk '{print $1}'):6443"
echo "Token: $K3S_TOKEN"
echo "URL: $K3S_URL"
```

## Adding Agent Nodes

### Step 1: Install K3s Agent

On the agent node:

```bash
# Replace with your server IP and token
curl -sfL https://get.k3s.io | K3S_URL=https://<server-ip>:6443 \
  K3S_TOKEN=<node-token> sh -
```

### Step 2: Verify Agent Connection

On the server:

```bash
# Check nodes
sudo kubectl get nodes

# View node details
sudo kubectl describe node <node-name>
```

## Configuration File Method

### Create Configuration File

```bash
# Create config directory
sudo mkdir -p /etc/rancher/k3s

# Create configuration file
sudo tee /etc/rancher/k3s/config.yaml > /dev/null <<EOF
write-kubeconfig-mode: "0644"
tls-san:
  - "$(hostname -I | awk '{print $1}')"
  - "$(hostname)"
disable:
  - traefik
  - servicelb
node-name: "k3s-server-01"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
cluster-dns: "10.43.0.10"
EOF
```

### Install with Configuration

```bash
# Install K3s (will use /etc/rancher/k3s/config.yaml)
curl -sfL https://get.k3s.io | sh -
```

## Advanced Installation Scenarios

### High Availability with Embedded etcd

#### Server 1 (Initialize cluster)

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --tls-san=<load-balancer-ip>
```

#### Server 2 & 3 (Join cluster)

```bash
# Get token from server 1
K3S_TOKEN=$(ssh server1 'sudo cat /var/lib/rancher/k3s/server/node-token')

# Join cluster
curl -sfL https://get.k3s.io | sh -s - server \
  --server https://<server1-ip>:6443 \
  --token $K3S_TOKEN \
  --tls-san=<load-balancer-ip>
```

### High Availability with External Database

#### Prepare MySQL Database

```sql
CREATE DATABASE k3s;
CREATE USER 'k3s'@'%' IDENTIFIED BY 'SecurePassword123!';
GRANT ALL PRIVILEGES ON k3s.* TO 'k3s'@'%';
FLUSH PRIVILEGES;
```

#### Install K3s Servers

```bash
# On each server
curl -sfL https://get.k3s.io | sh -s - server \
  --datastore-endpoint="mysql://k3s:SecurePassword123!@tcp(mysql-server:3306)/k3s" \
  --tls-san=<load-balancer-ip>
```

### Air-Gapped Installation

#### Step 1: Download K3s Binary and Images

On a connected machine:

```bash
# Download K3s binary
wget https://github.com/k3s-io/k3s/releases/download/v1.27.4+k3s1/k3s

# Download images
wget https://github.com/k3s-io/k3s/releases/download/v1.27.4+k3s1/k3s-airgap-images-amd64.tar.gz
```

#### Step 2: Transfer and Install

On the air-gapped machine:

```bash
# Copy binary
sudo cp k3s /usr/local/bin/k3s
sudo chmod +x /usr/local/bin/k3s

# Create images directory
sudo mkdir -p /var/lib/rancher/k3s/agent/images/

# Copy images
sudo cp k3s-airgap-images-amd64.tar.gz /var/lib/rancher/k3s/agent/images/

# Install
INSTALL_K3S_SKIP_DOWNLOAD=true ./install.sh
```

## System Service Management

### Service Commands

```bash
# Check status
sudo systemctl status k3s

# Start service
sudo systemctl start k3s

# Stop service
sudo systemctl stop k3s

# Restart service
sudo systemctl restart k3s

# Enable at boot
sudo systemctl enable k3s

# Disable at boot
sudo systemctl disable k3s

# View logs
sudo journalctl -u k3s -f
```

### Service Configuration

Edit `/etc/systemd/system/k3s.service.env`:

```bash
K3S_OPTS="--disable traefik --node-name mynode"
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart k3s
```

## Firewall Configuration

### UFW (Ubuntu)

```bash
# Allow K3s API
sudo ufw allow 6443/tcp

# Allow kubelet metrics
sudo ufw allow 10250/tcp

# Allow flannel VXLAN
sudo ufw allow 8472/udp

# Allow NodePort services (optional)
sudo ufw allow 30000:32767/tcp

# Reload
sudo ufw reload
```

### firewalld (CentOS/RHEL)

```bash
# Add K3s ports
sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --add-port=8472/udp
sudo firewall-cmd --permanent --add-port=30000-32767/tcp

# Reload
sudo firewall-cmd --reload
```

### iptables

```bash
# Allow K3s API
sudo iptables -A INPUT -p tcp --dport 6443 -j ACCEPT

# Allow kubelet
sudo iptables -A INPUT -p tcp --dport 10250 -j ACCEPT

# Allow flannel
sudo iptables -A INPUT -p udp --dport 8472 -j ACCEPT

# Save rules (Ubuntu/Debian)
sudo netfilter-persistent save

# Save rules (CentOS/RHEL)
sudo iptables-save > /etc/sysconfig/iptables
```

## Verification and Testing

### Check Installation

```bash
# Check nodes
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Check all resources
kubectl get all -A

# Cluster info
kubectl cluster-info

# Component status
kubectl get cs
```

### Deploy Test Application

```bash
# Create deployment
kubectl create deployment nginx --image=nginx

# Expose service
kubectl expose deployment nginx --port=80 --type=NodePort

# Get service details
kubectl get svc nginx

# Test access
NODE_PORT=$(kubectl get svc nginx -o jsonpath='{.spec.ports[0].nodePort}')
curl http://localhost:$NODE_PORT

# Cleanup
kubectl delete deployment nginx
kubectl delete svc nginx
```

## Troubleshooting

### Common Issues

#### 1. K3s won't start

```bash
# Check logs
sudo journalctl -u k3s -n 100 --no-pager

# Check system resources
free -h
df -h

# Check for port conflicts
sudo netstat -tulpn | grep :6443

# Reset and reinstall
sudo /usr/local/bin/k3s-uninstall.sh
curl -sfL https://get.k3s.io | sh -
```

#### 2. Cannot connect with kubectl

```bash
# Check kubeconfig
cat ~/.kube/config

# Check API server
curl -k https://localhost:6443

# Use k3s kubectl
sudo k3s kubectl get nodes

# Fix permissions
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
```

#### 3. Agent won't join cluster

```bash
# Verify server is reachable
curl -k https://<server-ip>:6443

# Check token is correct
echo $K3S_TOKEN

# Check firewall
sudo iptables -L -n | grep 6443

# View agent logs
sudo journalctl -u k3s-agent -f
```

#### 4. Pods stuck in pending

```bash
# Check node status
kubectl get nodes

# Check pod details
kubectl describe pod <pod-name>

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check storage
kubectl get pv
kubectl get pvc
```

## Performance Tuning

### Kernel Parameters

Edit `/etc/sysctl.conf`:

```bash
# Increase limits
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
fs.inotify.max_user_instances=8192
fs.inotify.max_user_watches=524288
```

Apply:

```bash
sudo sysctl -p
```

### Resource Limits

Edit `/etc/security/limits.conf`:

```
* soft nofile 65536
* hard nofile 65536
* soft nproc 65536
* hard nproc 65536
```

## Uninstallation

### Remove K3s Server

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

### Remove K3s Agent

```bash
sudo /usr/local/bin/k3s-agent-uninstall.sh
```

### Clean Up Completely

```bash
# Remove directories
sudo rm -rf /var/lib/rancher
sudo rm -rf /etc/rancher

# Remove kubeconfig
rm -rf ~/.kube
```

## Best Practices for Linux

1. **Use systemd for management**: Reliable service control
2. **Configure firewall properly**: Security first
3. **Use configuration files**: Easier to manage and version
4. **Regular backups**: Backup /var/lib/rancher/k3s
5. **Monitor logs**: Set up log rotation
6. **Update regularly**: Keep K3s up to date
7. **Use non-root access**: Configure kubectl for regular users

## Quick Reference

```bash
# Installation
curl -sfL https://get.k3s.io | sh -

# Service
sudo systemctl start/stop/restart/status k3s

# kubectl
kubectl get nodes
kubectl get pods -A

# Logs
sudo journalctl -u k3s -f

# Token
sudo cat /var/lib/rancher/k3s/server/node-token

# Uninstall
sudo /usr/local/bin/k3s-uninstall.sh
```

## Next Steps

- Set up multi-node cluster
- Configure persistent storage
- Deploy applications
- Set up monitoring

## Additional Resources

- [K3s Linux Documentation](https://docs.k3s.io/)
- [K3s GitHub](https://github.com/k3s-io/k3s)
- [K3s System Requirements](https://docs.k3s.io/installation/requirements)

## Lab Exercise

**Task**: Set up a 2-node K3s cluster on Linux.

```bash
# On server node
curl -sfL https://get.k3s.io | sh -
K3S_TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)
SERVER_IP=$(hostname -I | awk '{print $1}')

# On agent node
curl -sfL https://get.k3s.io | K3S_URL=https://$SERVER_IP:6443 \
  K3S_TOKEN=$K3S_TOKEN sh -

# Verify from server
kubectl get nodes

# Deploy test app
kubectl create deployment test --image=nginx --replicas=3
kubectl expose deployment test --port=80 --type=NodePort

# Cleanup
kubectl delete deployment test
kubectl delete svc test
```
